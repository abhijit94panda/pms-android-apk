# PMS Portal — Working Notes & Log

> Use this file for active work, decisions, bugs, and handoff notes between sessions.
> Keep permanent architecture and UI rules in `spec.md`.

## Current Status
- Last updated: 2026-12-19
- Live URL: `https://pmskendua.github.io/` (companion web app, external to this workspace)
- Android APK Repo: `https://github.com/abhijit94panda/pms-android-apk` (`pms-odisha-android-app.zip`, **67 files, 1,503.9 KB**)
- Firebase Backend: `pms-hostel-odisha` (`asia-south1`, Spark plan ₹0/month, Anonymous Auth enabled, Firestore Rules published)
- Active focus: Latest APK confirmed **"All good 👍"** after Build #50 fix, 8-fix UI/sync batch, and **Apply Active** force-fill + inline error update

## Recent Changes & Decisions
- 2026-12-19: User confirmed **"All good 👍"** on updated **Apply Active** behavior and APK build.
- 2026-12-18: Updated **Apply Active** (`src/App.tsx`, `src/components/tabs/PmsSheetTab.tsx`):
  - Fixed bug where `b.days > 0` skipped all boarders when everyone started at `0`.
  - Changed **Apply Active** to **force-fill all boarders** (whether currently `0` or non-zero), clamp to `0–daysInMonth`, and call `syncPerBeneficiaryVouchers` (syncs only `perBeneficiary` items in `dthMisc` and `toiletries`).
  - Kept **Apply Active** tappable (amber styling) while **Auto-Calculate Days from Daily Attendance** is on so pressing it changes no days, triggers the toast (*"Turn off Auto-Calculate Days from Daily Attendance first"*), and shows a red inline error that auto-clears when unchecked.
- 2026-12-18: Fixed **GitHub Actions Build #50** TypeScript errors in `src/components/tabs/AbstractVouchersTab.tsx`: deduplicated `Sparkles` import, added missing `AutoMatchVoucherModal` import, and explicitly typed `updates: Array<{ id: number; newRate: number }>`.
- 2026-12-18: Completed **8-fix UI & sync batch**:
  1. Added **`AutoMatchVoucherModal.tsx`** (**Auto-Match** / **Undo**, 3-tier whole-number rate matching excluding Rice / Transport Rice, preview checkboxes).
  2. Auto-synced **`Transport (Rice kg)`** in `nonFoodVouchers.kitchen` directly to `pms.expnd.riceQty` (`App.tsx`).
  3. Added `pb-32` bottom clearance in `PmsSheetTab.tsx`, `AbstractVouchersTab.tsx`, and `BudgetCalculatorTab.tsx` (clears Headmaster sign-off, Kitchen Mng. total row, and Monthly Expenditure For All Students card).
  4. Compact `table-fixed` **Grocery Voucher-1** (`Sl. 8% | Product 36% | Qty 18% | Rate 18% | Total 20%`, `w-full` inputs) when `!manageVouchers`.
  5. Compact `table-fixed` **Expenditure Reconciliation** (`Head 38% | Qty/Std 17% | Rate 17% | Amount 21% | Del 7%`, `w-full` inputs).
  6. Shortened `TopBar` role pill to `Asst. Supdt` / `Matron` only (removed `• KENDUA`).
  7. **Update Role Passwords** (`firebaseSync.ts`, `SettingsDrawer.tsx`, `App.tsx`) now requires current Asst. Supdt password verification and keeps existing passwords when either field is left blank.
  8. Removed 3-bar `Menu` icon from `TopBar.tsx`; made the **PMS App Logo** clickable to open **Settings** (remains non-clickable for Matron).
- 2026-12-18: Added **downward column-wise entry** (`Enter` / `Next` / `Tab`, `Shift+Tab` up), draft-backed decimal inputs (`type="text" inputMode="decimal"`), **Odia keyboard support** (`Inter` / `Noto Sans Oriya`, `lang="or"`, `isComposing`, `normalizeOdiaDigits`), and sticky-bar-clearing auto-scroll (`scrollVoucherInputIntoView`) on **Grocery Voucher-1**.
- 2026-12-18: Fixed **Budget** decimal entry trap on **both** `Act. Qty/Time (N std)` (`hostelQtyDrafts`, reverse-calc `+ 1e-9` to 6 decimals) and per-student `Act. Qty/Time` (`aQtyDrafts`) in `BudgetCalculatorTab.tsx`.
- 2026-12-18: Integrated **custom PMS App Logo** (`#D3EAD6` sage background, faint sparkle removed) across Android mipmaps (`mdpi`–`xxxhdpi`, 74% safe zone, `mipmap-anydpi-v26`), `public/app-logo.png`, `index.html`, `RoleLoginModal.tsx`, and `TopBar.tsx`.
- 2026-12-18: Implemented **Combined PDF** (`exportCombinedSelectedReportsPdf` merging all 7 checked reports with mixed A4 Landscape/Portrait orientation) and **Auto-Open After Download** (`@capacitor-community/file-opener`). User confirmed **"All work good"**.
- 2026-12-17: Split export actions — **Preview & Layout Adjustment** (`PMS PDF (A4 L)`, `Odia Voucher PDF`) vs. **Direct 1-Tap Download** (`Download PMS & Abstract`, `Download All`). Disabled `Share.share` by default (`openShareSheet = false`). Added `exportRollCallPdf` and `exportMonthlyRegisterPdf`. Fixed Build #33 (`nonFoodGroups` order).
- 2026-12-16: Fixed Build #25 TS errors. Added `ClearSectionModal`, `Force Logout Matron` (`matronSessionVersion`), `CloudSyncCheckModal`, and `AutoFillFromBudgetModal` (left as-is per user's `"No"` to extra checkboxes).
- Earlier: Chose Firebase Spark (₹0/month, Anonymous Auth) over SMS OTP / AppSheet; removed HM role (Asst. Supdt holds full authority); replaced jsPDF TTF Odia rendering with native `<canvas>` HarfBuzz rendering; fixed `build-apk.yml` for numbered Chrome ZIPs (`pms-odisha-android-app*.zip`) and `[ ! -f "android/gradlew" ]`; added 8-sheet Excel export (`PMS_Hostel_Odisha_Master.xlsx`).
- History gap note: Server compaction truncated 3 segments inside `c_7c89154f70e63b4b` (Turns 1–3, early Budget/Menu/Stock print planning, and verbatim Firebase/Build #25 turns); all resulting code is verified in `intermediate/pms-odisha-android/`. External `pmskendua.github.io` files are outside this workspace.

## Open Issues / Bugs
- [ ] Confirm `pms-sync.js` (v6) on `https://pmskendua.github.io/` matches the APK's extended `extra/fullState` fields (`foodOverridesByDays`, `fixedOverrides`, `customFoodItems`, `weeklyMenu`).

## Next Tasks
- [ ] Optional: Convert `WeeklyMenuTab.tsx` Weekly Summary `Per-Time` input from plain `type="number"` to draft-backed decimal (`type="text" inputMode="decimal"`).
- [ ] Optional: Add downward `Enter`/`Tab` jump inside **Budget** tab's own columns (`Act. Qty/Time (N std)` and per-student `Act. Qty/Time`).
- [ ] Optional: Sync `HANDOVER.md` with the 8-fix batch and **Apply Active** changes.
- [ ] Optional: Set up a signed Release APK keystore in GitHub Actions if distributing across multiple block schools.

## Quick Test Checklist
- [x] **Apply Active** force-fills all boarders (0 & non-zero) and shows inline error + toast when Auto-Calculate Days is on
- [ ] Mobile layout (`TopBar` logo opens Settings, shortened role pill, compact `table-fixed` Voucher/Reconciliation tables, `pb-32` bottom clearance)
- [ ] Vertical/column-wise keyboard navigation (`PMS` Days, `Voucher-1` Qty/Rate, `Stock` Opening/Received/Consumption)
- [ ] Decimal & Odia entry (Budget `1.2` / `.00033`, Voucher-1 Odia typing & auto-scroll, Auto-Match & Undo)
- [ ] Firebase sync (`meta/auth` password check, `months/{YYYY-MM}`, `extra/fullState`, Check Cloud Sync, Force Logout Matron) + offline fallback
- [ ] A4 print / PDF export formatting and totals (Preview for `PMS`/`Voucher`; direct combined PDF to `Documents/PMS_Hostel/` + auto-open; 8-sheet `.xlsx`)
