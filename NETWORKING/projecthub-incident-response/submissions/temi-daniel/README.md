# ProjectHub Network Operations and Production Incident Response

## 1. Project Overview

This project involved deploying, monitoring, troubleshooting and recovering a simulated SaaS application environment called ProjectHub.

The objective was to investigate network and service-related incidents, identify root causes, apply fixes and verify that services returned to normal operation.

The project was completed using Ubuntu on WSL2.

## 2. Environment and Tools

- Operating System: Ubuntu on Windows WSL2
- Shell: Bash
- Programming Language: Python 3
- Version Control: Git
- Testing Tools: curl, ss
- Database: SQLite
- Networking: TCP, UDP, DNS, HTTP

## 3. Network Architecture

The ProjectHub environment consists of four main services:

| Component | Address | Purpose |
|---|---|---|
| Gateway | 127.0.0.2:18080 | Receives and forwards HTTP requests |
| API | 127.0.0.3:18081 | Handles application requests |
| DNS | 127.0.0.4:15353 | Resolves internal service names |
| Worker | Connects to API | Processes background tasks |

### Request Flow

```text
Client
  |
  v
Gateway (127.0.0.2:18080)
  |
  v
DNS Resolution
  |
  v
API (127.0.0.3:18081)
  |
  v
SQLite Database

Background Worker
  |
  v
API
  |
  v
Processes queued tasks
```

## 4. Running the Project

The following commands were used to manage and verify the lab:

Start services:

```bash
sh scripts/start.sh
```

Check service status:

```bash
sh scripts/status.sh
```

Run verification:

```bash
sh scripts/verify.sh
```

Stop services:

```bash
sh scripts/stop.sh
```

## 5. Incident Summary

| Incident | Description | Root Cause | Resolution |
|---|---|---|---|
| 1 | Service Discovery Failure | Incorrect DNS record | Corrected API IP address |
| 2 | API Service Reachability Failure | Incorrect API bind address | Corrected bind host |
| 3 | Upstream Connection Failure | Incorrect gateway upstream port | Corrected upstream port |
| 4 | Application Routing Failure | Incorrect API prefix | Changed `/internal` to `/api` |
| 5 | Background Processing Outage | Incorrect worker API port | Corrected port to 18081 |

Detailed investigation reports are available in the `evidence/` directory.

## 6. Final Verification

After resolving all five incidents, the following checks were successful:

- API and gateway TCP connectivity confirmed.
- HTTP health endpoint returned 200 OK.
- Projects endpoint returned 200 OK.
- Task creation returned HTTP 201 Created.
- Background worker successfully processed queued tasks.
- All five incident reports and baseline evidence were documented.

## 7. Lessons Learned

This project improved my understanding of:

- DNS resolution and service discovery.
- TCP connectivity and service binding.
- API and gateway communication.
- HTTP routing and status codes.
- Background worker operations.
- Configuration troubleshooting.
- Incident investigation and root cause analysis.
- Service recovery and post-fix verification.

One important lesson was that a running process does not always mean a service is functioning correctly. Testing actual application requests and background processing is necessary to confirm service health.

## 8. WSL2 Environment Notes

The project was completed using Ubuntu on WSL2.

Shell scripts were executed with `sh`, and Python 3 was used for configuration updates and application support.

The lab used local loopback addresses and did not require external cloud infrastructure.

## 9. Evidence

The `evidence/` directory contains:

- `baseline.txt` – Initial environment verification.
- `incident-1/README.md` – Service Discovery Failure.
- `incident-2/README.md` – API Service Reachability Failure.
- `incident-3/README.md` – Upstream Connection Failure.
- `incident-4/README.md` – Application Routing Failure.
- `incident-5/README.md` – Background Processing Outage.
