# Splunk Threat Hunting: Malware C2 Beaconing Detection

## Objective
The objective of this lab is to perform advanced Threat Hunting on proxy/network traffic to detect hidden Malware Command and Control (C2) communications. Instead of relying on static Indicators of Compromise (IOCs), I utilized behavioral analysis and statistical anomalies to identify automated beaconing activity within a noisy network environment.

## Tools & Environment
* **SIEM:** Splunk Enterprise
* **Log Source:** Custom Simulated Proxy/Network Logs
* **Threat Analyzed:** Malware C2 Beaconing (Heartbeat)

## Step 1: Statistical Anomaly Detection & Regex (SPL)
To find the hidden C2 server without knowing its IP or domain, I wrote an advanced SPL query using Regular Expressions (`rex`) to dynamically extract all HTTP outbound requests. I then applied statistical commands (`stats count`) to sort and identify abnormal frequency patterns. 
* **Hunting Query:** `index="network" | rex field=_raw "(?<Hedef_URL>http[^\s]+)" | stats count by Hedef_URL | sort - count`

This behavioral approach immediately highlighted the malicious domain (`update-server-sys.xyz`) which had an unnaturally high frequency of automated connections compared to normal user web browsing.

<img src="1-c2-beaconing.png">

## Step 2: C2 Alert Configuration
Once the malicious C2 domain was identified, I engineered a high-severity alert to automatically trigger upon any future connections to this infrastructure, allowing the SOC team to quarantine infected endpoints immediately.
* **Target Indicator:** `update-server-sys.xyz`
* **Alert Title:** CRITICAL: Malware C2 Beaconing Activity Detected

<img src="2-c2-alert.png">

## Conclusion
This project demonstrates proficiency in proactive Threat Hunting, utilizing SPL Regular Expressions (Regex) and frequency analysis to detect unknown threats based on behavioral anomalies rather than known signatures.
