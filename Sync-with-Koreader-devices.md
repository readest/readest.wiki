# Sync Readest ↔ KOReader (Readest 0.9.71)

This page explains the two ways to keep Readest and KOReader in sync, what each method supports, and how to set them up step‑by‑step.

***


## What syncs today
* Reading progress ✅ (supported by both methods)
* Notes & files ⏳ planned (via Option 2 in future updates)

Tip: You can enable both options at the same time—they don’t conflict.


***


## Quick choose
* Option 1 — Readest ↔ KOReader Sync Server (progress only)
  * Simplest setup
  * No extra plugins needed
  * Uses KOReader’s official Sync Server
* Option 2 — KOReader ↔ Readest Sync Server (progress now; notes/files later)
  * Requires installing the Readest KOReader plugin
  * Best for users who want more than progress sync going forward

***


## Option 1: Readest ↔ KOReader Sync Server (progress only)

### Prerequisites
* Readest 0.9.71+
* A KOReader Sync Server account


### Step 1 — Connect from Readest
1. In Readest, go to Settings → KOReader Sync.
2. Enter the same KOReader Sync Server URL and credentials you use on your KOReader device.
3. Save/apply the settings.
4. Confirm KOReader Sync Settings shows “Sync Server Connected”.

### Step 2 — Sync on your KOReader device
1. On KOReader, open Progress Sync (from the tools menu).
2. Log in with the same server URL and same user credentials.
3. Trigger a Push or Pull to confirm progress sync works.

Note: Option 1 is limited to progress because the official KOReader Sync Server only supports progress syncing.


***


## Option 2: KOReader ↔ Readest Sync Server (progress now; notes/files later)

### Prerequisites
* Readest 0.9.71+
* KOReader (recent build recommended)
* Readest KOReader Plugin installed on KOReader
* Download: [Readest KOReader Plugin v0.9.71](https://github.com/readest/readest/releases/download/v0.9.71/Readest-0.9.71-2.koplugin.zip)

### Step 1 — Sign in everywhere
1. Readest: Sign in with your Readest account.
2. KOReader: Install the Readest KOReader plugin, then sign in with the same Readest account.

### Step 2 — Run a manual sync from KOReader
1. On KOReader, open Readest Sync (from the tools menu).
2. Trigger Push or Pull to verify the connection.
3. Once confirmed, you can toggle Auto Sync.



***


## Troubleshooting

### I don’t see “Sync Server Connected” in Readest (Option 1).
* Re‑enter your server URL and credentials on Readest.
* Test your network connection / VPN / firewall.

### Manual Push/Pull fails (Option 2).
* Ensure the Readest KOReader Plugin is installed and you’re signed into the same Readest account on both devices.
* Verify time and timezone are correct on both devices (large clock drift can cause token or TLS issues).
* Update to Readest 0.9.71+ and the latest plugin build.

### Progress doesn’t match after syncing.
* Try Pull on the device that’s behind, then Push from the device with the latest progress.
* Confirm you’re using the same book/file (file content/size differences can prevent matching).

### Can I enable auto sync right away?
* We recommend performing one manual Push/Pull first to confirm everything works, then enabling Auto Sync.


***


## FAQ

### Q: Which option should I pick?
* If you only need progress, choose Option 1 (simplest; no plugin).
* If you want progress now and notes/files later, choose Option 2.

### Q: Do these options conflict?
* No. You can keep both enabled.

### Q: What versions are required?
Readest 0.9.71+ and the Readest KOReader Plugin v0.9.71 (or newer) for Option 2.