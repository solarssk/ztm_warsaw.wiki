# 🚍 ZTM Warsaw Integration for Home Assistant

Welcome to the official **ZTM Warsaw Integration** wiki.

This integration brings real-time and timetable-based departure data from the City of Warsaw public transport API directly into Home Assistant. Track buses, trams, metro lines, night lines, and more — all from your dashboard or automations.

> Powered by data from [api.um.warszawa.pl](https://api.um.warszawa.pl) — the official Warsaw public transport data provider.

---

## 📚 Wiki Pages

| Page | Description |
|------|-------------|
| [Installation](0.-Installation) | How to install via HACS or manually |
| [Configuration](1.-Configuration) | How to set up stops, lines, and options |
| [Concepts](2.-Concepts) | Stop ID vs. Stop Number, night lines, service days explained |
| [Troubleshooting](3.-Troubleshooting) | Common issues and how to fix them |
| [Roadmap](4.-Roadmap) | What's planned for future versions |
| [Contributing](5.-Contributing) | How to contribute to the project |

---

## 🔧 Quick Start

1. Install via **HACS** (search for *Warsaw Public Transport*)
2. Restart Home Assistant
3. Go to **Settings → Devices & Services → Add Integration**
4. Search for **Warsaw Public Transport**
5. Enter your API key, stop ID, stop number, and line

That's it — your sensor is live.

---

## 📋 Requirements

- Home Assistant **2024.4** or newer
- API key from [api.um.warszawa.pl](https://api.um.warszawa.pl) (free registration)

---

**Questions or issues?** → [Open an issue on GitHub](https://github.com/solarssk/ztm_warsaw/issues)  
**Latest release** → [Releases](https://github.com/solarssk/ztm_warsaw/releases)
