# Encepha Suite — by NECO Foundation

Encepha Suite is NECO Foundation's clinical/research decision-support
software for doctors and researchers in neurology, cognitive science,
pharmacology and related fields. It runs on Windows (64-bit), works
offline, and keeps patient data on the doctor's own computer.

**Decision support and education only.** Encepha Suite does not diagnose
or prescribe; the final diagnosis is always the clinician's. No dosing
information is provided anywhere in the software.

- Website: https://encepha.neco.hvcrealm.com
- NECO Foundation: https://neco.hvcrealm.com
- NECO account: https://account.neco.hvcrealm.com
- Support: **neco@hvcrealm.com** (never send patient data by email)

## Download & install

Current release: **v1.0.1 (LTS)**, released 17 December 2026,
supported until **17 December 2027**.

Download from GitHub Releases:
https://github.com/hvcrealm/encepha-suite/releases/tag/v1.0.1

- `Encepha Suite_1.0.1_x64-setup.exe` — recommended installer
  - SHA-256: `27ab0beece992cdff771cbee1237ae186f7bdbe9c91a0a159af7c9b26b05ad8d`
- `Encepha Suite_1.0.1_x64_en-US.msi` — MSI installer
  - SHA-256: `4b9df1268a363d6917f3308e351bf2b27b1f8be5e2d19ffe2deb0ccb6b42c8c8`

The installer is currently **unsigned**, so Windows SmartScreen may ask
you to confirm before running it. Verify the SHA-256 checksum before
installing.

A free **NECO Foundation account** is required to sign in
(https://account.neco.hvcrealm.com). The account holds only the
doctor's own information — patient records never leave the doctor's
computer and are never sent to NECO. After first sign-in the software
works offline for up to 30 days before asking to sign in again.

The six PDF manuals — Instruction Manual, Reference Manual, Operating
Instructions, Getting Started Guide, Service & Repair Manual and User
Guide — are bundled inside the installer and open in the app under
**Help Centre → Manuals**.

## Update policy

The software reads `https://encepha.neco.hvcrealm.com/version.json` on
launch, periodically while running, and when the computer comes back
online. The file lists every version, the latest release, the LTS
release and the minimum allowed version.

- **LTS releases** run until their stated support date
  (`supportedUntil`), then must update.
- **Non-LTS releases**: when a newer version is released, there is a
  **30-day window** from that release date to update. The deadline is
  stored on the computer once seen, so the block applies after the
  deadline even if the computer stays offline. The computer clock
  cannot be turned back to extend it.
- **Force-update releases** (critical fixes) block immediately — no
  window.
- Versions below the **minimum allowed** version are blocked.
- If the computer has never been online to see a newer version, there
  is no block; the check applies as soon as it is online.
- **Patient data is never deleted** by an update block, and encrypted
  backup export remains available from the block screen.

Downloads are served from GitHub Releases
(https://github.com/hvcrealm/encepha-suite/releases).

## Your data, uninstall and backup

- Patient data is stored locally on the doctor's computer, separate
  from the program files, and can be protected with a passphrase
  (AES-256-GCM at-rest encryption) plus encrypted backups.
- **Uninstalling does not delete patient data.** The NSIS uninstaller
  removes data only if the user explicitly ticks "Delete the
  application data" (off by default); the MSI removes only the
  program. Updating or reinstalling also keeps the data.
- Export an encrypted backup before upgrading or moving computers.

## Agreements & licence

Use of Encepha Suite and the NECO account is governed by the NECO
Foundation agreements (version 2.1, effective 17 December 2026),
accepted at account creation and first sign-in: NECO Account Terms of
Service, Privacy Policy, Acceptable Use, Consent & Data-Processing
Notice, Liability / As-Is / No-Warranty Agreement, Encepha Suite
Terms, and Medical Disclaimer & Clinical Responsibility. They are
available in the NECO account.

The software itself is **proprietary** — see `LICENSE`. Service and
repair authority rests with NECO Foundation alone.

## Honest limits

- Knowledge-base content is seed material **pending clinician review**
  (review coverage ships at 0% approved) and is educational, not
  validated clinical guidance.
- **No clinical accuracy claim** is made. Internal synthetic-vignette
  results are an engineering signal, not clinical validation. No
  regulatory clearance (FDA / EU MDR / UK MHRA / CDSCO) is claimed.
- Assessment norms are seed placeholders; percentiles are orientation
  only. Licensed instruments (e.g. MoCA) are score recorders only —
  no test items are included.
- Trademark clearance for the name "Encepha" is pending.

## Deploying this website dist (NECO use)

`encepha-frontend-final.zip` is the complete static site for
encepha.neco.hvcrealm.com, including `version.json`, the landing page
with download section, `_worker.js` (Cloudflare Pages advanced-mode
proxy for `/v1/*` and `/health` to the Encepha profile worker) and
`_headers` (security headers; `version.json` served `no-store`).

1. In the Cloudflare Pages project for encepha.neco.hvcrealm.com,
   upload/replace with the **contents** of the zip (not the zip file
   itself as a single file).
2. It must be Cloudflare Pages so `_worker.js` runs — a plain static
   host would ignore it and API POSTs would fail.
3. After deploy, verify:
   - https://encepha.neco.hvcrealm.com loads with the download section
   - https://encepha.neco.hvcrealm.com/version.json returns the JSON
     with `latest: 1.0.1`
   - https://encepha.neco.hvcrealm.com/health returns OK

To publish a future release: create the GitHub release under
hvcrealm/encepha-suite, then update `version.json` (add the version,
set `latest`/`lts`/`minimumAllowed`, `forceUpdate` if critical) and
redeploy this dist.
