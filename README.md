# Keypad phone number capture with VobizXML

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-3776AB.svg)](https://www.python.org/)
[![Vobiz docs](https://img.shields.io/badge/Vobiz-docs-E83C00.svg)](https://www.vobiz.ai/docs/examples/vobiz-number-capture-xml-python)

Collect a phone number from a caller's keypad: they type it and press #, your server reads it back for confirmation and saves it as a lead.

**Built with:** Python, VobizXML `<Speak>`, `<Gather>` with `finishOnKey="#"`, `<Redirect>` and `<Hangup>`, FastAPI

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/how-it-works-dark.svg">
  <img src="./assets/how-it-works-light.svg" alt="A caller types a phone number followed by #, your server reads it back digit by digit, and on confirmation saves it as a lead.">
</picture>

1. A caller dials your number and, when asked, types a phone number followed by #.
2. The phone network delivers the call to Vobiz.
3. Vobiz posts the digits to `/number-received`, which checks them.
4. The server reads the number back one digit at a time and asks the caller to press 1 to confirm, 2 to re-enter or 3 to cancel. A confirmed number is saved as a lead, with duplicates detected.

## Before you start

- Python 3.9 or newer.
- A Vobiz account with a phone number (DID).
- A public HTTPS URL for your server. Locally, the app opens an [ngrok](https://ngrok.com) tunnel for you; in production, set `PUBLIC_URL`.

## Run it

### 1. Clone the repo

```bash
git clone https://github.com/vobiz-ai/Vobiz-Number-Capture-XML-Python.git
cd Vobiz-Number-Capture-XML-Python
```

### 2. Install the dependencies

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 3. Configure

```bash
cp .env.example .env
```

Fill in `.env` with the variables under [Configuration](#configuration). Leave `PUBLIC_URL` empty to use ngrok locally.

### 4. Start the server

```bash
python server.py
```

The banner prints the server's public URL, including the **Answer URL** and **Hangup URL**.

### 5. In the Vobiz console: point your number at the server

Create a [voice application](https://console.vobiz.ai/app/voice/applications) with the printed **Answer URL** and **Hangup URL**, both `POST`, then attach your number to it.

### 6. Test it

Call your number, type a 10-digit number and press `#`. Listen to the read-back and press `1`. `GET /leads` lists the number, and `GET /leads/analytics` shows the totals.

## Configuration

| Variable | Required | Default | Description |
|---|---|---|---|
| `HTTP_PORT` | No | `8000` | Port the server listens on, and the port ngrok tunnels to. |
| `PUBLIC_URL` | No | Empty | Your server's public HTTPS URL. When set, ngrok is skipped and every callback URL is built from it. |
| `NGROK_AUTH_TOKEN` | No | Empty | ngrok auth token for local development. Without it, ngrok opens a short-lived anonymous tunnel. |

## Endpoints

Vobiz calls `/answer` (the **Answer URL**), `/number-received`, `/number-confirm` and `/hangup` (the **Hangup URL**). Your app uses these:

| Method | Path | Description |
|---|---|---|
| GET | `/leads` | Every captured number. |
| GET | `/leads/export.csv` | Every lead as a CSV download, for CRM import. |
| GET | `/leads/analytics` | Total, unique, duplicates and today's count. |
| GET | `/leads/{lead_id}` | One lead. |
| DELETE | `/leads/{lead_id}` | Remove a lead. |
| GET | `/health` | Health check. |

## Troubleshooting

| Problem | Likely cause | Fix |
|---------|--------------|-----|
| Call connects, you hear nothing, then it hangs up | Vobiz could not reach your `action` URL, so it fell through to the fallback `<Speak>`/`<Hangup/>`. | Check the server log for the `/answer` request. If nothing arrives, the answer URL on the application is wrong or the tunnel URL changed. Restart and re-copy the printed URL, or set `PUBLIC_URL`. |
| Digits are collected but `/number-received` returns a 500 or an empty body | `python-multipart` is not installed, so `await request.form()` fails on the form-encoded webhook body. | `pip install -r requirements.txt` — it is a pinned dependency, not an optional extra. |
| Prompt plays, caller types digits, nothing happens until the call drops | The caller never pressed `#`, and `numDigits` is not set on the capture `<Gather>`. | The `#` terminator is required by design. Either say so more loudly in the prompt, or add `numDigits="10"` so Vobiz posts as soon as the tenth digit lands. |
| Every entry is rejected as "not a valid 10-digit number" | The caller is dialing a country code or a leading zero, so `Digits` is longer than ten characters. | Widen the regex in `_is_valid()`, or normalize before validating — strip a leading `0` or a known country prefix. |
| Read-back sounds like one long number rather than separate digits | `_spell_number()` was changed and lost its separator. | Restore the `",  "` join — the comma and double space are what make the TTS engine pause between digits. |
| `GET /leads/analytics` returns 404 "Lead not found" | The `/leads/{lead_id}` route was moved above the literal `/leads/analytics` route. FastAPI matches in declaration order, so the path parameter swallows `analytics`. | Keep `/leads/analytics` and `/leads/export.csv` declared before `/leads/{lead_id}` in `server.py`. |
| `/leads` is empty after a restart | The store is in memory. Restarting the process clears every captured lead. | Export before restarting, or wire a real database in at the save point (see [Persisting somewhere real](./REFERENCE.md#persisting-somewhere-real)). |
| ngrok fails to start, or the tunnel dies after a few minutes | No `NGROK_AUTH_TOKEN`, so the anonymous session limits apply. | Add an ngrok auth token to `.env`, or set `PUBLIC_URL` and run behind your own HTTPS endpoint. |
| Port 8000 already in use | Another process is bound to `HTTP_PORT`. | Set `HTTP_PORT` to a free port in `.env` — the tunnel follows it automatically. |

## Before you go to production

The data this example handles is personal data. Captured phone numbers identify individuals, and in most jurisdictions — GDPR, CCPA, India's DPDP Act — they are regulated personal information. Treat the following as required work before this pattern goes anywhere near real callers:

- **The lead and admin API is unauthenticated.** `GET /leads`, `GET /leads/export.csv`, and `DELETE /leads/{id}` are open to anyone who can reach the port. On a public tunnel that is the entire internet, and `export.csv` hands over every number in one request. Put the `/leads*` routes behind an API key, session auth, or a network boundary before exposing them, and do not run the ngrok tunnel unattended.
- **Verify that webhook requests really come from Vobiz.** The XML endpoints act on whatever posts to them. Validate the request signature on inbound webhooks — see [webhooks and signatures](https://www.vobiz.ai/docs/concepts/validating-callbacks) — or at minimum restrict the routes to Vobiz's source addresses.
- **The captured number travels in a query string.** `/number-confirm` receives `number`, `call_uuid`, and `from` as URL parameters. Query strings land in access logs, proxy logs, and error trackers far more readily than request bodies do. If you keep this design, scrub those logs; if you need to harden it, store the pending number server-side keyed by `CallUUID` and pass only the key.
- **The values interpolated into the XML are not escaped or URL-encoded.** DTMF input is constrained to digits, so the current flow is safe, but if you extend the app to interpolate speech transcriptions, caller names, or any other free text into `<Speak>` or into an `action` URL, XML-escape it and URL-encode it first.
- **Consent and retention.** Record what the caller was told before they keyed their number, keep the leads no longer than you need them, and give yourself a delete path — `DELETE /leads/{id}` exists for exactly that, but only works while the process is alive.
- **Keep `.env` out of version control.** It is already in `.gitignore`. Load production values from your platform's secret manager rather than a file on disk.
- **Serve over HTTPS only.** Vobiz requires it for webhook URLs, and the read-back flow carries personal data in both directions.

## Learn more

- [Docs page for this example](https://www.vobiz.ai/docs/examples/vobiz-number-capture-xml-python)
- [Reference](./REFERENCE.md): the full call flow, file layout, endpoints and customization notes
- [Outbound DTMF voice survey with VobizXML](https://github.com/vobiz-ai/Vobiz-Call-Survey-XML-Python): collect single key presses on an outbound call.
- [Multi-level IVR menu with VobizXML and Python](https://github.com/vobiz-ai/Vobiz-IVR-XML-Python): a full menu with DTMF routing.
- [Gather XML element: collect digits or speech](https://www.vobiz.ai/docs/xml/gather): every `<Gather>` attribute.
- [Redirect XML element: hand the call to a URL](https://www.vobiz.ai/docs/xml/redirect): every `<Redirect>` attribute.

## Support

- **A problem with this example:** [open an issue](https://github.com/vobiz-ai/Vobiz-Number-Capture-XML-Python/issues).
- **Your account, your numbers or a live call:** in the [Vobiz Console](https://console.vobiz.ai), click **Support** > **Submit a Ticket**. Include the call UUID and the time of the call. Never share your Auth Token.
- **Platform status:** [status.vobiz.ai](https://status.vobiz.ai)

## License

[MIT](./LICENSE) © Vobiz

**Maintainer:** Piyush Sahoo · [LinkedIn](https://www.linkedin.com/in/piyush-s713/)
