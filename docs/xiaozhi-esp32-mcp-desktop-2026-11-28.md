# Voice-driven CPU and GPU temperature monitoring

**Date:** 28 November 2026  
**Status:** Core integration validated by the operator.

## Objective

Extend the existing [Xiaozhi Prometheus integration](xiaozhi-esp32-mcp-prometheus-2026-11-26.md) to report desktop CPU and GPU temperatures by voice, while preserving DNS and infrastructure availability checks. Reuse the existing Windows Exporter, LibreHardwareMonitor metrics, Prometheus and FastMCP bridge without new hardware or services.

## Architecture

```text
Intel Core i5-14400F / NVIDIA RTX 4070 Ti
  -> existing Windows sensor collection / Windows Exporter
  -> Prometheus on monitor01
  -> get_desktop_status.py on ansible01 (LXC 202)
  -> existing FastMCP bridge / Xiaozhi service
  -> ESP32 spoken response
```

## Metric discovery and validation

The Prometheus metric-name API identified two custom metrics. Direct instant queries confirmed exactly one returned series for each, labelled `instance="PiottoDesktop",job="windows_exporter"`.

| Metric | Observed value |
| --- | --- |
| msi_cpu_temperature_celsius | 37 °C |
| msi_gpu_temperature_celsius | 33 °C |

These are observed readings, not permanent values or independently calibrated measurements.

```bash
curl -sS --max-time 10 'http://192.168.1.238:9090/api/v1/query?query=msi_cpu_temperature_celsius' | python3 -m json.tool
curl -sS --max-time 10 'http://192.168.1.238:9090/api/v1/query?query=msi_gpu_temperature_celsius' | python3 -m json.tool
```

## Implementation

Create `/opt/xiaozhi-mcp/get_desktop_status.py` using the existing Python environment:

```python
import json
import urllib.request
import urllib.parse
import math

PROMETHEUS_URL = "http://192.168.1.238:9090/api/v1/query"


def query_metric(metric):
    params = urllib.parse.urlencode({"query": metric})
    url = f"{PROMETHEUS_URL}?{params}"

    with urllib.request.urlopen(url, timeout=5) as response:
        data = json.load(response)

    if data.get("status") != "success":
        raise ValueError("Prometheus query failed")

    results = data["data"]["result"]

    if len(results) != 1:
        return None

    value = float(results[0]["value"][1])

    return round(value, 1) if math.isfinite(value) else None


def get_desktop_status() -> dict:
    """Get the current CPU and GPU temperatures of PiottoDesktop in Celsius."""

    try:
        available = query_metric(
            'up{instance="PiottoDesktop",job="windows_exporter"}'
        )

        if available != 1:
            return {
                "status": "unavailable",
                "message": "Desktop monitoring is unavailable"
            }

        cpu = query_metric(
            'msi_cpu_temperature_celsius{instance="PiottoDesktop"}'
        )

        gpu = query_metric(
            'msi_gpu_temperature_celsius{instance="PiottoDesktop"}'
        )

        return {
            "status": "success" if cpu is not None and gpu is not None else "partial",
            "desktop": "PiottoDesktop",
            "cpu_temperature_celsius": cpu,
            "gpu_temperature_celsius": gpu
        }

    except Exception as error:
        return {
            "status": "failed",
            "error": str(error)
        }
```

The availability check precedes the sensor queries. URL encoding, bounded HTTP waits, finite-number validation and explicit missing-data states reduce misleading responses. Three sequential queries may take up to roughly 15 seconds in timeout scenarios (excluding other overhead).

## Deployment and rollback

The existing MCP entry point is `check_dns.py`. Preserve the previous two-tool version before adding the new import and registration.

```bash
cd /opt/xiaozhi-mcp
cp check_dns.py check_dns.py.before_desktop.bak
# Add the following import alongside check_servers:
# from get_desktop_status import get_desktop_status
# Register before the main guard:
# mcp.tool()(get_desktop_status)
.venv/bin/python -m py_compile check_dns.py check_servers.py get_desktop_status.py
systemctl restart xiaozhi-mcp
systemctl status xiaozhi-mcp --no-pager
```

If registration causes problems, restore the saved entry point and restart:

```bash
cd /opt/xiaozhi-mcp
cp check_dns.py.before_desktop.bak check_dns.py
systemctl restart xiaozhi-mcp
```

## Validation evidence

Standalone test:

```bash
.venv/bin/python -c 'from get_desktop_status import get_desktop_status; import json; print(json.dumps(get_desktop_status(), indent=2))'
```

Observed output:

```json
{
  "status": "success",
  "desktop": "PiottoDesktop",
  "cpu_temperature_celsius": 37.0,
  "gpu_temperature_celsius": 33.0
}
```

The operator confirmed successful spoken responses to all five requested tests: CPU temperature, GPU temperature, combined temperatures, server availability and DNS resolution. This provides functional integration and regression evidence. Exact spoken transcripts and service logs were not supplied.

## Security and limitations

- Read-only queries to a fixed private LAN Prometheus endpoint; no arbitrary shell execution or infrastructure changes exposed by this tool.
- Keep the unencrypted HTTP endpoint restricted to trusted networks. No MCP credentials are included.
- A successful exporter scrape does not prove the underlying textfile sensor values are fresh. Sensor freshness, missing or duplicate metrics, desktop shutdown and API failure paths have not been deliberately tested.
- CPU/GPU load, RAM, VRAM, power, fan speed and disk metrics are outside the validated scope.
- Core temperature monitoring is complete. Future metrics should extend the existing tool only after discovery and validation.

## Skills demonstrated

PromQL instant queries, metric labels, Python HTTP and JSON handling, input/output validation, modular MCP tools, Linux service management, regression testing and rollback planning.
