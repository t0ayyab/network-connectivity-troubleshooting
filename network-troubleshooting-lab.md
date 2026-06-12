# Network Connectivity Troubleshooting Lab

**Date:** 2026-06-13
**Project:** 10 – Network Connectivity Troubleshooting
**Certification Objective:** CompTIA A+ 220-1201 2.8

---

## Project Overview

This project focused on diagnosing and fixing common network connectivity problems. I practiced checking IP configuration, routes, DNS resolution, packet loss, and listening network ports.

Network troubleshooting is important in cybersecurity because many security problems appear first as network issues. If DNS, routing, gateway, or ports are misconfigured, systems may fail to communicate properly.

---

## Basic Network Troubleshooting Method

The basic troubleshooting order I used was:

1. Check IP address.
2. Check default gateway.
3. Test internet connectivity using an IP address.
4. Test DNS using a domain name.
5. Check DNS lookup.
6. Check listening ports.
7. Document the issue and solution.

---

## Commands Practiced

| Command                | Purpose                                         |
| ---------------------- | ----------------------------------------------- |
| `ip addr`              | Shows IP addresses and network interfaces       |
| `ip route`             | Shows routing table and default gateway         |
| `ping -c 4 8.8.8.8`    | Tests internet connectivity using an IP address |
| `ping -c 4 google.com` | Tests internet connectivity and DNS             |
| `nslookup google.com`  | Checks DNS name resolution                      |
| `ss -tuln`             | Shows listening TCP and UDP ports               |

---

## Command Results Summary

### ping google.com

The `ping -c 4 google.com` command successfully reached Google.

Result summary:

```text
4 packets transmitted, 3 received, 25% packet loss
```

This means the system had internet connectivity, but one packet was lost. A small amount of packet loss can happen because of Wi-Fi, WSL2 delay, network congestion, or temporary connection issues.

The average response time was around:

```text
88 ms
```

This means the connection was working, but not extremely fast.

---

### nslookup google.com

The `nslookup google.com` command worked successfully.

DNS server used:

```text
10.255.255.254
```

Google resolved to:

```text
142.250.202.14
```

This proves DNS was working because the domain name was converted into an IP address.

---

### ss -tuln

The `ss -tuln` command showed listening TCP and UDP ports.

Important port shown:

```text
53
```

Port 53 is used for DNS. This means DNS-related services were listening locally inside the WSL2 environment.

---

## Common Network Problems and Causes

| Problem                           | Likely Cause                                      |
| --------------------------------- | ------------------------------------------------- |
| No internet                       | Wrong gateway, disconnected network, router issue |
| Can ping IP but not website       | DNS failure                                       |
| Website slow or unstable          | Packet loss or high latency                       |
| Duplicate IP warning              | IP address conflict                               |
| Service unreachable               | Firewall, closed port, or service stopped         |
| Cannot reach local network device | Wrong subnet or gateway issue                     |

---

# Troubleshooting Scenarios

## Scenario 1: DNS Failure

**Problem:** User can ping `8.8.8.8`, but cannot open `google.com`.

**Likely Cause:** DNS is not working.

**Troubleshooting Steps:**

1. Ping an IP address:

```bash
ping -c 4 8.8.8.8
```

2. Ping a domain name:

```bash
ping -c 4 google.com
```

3. Run DNS lookup:

```bash
nslookup google.com
```

4. Check DNS server settings.

**Solution:** Change DNS server to a working DNS provider such as Google DNS `8.8.8.8` or Cloudflare DNS `1.1.1.1`.

**Conclusion:** If IP works but domain name fails, the problem is usually DNS.

---

## Scenario 2: Wrong Default Gateway

**Problem:** Computer has an IP address but cannot access the internet.

**Likely Cause:** Default gateway is missing or incorrect.

**Troubleshooting Steps:**

1. Check IP address:

```bash
ip addr
```

2. Check routing table:

```bash
ip route
```

3. Look for default gateway line.

Example:

```text
default via 192.168.1.1
```

4. If no default route exists, add or correct the gateway.

**Solution:** Configure the correct gateway address.

**Conclusion:** Without a default gateway, a device may communicate locally but cannot reach the internet.

---

## Scenario 3: Packet Loss

**Problem:** Internet works but websites load slowly or calls/games lag.

**Observed Result:**

```text
4 packets transmitted, 3 received, 25% packet loss
```

**Likely Causes:**

* Weak Wi-Fi signal
* Router issue
* ISP congestion
* WSL2 networking delay
* Packet filtering or firewall issue

**Troubleshooting Steps:**

1. Ping a reliable IP:

```bash
ping -c 4 8.8.8.8
```

2. Ping a domain:

```bash
ping -c 4 google.com
```

3. Test again multiple times.
4. Restart Wi-Fi/router if packet loss continues.
5. Use wired Ethernet if possible.
6. Check if other devices have the same issue.

**Solution:** Improve network stability by reconnecting Wi-Fi, restarting router, or using a better connection.

**Conclusion:** Packet loss means some data is not reaching the destination or returning properly.

---

## Network Troubleshooting Flow

```text
No internet?
├── Check IP address
├── Check default gateway
├── Ping 8.8.8.8
│   ├── Works → Internet path is working
│   └── Fails → Check router/gateway/network
├── Ping google.com
│   ├── Works → DNS and internet are working
│   └── Fails → Check DNS
├── Run nslookup
└── Check ports with ss -tuln
```

---

## What I Learned

In this project, I learned how to troubleshoot network problems step by step. I practiced checking connectivity, DNS, packet loss, and listening ports. I also learned that if an IP address works but a website name fails, the issue is usually DNS. If there is packet loss, the connection may be unstable even if the internet is still working.

