# SWYNEX Security Assessment Report

## 1. Executive Summary
This defensive security assessment report consolidates the methodology, findings, qualitative risk ratings, supporting evidence, and remediation recommendations from a controlled virtual laboratory assessment completed during the SWYNEX Technologies cybersecurity internship.

The engagement covered three phases inside an authorized local VirtualBox environment:
1. **Security Fundamentals Assessment (Task 1)** — Host discovery and service enumeration.
2. **Network Security Analysis (Task 2)** — Packet capture and protocol hierarchy review.
3. **Web Security Review (Task 3)** — HTTP response header inspection and web vulnerability scanning.

**Assessment Scope & Environment**
* **Hypervisor:** Oracle VirtualBox (Isolated Host-Only Lab Network `192.168.89.0/24`)
* **Assessment Host:** Kali Linux VM (`192.168.89.10`)
* **Target Environment:** Metasploitable 2 (`192.168.89.3` for Task 1) and Metasploitable 2 / DVWA (`192.168.89.4` for Task 3)
* **Report Date:** December 29, 2026
* **Authorization & Data Hygiene:** Conducted strictly for defensive learning inside an authorized local lab and controlled test endpoints. Credentials, tokens, and sensitive personal identifiers have been excluded prior to submission.

---

## 2. Methodology

### Phase 1: Service Discovery & Enumeration (Task 1)
* Ran Nmap service/version detection and default safe scripts against the local lab target:
  ```bash
  nmap -sV -sC -e eth0 192.168.89.3
  ```
* Reviewed exposed ports across the `21–8180` range to identify legacy services and attack surface exposure.
* Full task repository: [SWYNEX-Security-Fundamentals-Assessment](https://github.com/arunktampi-crypto/SWYNEX-Security-Fundamentals-Assessment)

### Phase 2: Network Traffic Analysis (Task 2)
* Captured live lab traffic on interface `eth0` using **Wireshark** (54 packets captured) while generating baseline network requests:
  * `ping -c 4 google.com` (ICMP)
  * `curl http://testphp.vulnweb.com` (DNS & HTTP)
  * `curl http://example.com` (DNS & HTTP)
* Inspected **Protocol Hierarchy Statistics** to compare traffic distribution and evaluate cleartext vs. encrypted communication.
* Full task repository: [SWYNEX-Network-Security-Analysis](https://github.com/arunktampi-crypto/SWYNEX-Network-Security-Analysis)

### Phase 3: Defensive Web Security Review (Task 3)
* Target: Local Metasploitable 2 / DVWA instance at `192.168.89.4`.
* Used **curl** to inspect raw HTTP response headers and cookie security flags.
* Used **Nikto** to identify outdated server software, exposed metadata, and common web misconfigurations.
* Full task repository: [SWYNEX-Web-Security-Review](https://github.com/arunktampi-crypto/SWYNEX-Web-Security-Review)

---

## 3. Summary of Findings & Risk Ratings

| ID | Phase | Finding | Risk Rating | Potential Impact |
| :--- | :--- | :--- | :--- | :--- |
| **F-01** | Task 1 (Host/Net) | Legacy and unencrypted services exposed across ports `21–8180` (FTP, Telnet, Samba, SMTP, DNS, HTTP, MySQL, AJP13, Tomcat 5.5, SSH) | **High** | Cleartext credential exposure, unauthorized access, and exploitation of outdated service versions in non-isolated networks. |
| **F-02** | Task 3 (Web) | Outdated Apache HTTP Server and PHP versions | **High** | Exposure to publicly known vulnerabilities, including potential remote code execution or privilege escalation. |
| **F-03** | Task 3 (Web) | Missing HTTP security headers (`Content-Security-Policy`, `X-Frame-Options`) | **Medium** | Increased susceptibility to Cross-Site Scripting (XSS), clickjacking, and content injection attacks. |
| **F-04** | Task 3 (Web) | Insecure session cookie attributes | **Medium** | Greater risk of session hijacking via client-side scripts or unencrypted transport when protective flags are absent. |
| **F-05** | Task 2 (Traffic) | Unencrypted HTTP traffic visible in packet captures | **Medium** | Requests, responses, and potentially sensitive parameters can be intercepted or altered on shared networks. |

---

## 4. Detailed Findings & Remediation Recommend
