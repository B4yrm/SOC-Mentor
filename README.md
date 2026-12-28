# 🛡️ SOC Mentor

An offline, interactive training app that takes a learner from zero to SOC (Security Operations Center) analyst level.
The content is in Azerbaijani ([original README](README.az.md)). I built it by directing Claude Code: I planned the modules, reviewed the questions and tested the app.

## What's inside

- **L1 Junior SOC Analyst (11 modules):** security basics, Windows, Linux, networking (OSI/TCP-IP, DNS, HTTP/TLS, email), threats and malware, cryptography, logging and SIEM, alert triage, incident response basics
- **L2 SOC Analyst II / Incident Responder (7 modules):** Wireshark, Active Directory attacks, malware triage, threat intelligence, detection engineering (Sigma), IR playbooks and phishing
- **L3 Senior / Threat Hunter / DFIR (4 modules):** threat hunting, disk and memory forensics, reverse engineering, purple team

Each module has theory, a quiz with hundreds of practice questions across the app (80% pass mark), hands-on tasks on real log scenarios, and each level ends with a final exam.

Extras: interview questions, homelab guide, certifications, port and Event ID reference, glossary, full-text search.

## Run it

Open `index.html` in any modern browser. No install, internet or server needed; progress is saved in the browser (localStorage).
The `android/` folder wraps it as an Android app.

## Ethics

All attack techniques are for your own lab and authorized training platforms only (TryHackMe, PortSwigger, LetsDefend and similar).
