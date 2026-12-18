# PMS Portal — P.M.S. Hostel Odisha (Kendua Ashram School)

## Stack & Hosting
- **Android APK (Primary App):** React `18.3.1` + TypeScript `5.6.3` + Vite `5.4.10` + Tailwind CSS `3.4.14` + `lucide-react` `0.460.0`, wrapped in Capacitor v6 (`@capacitor/core`, `@capacitor/android`, `@capacitor/app`, `@capacitor/filesystem`, `@capacitor/share`, `@capacitor/status-bar`, `@capacitor-community/file-opener`). Built via GitHub Actions (`build-apk.yml`, Node 20, Java 17) from `github.com/abhijit94panda/pms-android-apk` (`pms-odisha-android-app.zip`, 66 files, 1,498.0 KB).
- **Companion Web App (External):** Single-file HTML / CSS / JS (`index.html`, `budget.html`, `pms-sync.js` v6) hosted on GitHub Pages (`https://pmskendua.github.io`). Generic public template omits real student names.
- **Sync / Backend:** Firebase v10 (`pms-hostel-odisha`, `asia-south1`, free Spark plan ₹0/month), Anonymous Auth enabled, Firestore rules `allow read, write: if request.auth != null;`.
  - `schools/{schoolCode}/meta/auth` (`matronPassword`, `asstPassword`, `matronSessionVersion`, `updatedAt` — raw passwords stored only in Firestore, never in docs).
  - `schools/{schoolCode}/hostels/{girls|boys}/months/{YYYY-MM}` (`boarders`, `dailyAttendance`, `pastDayApprovals`, `unlockRequests`, `unlockedDates`, `monthLocked`, `updatedAt`, `updatedBy`).
  - `schools/{schoolCode}/hostels/{girls|boys}/months/{YYYY-MM}/extra/fullState` (`school`, `rates`, `foodExtras`, `groceryVoucher`, `nonFoodVouchers`, `budgetAllotment`, `foodOverridesByDays`, `fixedOverrides`, `customFoodItems`, `weeklyMenu`, `stock`, `updatedAt`).
- **Offline Behavior:** 100% offline-first via Dexie.js `4.0.8` (IndexedDB) + Firestore `enableIndexedDbPersistence`, bundled local fonts (`Inter`, `Noto Sans Oriya`), zero external CDN calls, and Offline Mode fallback when no cloud session is active.
- **Branding & App Logo:** Cleaned sage-green (`#D3EAD6`) custom PMS logo across `public/app-logo.png`, `index.html` favicon/touch icon, `RoleLoginModal.tsx`, `TopBar.tsx`, and Android mipmaps (`mdpi`–`xxxhdpi` `ic_launcher`, `ic_launcher_round`, `ic_launcher_foreground` at 74% safe zone + `mipmap-anydpi-v26` adaptive XMLs).

## UI & UX Rules
- **Startup & Navigation:** App opens **Today's Menu** first (lands Matron on Daily Roll Call, Asst. Supdt on PMS Sheet). Bottom 5-tab bar (`PMS`, `Vouchers`, `Budget`, `Menu`, `Stock`) stays always visible; `body.restricted-mode .admin-only` hides admin controls from Matron. `TopBar` uses a 2-row mobile header so the Month Picker never hides the School Name, plus explicit **Logout**. `RoleLoginModal` always shows a top-right `×` close button.
- **Mobile-First Data Entry:**
  - All numeric inputs open `inputMode="numeric"` or `inputMode="decimal"` with leading-zero auto-clear.
  - **Draft-backed decimal fields** (`type="text" inputMode="decimal"`) on **Budget** (`Act. Qty/Time (N std)` and per-student `Act. Qty/Time`) and **Grocery Voucher-1** (`Qty` and `Rate`) so values like `1.2`, `.00033`, or `.5` never snap or clear mid-keystroke.
  - **Downward column-wise keyboard progression (`enterKeyHint="next"`):** `Enter` / `Tab` jumps straight down to the next row in the same column (`Shift+Tab` moves up) in **PMS Sheet** (`Days Present`), **Grocery Voucher-1** (`Qty` & `Rate`), and **Stock Ledger** (`Opening`, `Received`, `Consumption`).
- **Edit Locks & Clear Visual Hierarchy:**
  - **Budget:** `Times`, `Days`, `Market Price`, and per-student `Act. Qty/Time` stay locked behind **Edit Rate/Qty/Days**; `Act. Qty/Time (N std)` stays always editable and reverse-calculates `aQty`. Dark bottom cards show **Monthly Expenditure Per Student** & **For All (N Students)**; **Food Total** shows Actual Expenditure total.
  - **Vouchers:** Wider Odia product column (`w-[44%]`), **Manage** toggle hiding `Up`/`Down`/`Delete`, top **Target Net Balance / Actual Expend** summary, pinned **Voucher-1 Grand Total**, auto-synced **Transport Rice = Rice qty**, and sticky bottom **Grocery-1 / All Vouchers Total** reconciliation bar (`Matched` / `Diff`).
  - **Weekly Menu:** Split into 7-day card **Menu View** (current day highlighted with teal border + yellow **TODAY** badge) and **Ingredients Breakdown**; editable **Per-Time** and **Rate** in Weekly Summary.
  - **Stock Ledger:** Compact header stack with step toggles (`1 • Opening`, `2 • Received`, `3 • Consumption`) and **Data Entry / Month-to-Date** switch.

## Export & Print Rules
- **Rendering Policy:** Zero HTML / `html2canvas` for PDF layouts. Use direct native `<canvas>` HarfBuzz rendering + `jsPDF` so English headers and Odia conjuncts (`Noto Sans Oriya`) stay crisp offline.
- **Split Preview vs. Direct 1-Tap Download:**
  - **Open Print Preview & Layout Adjustment:** `PMS PDF (A4 L)` and `Odia Voucher PDF`.
  - **Direct 1-Tap Download (No Preview, No Share Sheet, Auto-Open):**
    - `Download PMS & Abstract (A4 Landscape)` → saves silently to `Documents/PMS_Hostel/` and opens automatically via `@capacitor-community/file-opener`.
    - `Download All (Select Reports)` → merges checked reports (`pms`, `abstract`, `rollcall`, `register`, `budget`, `vouchers`, `stock`) into one `PMS_Combined_Report_YYYY-MM.pdf`, preserving exact per-report orientation with zero distortion:
      - **A4 Landscape (`297 × 210 mm`):** `pms`, `abstract`, `register`, `budget`, `stock`.
      - **A4 Portrait (`210 × 297 mm`):** `rollcall`, `vouchers`.
- **Pagination & Totals:** Official headers repeat per page (PMS locked to 20 rows/page, `TOTAL` + signature block kept together on final page); 2-column dynamic split on Grocery Voucher-1; 4-row Odia Stock Register (`ବଳକା`, `ଜମା`, `ମୋଟ`, `ମୋଟ ଖର୍ଚ୍ଚ`) with 7 merged double food pairs.
- **Other Exports:** **Export All Data to Excel (`.xlsx`)** generates 8 formula-linked sheets (`Settings_Rates`, `PMS_Sheet`, `Abstract`, `Expenditure_Vouchers`, `Grocery_Voucher_1`, `Budget_Calculator`, `Weekly_Menu`, `Stock_Register`). PDF, Excel, JSON, and CSV all save silently to `Documents/PMS_Hostel/` (`openShareSheet = false`).

## Edge Cases & Guardrails
- **Govt. Calculation Rules (Res. No. 28834/SSD, 2025-11-27):** Girls ceiling ₹1,700 (Boys ₹1,600); fixed heads for active girls (`days > 0`): Tiffin ₹210, DTH & Misc. ₹49, Sanitation ₹55, Kitchen & Transport ₹40, Girl Toiletries ₹100 → net meal budget ₹1,246. Auto-rates by month length (28/29/30/31 days); `0` days present yields ₹0 expenditure and full ceiling unspent.
- **Rounding & Precision:** Reverse-calculation from `Act. Qty/Time (N std)` adds `+ 1e-9` and rounds to 6 decimals (`toFixed(6)`) so `roundDown(aQty × boarders, rnd)` never drops `1.2` to `1.1`. Leading zeros auto-clear; multiple decimal points blocked.
- **Zero-Attendance / Zero-Stock / Missing Fields:** Handles `0` days, `0` stock/opening/receipts, empty boarders (**Start Blank for New School**), and missing optional Firestore fields safely. Editing Budget `aQty` updates Menu & Stock expected consumption only—it never overwrites Vouchers without explicit **Auto-Fill from Budget**, and never alters PMS Sheet.
- **Role, Approval & Destructive Action Guards:**
  - **Matron:** Today's date only; past/future locked. Past-day edits require **Request Asst. Supdt Permission** and auto-re-lock after submission.
  - **Remote Force Logout:** Incrementing `matronSessionVersion` in `meta/auth` (with Asst. Supdt password confirmation) logs out all Matron devices immediately.
  - **Accidental-Action Protection:** `Manage` toggles hide Delete/Reorder icons; **Selective Clear Data** (`ClearSectionModal.tsx`) uses 2-step confirmation + typed `CLEAR` guard; **Check Cloud Sync** (`CloudSyncCheckModal.tsx`) provides read-only Local vs. Firestore comparison before Pull/Push.
- **Build & Continuity Guardrails:** `build-apk.yml` picks newest `pms-odisha-android-app*.zip` (handles Android Chrome `(1)` downloads) and checks `[ ! -f "android/gradlew" ]` so custom Gradle files and launcher icons are preserved on rebuilds. Preserve all existing working features when adding new views or fields.
