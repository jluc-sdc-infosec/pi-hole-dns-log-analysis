# Threat Intel & DNS Sinkholing: User-Reported Phishing Link
Proactive OSINT enrichment of external phishing lures (`VirusTotal` + `AbuseIPDB` + `WHOIS`) and wildcard DNS sinkholing via Pi-hole.

## 1. Incident Summary
* **Date:** November 22, 2026
* **Source:** External user-reported link (not in Pi-hole logs)
* **Verdict:** **Suspicious / Unverified** (Preventive Containment)
* **Finding:** `dunkin-lottery[.]com` (registered `2026-07-29`, `West263 International Limited`) appears to use a Dunkin' lottery lure. Scored **0/93** on VirusTotal behind Cloudflare (`104[.]21[.]30[.]167`); a shared Tor Exit Node (`185[.]220[.]101[.]42`, **100%** on AbuseIPDB) appeared in VT Relations.

---

## 2. Indicators of Compromise (IOCs)

| Type | Defanged Value | Findings |
| :--- | :--- | :--- |
| **Domain** | `dunkin-lottery[.]com` | **WHOIS:** Created `2026-07-29` (`West263 International Limited`); **VirusTotal:** `0/93` detections |
| **Proxy IP (VT Scan)** | `104[.]21[.]30[.]167` | Cloudflare reverse proxy seen during VirusTotal scan |
| **VT Relations IP** | `185[.]220[.]101[.]42` | **AbuseIPDB:** `100%` Confidence Score — Shared **Tor Exit Node** (weak attribution) |
| **AbuseIPDB usage type** | `Network for Tor-Exit traffic.` | Shared **Tor Exit Node** infrastructure |

---

## 3. Triage & Key Takeaway
1. **Passive OSINT:** Checked WHOIS, VirusTotal, and AbuseIPDB without touching the URL (`urlscan.io` and `crt.sh` were not run).
2. **Preventive Block:** `0/93` VT and a shared Tor exit node are weak proof alone, but the fresh registration, unfamiliar registrar, and lottery lure justified blocking it in Pi-hole.

---

## 4. Evidence

* **VirusTotal (`0/93`):**
 <img width="1775" height="867" alt="2026-11-22-213322_hyprshot" src="https://github.com/user-attachments/assets/f338b401-cab6-40cb-9598-c631ad4b0140" />

* **AbuseIPDB (`100%` Tor Exit Node):**
<img width="1735" height="813" alt="2026-11-22-213618_hyprshot" src="https://github.com/user-attachments/assets/5411b523-b371-42a7-b3c7-a7ac591db70a" />

* **WHOIS Registration:**
<img width="910" height="174" alt="2026-12-07-180703_hyprshot" src="https://github.com/user-attachments/assets/e50c2a93-204f-4e87-bcc4-491e3563482e" />

* **Pi-hole Blacklist (DNS Sinkhole):**
 <img width="992" height="346" alt="image" src="https://github.com/user-attachments/assets/c90f4264-02de-48d1-a366-c04dd269de7b" />

---

## 5. Containment
* Warned the recipient not to open the link, they confirmed the link was not opened; it was forwarded for analysis.
* Added `dunkin-lottery[.]com` to Pi-hole's local regex blacklist so any local query resolves to `0.0.0.0`.
