# SOC Home Lab — Wazuh SIEM Deployment & Brute-Force Detection

A hands-on Security Operations Center (SOC) lab built to practice SIEM deployment, multi-platform log integration, custom detection engineering, and automated incident response.

**Author:** Amina Albalushi — Cyber Security Student, Bahrain Polytechnic

---

## 📌 Overview

This project simulates a small enterprise SOC environment centered around **Wazuh SIEM**. It integrates Windows, Linux, and network firewall log sources, then validates detection capability by simulating real brute-force attack techniques and configuring automated response.

**Environment:**
| Component | Role | IP |
|---|---|---|
| Wazuh Manager / Indexer / Dashboard | SIEM Platform | 192.168.56.44 |
| Windows Server 2022 | Monitored Endpoint (Agent) | 192.168.56.55 |
| Bodhi Linux | Monitored Endpoint (Agent) | 192.168.56.110 |
| pfSense | Firewall / Network Log Source | 192.168.56.33 |
| Kali Linux | Attacker Machine | — |

---

## 🏗️ Part 1 — Wazuh SIEM Deployment

Deployed the Wazuh Manager, Indexer, and Dashboard via a pre-built virtual appliance in Oracle VirtualBox.

![Wazuh OVA Import](images/01-wazuh-ova-import.png)
*Importing the Wazuh virtual appliance into VirtualBox.*

![Wazuh Dashboard Login](images/02-wazuh-dashboard-login.png)
*Wazuh web dashboard login page, accessed via the manager's IP.*

![Manager and Indexer Active](images/03-manager-indexer-active.png)
*Confirming both the Wazuh Manager and Indexer services are active.*

![Dashboard Working](images/04-dashboard-working.png)
*Verifying the Wazuh dashboard is live and displaying correctly.*

---

## 🖥️ Part 2 — Endpoint Agent Integration

### Windows Server Agent
Deployed a Wazuh agent on Windows Server 2022, pointing it to the Wazuh Manager for centralized log forwarding.

![Windows Agent Deploy](images/05-windows-agent-deploy-step1.png)
*Configuring the agent deployment with the Wazuh Manager's IP address.*

![Windows Install Command](images/06-windows-agent-install-command.png)
*Running the generated install command in PowerShell (as Administrator).*

![Windows Agent Active](images/07-windows-agent-active.png)
*Windows agent successfully registered and active in the Wazuh dashboard.*

![Windows Validation Test](images/08-windows-validation-test.png)
*Validation test — a failed login attempt confirms logs are being received.*

### Bodhi Linux Agent
Deployed a second Wazuh agent on a Bodhi Linux (Ubuntu-based) machine using the DEB package.

![Bodhi Agent Deploy](images/09-bodhi-agent-deploy.png)
*Deploying the Wazuh agent on Bodhi Linux via the DEB amd64 package.*

![Bodhi Agent Active](images/10-bodhi-agent-active.png)
*Bodhi Linux agent successfully registered and active.*

![Bodhi Validation Test](images/11-bodhi-validation-test.png)
*Validation test confirming log collection from the Linux agent.*

---

## 🔥 Part 3 — Network Log Source: pfSense Firewall

Deployed pfSense as a virtual firewall to act as a network-level log source, forwarding logs to Wazuh via Syslog.

![pfSense Boot](images/12-pfsense-boot-ip.png)
*pfSense console after successful boot, showing the assigned LAN IP.*

![pfSense Web Login](images/13-pfsense-web-login.png)
*Accessing the pfSense WebConfigurator over HTTPS.*

![Connectivity Test](images/14-ping-test-connectivity.png)
*Ping test between the Wazuh Manager and pfSense to confirm network reachability.*

![pfSense Firewall Logs](images/15-pfsense-firewall-logs.png)
*Verifying ICMP traffic is being logged by the pfSense firewall.*

![ICMP Index Verification](images/16-icmp-index-pattern-verification.png)
*Confirming ICMP traffic from pfSense is successfully indexed and visible in Wazuh via Syslog forwarding.*

---

## ⚔️ Part 4 — Attack Simulation #1: SMB Brute-Force (Windows)

Using **Kali Linux** and **CrackMapExec**, simulated a brute-force authentication attack against the Windows Server agent over SMB.

![Allow ICMP on Windows](images/17-windows-allow-icmp-firewall.png)
*Enabling ICMP on Windows Defender Firewall to allow connectivity testing.*

![Pre-Attack Connectivity Test](images/18-pretest-connectivity-before-attack.png)
*Confirming connectivity between Kali, Windows, and Wazuh before initiating the attack.*

![CrackMapExec Installed](images/19-crackmapexec-installed.png)
*Verifying CrackMapExec is available on Kali Linux.*

### Custom Detection Rule
Built a custom Wazuh correlation rule to detect brute-force patterns — triggering when **5 failed login attempts occur within 60 seconds**.

![Custom Brute-Force Rule](images/20-custom-bruteforce-rule-xml.png)
*Custom Wazuh rule (level 10) referencing built-in rule 60122, with a frequency/timeframe threshold to detect brute-force patterns.*

```xml
<group name="windows,authentication,bruteforce">
  <rule id="100100" level="10" frequency="5" timeframe="60">
    <if_matched_sid>60122</if_matched_sid>
    <description>Possible SMB Brute Force Attack Detected</description>
    <group>authentication_failed,bruteforce</group>
  </rule>
</group>
```

![Attack Running](images/21-bruteforce-attack-running-windows.png)
*CrackMapExec launching repeated SMB authentication attempts against the Windows agent.*

![Alert Detected](images/22-bruteforce-alert-detected-windows.png)
*Custom rule successfully triggers — Wazuh correlates the failed logins into a single "Possible SMB Brute Force Attack Detected" alert (Rule ID 100100).*

---

## 🤖 Part 5 — Automated Active Response

Configured Wazuh to automatically respond to detected brute-force attacks by blocking the attacker's IP via a firewall-drop command.

![Agent Config](images/23-wazuh-agent-config-auth-log.png)
*Configuring the Wazuh agent to forward authentication logs (`/var/log/auth.log`) to the manager.*

![Firewall-Drop Command](images/24-firewall-drop-command-config.png)
*Registering the `firewall-drop` command block on the Wazuh Manager.*

![Active Response Block](images/25-active-response-block.png)
*Active-response configuration — automatically blocks the attacking IP for 180 seconds when the brute-force rule (ID 5763) is triggered.*

```xml
<active-response>
  <disabled>no</disabled>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>5763</rules_id>
  <timeout>180</timeout>
</active-response>
```

---

## ⚔️ Part 6 — Attack Simulation #2: SSH Brute-Force (Bodhi Linux)

Simulated a second attack scenario — an SSH brute-force attack against the Bodhi Linux agent using **Medusa**, testing detection on a Linux endpoint.

![Wordlists Created](images/26-medusa-wordlists-created.png)
*Creating custom username and password wordlists on Kali Linux for the Medusa attack.*

![Connectivity Check](images/27-ping-test-kali-to-bodhi.png)
*Confirming Kali can reach the Bodhi Linux target before launching the attack.*

**Attack command:**
```bash
medusa -U Users.list -P Passwords.list -h 192.168.56.110 -M ssh
```

![Medusa Attack Running](images/28-medusa-ssh-attack-running.png)
*Medusa systematically attempting username/password combinations over SSH.*

![SSH Brute-Force Detected](images/29-ssh-bruteforce-detected-bodhi.png)
*Authentication failures successfully detected and visible in Wazuh Security Events for the Bodhi Linux agent.*

---

## ✅ Results

- Successfully deployed a centralized Wazuh SIEM integrating **3 log sources**: Windows, Linux, and a network firewall (pfSense)
- Built a **custom correlation rule** to detect brute-force login patterns with configurable frequency/timeframe thresholds
- Validated detection across **two different protocols and platforms** (SMB/Windows and SSH/Linux)
- Configured **automated active-response** to auto-block attacking IPs, going beyond passive alerting into real incident response
- Confirmed end-to-end log ingestion, correlation, alerting, and response — the full SOC detection pipeline

## 🛠️ Skills Demonstrated

- SIEM deployment and administration (Wazuh)
- Multi-platform log source integration (Windows, Linux, network firewall)
- Custom detection/correlation rule authoring (XML, OSSEC ruleset)
- Offensive tooling for defensive testing (CrackMapExec, Medusa)
- Automated incident response configuration (active-response, firewall-drop)
- Network fundamentals (Syslog forwarding, connectivity troubleshooting)

---

*This lab was built as part of a university cybersecurity project and rebuilt independently for personal practice and portfolio purposes.*
