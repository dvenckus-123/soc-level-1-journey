## Attack Simulation: RDP Brute Force Against `bob`

**Goal:** run a real brute-force attempt against the domain account `bob` from Kali, then investigate it the way an analyst would: alert, pivot, timeline, conclusion.

### Setup

Wordlist: the first 100 passwords from the RockYou breach list, which ships with Kali.

```bash
head -n 100 /usr/share/wordlists/rockyou.txt > /home/kali/password_list_100.txt
```

Attack command, run from Kali against the pfSense WAN IP (the RDP port forward from section 11):

```bash
hydra -l `bob` -P /home/kali/password_list_100.txt rdp://172.16.10.2/lab.local
```

<img width="1372" height="792" alt="image" src="https://github.com/user-attachments/assets/75179b34-dbc7-47b5-8151-85ded7f626e5" />

> **Note on Hydra's output:** Hydra reported connection errors and `0 valid password found`, and its RDP module is marked experimental, so at first glance it looks like the attack never landed. But Windows logged 5 real failed logon events in that same window, and `bob`'s account ended up locked. The lockout only happens after real authentication attempts reach the domain controller, so the attempts were genuinely processed by Windows even though Hydra's own client-side view didn't reflect it cleanly.

---

### Investigation

Alert > pivot > timeline > conclusion.
* commonly used way to structure a SOC investigation, taking you from a raw detection to a defensible incident report.
* it helps to prove whether the attack succeeded, find every affected asset, evaluate how well your detections performed.

<br>

#### 1. Alert (The Trigger)

Documenting the initial detection and baseline facts.

60 Alerts fired in Wazuh SIEM on November 26 between 15:28 and 15:31, with all 5 logon failures within about 2.3 seconds. Alert metadata:

<br>

**"pfSense Suricata Alert: ET SCAN Behavioral Unusually fast Terminal Server Traffic Potential Scan or Infection (Inbound)"**
* Fired once
* Emerging Threats IDS rule (emerging-scan.rules, SID 2001972)
* Flags rapid inbound TCP connection attempts to port 3389 (RDP).
* Threshold metrics: Fires when a single source IP sends 20 SYN packets within 360 seconds
* Rule ID 100500
* Wazuh Severity level: 7
* Data source: Suricata IDS

<br>

**"pfSense Suricata Alert: ET INFO RDP - Response To External Host"**
* Fired 54 times
* Emerging Threats IDS rule (emerging-info.rules, SID 2001330)
* Flags when internal host responds to an external IP address on port 3389
* Threshold metrics: Fires every time the internal host responds
* Wazuh Severity level: 7
* Rule ID 100500
* Data source: Suricata IDS

The first Suricata alert shows the incoming flood of connections attempts (indicator of scanning or brute-force). The second Suricata alert confirms the server is answering back, proving port 3389 is open and reachable to the attacker. 

<br>

**"Logon Failure - Unknown user or bad password"**
* Fired 4 times
* Failed login attempt (Windows event ID 4625)
* Threshold metrics: Fires when an incorrect username or password is entered
* Wazuh Severity level: 5
* Rule ID 60122 
* Data source: Windows security logs (Wazuh agent)

<br>

**"Possible brute-force attack: 5 failed Windows logons from the same source IP within 60 seconds"**
* Fired once
* Custom correlation rule built in section 12.
* Threshold metrics: Fires when ID 4625 is logged 5 times within 60 seconds (4× rule 60122 + the 5th triggering rule 100100)
* Wazuh Severity level: 10
* Rule ID 100100
* Data source: Windows security logs (Wazuh agent)

<br>

**Initial indicators**
* **Source IP:** `172.16.10.10`  
* **Destination host:** `PC1`.lab.local, 192.168.10.20 (Windows 11 endpoint)  
* **Targeted username(s):** `bob`  
* **Protocol/port:** RDP/3389  



<br>

#### 2. Pivot (Expending the Scope)
Using alert artifacts to query the logs for what else happened before, during and after.
<br>
* **Pivot on source IP:** 5 login attempts on account `bob` @ 15:28 - 15:29. No other hosts/accounts were touched by offending IP `172.16.10.10`. Single account being hit suggests a brute force. 
* **Pivot on target account(s):** Focusing on victim account `bob`, the data suggests there were:
  * No login attempts (4625) from other IP addresses (distributed attack).
  * No successful logins (4624).
  * No account lockout (4740) events on endpoint. Event 4740 confirmed on Domain Controller DC1 @ 15:29:58 (DC1 not monitored in Wazuh).
* **Pivot on destination host:** Focusing on machine `PC1`.lab.local, the data suggests:
   * 5 login failures from same offending IP `172.16.10.10`.
* **Success validation:** N/A. Failures only. Attack blocked by reaching the lockout threshold
* **Post-exploitation check:** N/A
* **Threat intel enrichment:** N/A. Private IPs cant be enriched. Asset inventory checks confirm IP `172.16.10.10` belongs to red team range.

<br>

#### 3. Timeline (Chronological Reconstruction)

All times are Nov 26, 2026, in UTC.

| Time | Event | Source | Significance |
|---|---|---|---|
| 15:28:55.831 | **First** "ET INFO RDP - Response To External Host" (SID 2001330). Fired 54 times in total. | Suricata (pfSense) | First sighting of the attacker's traffic. `PC1` answers `172.16.10.10` on 3389, confirming the port is open and reachable. |
| 15:28:56.811 | Logon failure #1: `bob` (4625, rule 60122) | Windows Security log (Wazuh agent) | **Attack start** |
| 15:28:56.813 | Logon failure #2: `bob` | Windows Security log | Automated attempts, roughly 2 ms apart |
| 15:28:56.815 | Logon failure #3: `bob` | Windows Security log | |
| 15:28:59.134 | Logon failure #4: `bob` | Windows Security log | Second burst after a 2.3 sec pause |
| 15:28:59.136 | Logon failure #5: `bob`. **Custom rule 100100 fires** ("Possible brute-force attack: 5 failed logons within 60 s"), severity 10 | Wazuh correlation rule | **Detection** (about 2.3 sec after first failure) |
| 15:29:00.855 | **First** "ET SCAN Behavioral Unusually fast Terminal Server Traffic" (SID 2001972), severity 7. Fired once. | Suricata (pfSense) | The scan rule needs 20 SYNs, this confirms flood of connection attempts. |
| 15:29:58 | Account lockout (4740) for `bob` | DC1 (not monitored in Wazuh) | **Containment.** The lockout threshold stopped the attack. (About 1 sec after the last failure) |
| 15:31:10.584 | **Last** "RDP - Response To External Host" alert | Suricata (pfSense) | Last observed activity from `172.16.10.10` |

**Result:** 5 failed logons, 0 successful logons (no 4624), no post-exploitation. Attack blocked by account lockout. Source IP confirmed as the red team range via asset inventory.

<br>

#### 4. Conclusion (Assessment & Remediation)

* **Verdict:** Benign true positive. The alerts correctly identified real brute-force behaviour. The source IP matched the red team range in asset inventory. Attempted/Blocked. 5 failed logons (4625), no successful logon (4624), no post-exploitation. Lockout (4740) stopped the attack. 
* **Root cause and impact:** RDP (3389) port on PC1 was reachable from 172.16.10.10. Suricata IDS alert "Response To External Host" prove the port was open and answering. NAT port-forward rule on pfSense WAN interface allowed it. No impact, only account `bob` was targeted. Only `PC1` was involved. No other hosts or accounts were touched. The lockout threshold worked as a control.  
* **ATT&CK mapping:**
  * T1110.001 (Brute Force: Password Guessing)
  * T1021.001 (Remote Services: Remote Desktop Protocol)
  * T1046 (Network Service Discovery) - Suricata IDS scan alert.
* **Detection assessment:**

| Activity | Detected? | By what |
| :--- | :--- | :--- |
| RDP connection flood | Yes | Suricata SID 2001972 |
| Open RDP port responding | Yes | Suricata SID 2001330 (54 alerts, noisy) |
| Failed logons | Yes | Wazuh rule 60122 (4 alerts) |
| Brute-force pattern | Yes | Custom rule 100100 (severity 10) |
| Account lockout | No | DC1 is not monitored in Wazuh |

**Gaps:**
 1. DC1 is not monitored in Wazuh, so the lockout (4740) was not seen in SIEM.
 2. Suricata IDS SID 2001330 produced 54 alerts for one event, which is noisy.
 3. No alert combines network scan and logon failures into one incident. 

<br>

* **Containment and remediation:**

If this wasn't a simulation by the red team:
* **Immediate:**
  * Block source IP `172.16.10.10` at the perimeter firewall.
  * Reset password for user account `bob` before unlocking.
  * Delete NAT port forward rule for 3389 on pfSense WAN interface.
* **Long-term:**
  * Implement a VPN on pfSense such as WireGuard so the public internet can no longer see or reach the 3389 port at all. With WireGuard a connection is rejected immediately unless the device has a valid private key. Bots cannot even attempt a Windows username/password guess.
  * Onboard DC1 to Wazuh to see 4740 lockout alerts.
  * Tune Suricata SID 2001330 rule to reduce noise. 54 alerts logged for a 3 second brute-force is way too many. 
  * Add a correlation rule linking Suricata scan alert SID 2001972 and 4625 events from the same source IP. Increase severity of that rule.


* **Response metrics:**

  * Time to detect: About 2.3 sec. (first 4625 logon failure to rule 100100 possible brute-force)
  * Time to contain: Less than 1 sec. (rule 100100 possible brute-force to 4740 lockout on DC1)


<br>

**Supporting data:**
<img width="2519" height="944" alt="image" src="https://github.com/user-attachments/assets/947eeb31-e111-4ed1-9858-33921dcd04fd" />
<img width="2522" height="826" alt="image" src="https://github.com/user-attachments/assets/be70be8b-4bc8-4b72-8433-92de4a892178" />
<img width="2518" height="829" alt="image" src="https://github.com/user-attachments/assets/eaf1e502-b35d-48b1-8b14-3680aaba3ad9" />
<img width="2522" height="826" alt="image" src="https://github.com/user-attachments/assets/559ed13c-1a54-471d-a5a6-119e82b4b3b3" />
<img width="311" height="406.5" alt="image" src="https://github.com/user-attachments/assets/5a8919c2-0196-47f8-8753-ae1e2cb7d839" />
<img width="1431" height="307" alt="image" src="https://github.com/user-attachments/assets/05a878c0-c23a-45e1-ac6b-85a8a7528bf6" />
<img width="1625" height="346" alt="image" src="https://github.com/user-attachments/assets/282f2493-e6d6-45d1-a19e-d4f64304f129" />










