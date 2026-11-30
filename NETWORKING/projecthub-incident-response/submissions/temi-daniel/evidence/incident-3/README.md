# Incident 3: Upstream Connection Failure

## 1. Impact

The ProjectHub gateway could not successfully communicate with the API through its configured upstream connection.

Requests through the gateway returned HTTP 502 Bad Gateway with a connection-refused error.

The API itself remained operational, but the gateway was attempting to connect through an incorrect upstream port.

## 2. Investigation

### Step 1: Checked service status

Command:

sh scripts/status.sh

Findings:
- API TCP at 127.0.0.3:18081: reachable
- Gateway TCP at 127.0.0.2:18080: reachable
- API process: running
- Gateway process: running
- DNS process: running
- Worker process: running
- Gateway health: HTTP 502

### Step 2: Inspected the gateway configuration

Command:

cat config/gateway.json

The active configuration contained:

{
  "bind_host": "127.0.0.2",
  "port": 18080,
  "upstream_host": "api.projecthub.test",
  "upstream_port": 18099,
  "api_prefix": "/api"
}

The upstream port was incorrectly configured as 18099.

### Step 3: Compared with the known-good configuration

Command:

cat config/defaults/gateway.json

The known-good configuration specified:

"upstream_port": 18081

This matched the API's actual listening port.

### Step 4: Checked the API directly

Command:

curl -i http://127.0.0.3:18081/health

Result:

HTTP/1.0 200 OK

The API returned:

- Status: ok
- Service: projecthub-api
- Database: reachable

This confirmed that the API was healthy independently of the gateway.

### Step 5: Checked the incorrect upstream port

Command:

ss -ltnp | grep 18099

No output was returned, confirming that no TCP service was listening on port 18099.

## 3. Evidence

- API process was running.
- API direct health check returned HTTP 200.
- Gateway health initially returned HTTP 502.
- Active gateway configuration specified upstream port 18099.
- Known-good gateway configuration specified upstream port 18081.
- No service was listening on port 18099.
- After correction, gateway health returned HTTP 200.
- Projects endpoint returned HTTP 200.
- Task ID 4 changed from queued to processed.

## 4. Root Cause

The gateway's upstream port was incorrectly configured.

The gateway attempted to reach api.projecthub.test through port 18099, while the API was listening on port 18081.

Because no service was listening on the incorrect upstream port, the gateway received a connection-refused error and returned HTTP 502.

The API itself was healthy. The failure was in the gateway-to-API connection configuration.

## 5. Resolution

Updated config/gateway.json.

Changed the upstream port from:

18099

To:

18081

The upstream hostname, gateway bind address, gateway port and API prefix remained unchanged.

Stopped and restarted the lab services to reload the corrected gateway configuration.

Commands:

sh scripts/stop.sh
sh scripts/start.sh

## 6. Verification

After restarting the services:

- API TCP at 127.0.0.3:18081: reachable
- Gateway TCP at 127.0.0.2:18080: reachable
- Gateway health endpoint: HTTP 200
- Projects endpoint: HTTP 200
- Database: reachable
- Task creation: successful
- Task ID 4: changed from queued to processed
- DNS, API, gateway and worker processes: running

The application recovered successfully.

## 7. Prevention

- Validate upstream hostnames and ports against the service architecture.
- Compare active gateway configuration with known-good defaults.
- Monitor gateway-to-API connectivity.
- Include upstream connection checks in health monitoring.
- Test direct API connectivity separately from gateway connectivity.
- Maintain configuration validation before restarting services.
