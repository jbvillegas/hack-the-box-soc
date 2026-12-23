# Detecting Nmap Port Scanning

## Description/Explanation

This HTB Academy section, **Detecting Nmap Port Scanning**, explains port scanning with Nmap as a core attacker/penetration-tester technique and how to detect it in Splunk using Zeek connection logs. Nmap probes networked systems for open ports by systematically attempting TCP handshakes with each port in the target's address space; a successful connection indicates an open port, and the listening service may return a "banner" revealing the service and version. A key point clarified: apart from the TCP handshake itself, the payload of packets Nmap sends is **zero bytes** — no real data is sent. This zero-byte characteristic is the basis for detection: internal hosts receiving many connections with zero original bytes across many distinct destination ports in a short window are flagged as port scans.

## Summary

This section covers **Nmap port scanning mechanics and Splunk/Zeek detection**:

1. **Port scanning overview**:
   - Nmap probes systems for open ports — the "gates" through which data passes.
   - Open ports are like unlocked doors attackers could use for access.
   - Nmap systematically attempts a **TCP handshake** with each port in the target's address space; success = port open.
   - The listening service may return a **banner** revealing the service and version.
   - Key clarification: aside from the TCP handshake, Nmap sends **zero-byte payloads** — it is just trying to initiate a connection.

2. **Lab access**:
   - Spawn the target, then access Splunk at `https://[Target IP]:8000` → **Search & Reporting**.
   - Optional RDP access:
     ```bash
     xfreerdp /u:htb-student /p:'HTB_@cademy_stdnt!' /v:[Target IP] /dynamic-resolution
     ```
   - All files, logs, and PCAPs are in `/home/htb-student` and `/home/htb-student/module_files`.

3. **Related evidence**:
   - **Directory**: `/home/htb-student/module_files/cobaltstrike_beacon`
   - **Splunk Index**: `cobaltstrike_beacon`
   - **Splunk Sourcetype**: `bro:conn:json`

4. **Detecting Nmap port scanning with Splunk & Zeek logs**:
   ```splunk
   index="cobaltstrike_beacon" sourcetype="bro:conn:json" orig_bytes=0 dest_ip IN (192.168.0.0/16, 172.16.0.0/12, 10.0.0.0/8) 
   | bin span=5m _time 
   | stats dc(dest_port) as num_dest_port by _time, src_ip, dest_ip 
   | where num_dest_port >= 3
   ```
   **Result**: four events showing `_time`, `src_ip`, `dest_ip`, and `num_dest_port` — the scanning source, the target host, and the number of distinct ports probed.

   **Search breakdown**:
   - `index="cobaltstrike_beacon"` → restricts the search to the relevant index.
   - `orig_bytes=0` → focuses on network events where the original bytes sent are **zero** (Nmap sends no payload beyond the handshake).
   - `dest_ip IN (192.168.0.0/16, 172.16.0.0/12, 10.0.0.0/8)` → restricts to private/internal IP ranges (common internal network targets).
   - `| bin span=5m _time` → buckets events into 5-minute windows.
   - `| stats dc(dest_port) as num_dest_port by _time, src_ip, dest_ip` → counts the **distinct number of destination ports** per `_time`/`src_ip`/`dest_ip` combination, stored as `num_dest_port`.
   - `| where num_dest_port >= 3` → filters to records where the distinct port count is **3 or more** within the window — a port-scan indicator.

## What I did

- Reviewed Nmap port scanning fundamentals: TCP handshake probing of ports, open-port detection, service banner grabbing, and the zero-payload nature of Nmap probes.
- Spawned the target and accessed Splunk at `https://[Target IP]:8000` → **Search & Reporting**.
- Noted the optional RDP access command and the related evidence paths: `/home/htb-student/module_files/cobaltstrike_beacon`, index `cobaltstrike_beacon`, sourcetype `bro:conn:json`.
- Ran/reviewed the Zeek connection-log detection query using `orig_bytes=0`, private-IP CIDR filtering, `bin span=5m`, `stats dc(dest_port)`, and `where num_dest_port >= 3`.
- Interpreted the four result events: scanning `src_ip`, targeted `dest_ip`, and the number of distinct destination ports probed per 5-minute bucket.

## What I learned

- Nmap port scanning works by **TCP handshake probing**; a successful handshake means the port is open, and the service may return a **banner** identifying itself.
- Aside from the TCP handshake, **Nmap's packet payload is zero bytes** — the `orig_bytes=0` filter exploits this to separate scans from normal traffic (which sends real data).
- Zeek's `bro:conn:json` logs include `orig_bytes`, `dest_port`, `src_ip`, `dest_ip`, and `_time` — the fields needed for port-scan detection.
- `dest_ip IN (192.168.0.0/16, 172.16.0.0/12, 10.0.0.0/8)` uses **CIDR notation** to focus on internal/private targets.
- `bin span=5m _time` groups events into 5-minute buckets for windowed analysis.
- `stats dc(dest_port) as num_dest_port by _time, src_ip, dest_ip` counts **distinct destination ports** per source→destination pair per bucket — the key metric for port scanning.
- `dc()` (distinct count) is the SPL function for counting unique values; high distinct port counts from one source indicate scanning.
- `where num_dest_port >= 3` is the threshold filter — a low threshold works because legitimate connections rarely touch many distinct ports from one source in a 5-minute window with zero payload.
- Threshold tuning matters: the choice of ≥3 reflects the lab data, but real environments may need higher thresholds to avoid false positives from legitimate service discovery.
- The general detection pattern — **zero-payload connections + distinct port count per source/dest per time bucket + threshold** — is transferable to other scanning tools and protocols.