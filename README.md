# Jio Gemini Activation Scanner

A tool that discovers live Firebase Realtime Database panels, extracts phone numbers from their inboxes, authenticates with Jio via OTP, and attempts to claim Google Gemini activation links.

## Overview

The Jio Gemini Activation Scanner automates the flow from live Firebase panels to redeemable Google Gemini activation links:

1. **Panel Discovery** — Harvests Firebase panel URLs from multiple sources, retries legacy `*.firebaseio.com` names on regional `*.firebasedatabase.app` hosts, and probes each database for liveness before use.
2. **Schema-Aware Parsing** — Supports three panel schema families (`status`, `action`, `command`) used by SMS forwarder devices in the wild.
3. **Number Scoring** — Ranks candidate phone numbers by contextual evidence (SIM fields, message patterns, sender, freshness).
4. **Jio Authentication** — Sends and verifies OTPs with rate-limit handling, CAPTCHA throttle detection, and session warm-up.
5. **Activation Claiming** — Walks Jio's OTT subscription endpoints to harvest `serviceactivation.google.com` redeem URLs or `one.google.com` promo links.
6. **Result Tracking** — Writes results to CSV, dedupes links and numbers across runs, and records plan-hint eligibility from panel SMS.

## Features

- Multi-source panel harvesting (seed file, upstream lists, forks, GitHub search)
- Regional host retry for deactivated legacy Firebase databases
- 6-hour panel cache with 24-hour dead-name memory
- Three schema families supported: `status`, `action`, `command`
- Weighted number scoring with freshness and sender bonuses
- Paced OTP sending with randomized jitter
- 429 / CAPTCHA throttle detection and automatic wait-out
- Per-number lockout handling (`SEND_OTP_CURRENTLY_LOCKED`)
- Cross-run number deduplication via `seen_numbers.txt`
- Link deduplication via `gemini_activation_links.txt`
- Plan-hint eligibility (`active` / `expiring` / `expired`) from panel SMS
- 99 offline unit tests with no network required

## Requirements

- Python 3.10+
- `requests>=2.31`

## Installation

```bash
git clone https://github.com/your-org/Jio-Gemini-Activation-Scanner.git
cd Jio-Gemini-Activation-Scanner
pip install -r requirements.txt
```

## Quick Start

### 1. Discover live panels

```bash
python panel_discovery.py --refresh --print
```

This harvests panel candidates, probes each Firebase database, and prints the live ones with their detected schema.

### 2. Run the scanner

```bash
python Jio.py --refresh --sweeps 6
```

This re-harvests the panel list, then performs up to 6 device sweeps, attempting OTP verification and activation claiming for each candidate number.

### 3. Use a pinned panel list

```bash
python Jio.py --panels panels.txt --max-numbers 3 --otp-timeout 120
```

Scan only the panels in `panels.txt`, stopping after 3 numbers with a 120-second OTP window.

## Command Line Reference

### `Jio.py`

| Flag | Description | Default |
|------|-------------|---------|
| `--panels PATH` | Use a pinned panel file instead of discovery | — |
| `--refresh` | Re-harvest panels before running | disabled |
| `--probe-clients` | Count online devices during probe (slower) | disabled |
| `--write-panels` | Write discovered list to `panels.txt` and exit | disabled |
| `--limit N` | Max panels to scan | 0 (all) |
| `--skip N` | Skip first N panels | 0 |
| `--message-limit N` | Messages scanned per device | 150 |
| `--otp-timeout S` | OTP wait window in seconds | 90 |
| `--poll-interval S` | Firebase poll interval in seconds | 1.5 |
| `--max-numbers N` | Stop after N numbers | 0 (all) |
| `--sweeps N` | Repeat the device scan N times | 1 |
| `--sweep-gap S` | Seconds between sweeps | 60 |
| `--fresh-min N` | In re-sweeps, only devices with inbox fresher than N minutes | 45 |
| `--captcha-wait S` | Seconds to wait out a Jio throttle before skipping | 240 |

### `panel_discovery.py`

| Flag | Description |
|------|-------------|
| `--refresh` | Force a new harvest instead of using cache |
| `--probe-clients` | Also count online devices during probe |
| `--print` | Print live panels |
| `--limit N` | Cap printed rows |
| `--write` | Write `panels.txt` |
| `--recheck-dead` | Re-probe panels already known dead |

## Output Files

| File | Description |
|------|-------------|
| `gemini_activation_links.txt` | Redeemable Google activation URLs (deduped) |
| `gemini_results.csv` | Per-attempt results with panel, device, number, status, plan hint |
| `seen_numbers.txt` | Cross-run deduplication of attempted numbers |
| `panel_cache.json` | Cached live panel list (6h TTL) |

### CSV Columns

`serial_number`, `panel_schema`, `panel`, `device_id`, `mobile_number`, `status`, `plan_hint`, `activation_url`, `coupon_code`, `nepal_date`, `nepal_time`

## Panel Schemas

Panels use one of three schema families, detected automatically during probing:

| Family | `/clients` Record | Online Signal | Number Keys |
|--------|-------------------|---------------|-------------|
| `status` | `{status: bool, simInfo: {phoneNumber}}` | `status == true` | `simInfo.phoneNumber` |
| `action` | `{action: {address, body, …}}` | Inbox freshness | `action.address`, `cleanNumber` |
| `command` | `{pushId: {message, …}}` | Inbox freshness | `phone`, `mobile`, `msisdn`, `to` |

## Important: Offer Status

As of November 2026, the Jio–Google Gemini offer window has closed (30 Oct 2025 – 29 Oct 2026). The Jio terms page states: *"The Google Gemini Offer Is No Longer Available."*

Consequently, a successful Jio login still ends in `google_ai_unauthorized` rather than producing a link. This is an **entitlement gate on Jio's side** — no code change can lift it. The scanner reports this as its own distinct status so operators can distinguish entitlement failures from technical failures.

If Jio reopens the offer, the same code path will produce links again with no changes required.

## Project Structure

| File | Role |
|------|------|
| `Jio.py` | Scanner: discovery, schema adapters, OTP, activation claiming |
| `panel_discovery.py` | Panel harvest, regional retry, liveness probe, cache management |
| `tests.py` | 99 offline checks for parsing, scoring, and claim logic |
| `FIREBASE.md` | Defensive Firebase authorization and audit guide |
| `panels_seed.txt` | Hand-picked seed panels used as discovery base |
| `panels.txt` | Optional pinned panel list (`url|api_key|schema`) |
| `requirements.txt` | Python dependencies |

## Testing

Run the full offline test suite (no network required):

```bash
python tests.py
```

99 checks cover panel parsing, regional host expansion, schema classification, message flattening, number scoring, OTP extraction, link/coupon harvesting, activation fallback chains, and output deduplication.

## Security and Authorization

> **⚠️ Authorization Required**
>
> Only inspect Firebase projects, databases, applications, and infrastructure that **you own** or have **explicit written permission** to assess.
>
> Do **not** use this tool to discover, enumerate, dump, or collect data from third-party Firebase databases. Unauthorized access violates:
> - The Computer Fraud and Abuse Act (CFAA), United States
> - The Computer Misuse Act, United Kingdom
> - The Information Technology Act, India
> - Firebase Terms of Service
>
> A resolvable Firebase URL does **not** imply open access. Access is always governed by Firebase Security Rules. The `panels.txt` file should contain **only** databases you own or are explicitly authorized to test. If you obtained a URL from a public source without authorization, remove it.

See `FIREBASE.md` for the complete defensive authorization and audit guide.

## Legal Disclaimer

This project is provided for **educational and authorized security testing purposes only**. The databases belong to third parties. The maintainers do not condone, authorize, or facilitate unauthorized access to any system. Users are solely responsible for complying with all applicable laws and terms of service.

## Attribution

Flow and the Jio endpoint set come from [OshekharO's original Jio-Gemini-Activation-Scanner](https://github.com/OshekharO/Jio-Gemini-Activation-Scanner). Schema adapters, panel discovery, regional retry, and pacing are from this build.
