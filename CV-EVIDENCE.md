# Skills evidence: data collection, IoT, Splunk, big data and cloud

What I have built in my independent two-site lab, grouped by skill, with links to the code and
documentation. Each item says whether it is **live**, **built** or **planned**, so a reader can tell
hands-on work from work in progress.

> All addresses, names and identifiers in these repos are examples or `{{TOKENS}}`. No real IPs,
> device MACs, keys or personal data are published. Sample data is made up.

Last updated: 2026-12-15

## At a glance

| Skill area | Strongest evidence | Status |
|---|---|---|
| Data collection and pipelines | Meraki Scanning API → Cloud Run → Pub/Sub → BigQuery; BLE → MQTT → GCP bridge → Cloud Run | Live since Oct and Dec 2026 |
| IoT | Raspberry Pi BLE collector, MQTT broker, Meraki BLE/Wi-Fi telemetry, Arduino node design | Live (Pi + Meraki); Arduino nodes planned |
| Big data and analytics | BigQuery views for sessions, dwell, loyalty, device classification and an anomaly baseline; Looker Studio report ([public demo](https://lookerstudio.google.com/reporting/a05d8e33-2949-4988-b0bb-5bcbbcd004bf)) | Live |
| Splunk | Splunk Enterprise in Docker on a hardened VM, data onboarding and SPL practice; HEC pipeline designed | Built; data feeds planned |
| Cloud (GCP, serverless) | Cloud Run / Cloud Functions gen2, Pub/Sub, BigQuery, Firestore, Firebase Hosting, Secret Manager | Live, inside the free tiers |
| Monitoring and alerting | PRTG push and REST sensors on cloud endpoints, heartbeats, "no data" alarms | Live |
| Security and privacy | HMAC-hashed device IDs, least-privilege service accounts, keyed endpoints, sanitized public repos | Live |

## 1. Data collection and pipelines

**One Smart Location** ([repo](https://github.com/jorescal/one-smart-location)), live since 2026-10-08 at two sites:

- Receives Cisco Meraki **Scanning API** pushes (v2 and v3 formats) on a hardened Cloud Run receiver that
  validates the shared secret, strips it, and publishes to **Pub/Sub**.
- Cloud Functions parse the payloads, **hash every device MAC with HMAC-SHA256** before storage, and write
  observations to **BigQuery**.
- Python unit tests for the parser and endpoints (`src/tests/`), a deploy script, and per-request timing logs
  used to diagnose slow responses (all HTTP 200; root cause: Pub/Sub publish latency).
- Docs: [`src/README.md`](https://github.com/jorescal/one-smart-location/blob/main/src/README.md) (how it works),
  [`src/PROJECT-STATUS.md`](https://github.com/jorescal/one-smart-location/blob/main/src/PROJECT-STATUS.md) (architecture, retention, verification log).

**PM1630 radiation monitoring** ([repo](https://github.com/jorescal/pm1630-radiation), [live public page](https://pm1630-public.web.app)), live since December 2026:

- A Raspberry Pi reads a BLE dosimeter about once a second, publishes to an **MQTT** broker in the lab,
  and a bridge container sends **60-second batches** to Cloud Run with a local SQLite buffer (7 days),
  offline/stall events and outbound-only connectivity.
- Cloud Run writes live state to **Firestore** and the full ~1 Hz history to **BigQuery** via Pub/Sub, with dead-letter handling.
- Docs: [`docs/pm1630-radiation-sensor.md`](https://github.com/jorescal/pm1630-radiation/blob/main/docs/pm1630-radiation-sensor.md).

## 2. IoT

- **Live:** Raspberry Pi Zero W BLE GATT collector (systemd, restart on BLE loss, retained MQTT telemetry with
  last-will status, PRTG heartbeat); Meraki access-point BLE and Wi-Fi telemetry into MQTT; dedicated IoT
  SSID and VLAN.
- **Reverse engineering:** recovered the dosimeter's GATT UUIDs and byte layout from the vendor's Android app.
- **Planned:** Arduino sensor nodes over Classic Bluetooth (`rfcomm`) with a Pi gateway, MQTT over TLS with
  client certificates from the lab's own CA, and HVAC/energy automation loops.
- Docs: [onc-iot-sensors](https://github.com/jorescal/onc-iot-sensors) ([fleet design](https://github.com/jorescal/onc-iot-sensors/blob/main/docs/iot-sensor-fleet.md)).

## 3. Big data and analytics (BigQuery, Looker Studio)

In [`src/bigquery/views.sql`](https://github.com/jorescal/one-smart-location/blob/main/src/bigquery/views.sql):

- **Sessionization:** turns raw Wi-Fi observations into visits per device (`v_sessions`), then daily, hourly and
  loyalty roll-ups (`v_daily`, `v_hourly`, `v_loyalty`): visitors vs. passersby, capture rate, dwell-time bands,
  first-time vs. returning visitors.
- **Device classification** (`v_device_profile`): rule-based classes (infrastructure, resident, regular visitor,
  occasional) from how many hours and days a device is seen; the venue's own always-on equipment is then
  excluded from every metric (`v_own_equipment`). On one site this removed about half the "visitors" that were
  really fixed equipment.
- **Anomaly detection** (`v_unknown_hourly`, `v_unknown_anomaly`): unknown-device count per hour compared with an
  8-week same-weekday, same-hour baseline using a robust score (median and IQR). Exposed through a keyed
  Cloud Function that PRTG polls.
- **Looker Studio report** with one page per site (scorecards, proximity, engagement, loyalty and hour-of-day
  charts); layout guide in [`src/LOOKER-STUDIO-LAYOUT.md`](https://github.com/jorescal/one-smart-location/blob/main/src/LOOKER-STUDIO-LAYOUT.md).
  **[Public demo dashboard](https://lookerstudio.google.com/reporting/a05d8e33-2949-4988-b0bb-5bcbbcd004bf)**: a copy of the report with the sites renamed
  Site A and Site B (a calculated label field, so no real site names are shown); the original report stays private.

Background: this rebuilds, on current Google Cloud services, the analytics of **One Smart**, the Wi-Fi
foot-traffic analytics company I co-founded and served as technology architect (2018–2022).

## 4. Splunk

- **Built (Oct 2026):** Splunk Enterprise in Docker on an Ubuntu VM in the lab's server VLAN: pinned image,
  named volumes, secrets in an env file, host firewall and Docker `DOCKER-USER` allow-list (published Docker
  ports bypass `ufw`), HEC bound to localhost, nightly backups. Loaded and searched Splunk's tutorial data set
  (about 110,000 events across web-access, auth and sales source types) for SPL practice. Now on Splunk Free.
- **Designed, not built yet:** location data into Splunk through **HEC** from a Pub/Sub pull subscription, with
  MACs re-hashed under a separate key and IP/user fields dropped before indexing
  ([data contract](https://github.com/jorescal/one-smart-location/blob/main/docs/splunk-feed.md)).
- **Planned:** firewall syslog and Windows/Linux host logs through a syslog receiver and the Universal Forwarder,
  so Splunk becomes the lab's correlation layer while BigQuery stays each project's system of record.

## 5. Cloud and serverless (Google Cloud)

Cloud Run, Cloud Functions gen2, Pub/Sub (with dead-letter topics), BigQuery, Firestore, Firebase Hosting with
Google sign-in, Secret Manager, least-privilege service accounts, Cloud Logging. Both projects run inside the GCP
free tiers.

## 6. Monitoring and alerting

PRTG Network Monitor watches the cloud pipelines as well as the lab: push heartbeats from the IoT collectors,
an HTTP heartbeat endpoint for the location pipeline, and a REST sensor on the anomaly endpoint (numeric flag
per site). Backend "no data" alarms for the radiation feed. Lab overview: [README](README.md).

## Keywords

Python · SQL · BigQuery · Looker Studio · Splunk · SPL · HEC · Google Cloud · Cloud Run · Cloud Functions ·
Pub/Sub · Firestore · Firebase · MQTT · Mosquitto · BLE · Raspberry Pi · Arduino · IoT · Cisco Meraki ·
Meraki Scanning API · PRTG · REST APIs · Docker · Proxmox · Linux · ETL · data pipelines · anomaly detection ·
privacy by design (hashing, data minimisation)
