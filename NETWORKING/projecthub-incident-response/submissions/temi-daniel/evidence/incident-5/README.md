# Incident 5: Background Processing Outage

## 1. Impact
New tasks were successfully created but remained in the `queued` state because the background worker could not communicate with the API.

## 2. Investigation
Checked service health using `sh scripts/status.sh`. All processes were running, but task ID 6 remained queued after submission.

Inspected `config/worker.json` and compared it with `config/defaults/worker.json`.

## 3. Evidence
- API and gateway were reachable.
- Health endpoint returned HTTP 200 OK.
- Worker process was running.
- Task ID 6 remained queued.
- Active worker configuration used port `18099`, while the default used `18081`.

## 4. Root Cause
The worker was configured with an incorrect API port (`18099`) instead of the correct port (`18081`).

## 5. Resolution
Updated `api_port` in `config/worker.json` to `18081` and restarted the ProjectHub services.

## 6. Verification
- All services restarted successfully.
- API and gateway connectivity checks passed.
- Health endpoint returned HTTP 200 OK.
- Task ID 6 successfully changed from `queued` to `processed`.

## 7. Prevention
- Validate worker configuration before deployment.
- Compare active settings with known-good defaults.
- Monitor queued tasks and processing delays.
- Include background worker checks in routine health monitoring.
