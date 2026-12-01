### Tomasz Urban — Independent Full-Stack & Infrastructure Engineer

15+ years shipping and maintaining production systems. Based in Poland (CET — full EU overlap, 3–4 hours with US East).

I run **[BadTrip Software](https://badtrip.software)** and work directly with founders, CTOs, and small teams on fixed-scope work — no agency layers, no open-ended hour dumps.

---

#### Flagship production work
- **[ATL.nu](https://atl.nu) (LRF Media AB, Stockholm · 2018–2023)** — Five years rebuilding the publishing stack for a 140-year-old Swedish national title: led a zero-downtime migration of ~100,000 paywalled articles and media assets, designed shared SSO and subscription management across sister titles, and owned architecture and infrastructure alongside the tech lead.

---

#### Public code you can actually inspect
Most client work sits behind NDAs, so these repos exist to show how I handle security, edge cases, and operations when nobody is watching:

- **[med-journal](https://github.com/carthage84/med-journal)** *(Rust, Tauri v2, Kotlin, Svelte 5, SQLite · MIT)* — Offline-first Android & desktop health diary (blood pressure + epilepsy). Zero `INTERNET` permission in release builds, `allowBackup="false"` + Android 12+ `dataExtractionRules`, custom Kotlin plugin (`AlarmManager.setAlarmClock`, zero-permission SAF exports), and pure-Rust vector PDF reports (`krilla`).
- **[pwstash](https://github.com/carthage84/pwstash)** *(Rust · MIT)* — Local encrypted password vault (Argon2id + AES-256-GCM) with atomic writes, auto-lock/memory wiping, self-erasing clipboard, written threat model, and cross-platform CI (`clippy -D warnings`).
- **[mailGopher](https://github.com/carthage84/mailGopher)** *(Node.js · Source available)* — Self-hosted POP3/IMAP-to-Gmail sync daemon running under hardened systemd (`ProtectSystem=strict`, `LoadCredential=`), with full handover/deployment docs and a failure-symptom troubleshooting table.

---

#### What I’m open for (1–2 week sprints & fixed-scope builds)
- **Internal tools & API integrations** that eliminate recurring manual/spreadsheet work
- **Cloud bill reduction & EU migrations** (AWS / MongoDB Atlas cleanup or lean Linux/Docker self-hosting)
- **Production hardening & legacy rescue** (AI/vibe-coded MVPs, PHP/Laravel/WordPress, security & CI/CD)

*Stack:* PHP (Laravel, Symfony, WordPress), Node.js, Vue, Svelte, Rust, SQL & MongoDB, AWS, Linux/Nginx/Docker, CI/CD.

---

**Site & pricing:** [badtrip.software](https://badtrip.software) · **Email:** [tomasz@badtrip.software](mailto:tomasz@badtrip.software) · **LinkedIn:** [tomasz-urban-badtrip](https://www.linkedin.com/in/tomasz-urban-badtrip/)
