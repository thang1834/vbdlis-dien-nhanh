**English** | [Tiếng Việt](README-vi.md)

# VBDLIS Quick Fill — toolkit for entering dossiers into VBDLIS

A toolkit for entering land dossiers into the VBDLIS system
(`bgi.mplis.gov.vn`) through a Chrome extension that auto-fills and clicks
in the web UI, plus a Claude skill that prepares data from signed
notifications (TBXN) and registration forms.

> **Not a backend/API.** The extension calls no VBDLIS API and reads no
> cookies or tokens — it only manipulates the DOM like a user, in the exact
> Chrome tab signed in as a commune specialist/leader account. It therefore
> **runs on the operator's machine, not on a central server**. The server
> only serves as the data source (Phase A) and progress tracker (Phase B).

## What's in this directory

| Item | Purpose |
|---|---|
| `extension/` | Chrome extension, Manifest V3, "VBDLIS Điền Nhanh" (v1.0.0) |
| `skill/du-lieu-tool-cam-ly/` | Claude skill: turns signed TBXN + registration forms into tool-ready data |
| `mau/mau-du-lieu-cam-ly.xlsx` | Sample Excel file with the exact columns the tool reads (**delete sample rows before loading**; ID numbers in it are samples) |
| `DOC-TRUOC.md` | Commune-specific guide (install, per-batch workflow, first-run checks) |
| `CHANGELOG.md` | Version history of the extension + skill |

## Installing the extension (operator machine)

1. Unzip the release into a fixed folder (not Downloads, where it may be deleted).
2. Open Chrome, go to `chrome://extensions`, enable **Developer mode**.
3. Click **Load unpacked** and select the `extension/` folder.
4. Open VBDLIS and press **Alt+W** to show the fill panel.
5. In the panel, choose the **Role** (Specialist / Leader), then enter the
   specialist and leader forwarding accounts in settings. Accounts live in
   `extension/cau-hinh.local.json` on the machine — **this file never goes
   to git** (see `.gitignore` at the repo root).

Details of the automation flow (🤖 full auto, Leader role, "Fields" tab,
progress tracking, duplicate parcels…): `extension/HUONG-DAN.md`.

## Preparing data (Claude skill)

1. On claude.ai, go to **Settings → Capabilities / Skills**, click **Upload
   skill**, and pick the release file `du-lieu-tool-cam-ly-<version>.zip`
   (packaged from `skill/`).
2. Tell Claude, e.g. "process the signed TB data in D:\…\TB Cam Ly 01-12,
   split into 2 tabs". Claude must be connected to the machine (Claude
   desktop app with the folder added) to read and write files.
3. Result: a `du-lieu-…-Phan-k.xlsx` file and `TB <number>` folders
   (TBXN + registration form). In the tool panel: **Data → Open file…**,
   pick that part's Excel file, enable **🤖 Auto**. Each VBDLIS tab runs
   one part.

The main path going forward (Phase A plan): the Bá Nin system exports
CSV/XLSX directly for the extension from dossier data in PostgreSQL; the
skill remains only as a fallback for batches not yet in the system.

## Per-commune configuration (currently: one commune)

This build hard-codes one commune's values (administrative code, ward field,
receipt number pattern, workflow code, condition and origin codes, term
years). Phase C of the plan will move these into per-area configuration so
one extension build serves many communes/wards.

## Real data never goes to git

- Never commit batch data files (`du-lieu*.json/xlsx/csv`, `TB */` folders,
  `extension/data/` beyond `.gitkeep`), `cau-hinh.local.json`, or any file
  containing residents' names/ID numbers/addresses. CI scans diffs to block
  this.
- The extension's progress backup file (`tien-do-vbdlis-….json`) is already
  filtered (only TB number, time, status — no names, no document numbers);
  keep that rule when syncing progress to the server (Phase B).

## Release

- Single version source: `extension/manifest.json` (`version`) and
  `extension/panel.js` (`PANEL_VERSION`) bump together; record in
  `CHANGELOG.md`.
- Tag `vbdlis-v<version>` → GitHub Release with
  `vbdlis-dien-nhanh-<version>.zip` + `.sha256` (packaged from
  `extension/`) and the skill zip when the skill changes. Releases contain
  only code + blank templates, no batch data.

## License

MITNC-1.0 (source-available, not OSI-approved; earlier releases keep old license) - see [LICENSE](LICENSE).
