# Labour Hazri & Payment — Signed Android APK Releases

Direct APK download (1.2 MB, signed RSA-2048 v2/v3, 100% offline — no `INTERNET` permission):

- **Latest Release (v1.3.0, versionCode 4):** [Download Labour-Hazri-Payment-v1.3.0.apk](https://github.com/7sunnychauhan-sudo/labour-hazri-app/raw/apk-releases/Labour-Hazri-Payment-v1.3.0.apk)
- **SHA-256:** `46a5e173a6bfba5cb849c0e0e52b3621fa6d1e578da38c5055d9ab243967cb51`
- Previous: [v1.2.0](https://github.com/7sunnychauhan-sudo/labour-hazri-app/raw/apk-releases/Labour-Hazri-Payment-v1.2.0.apk)

## What's New in v1.3.0
- **Week-Scoped Rate Locking (DB v4):** Changing a worker's daily rate now NEVER changes past weeks — whether paid or unpaid!
- **Two Clear Options in Edit Rate (`Backup → Edit Rate` & tappable `Rate: ₹X/din ✎` on `Payment` cards):**
  1. **`Sirf Is Week`** *(default)* — changes ONLY the selected week; past & future weeks stay locked.
  2. **`Is Week se Aage`** — updates the selected week and future weeks; all earlier weeks remain safely locked.
- **Auto-Lock on Attendance:** Marking attendance automatically locks that week's rate forever.
- **Accurate Monthly Report & Backups:** Monthly earnings use each week's locked rate; JSON & Excel backups now include `WeekRates` (5th sheet).
- **Upgrade Safe:** Same RSA-2048 v2/v3 certificate with non-destructive SQLite `v1 → v2 → v3 → v4` migrations.
