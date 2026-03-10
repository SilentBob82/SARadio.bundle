# SA Radio — Power Automate Cloud Flows

This directory contains sample [Power Automate](https://make.powerautomate.com/) cloud flow definitions for the SARadio.bundle Plex plugin.

## Flows

### `sa-radio-stream-monitor.json` — Stream Availability Monitor

Runs **every hour** and performs an HTTP health-check against each of the four SA Radio stream URLs. If any stream is unreachable, an alert email is sent with a table of the failing stations.

| Property | Value |
|---|---|
| Trigger | Recurrence — every 1 hour |
| Connections required | Office 365 Outlook (for email alerts) |
| Parameter | `alertEmailAddress` — recipient of alert emails |

**Stations monitored:**

| Station | Stream URL |
|---|---|
| Jacaranda 94.2 FM | `https://stream.iono.fm/e/258/icecast.audio` |
| 5FM | `http://antfarm.co.za:80/5fm-stream` |
| 702 Talk Radio | `http://playerservices.streamtheworld.com/api/livestream-redirect/TALK702AAC` |
| RSG | `http://antfarm.co.za:80/rsg-stream` |

**Flow logic:**

```
Recurrence (hourly)
  └─ Initialize StreamResults []
       └─ HTTP GET each stream URL (with 2 retries)
            └─ Append {station, url, statusCode, isUp} to StreamResults
                 └─ Filter: where isUp == false
                      └─ If any down → Build HTML table → Send alert email
                         Else        → Compose "All streams OK" log message
```

---

## Importing into Power Automate

### Option A — Manual recreation (recommended for new users)

1. Open [make.powerautomate.com](https://make.powerautomate.com/) and sign in.
2. Click **+ Create** → **Instant cloud flow** (or **Scheduled cloud flow**).
3. Recreate each action by following the JSON structure in the flow file. The JSON field names map directly to Power Automate action names.

### Option B — Import as a Logic Apps definition

The flow JSON follows the **Azure Logic Apps workflow definition language** and can be imported directly into an Azure Logic App:

1. In the [Azure Portal](https://portal.azure.com), create a new **Logic App** (Consumption plan).
2. In the Logic App designer, switch to **Code view**.
3. Paste the contents of `sa-radio-stream-monitor.json`.
4. Add an **Office 365 Outlook** connection and wire it to the `Send_Alert_Email` action.
5. Set the `alertEmailAddress` parameter to your desired recipient.
6. Save and enable the Logic App.

### Option C — Power Automate export/import ZIP

Power Automate's native import format is a ZIP package. To convert this JSON:

1. Create the flow manually in Power Automate using the JSON as a reference.
2. Use **Export → Package (.zip)** to produce a shareable package for future imports.

---

## Customisation

- **Check interval**: Change `"interval": 1` under the `Recurrence` trigger to any value (e.g. `6` for every 6 hours).
- **Add a station**: Copy any `Check_*` + `Append_*` action pair, update the station name and URL, and chain it into the sequence.
- **Change notification channel**: Replace the `Send_Alert_Email` action with a Teams message, SMS (Twilio), or webhook action to suit your setup.
- **Alert email address**: Edit the `alertEmailAddress` parameter default value, or override it at import time.
