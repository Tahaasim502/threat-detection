# Threat Intel Triage: setup guide

An n8n workflow that acts like a first-line SOC analyst. A suspicious IP, URL, domain or log line comes in, gets checked against AbuseIPDB, VirusTotal and URLhaus, a Gemini AI agent gives a verdict (severity, reason, next action), High and Critical alerts go to Telegram, and everything is logged to Google Sheets.

File to import: `threat-intel-triage.workflow.json` (n8n menu, **Import from File**).
Tested by importing and running it on n8n 2.50 with mocked API responses (no real keys).

## How it flows

```
Webhook / n8n Form / Gmail ──► Normalize ──► Extract Indicator ──► Has indicator?
                                                                      │ yes
                                                     Is IP? ─► AbuseIPDB ─┐
                                                        └────────────────►VirusTotal ─► URLhaus
                                                                                         │
           Build Intel Summary (+ rule-based fallback score) ◄────────────────────────────┘
                     │
           AI Triage Agent (Gemini + strict JSON schema)
                     │
           Final Verdict ─► Log to Google Sheet
                         └► High or Critical? ─► Telegram Alert
```

Reliability choices for a live demo:
- Every API node has "continue on error", so one API being down or rate-limited never kills the run.
- If Gemini fails, a rule-based score is used instead and the sheet says "Rule-based fallback (AI unavailable)".
- "Extract Indicator" pulls the IP or URL out of a log line, prefers public IPs over private ones, and un-defangs `hxxp://` and `[.]`.

## 1. Accounts and keys (all free)

| Service | Where to get it | n8n credential to create | Free limit |
|---|---|---|---|
| AbuseIPDB | abuseipdb.com, Account, API | **Header Auth**: Name `Key`, Value = your key | 1,000 checks/day |
| VirusTotal | virustotal.com, profile menu, API key | **Header Auth**: Name `x-apikey`, Value = your key | 4 lookups/min, 500/day |
| URLhaus (abuse.ch) | auth.abuse.ch, sign in, generate Auth-Key | **Header Auth**: Name `Auth-Key`, Value = your key | generous, fair use |
| Gemini | aistudio.google.com, Get API key | **Google Gemini (PaLM) API** credential | free tier on Flash models |
| Telegram | Talk to @BotFather, `/newbot`, copy the token | **Telegram API** credential | free |
| Google Sheets + Gmail | Google Cloud OAuth client (or n8n Cloud's one-click Google sign-in) | **Google Sheets OAuth2**, **Gmail OAuth2** | free |

Then open each node and pick the matching credential: AbuseIPDB, VirusTotal, URLhaus (each its own Header Auth), Google Gemini Chat Model, Telegram Alert, Log to Google Sheet, Gmail Alert Intake.

Never put keys in the workflow JSON itself; keep them in n8n credentials so you can share the workflow file safely.

## 2. Placeholders to replace

- **Telegram Alert, Chat ID**: `PASTE_YOUR_CHAT_ID`. Send any message to your bot, then open `https://api.telegram.org/bot<TOKEN>/getUpdates` and copy `chat.id`.
- **Log to Google Sheet, Document**: `PASTE_YOUR_SHEET_ID` in the URL. Paste your sheet's URL.
- **Google Gemini Chat Model, Model**: set to `models/gemini-flash-latest`. If it errors, pick any current Flash model from the dropdown.

## 3. Google Sheet

Create a sheet with a tab named exactly **Triage Log** and this header row (row 1, one per column, same spelling):

```
Timestamp | Source | Reporter | Indicator | Type | Severity | Confidence | Reason | Next Action | AbuseIPDB Score | VT Malicious | URLhaus | Verdict By | Raw Input
```

Tip for the demo: add conditional formatting on the Severity column (Critical red, High orange, Medium yellow, Low green).

## 4. The three intake paths

**Webhook** (best for the live demo, fires instantly). While testing, click "Listen for test event" and use the `/webhook-test/` URL. After you activate the workflow, use `/webhook/`.

```bash
curl -X POST https://YOUR-N8N/webhook/threat-intel \
  -H "Content-Type: application/json" \
  -d '{"indicator": "185.220.101.1", "reporter": "demo"}'
```

Accepted body fields: `indicator`, `log` or `text`.

**Form**: open the Form Intake node and copy its production URL. It's a clean page visitors can type into, which works well at a booth.

**Gmail**: emails whose subject contains `[THREAT]` are picked up within about a minute (it polls). The subject and preview text are scanned for an indicator.

## 5. Demo test inputs

| What to show | Input | Expected |
|---|---|---|
| Known-bad IP | `185.220.101.1` (Tor exit node) | High or Critical, Telegram alert |
| Clean IP | `8.8.8.8` | Low, logged only |
| SSH brute force log | `Dec 8 10:01:22 web01 sshd[2211]: Failed password for root from 45.155.205.233 port 50122 ssh2` | IP pulled out of the log, usually High |
| Internal-only log | `Accepted password for admin from 10.0.0.15 port 51522 ssh2` | AI judges from context, no public intel |
| AV test URL | `https://secure.eicar.org/eicar.com` | many VirusTotal engines flag it |
| Live malware URL | Pick a fresh "online" URL from urlhaus.abuse.ch/browse on demo morning, and write it defanged (`hxxp://...[.]...`) | Critical, shows URLhaus and defang handling |
| No indicator | `user said the printer is slow` | Low, "No indicator found" |

Reputation changes daily, so run through this list on Dec 18 and keep the ones that give the clearest result. Pace VirusTotal lookups at 4 per minute or fewer.

## 6. Demo-day checklist

- Activate the workflow (toggle at top right) so the production webhook, form and Gmail trigger are live.
- Keep Telegram open on your phone so people can see alerts arrive.
- Keep the Google Sheet open in a second tab.
- Backup plan: if wifi or an API fails, the run still completes with "Rule-based fallback". You can say this is a designed-in safety net.

## Talking points

- Cuts the manual "copy the IP into three websites" step out of an analyst's day.
- The AI is constrained to a strict JSON schema (severity enum, reason, next action, confidence), so the output is machine-usable, not just chat text.
- Defence in depth: rule-based scoring backs up the AI.
- Easy to extend: add Shodan or GreyNoise, or auto-block on the firewall when severity is Critical.
