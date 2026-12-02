# ESP32 Xiaozhi — AdGuard Home API monitoring

**Date:** 2 December 2026  
**Status:** Core integration complete; operational hardening remains future work.

## Objective

Extend the existing voice-driven HomelabDNS MCP server with read-only AdGuard Home health and aggregate DNS statistics. Reuse the existing ESP32, Python virtual environment and systemd bridge without changing DNS settings, firmware or installing additional dependencies.

## Architecture

```mermaid
flowchart LR
    A[ESP32 Xiaozhi] <--> B[Xiaozhi cloud]
    B <-->|Existing MCP bridge| C[ansible01 / FastMCP]
    C -->|HTTP GET / Basic authentication| D[AdGuard Home]
    C --> E[BIND9]
    C --> F[Prometheus]
```

| Component | Configuration |
| --- | --- |
| Automation controller | Debian LXC 202, ansible01, pve3080b |
| MCP working directory | /opt/xiaozhi-mcp |
| Service | xiaozhi-mcp.service |
| Service account and group | xiaozhi-mcp |
| Python interpreter | /opt/xiaozhi-mcp/.venv/bin/python |
| AdGuard Home | 192.168.1.129:80, v0.107.79 |
| DNS service port | 53 |

## Implementation

The API endpoints were first tested with curl, using an interactive password prompt rather than embedding credentials in shell history.

```bash
curl -i --max-time 10 http://192.168.1.129/control/status
curl -i -u '<ADGUARD_USER>' --max-time 10 http://192.168.1.129/control/status
curl -sS -u '<ADGUARD_USER>' --max-time 10 http://192.168.1.129/control/stats | python3 -m json.tool
```

The first unauthenticated request returned HTTP 401, demonstrating HTTP reachability. The authenticated status request returned HTTP 200 and JSON. Both endpoints were subsequently validated.

### Credential management

A separate credential file was created outside the Git working tree. The existing bridge.env was left unchanged.

```bash
install -d -m 750 -o root -g xiaozhi-mcp /etc/xiaozhi-mcp
# Initial creation only; this command would truncate an existing file.
install -m 640 -o root -g xiaozhi-mcp /dev/null /etc/xiaozhi-mcp/adguard.env
nano /etc/xiaozhi-mcp/adguard.env
runuser -u xiaozhi-mcp -- test -r /etc/xiaozhi-mcp/adguard.env && echo "OK: arquivo acessivel"
```

Configuration template (placeholders only):

```ini
ADGUARD_URL=http://192.168.1.129
ADGUARD_USER=YOUR_USERNAME
ADGUARD_PASSWORD=YOUR_PASSWORD
```

The simple parser expects literal unquoted values, splitting each line at its first equals sign. Directory permissions are 750 and file permissions 640, owned by root with group xiaozhi-mcp. The service account's read access was confirmed.

### Python tools

Two standalone modules were added in /opt/xiaozhi-mcp. They use the standard library: json, base64 and urllib.request. Both use a ten-second request timeout and catch exceptions to return structured errors.

```python
# Shared request pattern used in both scripts (illustrative extraction).
import json
import base64
import urllib.request

def request_adguard(endpoint):
    config = {}
    with open("/etc/xiaozhi-mcp/adguard.env") as file:
        for line in file:
            if "=" in line:
                key, value = line.rstrip("\n").split("=", 1)
                config[key.strip()] = value
    credentials = config["ADGUARD_USER"] + ":" + config["ADGUARD_PASSWORD"]
    token = base64.b64encode(credentials.encode()).decode()
    request = urllib.request.Request(config["ADGUARD_URL"] + endpoint)
    request.add_header("Authorization", "Basic " + token)
    with urllib.request.urlopen(request, timeout=10) as response:
        return json.load(response)
```

The deployed scripts each contain their own request logic; the shared helper above is an explanatory extract, not a deployed refactor.

| Script / tool | Endpoint | Returned fields |
| --- | --- | --- |
| check_adguard.py / check_adguard | /control/status | status, service, version, running, protection_enabled, dns_port |
| adguard_stats.py / adguard_stats | /control/stats | status, service, dns_queries, blocked_queries, blocked_percentage, avg_processing_time_ms, time_units, period_intervals |

The statistics tool calculates blocked queries divided by total queries times 100 (with a zero-total guard), converts average processing time from seconds to milliseconds, and reports the API's interval units and count. It does not return client identifiers or queried domains.

### MCP registration

The existing check_dns.py remains the FastMCP entry point. A backup was created before modification.

```bash
cp -a /opt/xiaozhi-mcp/check_dns.py /opt/xiaozhi-mcp/check_dns.py.before_adguard.bak
```

The following imports and registrations were added to the existing module, before its main guard, preserving check_dns, check_servers and get_desktop_status:

```python
from check_adguard import check_adguard
from adguard_stats import adguard_stats

# Register after the existing tools, using the existing mcp instance.
mcp.tool(
    description="Check AdGuard Home service status and DNS protection."
)(check_adguard)

mcp.tool(
    description="Get AdGuard DNS statistics and blocking percentage."
)(adguard_stats)
```

## Validation evidence

Commands executed as the actual service account:

```bash
cd /opt/xiaozhi-mcp
runuser -u xiaozhi-mcp -- .venv/bin/python check_adguard.py
runuser -u xiaozhi-mcp -- .venv/bin/python adguard_stats.py
runuser -u xiaozhi-mcp -- .venv/bin/python -B -c 'import check_dns; print("OK: MCP tools loaded")'
```

Observed health result:

```json
{
  "status": "success",
  "service": "AdGuard Home",
  "version": "v0.107.79",
  "running": true,
  "protection_enabled": true,
  "dns_port": 53
}
```

Observed statistics snapshot:

```json
{
  "status": "success",
  "service": "AdGuard Home",
  "dns_queries": 63141,
  "blocked_queries": 3205,
  "blocked_percentage": 5.08,
  "avg_processing_time_ms": 15.36,
  "time_units": "hours",
  "period_intervals": 24
}
```

These are DNS queries, not unique advertisements or devices. The 24 hourly intervals can include a partial current hour. The timing is the API's average processing metric, not end-to-end voice latency.

The import check returned `OK: MCP tools loaded`. The bridge restart and voice-test procedure was then provided:

```bash
systemctl restart xiaozhi-mcp.service
systemctl status xiaozhi-mcp.service --no-pager -l
```

The operator confirmed that the device answered all questions. Example prompts covered AdGuard status, query count, blocked count and processing time; regression prompts covered the existing tools. Individual voice transcripts and the post-restart systemctl output were not captured in this session.

## Troubleshooting

| Symptom | Diagnosis and resolution |
| --- | --- |
| HTTP 401 with admin | Incorrect username; used the actual account name and interactive password. HTTP 200 confirmed. |
| JSON parser reported Expecting value | Empty HTTP response; inspected HTTP headers instead of assuming JSON was returned. |
| sudo: command not found | Used runuser from root; no new package required. |
| Python HTTP 401 | Incorrect password in adguard.env; corrected locally and reran successfully. |
| SyntaxError in check_dns.py | Duplicated text during paste. Restored backup, inserted imports and registrations incrementally, validated import before restart. |

## Security and limitations

- Tools perform only GET requests; no DNS settings were changed. This is application-level read-only behaviour, not a verified read-only AdGuard account permission.
- Basic authentication over HTTP is not encrypted; Base64 is encoding, not encryption. HTTPS and narrower credential scope remain desirable.
- Credentials are plaintext at rest, protected by filesystem permissions. Never publish the environment files, MCP tokens, personal account identifiers or raw query logs.
- Only health and aggregated statistics are returned to the voice integration; aggregate infrastructure information still traverses the existing cloud path.
- An earlier upstream statistics snapshot showed Quad9 and the LAN router, but not BIND9. This is not proof of a forwarding failure: conditional internal queries require a separate targeted test.
- Network-wide DNS adoption, full LXC reboot recovery, outage simulation and long-term stability were not established by this session.

## Rollback

If the new tools cause a problem, restore the pre-change entry point and restart the bridge:

```bash
cp -a /opt/xiaozhi-mcp/check_dns.py.before_adguard.bak /opt/xiaozhi-mcp/check_dns.py
cd /opt/xiaozhi-mcp
runuser -u xiaozhi-mcp -- .venv/bin/python -B -c 'import check_dns; print("OK: MCP tools loaded")'
systemctl restart xiaozhi-mcp.service
systemctl status xiaozhi-mcp.service --no-pager -l
```

Retest DNS, server availability and desktop temperature. This rollback procedure is documented but was not exercised after the successful deployment.

## Learning outcomes and closure

Practical experience: Linux permissions and service accounts, HTTP status codes, REST API authentication, JSON processing, Python exception handling, MCP tool registration, staged deployment and regression testing.

The core voice monitoring extension is complete based on successful standalone API/script tests, import validation and operator-confirmed voice responses. The broader AdGuard/BIND9 validation remains a separate task. Further CPU, memory and storage tools are optional future extensions.

Related: [Initial DNS integration](xiaozhi-esp32-mcp-dns-2026-11-22.md), [Prometheus monitoring](xiaozhi-esp32-mcp-prometheus-2026-11-26.md), [Desktop monitoring](xiaozhi-esp32-mcp-desktop-2026-11-28.md).
