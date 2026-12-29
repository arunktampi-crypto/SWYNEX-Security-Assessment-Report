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

## 4. ## 4. Detailed Findings & Remediation Recommendations

### F-01: Legacy & Unencrypted Services Exposed (Ports 21–8180)
* **Observation:** Nmap enumeration of `192.168.89.3` identified multiple legacy services commonly present on Metasploitable 2, including FTP, Telnet, Samba, SMTP, DNS, HTTP, MySQL, AJP13, Tomcat 5.5, and SSH.
* **Risk:** **High**
* **Remediation:**
  * Disable unnecessary services and remove unused software packages to minimize attack surface.
  * Replace cleartext protocols (Telnet, FTP) with encrypted alternatives (SSH, SFTP).
  * Restrict database and management services (such as MySQL and AJP13) using host firewalls and network segmentation so they are never publicly reachable.
  * Upgrade legacy components such as Tomcat 5.5 to actively supported versions.

### F-02: Outdated Apache and PHP Software
* **Observation:** Nikto scan results and HTTP response inspection on `192.168.89.4` indicated outdated Apache and PHP versions.
* **Risk:** **High**
* **Remediation:**
  * Upgrade Apache HTTP Server and PHP to currently supported, patched releases.
  * Suppress server banner disclosure (`ServerTokens Prod` and `ServerSignature Off` in Apache; `expose_php = Off` in PHP).
  * Implement routine patch management and periodic vulnerability scanning.

### F-03: Missing HTTP Security Headers
* **Observation:** Header inspection via `curl` showed missing protective browser headers, including `Content-Security-Policy` (CSP) and `X-Frame-Options`.
* **Risk:** **Medium**
* **Remediation:**
  * Configure a strict `Content-Security-Policy` limiting scripts, styles, and frames to trusted origins.
  * Add `X-Frame-Options: DENY` or `SAMEORIGIN` (and CSP `frame-ancestors`) to mitigate clickjacking.
  * Enable complementary hardening headers such as `X-Content-Type-Options: nosniff` and `Referrer-Policy: strict-origin-when-cross-origin`.

### F-04: Insecure Cookie Attributes
* **Observation:** Response analysis highlighted session cookies lacking hardened defensive attributes.
* **Risk:** **Medium**
* **Remediation:**
  * Serve application traffic exclusively over HTTPS and enable `Strict-Transport-Security` (HSTS).
  * Set `HttpOnly`, `Secure`, and `SameSite=Lax` (or `Strict`) flags on all session cookies.

### F-05: Unencrypted HTTP Traffic Visibility
* **Observation:** Wireshark captures (54 packets across ICMP, DNS, and HTTP) confirmed that plain HTTP traffic exposes readable application details in transit.
* **Risk:** **Medium**
* **Remediation:**
  * Enforce TLS/HTTPS for all web communications and redirect HTTP requests to HTTPS.
  * Perform periodic traffic baselining and protocol hierarchy checks to identify unexpected cleartext protocols.

---

## 5. Supporting Evidence

All detailed task evidence is maintained across the linked phase repositories and embedded below from this repository.

### Task 1 — Nmap Service Discovery (`192.168.89.3`)
* Repository: [SWYNEX-Security-Fundamentals-Assessment](https://github.com/arunktampi-crypto/SWYNEX-Security-Fundamentals-Assessment)

![Nmap Scan 1](nmap-scan%201.png)
![Nmap Scan 2](nmap-scan2.png)
![Nmap Scan 3](nmap-scan3.png)

### Task 2 — Wireshark Traffic Analysis
* Repository: [SWYNEX-Network-Security-Analysis](https://github.com/arunktampi-crypto/SWYNEX-Network-Security-Analysis)

![Protocol Hierarchy](protocol%20hierarchy.png)
![ICMP Traffic](icmp%20screenshot.png)
![DNS Traffic](dns%20screenshot.png)
![HTTP Traffic](http%20screenshot.png)

### Task 3 — Web Security Review (`192.168.89.4`)
* Repository: [SWYNEX-Web-Security-Review](https://github.com/arunktampi-crypto/SWYNEX-Web-Security-Review)

![HTTP Headers](headers.png)
![Nikto Scan Part 1](nikto_scan_1.png)
![Nikto Scan Part 2](nikto_scan_2.png)

---

## 6. Conclusion & Key Learnings
Consolidating Tasks 1 through 3 reinforced how host enumeration (Nmap), traffic inspection (Wireshark), and web hardening checks (`curl` and Nikto) fit together in a defensive workflow. Translating raw tool output into structured risk ratings and prioritized remediation plans demonstrated the importance of layered defense: patching legacy software, disabling unused services, enforcing encryption in transit, hardening HTTP headers, and securing session cookies.
