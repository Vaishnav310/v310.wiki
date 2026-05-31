# FortiGate Log Normalization with Vector + Wazuh
## A Complete Setup Guide

---

## Overview

This document covers the full setup of **Vector** as a transparent log normalization middleware between a **FortiGate firewall** (syslog output) and a **Wazuh Manager**. Vector intercepts raw FortiGate syslog logs, removes unwanted fields to reduce noise and storage overhead, archives the original raw log, and forwards the cleaned log to Wazuh — all without breaking any existing Wazuh decoders.

**Architecture:**

```
FortiGate Firewall
       │  (UDP syslog → port 5140)
       ▼
  Vector (Ubuntu Server)
  ├── Raw Archive → /var/log/vector/raw/fortigate-raw.log
  └── Normalized → Wazuh Manager (port 514 TCP)
```

---

## Prerequisites

| Component | Requirement |
|-----------|-------------|
| OS | Ubuntu 20.04 / 22.04 LTS |
| Vector | v0.55.0+ |
| Wazuh Manager | v4.x |
| FortiGate | Any firmware supporting syslog |
| Ports | UDP 5140 (Vector in), TCP 514 (Wazuh in) |

---

## Step 1: Install Vector

```bash
# Add Vector APT repository
curl -1sLf 'https://repositories.timber.io/public/vector/cfg/setup/bash.deb.sh' | sudo bash

# Install Vector
sudo apt install vector -y

# Verify installation
vector --version

# Stop the default service (we use a custom config)
sudo systemctl stop vector
```

---

## Step 2: Prepare Log Directories

```bash
sudo mkdir -p /var/log/vector/raw /var/log/vector/normalized
sudo chown -R $USER:$USER /var/log/vector
sudo chown -R $USER:$USER /var/lib/vector
```

---

## Step 3: Real FortiGate Log Format

Your FortiGate sends syslog in this format (RFC syslog header + key=value body):

```
2026-05-25T08:49:48.263525+00:00 192.168.11.1 date=2026-05-25 time=14:19:47 devname="FortiGate-61E"
devid="FGT61ETK19002383" eventtime=1779698987669224148 tz="+0530" logid="0001000014" type="traffic"
subtype="local" level="notice" vd="root" srcip=192.168.11.111 srcport=46637 srcintf="VM-VLAN-11"
srcintfrole="lan" dstip=192.168.10.1 dstport=53 dstintf="root" dstintfrole="undefined"
srccountry="Reserved" dstcountry="Reserved" sessionid=31453015 proto=17 action="deny" policyid=0
policytype="policy" service="DNS" trandisp="noop" app="Domain Name Server" duration=0 sentbyte=0
rcvdbyte=0 sentpkt=0 rcvdpkt=0 crscore=5 craction=262144 crlevel="low" msg="Connection Failed"
devtype="Computer" osname="Ubuntu" mastersrcmac="bc:24:11:66:6c:11" srcmac="bc:24:11:66:6c:11" srcserver=0
```

**Total log size: ~779 bytes**

> **Important:** FortiGate logs are NOT valid RFC5424/RFC3164 syslog. The Vector `syslog` source will reject them with a `ParsingError`. Use the `socket` source type instead.

---




| Field | Example Value | Reason to Remove |
|-------|---------------|-----------------|
| `devid` | `FGT61ETK19002383` | Device serial — known device |
| `eventtime` | `1779698987669224148` | Epoch timestamp — redundant |
| `tz` | `+0530` | Timezone — inferred from server |
| `logid` | `0001000014` | Log type ID — decoded by Wazuh |
| `vd` | `root` | Virtual domain — default value |
| `srccountry` | `Reserved` | Always "Reserved" for private IPs |
| `dstcountry` | `Reserved` | Same |
| `sessionid` | `31453015` | Session tracking |
| `policytype` | `policy` | Rarely changes |
| `trandisp` | `noop` | NAT status — rarely needed |
| `duration` | `0` | Always 0 for denied traffic |
| `sentbyte` | `0` | Always 0 for denied traffic |
| `rcvdbyte` | `0` | Same |
| `sentpkt` | `0` | Same |
| `rcvdpkt` | `0` | Same |
| `crscore` | `5` | Internal threat score |
| `craction` | `262144` | Internal threat action code |
| `crlevel` | `low` | Threat level |
| `devtype` | `Computer` | Device type — unreliable |
| `osname` | `Ubuntu` | OS — unreliable in firewall logs |
| `mastersrcmac` | `bc:24:11:66:6c:11` | MAC — rarely needed in SIEM |
| `srcmac` | `bc:24:11:66:6c:11` | MAC — rarely needed |
| `srcintfrole` | `lan` | Redundant with interface name |
| `dstintfrole` | `undefined` | Same |
| `app` | `Domain Name Server` | Redundant with service field |
| `srcserver` | `0` | Not useful |

**Estimated size reduction: ~350 bytes per log (45% smaller)**

---

## Step 4: Vector Configuration

Save as `/etc/vector/vector-test.yaml`:

```yaml
sources:
  firewall_raw:
    type: socket
    address: "0.0.0.0:5140"
    mode: udp

transforms:
  remove_srcserver:
    type: remap
    inputs:
      - firewall_raw
    source: |
      .message = replace(string!(.message), " srcserver=0", "")
      .appname = "fortigate"

sinks:
  raw_archive:
    type: file
    inputs:
      - firewall_raw
    path: "/var/log/vector/raw/fortigate-raw.log"
    encoding:
      codec: text

  normalized_output:
    type: file
    inputs:
      - remove_srcserver
    path: "/var/log/vector/normalized/fortigate-normalized.log"
    encoding:
      codec: text
```



---



### Validate Config

```bash
vector validate --no-environment /etc/vector/vector-test.yaml
```

### Start Vector

```bash
sudo vector --config /etc/vector/vector-test.yaml
```

### Send a Test Log

```bash
# Install netcat if not available
sudo apt install netcat-openbsd -y

# Send FortiGate sample log
echo '2026-05-25T08:49:48.263525+00:00 192.168.11.1 date=2026-05-25 time=14:19:47 devname="FortiGate-61E" devid="FGT61ETK10002383" eventtime=1779698987669224148 tz="+0530" logid="0001000014" type="traffic" subtype="local" level="notice" vd="root" srcip=192.168.11.111 srcport=46637 srcintf="VM-VLAN-11" srcintfrole="lan" dstip=192.168.10.1 dstport=53 dstintf="root" dstintfrole="undefined" srccountry="Reserved" dstcountry="Reserved" sessionid=31453015 proto=17 action="deny" policyid=0 policytype="policy" service="DNS" trandisp="noop" app="Domain Name Server" duration=0 sentbyte=0 rcvdbyte=0 sentpkt=0 rcvdpkt=0 crscore=5 craction=262144 crlevel="low" msg="Connection Failed" devtype="Computer" osname="Ubuntu" mastersrcmac="bc:24:11:66:6c:11" srcmac="bc:24:11:66:6c:11" srcserver=0' | nc -u 127.0.0.1 5140
```


### Verify Output

```bash
# Check raw log (srcserver=0 should be present)
tail -1 /var/log/vector/raw/fortigate-raw.log

# Check normalized log (srcserver=0 should be removed)
tail -1 /var/log/vector/normalized/fortigate-normalized.log

# Quick diff
grep -o "srcserver=[^ ]*" /var/log/vector/raw/fortigate-raw.log && echo "FOUND in raw" || echo "NOT in raw"
grep -o "srcserver=[^ ]*" /var/log/vector/normalized/fortigate-normalized.log && echo "FOUND in normalized" || echo "NOT in normalized (correct)"
```

### Clear Test Logs

```bash
truncate -s 0 /var/log/vector/raw/fortigate-raw.log
truncate -s 0 /var/log/vector/normalized/fortigate-normalized.log
```

---

## Step 7: Test with Wazuh Logtest

```bash
sudo /var/ossec/bin/wazuh-logtest -v
```

Paste the normalized log at the prompt. Expected output:

```
**Phase 1: Completed pre-decoding.
        full event: '2026-05-25T08:49:48... date=2026-05-25 ...'
        timestamp: '...'
        hostname: '192.168.11.1'

**Phase 2: Completed decoding.
        decoder: 'fortigate'
        src_ip: '192.168.11.111'
        dst_ip: '192.168.10.1'
        action: 'deny'
        service: 'DNS'

**Phase 3: Completed filtering (rules).
        Rule id: 81600
        Level: 3
        Description: 'FortiGate: Traffic denied.'
```

---

## Step 8: Wazuh Manager Configuration

If Wazuh Manager is on the same server as Vector, configure it to accept syslog from localhost:

Edit `/var/ossec/etc/ossec.conf`:

```xml
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>tcp</protocol>
  <allowed-ips>127.0.0.1/32</allowed-ips>
</remote>
```

Restart Wazuh Manager:

```bash
sudo systemctl restart wazuh-manager
```

---



Enable and start Vector as a service:

```bash
sudo systemctl enable vector
sudo systemctl start vector
sudo systemctl status vector
```

---
