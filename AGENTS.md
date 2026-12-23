# AGENTS.md — ÖSYM Takvim Bot

## 1. Project Overview & Architecture
**ÖSYM Takvim Bot** is an autonomous macOS background bot developed by **11Hopem**. It scrapes the official ÖSYM exam calendar schedule ([osym.gov.tr/Sayfa/SinavTakvimi](https://www.osym.gov.tr/Sayfa/SinavTakvimi)) on a weekly schedule (every Monday 10:00), parses application deadlines, late application windows, and exam dates for configured exams (ALES, KPSS Lisans, YÖKDİL, YDS), and synchronizes them directly into macOS Calendar and Google Calendar via native AppleScript/JXA integration.

### Core Architecture
- **Language / Runtime:** Python 3.9+ (Zero external pip dependencies, standard library only).
- **Automation / Scheduler:** macOS `launchd` LaunchAgent (`com.umut.osym-takvim-bot`).
- **Data Flow:**
  1. `scraper.py`: Fetches official HTML via `/usr/bin/curl`, parses table rows and moments.
  2. `events.py`: Filters exams based on user criteria (`config.json`), groups joint application periods, and builds calendar events with smart reminder alarms.
  3. `apple_calendar.py`: Interfaces with macOS Calendar (`Calendar.app`) through `osascript` with unique marker hashes (`osym-bot:<key>#<hash>`) to guarantee idempotency and atomic updates.
  4. `telemetry/logger.py`: Enterprise dual-tier telemetry streaming with automated PII scrubbing (TCKN, credit cards, phones, bearer tokens) and non-blocking Cloud Firestore REST ingestion.
  5. `scripts/backup.py`: Autonomous SHA-256 verified snapshot backup engine.

---

## 2. Technology Stack & Commands
- **Language:** Python 3.12+
- **Test Framework:** Python standard library `unittest`
- **Automation:** macOS `launchd`
- **Cloud Infrastructure:** Firebase Ecosystem (`hopem-software-cloud` / Firestore REST)
- **Attribution:** [11Hopem](https://11hopem.com)

### Common Commands
- **Dry-Run Inspection:** `python3 -m osym_bot --dry-run`
- **Manual Sync:** `python3 -m osym_bot`
- **Run Automated Tests:** `python3 -m unittest discover tests`
- **Autonomous Backup:** `python3 scripts/backup.py`
- **Install Service:** `./scripts/install.sh`
- **Uninstall Service:** `./scripts/uninstall.sh`
- **View System Logs:** `tail -f ~/Library/Logs/osym-takvim-bot.log`

---

## 3. Strict Development & Confidentiality Rules
1. **Mandatory Automated Tests :** Zero untested code. All changes must pass tests with 100% success rate.
2. **Brand Identity :** Attribution strictly `11Hopem` with link `https://11hopem.com`. Dedicated SVG logo and favicon maintained in `assets/`.
3. **Telemetry & Zero-Crash :** Logging must stream sanitized structured events to Firestore REST API with zero-crash guarantee and local data custody.

## Shared rules
Language, tests, signature, branches, commits, publishing and security follow the shared rules: read `/Users/umut/AGENTS.md` first.
Work on `dev`; `master` is only for shipped versions: `/Users/umut/ai-context/kurallar/git-ve-yayin.md`.
