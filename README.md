# QuickPharm — Official Download & Updates

> **Modern, 100% Offline Pharmacy ERP for Windows** — built for Lebanese pharmacies (English & Arabic RTL, SQL Server Express, multi-counter LAN).  
> Start a new pharmacy from zero or migrate an existing SoftPharm database seamlessly — free of charge.

> [!NOTE]
> **Public distribution status:** This repository is the official **binary & update channel** (`QuickPharmSetup.exe`, `SHA256SUMS.txt`, and `latest.json`).  
> Source code is private. Public releases will appear under [**Releases**](https://github.com/M35mar/Quick/releases) once distribution opens.

---

## Key Highlights

- **Fast Counter POS**: Barcode & GS1-2D expiry/batch scanning, FEFO lot deduction, Box / Sachet / Tablet split, dual LBP + USD cash drawer, Visa/Whish/Credit/Co-Pay, parked carts, and 80mm thermal receipts (ESC/POS + Arabic raster).
- **Lebanese Pharmacy Compliance**: MOPH 2026 drug catalog & automatic price sync, MOPH/OPL Psychotropic Register, NSSF/CNSS A4 invoicing & insurance Bordereaux, and bilingual EN/AR posology roll labels.
- **Inventory & Smart Purchasing**: Multi-year Product History, EWMA Smart Orders, near-expiry monitor & supplier returns, LAN customer reservations, and full stock count/adjustments.
- **Finance & Accounting**: Dual-currency USD/LBP treasury & daily closing, cheques register, Lebanese VAT (11% / 0%) returns, trial balance, period locking (`LockingDate`), and year-end rollover.

---

## Installation & Verification

1. Download **`QuickPharmSetup.exe`** and **`SHA256SUMS.txt`** from the latest release on [**Releases**](https://github.com/M35mar/Quick/releases/latest).
2. Verify the installer integrity in PowerShell before running it:
   ```powershell
   Get-FileHash .\QuickPharmSetup.exe -Algorithm SHA256
   ```
   Compare the output hash against `SHA256SUMS.txt`.
3. **Unsigned freeware notice**: QuickPharm is distributed free of charge without a paid code-signing certificate. Windows SmartScreen may show *"Unknown publisher"* — after verifying the SHA-256 hash, click **More info → Run anyway**.
4. **Database setup**: On the main server PC, the installer can automatically download and configure **SQL Server Express 2022** (internet required during first setup only). Additional counter PCs connect over the local LAN.

## In-App Updates

When public releases are published, QuickPharm checks `latest.json` from this channel (*System → Health & Support → Check for updates*), verifies the downloaded installer against the manifest **SHA-256** before running, and preserves all pharmacy databases and local settings.