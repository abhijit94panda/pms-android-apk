# PMS Portal — Working Notes & Log

> Use this file for active work, decisions, bugs, and handoff notes between sessions.
> Keep permanent architecture and UI rules in `spec.md`.

## Current Status
- Last updated: 2026-12-18
- Live URL: `https://pmskendua.github.io/` (companion web app, external to this workspace)
- Android APK Repo: `https://github.com/abhijit94panda/pms-android-apk` (`pms-odisha-android-app.zip`, **66 files, 1,498.0 KB**)
- Firebase Backend: `pms-hostel-odisha` (`asia-south1`, Spark plan ₹0/month, Anonymous Auth enabled, Firestore Rules published)
- Active focus: Mobile decimal & downward column entry (`Budget` + `Grocery Voucher-1`), custom App Logo, combined PDF auto-open, and clean session handover

## Recent Changes & Decisions
- 2026-12-18: Added **downward column-wise entry** (`Enter` / `Next` / `Tab`, `Shift+Tab` up) and draft-backed decimal inputs (`type="text" inputMode="decimal"`) to **Grocery Voucher-1** `Qty` and `Rate` in `AbstractVouchersTab.tsx`.
- 2026-12-18: Fixed **Budget** decimal entry trap on **both** `Act. Qty/Time (N std)` (`hostelQtyDrafts`, reverse-calc `+ 1e-9` to 6 decimals) and per-student `Act. Qty/Time` (`aQtyDrafts`) in `BudgetCalculatorTab.tsx` so values like `1.2` and `.00033` type cleanly without `roundDown` snapping. Verified cross-tab impact: edits update Budget, Weekly Menu, Stock Ledger expected consumption, and exports — never overwrite Vouchers unless **Auto-Fill from Budget** is run, and never affect PMS Sheet.
- 2026-12-18: Integrated **custom PMS App Logo** (`#D3EAD6` sage background, faint bottom-right sparkle removed) across Android launcher/adaptive mipmaps (`mdpi`–`xxxhdpi`, 74% safe zone, `mipmap-anydpi-v26`), `public/app-logo.png`, `index.html`, `RoleLoginModal.tsx`, and `TopBar.tsx`.
- 2026-12-18: Implemented **Combined PDF** (`exportCombinedSelectedReportsPdf` merging all 7 checked reports with mixed A4 Landscape/Portrait orientation) and **Auto-Open After Download** (`@capacitor-community/file-opener`). Patched unasserted `targetDoc` replacements in `exportGroceryVoucherPdf`, `exportBudgetPdf`, and `exportStockLedgerPdf`. User confirmed **"All work good"**.
- 2026-12-17: Split export actions — **Preview & Layout Adjustment** (`PMS PDF (A4 L)`, `Odia Voucher PDF`) vs. **Direct 1-Tap Download** (`Download PMS & Abstract`, `Download All`). Disabled `Share.share` by default (`openShareSheet = false`) in both `saveAndShareBinaryFile` and `saveAndShareTextFile` so files save silently to `Documents/PMS_Hostel/`. Added `exportRollCallPdf` and `exportMonthlyRegisterPdf`.
- 2026-12-17: Fixed GitHub Actions Build #33 (`nonFoodGroups` declaration order in `AbstractVouchersTab.tsx`). Completed full 5-tab UI overhaul (Today's Menu on launch, persistent 5-tab `BottomNav`, top-right `×` on login modal, `Logout` button, sticky totals/reconciliation bars, Budget Edit toggle & dark summary cards, Menu 7-day card view + `TODAY` pill, Stock vertical column entry).
- 2026-12-16: Fixed GitHub Actions Build #25 TS errors (`rollDateStr`, `DEFAULT_WEEKLY_MENU`, `loginNotice`, `onClearWeeklyMenuData`, 2-arg `pushFullStateExtraToCloud`). Added `ClearSectionModal`, `Force Logout Matron` (`matronSessionVersion`), `CloudSyncCheckModal`, and `AutoFillFromBudgetModal`.
- Earlier: Chose Firebase Spark (₹0/month, Anonymous Auth) over SMS OTP / AppSheet; removed HM role (Asst. Supdt holds full authority); replaced broken jsPDF TTF Odia rendering (`DOC-20261216-WA0007.pdf`) with native `<canvas>` HarfBuzz rendering; fixed `build-apk.yml` for numbered Chrome ZIPs (`pms-odisha-android-app*.zip`) and `[ ! -f "android/gradlew" ]`; added 8-sheet Excel export (`PMS_Hostel_Odisha_Master.xlsx`).
- History gap note: Server compaction truncated 3 segments inside `c_7c89154f70e63b4b` (Turns 1–3, early Budget/Menu/Stock print planning, and verbatim Firebase/Build #25 turns); all resulting code is verified in `intermediate/pms-odisha-android/`. External `pmskendua.github.io` files are outside this workspace.

## Open Issues / Bugs
- [ ] Verify the latest `pms-odisha-android-app.zip` (with custom App Logo + Budget decimal fixes + Grocery Voucher-1 downward entry) builds green in GitHub Actions and test on device.
- [ ] Confirm `pms-sync.js` (v6) on `https://pmskendua.github.io/` matches the APK's extended `extra/fullState` fields (`foodOverridesByDays`, `fixedOverrides`, `customFoodItems`, `weeklyMenu`).

## Next Tasks
- [ ] Upload latest `pms-odisha-android-app.zip` (`66 files, 1,498.0 KB`) to `github.com/abhijit94panda/pms-android-apk`, run **Build Android APK**, and install the new `app-debug.apk`.
- [ ] Decide if downward `Enter`/`Tab` jump should also be added inside **Budget** tab's own columns (`Act. Qty/Time (N std)` and per-student `Act. Qty/Time`).
- [ ] Optional: Set up a signed Release APK keystore in GitHub Actions if distributing across multiple block schools.

## Quick Test Checklist
- [ ] Mobile layout (no overflow, logo crisp on TopBar/Login/Home Screen, single-column editing works)
- [ ] Vertical/column-wise keyboard navigation (`PMS` Days, `Voucher-1` Qty/Rate, `Stock` Opening/Received/Consumption)
- [ ] Decimal entry in Budget (`1.2` in Dal `Act. Qty/Time (30 std)`, `.00033` in per-student `Act. Qty/Time`)
- [ ] Firebase sync (`meta/auth`, `months/{YYYY-MM}`, `extra/fullState`, Check Cloud Sync, Force Logout Matron) + offline fallback
- [ ] A4 print / PDF export formatting and totals (Preview for `PMS`/`Voucher`; direct combined PDF to `Documents/PMS_Hostel/` + auto-open; 8-sheet `.xlsx`)
