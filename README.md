# dannyush-pfsense-suricata-IDS-IPS-Lab-exercise-
pfSense home lab with network segmentation (LAN, DMZ, STAFF, GUEST) and Suricata IDS/IPS, tested with Nikto attacks from Kali Linux and tuned by suppressing false-positive alerts.
# Suricata IDS/IPS on pfSense: Home Lab

A hands-on network security project: deploy **Suricata** on a **pfSense** firewall in a virtual lab, detect real scanning and exploit-probe traffic from Kali Linux, reduce alert noise, and then switch Suricata into **blocking (IPS) mode** to stop an attacker automatically.

**What this project demonstrates**

- Installing and configuring Suricata (Emerging Threats Open rules) on pfSense
- Monitoring two network segments (LAN and DMZ) with separate Suricata instances
- Generating attack traffic with Nmap and Nikto, and reading the resulting alerts
- Hardening the firewall against the DMZ and verifying the fix with a rescan
- Tuning: suppressing a noisy signature and fixing a VirtualBox-caused false positive
- IPS mode: automatic blocking of the attacking host, verified and then reverted

---

## Scope

| In scope | Out of scope |
|---|---|
| LAN (`em1`) and DMZ (`em2`) monitored by Suricata | **STAFF and GUEST VLANs.** Configured in pfSense, but Suricata was **not** deployed on them. This was optional, and the lab runs on a laptop with limited RAM. |
| Alert-only (IDS) mode, then a blocking (IPS) demo on LAN | Inline IPS mode (Legacy Mode was used) |
| Emerging Threats **Open** ruleset | Paid rulesets (Snort Subscriber, etc.) |

---

## Lab architecture

```mermaid
flowchart LR
    NAT[VirtualBox NAT / Internet] --- PF
    PF["pfSense 2.7.0 + Suricata<br/>WAN em0 10.0.2.15"]
    PF -- "LAN em1<br/>192.168.1.1/24" --- KALI["Kali (attacker)<br/>192.168.1.100"]
    PF -- "DMZ em2<br/>192.168.30.1/24" --- DMZ["dmz-server (Apache2)<br/>192.168.30.100"]
    PF -. "STAFF 192.168.10.0/24<br/>GUEST 192.168.20.0/24<br/>(not monitored)" .- VLANS[Other VLANs]
```

| VM | Role | Address |
|---|---|---|
| pfSense 2.7.0 | Firewall + Suricata sensor | LAN 192.168.1.1, DMZ 192.168.30.1 |
| Kali Linux | Attacker / test client (on LAN) | 192.168.1.100 |
| dmz-server (Kali-based) | DMZ web server, also used as a DMZ-side attacker | 192.168.30.100 |

Everything runs in VirtualBox on a Windows 10 laptop (8 GB RAM), so VMs were started only as needed.

**Tools:** pfSense, Suricata (pfSense package), Emerging Threats Open rules, Nmap 7.98, Nikto 2.6.0, Apache2, VirtualBox snapshots.

---

## Walkthrough

### 1. Baseline

Before any testing, I confirmed the DMZ web server was listening and reachable, and took VirtualBox snapshots so I could roll back after each phase.



![Apache listening on port 80](screenshots/apache_listening_1.png)


*Apache2 listening on port 80 on dmz-server (192.168.30.100).*



![curl to the DMZ web server](screenshots/Annotation_2026-12-14_122320_1.png)


*Kali reaches the DMZ web server through pfSense (`HTTP/1.1 200 OK`).*



![VirtualBox snapshot tree](screenshots/Annotation_2026-12-14_122552_1.png)


*Snapshot chain (`before-suricata` → `before-ips-blocking`) used to roll back safely.*

### 2. Suricata setup

Suricata was installed from the pfSense package manager (after upgrading pfSense 2.6.0 to 2.7.0, which the package requires). The Emerging Threats Open ruleset was downloaded; the other rule sets are not enabled.



![ET Open rules installed](screenshots/et-update_1.png)


*Rule update succeeded; only Emerging Threats Open is enabled.*

Suricata runs one instance per interface, both in **alert-only** mode at this stage (Blocking Mode: DISABLED).



![Suricata interfaces in IDS mode](screenshots/final-interfaces-ids-mode_1.png)


*LAN (em1) and DMZ (em2) instances running with blocking disabled.*

### 3. Detection (IDS mode)

#### 3a. LAN instance: Nmap from Kali

Kali scanned the DMZ web server across the firewall. Nmap's HTTP scripts send an Nmap User-Agent, which Suricata recognised.



![Nmap scan from Kali](screenshots/nmap-attack_1.png)


*`nmap -sV --script=http-title 192.168.30.100` identifies Apache 2.4.66.*



![Nmap User-Agent alerts on LAN](screenshots/suricata-nmap-alert_1.png)


*`ET SCAN Possible Nmap User-Agent Observed` (SID 2024364), source 192.168.1.100.*

#### 3b. DMZ instance: scanning the firewall from the DMZ

From the DMZ server I scanned the firewall's DMZ address (192.168.30.1). Before any hardening, ports 53, 80 and 443 were reachable from the DMZ.



![Nmap from the DMZ](screenshots/dmz-nmap-scan-command_1.png)


*Before hardening: DNS (53), HTTP (80) and HTTPS (443) are open from the DMZ.*



![DMZ Nmap alerts](screenshots/dmz-alert-nmap-useragent_1.png)


*The DMZ instance raises the same Nmap User-Agent alert.*

Next, Nikto (a web vulnerability scanner) ran against the firewall's web interface.



![Nikto from the DMZ](screenshots/attack_1.png)


*Nikto: 8,219 requests in 33 seconds, 7 findings (mostly missing security headers).*



![Exploit signature alerts on DMZ](screenshots/attempt_1.png)


*Priority-1 alerts for Cisco ASA (CVE-2020-3452), F5 TMUI (CVE-2020-5902) and a "Host header ambiguous" alert.*

> **Reading these alerts correctly:** pfSense is not a Cisco, F5 or Citrix device. These signatures matched the *request patterns* Nikto sends while probing for those products. They are real detections of an exploit-style scan, **not** evidence of a successful exploit or a vulnerable system.

#### 3c. LAN instance: Nikto from Kali

The same Nikto scan was run from Kali against the firewall's LAN address to compare detection on the second instance.



![Nikto from Kali](screenshots/nikto-lan-side_1.png)


*Nikto against 192.168.1.1 (8,189 requests, 7 findings).*



![LAN exploit alerts before tuning](screenshots/lan-alerts-before-turning_1.png)


*The LAN instance shows the same exploit signatures plus the noisy HTTP Host header alert.*

### 4. Hardening: blocking the DMZ from the firewall web GUI

Findings from step 3b showed the DMZ could reach the firewall's management ports. I added a rule at the top of the DMZ ruleset that blocks **DMZ net → This Firewall** on the **TCP port range 80-443**, with logging enabled.



![DMZ rules](screenshots/dmz_rule_list_1.png)


*The block rule sits above the other DMZ rules.*

The rescan now shows only DNS (53) reachable. Nikto can no longer connect.



![Nmap after the rule](screenshots/dmz-nmap-after-hardening-rule_1.png)


*After the rule, only 53/tcp (DNS) is open. Ports 80 and 443 are filtered.*



![Nikto fails after the rule](screenshots/nikto_fail_1.png)


*`[FAIL] Unable to connect to 192.168.30.1:80`*



![Firewall log, filtered](screenshots/block-dmz-to-firewall_1.png)


*Firewall log filtered to the DMZ interface, blocked traffic, destination port 80: 32 matched entries.*



![Firewall log, blocked scan ports](screenshots/firewall-log-dmz-block_1.png)


*Because the rule covers a range, the scan's SYN packets to other ports in 80-443 (110, 143, 161, 199, 212, ...) were blocked too.*

Suricata also stopped alerting. The firewall dropped the connection attempts before a TCP handshake completed, so no HTTP request was ever sent for Suricata to inspect.



![No new DMZ alerts after the block](screenshots/dmz-alerts-no-new-after-block_1.png)


*The newest DMZ alert is still the pre-hardening run; the rescan and second Nikto run produced none.*

### 5. Tuning

#### 5a. Suppressing a noisy signature

`SURICATA HTTP Host header ambiguous` (SID 2221015) is a low-priority (3) protocol-anomaly alert that Nikto's unusual requests trigger repeatedly. I suppressed it on the LAN instance so analysts see the higher-value alerts.



![Suppress list](screenshots/suppress-list-lan_1.png)


*Suppression list entry: `suppress gen_id 1, sig_id 2221015`.*

After restarting Suricata and re-running Nikto, filtering the alert log by SID 2221015 shows only the earlier entries and nothing new.



![Filtered by SID 2221015](screenshots/filtered-view_1.png)


*No new SID 2221015 alerts after the suppression.*

Other anomaly alerts (for example SID 2221028 "Host header invalid") were **deliberately left enabled**. Suppression silences one signature, not the whole category.



![Other HTTP anomaly alerts still fire](screenshots/attack-log_1.png)


*Other HTTP anomaly signatures still alert during the rerun, as intended.*

#### 5b. VirtualBox checksum false positives

The LAN instance initially raised `SURICATA UDPv4 invalid checksum` (SID 2200075) alerts for normal DNS traffic. This is a virtualisation artifact: with hardware checksum offload, packets are captured before the checksum is filled in. I disabled hardware checksum offload on pfSense to remove the false positives.



![UDP invalid checksum alerts](screenshots/before-shot_1.png)


*Example of the false-positive alerts before the fix.*

### 6. IPS demo: automatic blocking of the attacker

To show active prevention, I enabled blocking on the LAN instance with these settings:



![LAN blocking configuration](screenshots/lan-legacy-mode_1.png)


*Block Offenders on, Legacy Mode, Kill States on, block the source IP, Pass List: none.*

| Setting | Value |
|---|---|
| Block Offenders | Enabled |
| IPS Mode | Legacy Mode |
| Which IP to Block | SRC |
| Block On DROP Only | Not checked (any alert triggers a block) |
| Pass List | None |

**Before the attack:** the Blocks table is empty and Kali can reach the firewall (a 301 redirect to HTTPS from the pfSense web server).



![Blocks table empty](screenshots/psu-before-shot_1.png)


*No hosts blocked.*



![Baseline curl](screenshots/ips-before-attack_1.png)


*Baseline request returns `301 Moved Permanently`.*

**Attack:** Nikto from Kali against 192.168.1.1 stalls after printing a few header findings.



![Nikto interrupted](screenshots/ips-nikto-interrupted_1.png)


*The scan hangs partway through, because the connection was cut mid-scan.*



![Alerts at block time](screenshots/ips-alerts_1.png)


*Suricata alerts at the time of the block (SID 2221028 and SID 2260002).*

**After the attack:** Kali can no longer reach the firewall at all.



![Kali blocked](screenshots/ips-kali-blocked_1.png)


*`curl` times out and `ping` shows 100% packet loss.*

**Proof of the block:** from the pfSense console, the block table (`snort2c`) lists the attacker's IP.



![pfctl block table](screenshots/ips-block-table_1.png)


*`pfctl -t snort2c -T show` lists 192.168.1.100.*

**Cleanup:** I removed the block (`1 addresses deleted`) and returned the LAN instance to alert-only mode.



![Block removed](screenshots/pfsense-dashboard_1.png)


*Block table entry deleted from the console.*

The final interface overview (see step 2) shows both instances back to Blocking Mode: DISABLED.

---

## Results summary

| Test | Result |
|---|---|
| Nmap from Kali (LAN → DMZ) | Detected: `ET SCAN Possible Nmap User-Agent Observed` |
| Nmap from DMZ (DMZ → firewall) | Detected on the DMZ instance; 53, 80, 443 reachable |
| Nikto vs. firewall (DMZ and LAN) | Detected: Cisco ASA, F5 TMUI and Citrix exploit-probe signatures |
| DMZ hardening rule (TCP 80-443) | Rescan shows only 53 open; Nikto fails to connect; blocks logged |
| Suppression of SID 2221015 | No new alerts after restart and rerun |
| Checksum offload | UDP invalid-checksum false positives removed |
| IPS block (Legacy Mode) | Attacker blocked mid-scan; `curl` and `ping` fail; IP visible in the block table |

---

## Lessons learned

- **Alerts are not compromises.** The Cisco/F5/Citrix alerts fired on a pfSense box because the scanner's probe URLs matched the signatures.
- **Prevention beats detection where possible.** The firewall rule removed the attack surface entirely, so the scan had nothing left to alert on.
- **"Block on any alert" is aggressive.** With *Block On DROP Only* unchecked, even low-priority protocol-anomaly alerts can trigger a block. In production, restrict blocking to high-confidence rules and keep admin hosts on a Pass List. Here the Pass List was "none" deliberately, so the attacker would be blocked.
- **Legacy Mode leaks.** Suricata inspects copies of packets, so some traffic gets through before the block lands. This is why Nikto printed a few findings before stalling. Inline mode avoids this but needs NIC driver support, and I did not test it.
- **Virtual labs create their own false positives.** Checksum offload is a classic example.
- **Snapshots made experimentation safe.** I could try blocking and roll back without rebuilding.

## Limitations and future work

- Only Nmap and Nikto were used as attack tools, and only the ET Open ruleset was enabled.
- Suricata was not deployed on **STAFF** or **GUEST** (optional, skipped for resource reasons). Adding them would follow the same steps as the DMZ instance.
- Possible next steps: test Inline IPS mode, forward alerts to a log/SIEM stack, add custom Suricata rules, and use a Pass List for the management host.

## Notes

- pfSense and Suricata timestamps are **7 hours ahead** of the Kali VM clocks (for example 10:47 on pfSense corresponds to 03:47 on Kali). The clocks are in different timezones; the events are the same.
- This is an isolated lab. All scans were run against my own virtual machines only.
