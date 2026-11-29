## Wazuh active response to pfSense (for build log)

### create  a block list on pfsense

Need to set up an automated, dynamically updated IP blocklist in pfSense (for Wazuh active response). Wazuh will dynamically inject attacker IP addresses into this list in real time.

* Create an empty alias (Firewall > Aliases): Creating the alias in the GUI tells pfSense to build a persistent in-memory table (wazuh_blocklist). Alias is a container that holds items such as IP addresses and lets you reference them with a single name and can be used in a firewall rule.

<img width="1722" height="159" alt="image" src="https://github.com/user-attachments/assets/131e12a2-2485-45ea-98bb-afb7960614db" />

Firewall > Rules > WAN: add a Block rule with source = that alias, placed above the RDP port-forward rule so it's evaluated first.
• Action: Block 
• Interface: WAN 
• Address Family: IPv4
• Protocol: Change TCP to Any (If an attacker scans you via UDP or ICMP, TCP alone won't block them).
• Source: Address or Alias -> wazuh_blocklist 
• Destination: Any 
(Optional: Check Log packets that are handled by this rule under Extra Options if you want to see blocked attempts in Status > System Logs > Firewall)

<img width="1725" height="218" alt="image" src="https://github.com/user-attachments/assets/5bc63526-48cb-4682-9069-71a63c16d98d" />


### SSH access from the Wazuh manager to pfSense
System > Advanced > Admin Access: enable Secure Shell on pfSense.

Create SSH authentication key pairs (private & public key with RSA (4096-bit)) on wazuh manager to connect passwordless:
* sudo ssh-keygen -t rsa -b 4096 -f /root/.ssh/id_rsa -N ""
* copy the public key sudo cat /root/.ssh/id_rsa.pub

Next, in pfSense:
Go to System > User Manager and click Add.

username: wazuh-ar
group member: nothing, dont add it to admins.
paste public key you copied into the Authorized SSH Keys box. (private key stays on wazuh manager and is used to prove your identity (authentication) when connecting to pfsense)

New user acount wazuh-ar seen in users:
<img width="1422" height="214" alt="image" src="https://github.com/user-attachments/assets/6d254e4c-8538-4804-b57d-a1946fefccd5" />


1. Authentication & Integrity (Your RSA Key Pair)

• Digital Signatures: When your Wazuh server connects to a remote machine (pfSense), the remote machine sends a random challenge. Your server uses its private key (/root/.ssh/id_rsa) to cryptographically sign that challenge.
• Verification: The remote machine (pfsense) uses your public key (/root/.ssh/id_rsa.pub) to verify the signature. Because only your private key could have created that exact signature, this proves your identity (authentication) and proves the challenge wasn't altered in transit (integrity).

2. Confidentiality (Symmetric Encryption)

• Once you are authenticated, SSH does not use your RSA keys to encrypt your ongoing terminal session or file transfers, because RSA is too slow for bulk data.
• Instead, during the initial handshake, both machines agree on a temporary, shared secret key using a key-exchange protocol (like ECDH). They then use fast symmetric encryption (like AES-256) to scramble all your actual traffic, which provides confidentiality.


if you try to enter command on wazuh manager: sudo ssh -i /root/.ssh/id_rsa wazuh-ar@192.168.10.1, you will get an error kex_gen_client: Key exchange type c25519 is not allowed in FIPS mode:

<img width="979" height="102" alt="image" src="https://github.com/user-attachments/assets/67378f09-46e9-4982-9706-3b9e4e8158d0" />

more details on this in [lessons learned](docs/lessons-learned.md) document.


we need to use `sudo ssh -o KexAlgorithms=ecdh-sha2-nistp256 -i /root/.ssh/id_rsa wazuh-ar@192.168.10.1`



Adding `-o KexAlgorithms=ecdh-sha2-nistp256` forced SSH to skip the blocked c25519 method and use ecdh-sha2-nistp256 instead. Because that method is FIPS-approved, the tunnel succeeded and your RSA key logged you in:
<img width="1403" height="50" alt="image" src="https://github.com/user-attachments/assets/5c78d8f0-5011-458e-b323-43b4a96d936c" />


### passwordless, least-privilege SSH + pfctl access from the Wazuh manager to pfSense.

Give wazuh-ar passwordless sudo permissions

* Install the sudo package on pfSense. Go to System > Package Manager > Available Packages, search for sudo, and install it. sudo allows delegation of privileges to users in the shell so commands can be run as other users, such as root.




1. Install sudo on pfSense

1. Navigate to System > Package Manager > Available Packages.
2. Search for sudo and install it.

2. Create a Restricted wazuh-ar User on pfSense

1. Go to System > User Manager and click Add.
2. Set Username to wazuh-ar with a strong password.
3. Do not add the user to the admins group (keep it out of all admin groups).
4. Paste the Wazuh manager's /root/.ssh/id_rsa.pub public key into Authorized SSH Keys.
5. Save the user, then edit it and under Effective Privileges, assign User - System: Shell account access so SSH drops into a shell instead of the pfSense console menu.

3. Configure Granular Passwordless sudo for pfctl

1. Navigate to System > sudo.
2. Add a rule with the following settings:
	• User/Group: User: wazuh-ar
	• Run As: User: root
	• No Password: Checked (NOPASSWD)
	• Command List: /sbin/pfctl * (the trailing wildcard is required to allow flags and IP arguments)
3. Click Save.

4. Configure SSH Client on Wazuh Manager (FIPS-Compatible)

Because the Wazuh server runs in FIPS mode (which blocks curve25519 key exchange), specify a FIPS-approved NIST algorithm (ecdh-sha2-nistp256) when connecting to pfSense:
(test IP to confirm all working)
`ssh -o KexAlgorithms=ecdh-sha2-nistp256 -i /root/.ssh/id_rsa wazuh-ar@192.168.10.1 "sudo /sbin/pfctl -t wazuh_blocklist -T add 192.168.10.100"`

1/1 address added confirmation: 
<img width="1442" height="73" alt="image" src="https://github.com/user-attachments/assets/28baab50-81bb-4c57-bdf0-083ed25fb960" />

in pfsense GUI. Diagnostics > Table. confirmation 192.168.10.100 sits in the table.

<img width="1424" height="161" alt="image" src="https://github.com/user-attachments/assets/9ef55eb6-a8ff-4849-b199-39eb585ea59d" />



<br><br>

---

## 13. Attack Simulation: RDP Brute Force Against Bob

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


