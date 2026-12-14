<div align="center">

# UoS Course Seat Monitor

**Real-time course seat monitor and instant notification tool for University of Sharjah registration.**

![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-black)
![Language](https://img.shields.io/badge/Python-3.11%2B-black)
![License](https://img.shields.io/badge/License-MIT-black)

<img src="docs/images/7.png" alt="UoS Course Seat Monitor interface" width="600">

</div>

## What it does

- **Instant seat alerts:** Delivers instant push notifications to your phone via ntfy, Windows desktop popups, and optional email alerts when class seats open.
- **Zero-login public browsing:** Queries the public University of Sharjah (UoS) Banner class schedule directly without requiring student account passwords or multi-factor authentication (MFA).
- **Linked bundle tracking:** Tracks linked lecture and lab requirements together and prioritizes complete section pairs over partial openings.
- **Accurate seat parsing:** Distinguishes genuine registration seats from waitlist availability to prevent false alarms.

## Quick start

### Windows installer

Download and run the standalone setup executable:

[**Download UoS-Course-Seat-Monitor-Setup.exe (v1.0.0)**](https://github.com/IamOumarIbrahim/class-watcher-uos/releases/download/v1.0.0/UoS-Course-Seat-Monitor-Setup.exe)

### Run from source

```bash
git clone https://github.com/IamOumarIbrahim/class-watcher-uos.git
cd class-watcher-uos/uos-seat-monitor
pip install -r requirements.txt
python gui.py
```

On Windows PowerShell, use the provided helper scripts:

```powershell
.\install.ps1
.\run_gui.ps1
```

## Usage

Configure your target Course Reference Numbers (CRNs) and notification channels before launching the polling loop.

| Mode or Flag | Action | Default |
|---|---|---|
| `python gui.py` | Launch the graphical configuration and monitoring interface | n/a |
| `python monitor.py` | Start the continuous background polling loop | `30 s` poll interval |
| `python monitor.py --once` | Run a single poll cycle, print the live seat table, and exit | n/a |
| `python monitor.py --test-notification` | Dispatch a test alert across configured channels and exit | n/a |

<details>
<summary>Setting up phone alerts with ntfy</summary>

1. Install the free **ntfy** application on [iOS](https://apps.apple.com/us/app/ntfy/id1625396347) or [Android](https://play.google.com/store/apps/details?id=io.heckel.ntfy).
2. Tap **Add Topic** and create a private topic name (for example, `uos-alerts-yourname`).
3. Enter that exact topic name into the monitor interface or your `.env` file under `NTFY_TOPIC`.
4. Run `python monitor.py --test-notification` to verify phone alert delivery.

</details>

<details>
<summary>Configuration file format (config.json)</summary>

You can define monitored CRNs and polling intervals in `config.json`:

```json
{
  "term": {
    "code": "202610",
    "name": "Fall 2026/2027"
  },
  "required": {
    "individual": {
      "NETSEC": "12126"
    },
    "micro": {
      "lecture": "12091",
      "labs_in_preference_order": [
        "12093",
        "12094"
      ],
      "required_lab_count": 1
    }
  },
  "watch_only": {
    "TELE-LAB": "12781"
  },
  "poll_seconds": 30,
  "poll_jitter_seconds": 5
}
```

</details>

<details>
<summary>Frequently asked questions</summary>

- **What is a CRN?** The 5-digit Course Reference Number listed on the UoS Banner registration schedule.
- **Does this app register classes automatically?** No. Automated registration is strictly prohibited. The app notifies you immediately so you can register manually.
- **Does my computer need to stay on?** Yes. The polling loop runs locally, so keep your machine connected to power and the internet.

</details>

## License

Released under the [MIT License](LICENSE).
