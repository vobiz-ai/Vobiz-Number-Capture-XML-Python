# Reference: Keypad phone number capture with VobizXML

The details behind this example. To set it up and run it, start with the [README](./README.md).

## How it works

Vobiz fetches XML from your server at each step of the call, executes it, and posts the result back to the `action` URL you named. There is no long-lived session on your side — each webhook is a fresh HTTP request, and the state that must survive between steps (the number the caller typed) is carried in the query string of the confirmation `action` URL.

```
/answer
  └── "Enter your 10-digit number followed by #. You have 15 seconds."
        └── <Gather finishOnKey="#" executionTimeout="15">
              └── /number-received
                    ├── Invalid / empty → "Try again." → back to /answer
                    └── Valid (10 digits) → Read back: "You entered: 9, 8, 7, 6..."
                          └── Gather: 1=Confirm, 2=Re-enter, 3=Cancel
                                ├── 1 → "Number saved." → Hangup
                                ├── 2 → Back to /answer
                                └── 3 → "Cancelled." → Hangup
```

### The confirmation state machine

The interesting part is what happens after the read-back. Four outcomes are possible, and each returns different XML:

```mermaid
stateDiagram-v2
    [*] --> Prompting: Vobiz answers, requests /answer

    Prompting --> Validating: caller keys digits + # → /number-received
    Prompting --> Ended: no input within executionTimeout

    Validating --> Prompting: empty or not 10 digits → Redirect to /answer
    Validating --> Confirming: 10 digits → read back + Gather 1/2/3

    Confirming --> Saved: press 1 → store.save()
    Confirming --> Prompting: press 2 → Redirect to /answer
    Confirming --> Cancelled: press 3 → nothing stored
    Confirming --> Confirming: any other key → re-prompt 1/2/3
    Confirming --> Ended: no input within executionTimeout

    Saved --> [*]: Hangup
    Cancelled --> [*]: Hangup
    Ended --> [*]: Hangup
```

Three details are worth calling out:

- **Nothing is stored before confirmation.** `store.save()` is called in exactly one place — the `digit == "1"` branch of `/number-confirm`. Cancel and timeout write nothing.
- **The unrecognized-key branch loops in place.** Pressing `4` re-issues the same `<Gather>` with the same `action` URL, so the caller keeps their typed number and simply hears the options again. It does not send them back to the start.
- **Re-entry is a `<Redirect>`, not a retry.** Pressing `2` sends the caller back to `/answer`, which discards the previous attempt and starts a clean capture.

### Read-back

Digits are spelled out individually rather than read as a number, which is what makes the read-back checkable by ear. `_spell_number()` joins the digits with a comma and two spaces (`"9,  8,  7"`), and the punctuation is what makes the TTS engine pause between them.

## Architecture

| File | Responsibility |
|------|----------------|
| `server.py` | The whole FastAPI app: the four Vobiz webhooks that return XML, the five lead/admin endpoints, `/health`, DTMF validation, digit spelling, and ngrok tunnel setup in `main()`. |
| `lead_store.py` | `Lead` dataclass and the in-memory `LeadStore` — save with duplicate detection, get, delete, list (optionally excluding duplicates), CSV export, and counters. |
| `requirements.txt` | Pinned dependencies: FastAPI, Uvicorn, `python-multipart` (required to parse Vobiz's form-encoded webhooks), `python-dotenv`, `pyngrok`. |
| `.env.example` | Template for the three environment variables the app reads. Copy to `.env`. |
| `LICENSE` | MIT license text. |

Route declaration order in `server.py` is load-bearing: `/leads/analytics` and `/leads/export.csv` are declared **before** `/leads/{lead_id}`. FastAPI matches in declaration order, so reversing them would make the literal paths get swallowed by the path parameter.

## Running it

```bash
source .venv/bin/activate
python server.py
```

On startup you should see the banner:

```
============================================================
  08 — Phone Number Capture
  Answer URL    : https://<host>/answer
  View leads    : GET https://<host>/leads
  Export CSV    : GET https://<host>/leads/export.csv
  Analytics     : GET https://<host>/leads/analytics
============================================================
```

Confirm the process is healthy before you dial:

```bash
curl -s http://localhost:8000/health
# {"status":"ok","base_url":"https://...","example":"08_number_capture",
#  "total":0,"unique":0,"duplicates":0,"today":0}
```

Now ring your Vobiz number, key in ten digits and `#`, listen to the read-back, and press `1`. The log line to look for is:

```
2026-01-01 12:00:00 [INFO] Number received: '5550003333', CallUUID=...
2026-01-01 12:00:07 [INFO] Lead saved — id=..., number=5550003333, duplicate=False
```

Then read it back out over HTTP:

```bash
curl -s http://localhost:8000/leads | python3 -m json.tool
curl -s -OJ http://localhost:8000/leads/export.csv
```

## Endpoint reference

### Vobiz webhooks

Vobiz posts `application/x-www-form-urlencoded` bodies to these. All four return XML except `/hangup`.

| Method | Path | Purpose | Returns |
|--------|------|---------|---------|
| `POST` | `/answer` | Call entry point. Prompts for the number and opens the capture `<Gather>`. | `application/xml` — `<Gather>` with `finishOnKey="#"`, followed by a goodbye `<Speak>` and `<Hangup/>` as the no-input fallback. |
| `POST` | `/number-received` | Receives `Digits`. Rejects empty or non-10-digit input with a `<Redirect>` back to `/answer`; otherwise spells the number back and opens the confirmation `<Gather>`. | `application/xml` |
| `POST` | `/number-confirm` | Handles the confirmation keypress. `1` saves, `2` redirects to `/answer`, `3` cancels, anything else re-prompts. Carries `number`, `call_uuid`, and `from` in its own query string. | `application/xml` |
| `POST` | `/hangup` | Optional end-of-call notification. Logs the `CallUUID`. | `text/plain` — `OK` |

Form parameters consumed: `CallUUID`, `From`, and `Digits`. See [Gather](https://www.vobiz.ai/docs/xml/gather) for the complete list Vobiz sends.

### Lead and admin API

| Method | Path | Purpose | Response |
|--------|------|---------|----------|
| `GET` | `/leads` | List captured leads, newest first. Accepts `?include_duplicates=false` to hide repeats. | `200` — JSON array of lead objects. |
| `GET` | `/leads/analytics` | Counters over the store. | `200` — `{"total":0,"unique":0,"duplicates":0,"today":0}` (`today` is counted in UTC). |
| `GET` | `/leads/export.csv` | Download every lead, oldest first. | `200` — `text/csv` with `Content-Disposition: attachment; filename=leads.csv`. Header row: `id,captured_number,caller_number,call_uuid,timestamp,is_duplicate`. |
| `GET` | `/leads/{lead_id}` | Fetch one lead by its UUID. | `200` — a lead object; `404` — `{"detail":"Lead not found"}`. |
| `DELETE` | `/leads/{lead_id}` | Remove one lead. The number is dropped from the duplicate set only if no other lead still holds it. | `200` — `{"status":"deleted","id":"..."}`; `404` — `{"detail":"Lead not found"}`. |
| `GET` | `/health` | Liveness plus the analytics counters and the resolved `base_url`. | `200` — JSON. |

A lead object:

```json
{
  "id": "3f6c2b0e-1f2a-4c8d-9a11-7c0f5b2d84e6",
  "captured_number": "5550003333",
  "caller_number": "+15550003333",
  "call_uuid": "a1b2c3d4-....",
  "timestamp": "2026-01-01T12:00:07.512340",
  "confirmed": true,
  "is_duplicate": false
}
```

`captured_number` is what the caller typed; `caller_number` is the `From` on the call. They are frequently different, which is the point of asking.

## XML reference

| Element | Where | Notes |
|---------|-------|-------|
| [`<Gather>`](https://www.vobiz.ai/docs/xml/gather) | `/answer` | `inputType="dtmf"`, `finishOnKey="#"`, `executionTimeout="15"`. Variable-length capture: the caller signals completion with `#`. |
| [`<Gather>`](https://www.vobiz.ai/docs/xml/gather) | `/number-received`, `/number-confirm` | `inputType="dtmf"`, `numDigits="1"`, `executionTimeout="10"`. Single-key menu — Vobiz posts as soon as one digit lands. |
| [`<Speak>`](https://www.vobiz.ai/docs/xml/speak) | Everywhere | `voice="WOMAN"`, `language="en-US"`. Used both nested inside `<Gather>` as the prompt and standalone for the read-back and fallbacks. |
| [`<Redirect>`](https://www.vobiz.ai/docs/xml/redirect) | `/number-received`, `/number-confirm` | `method="POST"` back to `/answer` to restart the capture. |
| [`<Hangup>`](https://www.vobiz.ai/docs/xml/hangup) | Terminal branches | Ends the call after save, cancel, or a no-input timeout. |

### `executionTimeout`, not `timeout`

`<Gather>` in Vobiz XML has **no `timeout` attribute**. The attribute that bounds how long Vobiz waits for input is `executionTimeout`, valid from `5` to `60` seconds, defaulting to `15`. Its timer starts *after* the nested `<Speak>` or `<Play>` finishes, not when the element begins. The similarly named `timeout` belongs to [`<Dial>`](https://www.vobiz.ai/docs/xml/dial) and `<Number>`, where it bounds how long Vobiz waits for the B-leg to answer — a different concept entirely.

Both `<Gather>` elements in this repo use `executionTimeout`:

```xml
<Gather action="{BASE_URL}/number-received" method="POST"
        inputType="dtmf"
        finishOnKey="#"
        executionTimeout="15">
    <Speak voice="WOMAN" language="en-US">
        Welcome! Please enter your 10-digit mobile number,
        followed by the hash key.
    </Speak>
</Gather>
<Speak voice="WOMAN" language="en-US">We did not receive your number. Goodbye!</Speak>
<Hangup/>
```

The `<Speak>` and `<Hangup/>` after the `<Gather>` are the no-input path: when `executionTimeout` elapses Vobiz simply continues to the next element in the document. Always put a fallback there.

### `finishOnKey="#"`

- The caller enters a variable number of digits and presses `#` to submit.
- The `#` itself is **not** included in the `Digits` parameter — `_is_valid()` sees exactly ten characters.
- Set `finishOnKey=""` or `finishOnKey="none"` to rely on `numDigits` or the timeout instead.

### Changing the validation rule

Validation lives in one function in `server.py` and checks for exactly ten digits:

```python
def _is_valid(number: str) -> bool:
    return bool(re.fullmatch(r"\d{10}", number))
```

Edit that regex for a different length or format — an order number, a postcode, a fixed-length account reference — and the rest of the confirm/re-enter/cancel flow works unchanged.

### Persisting somewhere real

The single save point is the `digit == "1"` branch of `/number-confirm`. Replace or supplement `store.save()` there:

```python
if digit == "1":
    lead = store.save(number, from_num, call_uuid)
    # Your database
    db.save_phone_number(call_uuid=call_uuid, number=number)
    # Or your CRM
    requests.post("https://your-crm.example/api/contacts", json={"phone": number})
```

Keep the write on the confirm branch. Saving in `/number-received` would record every typo the caller corrected.
