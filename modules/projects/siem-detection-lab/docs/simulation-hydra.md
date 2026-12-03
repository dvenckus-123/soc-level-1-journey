## Attack Simulation: RDP Brute Force Against Bob

**Goal:** run a real brute-force attempt against the domain account `bob` from Kali, then investigate it the way an analyst would: alert, pivot, timeline, conclusion.

### Setup

Wordlist: the first 100 passwords from the RockYou breach list, which ships with Kali.

```bash
head -n 100 /usr/share/wordlists/rockyou.txt > /home/kali/password_list_100.txt
```

Attack command, run from Kali against the pfSense WAN IP (the RDP port forward from section 11):

```bash
hydra -l bob -P /home/kali/password_list_100.txt rdp://172.16.10.2/lab.local
```

<img width="1372" height="792" alt="image" src="https://github.com/user-attachments/assets/75179b34-dbc7-47b5-8151-85ded7f626e5" />

> **Note on Hydra's output:** Hydra reported connection errors and `0 valid password found`, and its RDP module is marked experimental, so at first glance it looks like the attack never landed. But Windows logged 5 real failed logon events in that same window, and Bob's account ended up locked. The lockout only happens after real authentication attempts reach the domain controller, so the attempts were genuinely processed by Windows even though Hydra's own client-side view didn't reflect it cleanly.

---

### Investigation

Alert > pivot > timeline > conclusion.
* commonly used way to structure a SOC investigation, taking you from a raw detection to a defensible incident report.
* it helps to prove whether the attack succeeded, find every affected asset, evaluate how well your detections performed.

<br>

#### 1. Alert (The Trigger)

Documenting the initial detection and baseline facts.

60 Alerts fired in Wazuh SIEM on November 26 @ 15:28 (All within approximately 2sec, 15:28 - 15:30). Alert metadata:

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
* Threshold metrics: Fires when ID 4625 is logged 5 times within 60 seconds
* Wazuh Severity level: 10
* Rule ID 100100
* Data source: Windows security logs (Wazuh agent)

<br>

**Initial indicators**
* **Source IP:** 172.16.10.10  
* **Destination host:** PC1.lab.local, 192.168.10.20 (Windows 11 endpoint)  
* **Targeted username(s):** bob  
* **Protocol/port:** RDP/3389  



<br>

#### 2. Pivot (Expending the Scope)
Using alert artifacts to query the logs for what else happened before, during and after.
<br>
* **Pivot on source IP:** 5 login attempts on account bob @ 15:28 - 15:29. No other hosts/accounts were touched by offending IP 172.16.10.10. Single account being hit suggests a brute force. 
* **Pivot on target account(s):** Focusing on victim account bob, the data suggests there were:
  * No login attempts (4625) from other IP addresses (distributed attack).
  * No successful logins (4624).
  * No account lockout (4740) events on endpoint. Event 4740 confirmed on Domain Controller DC1 @ 13:29 (DC1 not monitored in Wazuh).
* **Pivot on destination host:** Focusing on machine PC1.lab.local, the data suggests:
   * 5 login failures from same offending IP 172.16.10.10.
* **Success validation:** N/A. Failures only. Attack blocked by reaching the lockout threshold
* **Post-exploitation check:** N/A
* **Threat intel enrichment:** N/A. Private IPs cant be enriched. Asset inventory checks confirm IP 172.16.10.10 belongs to red team range.

#### 3. Timeline (Chronological Reconstruction)

**Initial probe:**
* Nov 26, 2026 @ 15:28:55.831:  
* Suricata IDS flags internal host PC1.lab.local 192.168.10.20 is responding to the attacker on RDP port 3389. 
* First timestamp the source IP 172.16.10.10 appears. No earlier activity found. 

The first Suricata alert shows the incoming flood of connections attempts (indicator of scanning or brute-force). The second Suricata alert confirms the server is answering back, proving port 3389 is open and reachable to the attacker. 

**Attack start and peak:**
* Nov 26, 2026 @ 15:28:56.811
* First login attempt to account bob failed.

Nov 26, 2026 @ 15:28:59.136
The 5th and final login attempt to account bob failed. Custom correlation rule is triggered on the 5th attempt, flagging possible-brute force attack.

**Attack end/containment:**
15:28:59 - Lockout event 4740 confirmed on DC1. 
No successful authentication from this IP found across all pivoted sources.























































<br><br><br><br><br><br><br><br><br><br><br><br><br>
<br><br><br><br><br><br><br><br><br><br><br><br><br>
<br><br><br><br><br><br><br><br><br><br><br><br><br>

### Investigation

#### Alert

Several Suricata signatures fired, but the alert that matters is the one built for this exact scenario:

> **Rule 100100** — *"Possible brute-force attack: 5 failed Windows logons from the same source IP within 60 seconds"* — **Level 10**, fired at `2026-11-26 15:28:59.136`, **MITRE T1110 (Brute Force)**, tactic **Credential Access**.

This is the correlation rule built in section 12. It fired once rule `60122` ("Logon Failure – Unknown user or bad password") matched five times from the same source IP inside the 60-second window.

<img width="1625" height="346" alt="image" src="https://github.com/user-attachments/assets/282f2493-e6d6-45d1-a19e-d4f64304f129" />

<img width="2523" height="831" alt="image" src="https://github.com/user-attachments/assets/1cedc1de-1822-412b-b71c-c0da3479336a" />


#### Pivot 1: the individual logon failures

The five Event ID 4625 entries behind the correlation all point at the same actor and method:

- **Target account:** `bob`, domain `lab.local`
- **Source IP:** `172.16.10.10` (Kali)
- **Logon type:** `3` (network logon), package `NTLM`
- **Timing:** all five failures landed within about 2.6 seconds, well inside the 60-second window


#### Pivot 2: the network layer

Two Suricata signatures fired, and they're telling different stories:

- **`ET INFO RDP - Response To External Host` (SID 2001330)** fired 55 times. Its own rule logic (`target:src_ip`, response flowing `to_client`) shows this is just PC1's RDP service replying to an external host — a normal side effect of the port forward being hit, not a detection of the brute force itself.

  <img width="1732" height="97" alt="image" src="https://github.com/user-attachments/assets/d4c51aaa-a0b1-48e6-b9b8-18fcf941a46f" />

  ```
  alert tcp $HOME_NET 3389 -> $EXTERNAL_NET any (msg:"ET INFO RDP - Response To External Host"; flow:established,to_client; content:"|03|"; offset:0; depth:1; content:"|D0|"; offset:5; depth:1; classtype:misc-activity; sid:2001330; rev:10; metadata:attack_target Client_and_Server, created_at 2010_07_30, deployment Perimeter, performance_impact Significant, confidence Medium, signature_severity Informational, updated_at 2023_04_25, reviewed_at 2024_05_02; target:src_ip;)
  ```

- **`ET SCAN Behavioral Unusually fast Terminal Server Traffic` (SID 2001972)** fired once, at `15:29:00.855`. This one tripped its own threshold (20 SYN packets from one source within 360 seconds), which is a genuine behavioral detection of brute-force-style connection activity. It confirms the attack at the network layer.

  <img width="1733" height="125" alt="image" src="https://github.com/user-attachments/assets/5ad55a1f-81f7-4366-a28e-39d173134e22" />

  ```
  alert tcp $EXTERNAL_NET any -> $HOME_NET 3389 (msg:"ET SCAN Behavioral Unusually fast Terminal Server Traffic Potential Scan or Infection (Inbound)"; flow:not_established,to_server; flags: S,12; threshold: type both, track by_src, count 20, seconds 360; classtype:network-scan; sid:2001972; rev:21; metadata:created_at 2010_07_30, confidence Medium, signature_severity Informational, updated_at 2023_11_14;)
  ```

#### Pivot 3: automated containment

Checking Active Directory after the fact: Bob's account was locked out. The lockout policy from section 10 triggered automatically, with no manual action needed.

<img width="311" height="406.5" alt="image" src="https://github.com/user-attachments/assets/5a8919c2-0196-47f8-8753-ae1e2cb7d839" />

---

### Timeline

| Time (UTC) | Source | Event |
| :--- | :--- | :--- |
| `15:28:45` | Kali / Hydra | Attack launched: `hydra -l bob -P password_list_100.txt rdp://172.16.10.2/lab.local` |
| `15:28:55.785` | PC1 / Event 4625 | Failed logon #1 — `bob`, NTLM, source `172.16.10.10` |
| `15:28:55.798` | PC1 / Event 4625 | Failed logon #2 |
| `~15:28:55.831` onward | pfSense / Suricata | First `ET INFO RDP - Response To External Host` alerts begin logging |
| `15:28:56.075` | PC1 / Event 4625 | Failed logon #3 |
| `15:28:58.098` | PC1 / Event 4625 | Failed logon #4 |
| `15:28:58.374` | PC1 / Event 4625 | Failed logon #5 — satisfies rule 100100's frequency condition |
| `15:28:59.136` | Wazuh | **Rule 100100 fires:** possible brute-force attack detected |
| `15:29:00.855` | pfSense / Suricata | Behavioral scan threshold fires (SID 2001972) |
| `15:29:02` | Kali / Hydra | Hydra exits: `0 of 1 target completed, 0 valid password found` |
| *(post-attack)* | Active Directory | `bob` found locked out — automated containment confirmed |

---

### Conclusion

- **Verdict:** True Positive. A real, externally-sourced brute-force attempt against PC1's RDP service, correctly flagged by the custom correlation rule, confirmed independently at the network layer, and automatically contained by the account lockout policy before any analyst had to step in.
- **MITRE ATT&CK:** T1110 (Brute Force), specifically T1110.001 (Password Guessing) — multiple passwords tried against one known username.
- **On Hydra's own output:** it reported no valid password found and connection errors, but that's a limitation of Hydra's experimental RDP module reporting back to the attacker, not a sign the attack had no effect. The failed logons and the resulting lockout show the attempts genuinely reached Windows.

**What this confirms about the lab:** the full detection chain works end to end — perimeter (port forward + Suricata), host (Windows auditing via the Wazuh agent), SIEM correlation (the custom rule), and automated response (AD lockout) — with no manual intervention at any layer.


**Next steps (analyst actions)**

The lockout contained the account, but the source IP is still able to reach PC1's RDP port. A real analyst would typically:

1. **Block the source IP at the firewall**. Add 172.16.10.10 to a pfSense alias and a block rule on the WAN interface, so it can't retry or probe other accounts.
2. **Check for a wider pattern** — query Wazuh for any other accounts the same source IP touched, to rule out a wider spray rather than a single-account attempt.
3. **Confirm with the account owner** before unlocking Bob, since lockout alone doesn't confirm the password wasn't eventually guessed.
4. **Escalate or close the alert** per whatever runbook/playbook exists, with this investigation as supporting evidence.


