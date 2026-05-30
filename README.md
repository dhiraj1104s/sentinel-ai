# 🛡 SENTINEL//AI — AWS Threat Detection System

> College demo project — AI-powered cloud security monitoring using Google Gemini Pro

## Demo

Open `dashboard.html` in your browser. It reads from `alerts_log.json` automatically.
No server needed. No API keys needed for the demo.

## What It Shows

- **Real-time threat dashboard** — threat level, score, attack type
- **Alert feed** — timeline of detected attacks
- **Suspicious IP tracking** — with geolocation
- **AI recommendations** — remediation steps from Gemini
- **Attack prediction** — what the attacker might do next

## Demo Scenarios in alerts_log.json

| Time | Level | Attack |
|------|-------|--------|
| 08:12 | 🔴 CRITICAL | Brute Force + Privilege Escalation (Tor node, Russia) |
| 08:09 | 🟠 HIGH | Port Scan + Reconnaissance (Romania) |
| 07:55 | 🟡 MEDIUM | Unusual API Activity (anomalous region access) |
| 06:30 | 🟢 NORMAL | Routine activity — no threats |

## Full System (Real Deployment)

For actual AWS monitoring, the full system uses:
- `threat_detector.py` — pulls AWS CloudTrail + VPC Flow Logs → Gemini AI → alerts
- **SMS** via Twilio, **Email** via Gmail
- Runs on laptop or **Raspberry Pi 5** as a 24/7 service

## Stack

`Python` · `Google Gemini Pro` · `AWS CloudTrail` · `Boto3` · `Twilio` · `HTML/CSS/JS`

---

Made by Dhiraj S | Electronics & Communication Engineering | Atria Institute of Technology
