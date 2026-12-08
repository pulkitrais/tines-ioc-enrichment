# IOC Enrichment & Alert History in Tines

A defensive SOAR lab that enriches public IP indicators with VirusTotal, caches reputation in Google Sheets, and tracks repeat alerts by IP and username. A repeated IP stays visible in the alert history without requiring another lookup once its report is cached.

[Open the SIEM alert simulator](https://siem-alert-relay.vercel.app/) with your own Tines webhook. Reports and logs stay off the public site.

## Architecture

```mermaid
flowchart TD
    A["SIEM alert simulator"] -->|Form POST| C["receive-ip webhook"]
    B["Standalone Tines HTTP Request"] -.->|Manual POST| C
    C --> D["Cache Live Read"]
    D --> E["Cache Live History: append alert"]
    D --> F["Cache Live Resolve: match IP and watchlist"]
    E --> J["Private Google Sheets: IP Summary"]
    F --> G{"Cache Live Public Miss"}
    G -->|Eligible public IP miss| H["Cache Live VirusTotal: get IP report"]
    G -->|Cache hit| K["Reuse stored reputation; no API call"]
    G -->|Ineligible or cache read failed| L["No VirusTotal request"]
    H -->|Successful response only| I["Cache Live Save: append reputation"]
    I --> J
```

## How it works

| Tines action | Purpose |
| --- | --- |
| `receive-ip` | Receives simulated alerts at a single webhook. |
| `Cache Live Read` | Reads saved reputation rows from a private workbook using Google Sheets OAuth. |
| `Cache Live History` | Logs the alert independently of whether VirusTotal needs to run. History records IP, username, receipt time and alert ID. |
| `Cache Live Resolve` | Checks the IP against the cache and an internal watchlist. The username does not affect the cache key. |
| `Cache Live Public Miss` | Gates lookups on a successful cache read, a missing result, and an eligible public IPv4 or IPv6 address. |
| `Cache Live VirusTotal` | Retrieves an existing IP report with a stored credential. It does not request a new scan. |
| `Cache Live Save` | Saves successful reports so repeat alerts can reuse them. A failed response is not a clean verdict. |

The **IP Summary** groups alerts into one row per IP. It shows the total, counts by username, first and last seen, country, and VirusTotal community reputation. Country describes the network, not a person’s location. Community reputation is distinct from vendor detection counts, and zero detections do not prove safety.

## Rebuild in your own lab

1. Create a Tines story and a private Google Sheets workbook. Keep history and cached reputation in separate ranges, and build a dedicated overview tab.
2. Connect a webhook to the Sheets read action. Branch into history logging and cache resolution.
3. Store the Google Sheets OAuth connection and VirusTotal API key in Tines credentials, not in the simulator or in source control.
4. Gate external lookup on an eligible public-IP cache miss. Use VirusTotal API v3’s IP report endpoint and save only successful responses.
5. Send test alerts with your own webhook from the simulator or a standalone HTTP Request action. Keep the live endpoint and report data private.

## Verification

| Case | Expected outcome |
| --- | --- |
| First eligible public IP | Alert is logged; VirusTotal report is fetched and saved. |
| Same IP, different dummy username | A second alert is logged against the same IP and the cached report is reused. |
| Private or documentation-only address | No VirusTotal request is made. |
| Cache read fails | No lookup is made based on the failed read. |

In a sequential lab test, two alerts with the same IP and different dummy usernames yielded **two total alerts, one per username, and one VirusTotal request**. Public IPv4, public IPv6, and private-address routing were also tested.

## Limitations and privacy

This is a documented lab, not a production deployment or an importable workflow export. The cache does not expire automatically and does not lock concurrent misses; equivalent IPv6 strings may use different cache keys. The repository contains no live webhook URLs, private workbook or story identifiers, credentials, or real alert data.
