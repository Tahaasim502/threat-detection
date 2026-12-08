# Threat Intel Triage: an AI SOC Analyst in n8n

An [n8n](https://n8n.io) workflow that does first-line security triage automatically. Send it a suspicious IP, URL, domain or raw log line, and within seconds it:

1. pulls the indicator out of the text (including defanged forms like `hxxp://evil[.]com`),
2. checks it against **AbuseIPDB**, **VirusTotal** and **URLhaus**,
3. asks a **Google Gemini** AI agent for a structured verdict: severity, confidence, reason and next action,
4. sends **High** and **Critical** findings to **Telegram**,
5. logs every case to a **Google Sheet**.

![Architecture](docs/architecture.png)

📄 One-page project proposal: [docs/threat-intel-triage-proposal.pdf](docs/threat-intel-triage-proposal.pdf)

## Why

Analysts spend 5 to 15 minutes per alert copying indicators into several threat-intel sites and deciding how serious they are. This workflow cuts that to under 30 seconds, records the reasoning for every decision, and only pages people for alerts that matter, which reduces alert fatigue.

## Features

- **Three intake paths:** webhook (for SIEMs or `curl`), an n8n web form, and Gmail (subject contains `[THREAT]`).
- **Log-aware extraction:** finds IPs and URLs inside syslog lines, prefers public over private IPs, and un-defangs indicators.
- **Parallel enrichment:** AbuseIPDB (IP reputation), VirusTotal v3 (70+ engines), URLhaus (malware URL feed).
- **Machine-usable AI:** the Gemini agent must answer in a strict JSON schema with a severity enum (Low, Medium, High, Critical), so the output drives logic, not just chat.
- **Fail-safe by design:** every API call continues on error, and if the AI is unavailable a rule-based score is used and the log says so.
- **Free to run:** every service used has a free tier.

## Tech stack

| Layer | Tools |
|---|---|
| Orchestration | n8n (20 nodes, 3 triggers) |
| Threat intelligence | AbuseIPDB, VirusTotal, URLhaus (abuse.ch) |
| AI | Google Gemini via the n8n AI Agent node and a structured output parser |
| Alerting and logging | Telegram Bot API, Google Sheets |
| Logic | JavaScript Code nodes |

## Quick start

1. In n8n, choose **Import from File** and select [`threat-intel-triage.workflow.json`](threat-intel-triage.workflow.json).
2. Create the credentials (AbuseIPDB, VirusTotal and URLhaus as Header Auth, plus Gemini, Telegram, Google Sheets and Gmail) and attach them to the matching nodes.
3. Replace the placeholders `PASTE_YOUR_CHAT_ID` (Telegram node) and `PASTE_YOUR_SHEET_ID` (Google Sheets node).
4. Create a Google Sheet with a tab named **Triage Log** and the header row listed in the setup guide.
5. Activate the workflow and send a test:

```bash
curl -X POST https://YOUR-N8N/webhook/threat-intel \
  -H "Content-Type: application/json" \
  -d '{"indicator": "185.220.101.1", "reporter": "demo"}'
```

Full step-by-step instructions, demo inputs and expected results are in **[SETUP.md](SETUP.md)**.

## Example AI verdict (input `185.220.101.1`)

```json
{
  "severity": "High",
  "confidence": "High",
  "reason": "AbuseIPDB confidence 100 with thousands of reports; known Tor exit node.",
  "next_action": "Block at the perimeter firewall and review recent sessions from this IP."
}
```

## Security note

This repository contains **no API keys or credentials**. All secrets live in n8n's encrypted credential store and are attached to nodes after import. Never paste keys into the workflow JSON.

## Roadmap

- Shodan and GreyNoise enrichment
- Auto-block Critical IPs on the firewall
- De-duplicate repeat indicators
- Push results into a SIEM dashboard (Wazuh or Elastic)
