# Incident 4: Application Routing Failure
# Incident 4: Application Routing Failure

## 1. Impact
Requests to the `/projects` endpoint returned HTTP 404 Not Found, preventing users from retrieving project information. The gateway, API, database and background worker were still running.

## 2. Investigation
Checked service health using `sh scripts/status.sh`. All services were running, and the health endpoint returned HTTP 200 OK.

Tested the projects endpoint and received a 404 response showing `/internal/projects`. Inspected `config/gateway.json` and compared it with `config/defaults/gateway.json`.

## 3. Evidence
- Gateway and API TCP connections were reachable.
- Health endpoint returned HTTP 200 OK.
- `/projects` returned HTTP 404 Not Found.
- Active configuration used `api_prefix: /internal`.
- Default configuration used `api_prefix: /api`.

## 4. Root Cause
The gateway had an incorrect API routing prefix (`/internal`) instead of the expected `/api`, causing requests to be forwarded to invalid API routes.

## 5. Resolution
Updated `api_prefix` in `config/gateway.json` from `/internal` to `/api`, then stopped and restarted the ProjectHub services.

## 6. Verification
- `sh scripts/status.sh` confirmed all services were running.
- `/projects` returned HTTP 200 OK with project data.
- Task creation returned HTTP 201 Created.
- Test task ID 5 successfully changed from `queued` to `processed`.

## 7. Prevention
- Validate gateway routing configurations before deployment.
- Compare active configurations against known-good defaults.
- Include application endpoint tests in routine health checks.
- Monitor gateway errors and verify request routing after configuration changes.
