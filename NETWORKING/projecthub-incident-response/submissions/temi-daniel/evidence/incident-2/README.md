# Incident 2: API Service Reachability Failure

## 1. Impact

The ProjectHub gateway could not communicate successfully with the API.

Requests through the gateway returned HTTP 502 Bad Gateway with a connection-refused error.

The API process was running, but it was listening on the wrong loopback address. This prevented the gateway from reaching the API through its expected network address.

## 2. Investigation

### Step 1: Checked service status

Command:

sh scripts/status.sh

Findings:
- API process: running
- Gateway process: running
- DNS process: running
- Worker process: running
- API TCP at 127.0.0.1:18081: reachable
- Gateway TCP at 127.0.0.2:18080: reachable
- Gateway health: HTTP 502
- Error: Connection refused

### Step 2: Checked DNS resolution

Command:

sh scripts/dns-lookup.sh api.projecthub.test

Result:

api.projecthub.test -> 127.0.0.3

DNS resolution was correct.

### Step 3: Inspected the API configuration

Command:

cat config/api.json

The active configuration contained:

{
  "bind_host": "127.0.0.1",
  "port": 18081
}

The known-good configuration in config/defaults/api.json contained:

{
  "bind_host": "127.0.0.3",
  "port": 18081
}

### Step 4: Inspected the listening socket

Command:

ss -ltnp | grep 18081

Result:

127.0.0.1:18081

This confirmed that the API was listening on 127.0.0.1 instead of the expected 127.0.0.3.

## 3. Evidence

- DNS correctly resolved api.projecthub.test to 127.0.0.3.
- The active API configuration specified 127.0.0.1.
- The known-good configuration specified 127.0.0.3.
- The listening socket confirmed 127.0.0.1:18081.
- Gateway health initially returned HTTP 502.
- After the fix, gateway health returned HTTP 200.
- The projects endpoint returned HTTP 200.
- A newly created task was successfully processed by the background worker.

## 4. Root Cause

The API service was configured with an incorrect bind address.

The API was listening on 127.0.0.1:18081, while the gateway attempted to reach it through 127.0.0.3:18081.

Although both addresses belong to the local loopback network, they are different IP addresses.

Because the API was bound specifically to 127.0.0.1, it did not accept connections addressed to 127.0.0.3.

DNS was operational and correctly configured. The failure was caused by the API listener binding to the wrong address.

## 5. Resolution

Updated config/api.json.

Changed the bind address from:

127.0.0.1

To:

127.0.0.3

The API port remained 18081.

Stopped and restarted the lab services so the API would load the corrected configuration.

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
- Task ID 3: changed from queued to processed
- DNS, API, gateway and worker processes: running

The application recovered successfully.

## 7. Prevention

- Validate service bind addresses against the network architecture.
- Compare active configurations with known-good defaults.
- Check listening sockets during troubleshooting.
- Monitor API availability from the gateway's network perspective.
- Include service-to-service connectivity checks in health monitoring.
- Test background worker communication after network configuration changes.
