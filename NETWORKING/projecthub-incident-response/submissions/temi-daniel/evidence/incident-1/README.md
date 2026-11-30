# Incident 1: Service Discovery Failure

## 1. Impact

The ProjectHub gateway could not successfully communicate with the API using its private hostname, api.projecthub.test.

The gateway returned HTTP 502 Bad Gateway with a connection-refused error.

This disrupted application requests through the gateway. The background worker's communication with the API was also at risk because it uses the same API hostname.

## 2. Investigation

### Step 1: Checked service status

Command:
sh scripts/status.sh

Findings:
- API TCP listener: reachable
- Gateway TCP listener: reachable
- DNS process: running
- API process: running
- Gateway process: running
- Worker process: running
- Gateway health: HTTP 502
- Error: [Errno 111] Connection refused

### Step 2: Tested DNS resolution

Command:
sh scripts/dns-lookup.sh api.projecthub.test

Actual result:
api.projecthub.test -> 127.0.0.9

Expected result:
api.projecthub.test -> 127.0.0.3

The gateway hostname continued resolving correctly:
edge.projecthub.test -> 127.0.0.2

### Step 3: Compared DNS configurations

The active config/hosts.json contained:
api.projecthub.test -> 127.0.0.9

The known-good config/defaults/hosts.json contained:
api.projecthub.test -> 127.0.0.3

### Step 4: Inspected the DNS implementation

Inspected application/dns.py.

The DNS server reads config/hosts.json inside build_response() for each DNS query. This established that configuration changes take effect without restarting the DNS process.

## 3. Evidence

- Gateway health returned HTTP 502 before the fix.
- API hostname resolved to 127.0.0.9 instead of 127.0.0.3.
- The active DNS configuration contained the incorrect address.
- The known-good configuration contained the correct address.
- After correction, DNS returned 127.0.0.3.
- Gateway health and project retrieval subsequently returned HTTP 200.
- A newly created task changed from queued to processed.

## 4. Root Cause

The API DNS A record was incorrectly configured.

The hostname api.projecthub.test resolved to 127.0.0.9, while the actual API listener was configured at 127.0.0.3:18081.

Consequently, clients using the hostname attempted to connect to the wrong IP address.

The DNS service itself was operational; the problem was the incorrect DNS record it served.

## 5. Resolution

Updated config/hosts.json:

Changed:
api.projecthub.test -> 127.0.0.9

To:
api.projecthub.test -> 127.0.0.3

The gateway record was left unchanged.

No application code, system DNS settings, firewall rules or operating-system network settings were modified.

The DNS process did not require restarting because it reads the hosts configuration for each query.

## 6. Verification

After the correction:

- API DNS resolution: 127.0.0.3
- Gateway health endpoint: HTTP 200
- Projects endpoint: HTTP 200
- Database: reachable
- Task creation: successful
- Background task processing: queued -> processed
- DNS, API, gateway and worker processes: running

The application recovered successfully.

## 7. Prevention

- Validate DNS records before deploying configuration changes.
- Maintain known-good configuration backups.
- Monitor service discovery and DNS resolution.
- Alert when service names resolve to unexpected IP addresses.
- Include end-to-end connectivity checks in health monitoring.
- Test background worker communication independently of gateway health checks.
