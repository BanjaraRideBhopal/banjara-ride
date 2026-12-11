# Banjara Ride — Project Context for Claude

> **Multi-centre build in progress.** See `MULTI_CENTRE_SPEC.md` (repo root) for the full architecture, data model, RLS rules, and phase plan. That file is the source of truth for all multi-centre work — this CLAUDE.md covers the base app and current live state.

## About the Business
- Company: Banjara Ride, Bhopal, Madhya Pradesh, India
- Est. 2017
- Rental business: Vehicles (bikes/scooters), Electronics, Furniture, Appliances
- Replacing Google Sheets with this custom app
- Users: Office staff and manager (multiple simultaneous users)
- Access: Web browser (desktop + mobile), installable as PWA

## Tech Stack
- Frontend: React (create-react-app)
- Database: Supabase (PostgreSQL + Auth) — URL: https://bmjminovnhhbrthuqgkt.supabase.co
- GitHub: github.com/BanjaraRideBhopal/banjara-ride (public)
- Deployed: https://banjara-ride.vercel.app (Vercel, auto-deploys on push to main)
- No backend — frontend only
- Always run `npm run build` before pushing — Vercel treats ESLint warnings as build errors

## Current Build Status (as of 2026-11-09)
- Phases 1–16 of multi-centre build are complete and live
- Phase 1: DB migration — centres, vehicle_types, vehicles tables seeded; bookings/customers restructured with centre_id
- Phase 2: Auth foundation — 4 Supabase Auth accounts + profiles table + RLS helper functions
- Phase 3: RLS live on all 6 tables (per-centre data isolation, anon access fully blocked)
- Phase 4: Login page live; session routing in App.js; centre-lock for staff
- Phase 5a: Company/franchise grouping — IISER fully isolated; Sonagiri + Rani Kamlapati share vehicle fleet and customer pool via group-based RLS
- Phase 5b: Booking sheet UI — centre switcher tabs for super_admin; centre field removed from staff form; centre column/card/bell scoped to super_admin only; Paid To / Refund By dropdowns scoped by centre (IISER → Banjara Ride only)
- Phase 6a: Vehicle Master — super_admin can assign vehicles to centres, mark inactive, add new registrations
- Phase 7a: Split payment — Cash / UPI / App Payment fields with individual Paid To dropdowns; payment match indicator; Mode of Payment and Credit To removed
- Phase 7b: Split refund — Refund Cash / UPI / App Payment fields with individual Refund By dropdowns; refund match indicator; single Refund By removed
- Phase 8a: Vehicle Master — "+ Add new type..." option in Vehicle Type dropdown; expands inline sub-section with name, deposit, late charge, all 13 rates (all required); two-step save (vehicle_type insert → vehicle insert)
- Phase 8b: Booking list UX — filter bar + tables hidden while any form is open (formOpen = showForm || !!returningId); Active Bookings card (amber border) shows status='start' bookings from previous days above Today's Bookings; independent sort per section; hidden when empty or in search mode
- Phase 9: Editable auto-filled fields (Rent Amount, Security Deposit, Extra Hours/Days Charge, Actual Rent, Refund Amount — all editable with guarded recalculation cascade); Extra Days field parallel to Extra Hours in close booking (extra_days, extra_days_charge DB columns; Total Extra Charge = Extra Hours Charge + Extra Days Charge); super_admin Delete button on every booking row (Today's + Active Bookings, desktop + mobile)
- Phase 10: Date-range CSV export (super_admin only) — From/To date pickers + Export button in the filter bar; fresh date-range query independent of on-screen state; respects centre switcher; every active booking field (initial + close) as one column each, no new dependency (plain JS CSV building + Blob download)
- Phase 11: Vehicle Maintenance page (`src/pages/Maintenance.js`) — accessible to all logged-in users; vehicle list with insurance status badge (green/amber/red), 3 sections per vehicle (Maintenance Expenses, Insurance Status, Battery Status), each append-only (latest record + full history + inline add form); `App.js` routes `activePage === 'maintenance'`; `BookingSheet.js` header has a Maintenance nav link with a red badge (insurance due ≤7 days), and the bell dropdown shows an Insurance Due section below return reminders. 3 new tables (`maintenance_expenses`, `insurance_records`, `battery_records`) — RLS mirrors `vehicles`' group-sharing pattern (company centres share, franchise isolated), not simple per-centre isolation, so Sonagiri/Rani Kamlapati share maintenance history for shared vehicles. `centre_id` on every insert = the vehicle's own `centre_id`, not the logged-in user's.
  - Post-ship fix (2026-07-29): centre switcher rebuilt to match `vehicles`' actual grouping — "All Centres" / "Company Owned" / one tab per franchise centre (loaded live from `centres` table), replacing the original literal Sonagiri/Rani Kamlapati/IISER tabs which incorrectly showed 0 vehicles for Rani Kamlapati (all 52 are literally registered to Sonagiri; Rani Kamlapati only sees them via group sharing).
  - Post-ship fix: vehicle list changed from a flat list of all vehicle tiles to a Vehicle Type dropdown → Vehicle Number dropdown cascade (same pattern as the booking form), to avoid listing 50+ vehicles at once.
  - Post-ship addition: `battery_records` gained an optional `next_due DATE` column + form field — plain data capture only, no badge or bell alert (unlike insurance's next_due).
- Phase 12: Dashboard page (`src/pages/Dashboard.js`, super_admin only) — first and only page using a charting library (`recharts`, explicitly approved new dependency). From/To date filter (default today) + centre dropdown, all data re-fetched on any filter change via one `Promise.all`. 6 summary cards, then Vehicle Performance / Financial Breakdown / Booking Patterns / Customer Insights / Maintenance Overview / Staff Performance sections — pies, bars, a line chart, and 4 plain read-only tables (Pending Refunds, Top 10 Customers, Insurance Due ≤30 days, Vehicles with No Recent Maintenance). "Active Right Now," "Outstanding Deposits," insurance-due, and no-recent-maintenance all ignore the date filter by design (always current), but still respect the centre filter. `BookingSheet.js` gained a "Dashboard" nav link (super_admin only, no badge), same condition as the Vehicles link.
- Phase 12b: Dashboard fixes — "Total Revenue" card split into "Rent Revenue" (`final_rent`, `status='end'` only) + "Deposits Held" (`security_deposit`, all bookings); revenue charts (vehicle type pie, centre bar, trend line) switched from `full_amount_received` to `final_rent`; summary cards now 7 (`br-grid-4` + `br-grid-3`). Helmet Usage pie removed entirely. New vs Repeat Customers classification rebuilt: no longer uses `customers.created_at` (was nearly-always-100%-new and useless) — now counts each mobile's all-time bookings (centre-filtered), Repeat = >1 ever, New = exactly 1. `Maintenance.js` gained super_admin-only Delete buttons on all 3 record types (expenses/insurance/battery), backed by 3 new `super_admin_delete` DELETE RLS policies (one per maintenance table).
- Phase 13: Deduction folded into Actual Rent. `final_rent` (Actual Rent) now = Base Rent + Total Extra Charge + Deduction (previously deduction was subtracted separately at the Refund Amount stage, not part of Actual Rent). Refund Amount = Full Amount − Actual Rent (deduction no longer subtracted a second time). Deduction change now cascades to Actual Rent then Refund Amount (previously skipped straight to Refund Amount). UI: Deduction / Reason for Deduction / Damage-Fine Description moved above Actual Rent in the close booking form; Actual Rent label + value now bold. One-time backfill: 6 historical `status='end'` bookings with `deduction > 0` had `final_rent` increased by their `deduction` amount, so historical and new bookings are consistent under the new formula. `Dashboard.js` needed no change — "Rent Revenue" already reads `final_rent`.
- Phase 14: Rate Groups. Rates now live per `(vehicle_type, rate_group)` combination in a new `vehicle_type_rates` table, not globally on `vehicle_types` — lets the same vehicle type (e.g. Activa) have different prices at different rate groups (Company Owned vs IISER). `vehicle_types` rate columns are **deprecated** (kept, unused by app logic, reference only). Every vehicle now has a `rate_group_id`; rate lookups in `BookingSheet.js` (initial booking auto-fill, duration dropdown filtering, and close-booking extra-charge calculations) all resolve via `(selected vehicle's own vehicle_type_id, its registration's rate_group_id)`, not the vehicle type alone. Missing rate card → inline warning, blank rent/deposit, blocked save. `VehicleMaster.js` gained: a Rate Group column, a full edit form (registration + active for staff, + vehicle type + rate group + centre for super_admin, with duplicate-registration validation), a Rate Group field on Add Vehicle (auto-defaulted from centre), and a super_admin-only Rate Cards management section (add/edit rate cards, no delete). **Vehicle Master is now reachable by staff too** (was super_admin-only) — `App.js` routing and the `BookingSheet.js` nav link both opened up; a new `vehicles_update_staff_own_centre` RLS policy lets staff UPDATE vehicles in their own centre (DB-level scoping is by row/centre only, not by column — the UI is what limits staff to Registration+Active).
  - Post-ship cleanup (2026-08-17): Step 3c's migration copied *every* vehicle type into a Company Owned rate card, including two that are actually IISER-only in practice — `VEHICLE BHAURI` (a pure IISER placeholder type) and `Access 125` (only ever registered at IISER, MP04SQ7201). VEHICLE BHAURI's Company Owned card was unused dead data — deleted (0 company vehicles used that type). Access 125's Company Owned card was **reassigned to IISER** instead of deleted, since Access 125 had no IISER card yet (the exact gap flagged at ship time) — this single UPDATE both removed the wrong Company Owned entry and created the IISER card MP04SQ7201 needed, reusing its real existing rates rather than inventing new ones. MP04SQ7201 no longer shows the "no rate card" warning.
  - Post-ship addition (2026-08-17): the vehicle Edit form's Vehicle Type dropdown only ever listed existing `vehicle_types` — no way to correct a vehicle to a genuinely new type (e.g. relabeling a `VEHICLE BHAURI` placeholder to a real type like "Maestro") without first creating that type elsewhere. Rather than crowd a "+ Add new type..." sub-form into the compact per-row edit table, the capability was added to the roomier **Rate Cards → Add Rate Card** form instead: its Vehicle Type dropdown gained the same `__new__` sentinel + inline Type Name field pattern as the Add Vehicle form, so `saveAddRateCard()` can insert a fresh `vehicle_types` row before the `vehicle_type_rates` insert. Two-step flow for a correction like this: (1) Rate Cards → Add Rate Card → "+ Add new type..." → create the type + its rate card for the right rate group; (2) then edit the vehicle normally — the new type now appears in its dropdown.
- Phase 15: Vendor Attachment & Revenue Sharing. New `vendors` (15 rows) and `vendor_vehicles` (57 rows, `UNIQUE(vehicle_id)`) tables — links a vehicle registration to an external owner with a monthly revenue-share `owner_share_pct` and a fixed `parking_charge` (default ₹1000). New `src/pages/VendorPayouts.js` (super_admin only, `BookingSheet.js` nav link + `App.js` routing on `activePage === 'vendorpayouts'`): a month-picker + vendor-filter statement table, one row per active `vendor_vehicles` entry, grouped by vendor with subtotal + grand total rows. Per vehicle per month: `Credit` = SUM(`final_rent`) for that registration's `status='end'` bookings in the month → `GST 6%` → `Credit after GST` → minus `Parking Charge` and SUM(`maintenance_expenses.amount`) for that vehicle in the month → `Amount Left` → split by `owner_share_pct` into `Owner Amt` / `BJ Earn`. BanjaRide LLP's 15 company-owned vehicles are seeded with `owner_share_pct = 0`, so they appear in the statement like everyone else with Owner Amt = ₹0 — no special-casing needed. Vehicles with no bookings in the month still show (Credit = ₹0, parking still deducted). Below the statement: a Vendors management section (add/edit name+phone+notes, no delete) and a Vendor Vehicles section (reassign vendor, edit share %/parking/attached date/active — no delete, detach via `active=false`). `attached_date` is nullable and was seeded `NULL` for all 57 rows — the source vendor sheet had per-vehicle revenue shares but no usable per-vehicle date data; can be backfilled later via the edit UI if wanted.
  - Migration note: the draft spec (`.claude/specs/phase-15-vendor-payouts.md`) originally used `SERIAL`/`INT` for the new tables' PKs/FKs — corrected to `BIGINT` before running, matching every other table in this DB (`vehicles.id`, `vehicle_types.id`, `rate_groups.id`, etc.) — the fourth time this exact spec-vs-live-schema mismatch has been caught in this project.
  - Verification gap caught before seeding: the spec's original vehicle-sheet check (2026-08-17) found 2 missing registrations; a full re-verification on 2026-08-31 (right before implementation) found 2 *more* it had missed — `MP04UJ5183` and `MP04UP2944` (both Rishabh Tiwari, Activa 6G, Company Owned, Sonagiri) — added via SQL before the `vendor_vehicles` seed ran, so all 57 sheet registrations resolved cleanly with no orphaned rows.
  - Post-ship fix (2026-08-31): the statement table originally reused the `.desktop-table` CSS class's sticky-header rules, which are built for `BookingSheet.js`'s two-row `<thead>` — with only one header row here, both the `:first-child` (top:0) and `:last-child` (top:40px) selectors matched the same row and the latter won, pushing the header down and visually covering the row beneath it (looked like a vendor's first vehicle was missing) plus an overlap glitch on scroll. Restructured into one bordered card per vendor (name + Owner/BJ Earn subtotal in the card header, a small `overflowX:auto` table of that vendor's vehicles underneath) instead of one flat table with interleaved subtotal rows — also drops the now-redundant "Attached By" column and the separate desktop/mobile render paths (the per-vendor tables scroll horizontally on their own on narrow screens).
  - Post-ship fix (2026-12-08): editing a vehicle's `parking_charge`/`owner_share_pct` was retroactively changing already-closed past months' Owner Amt/BJ Earn/Profit, because `computeVendorRow()` always read those two fields straight off the `vendor_vehicles` row — i.e. whatever is true *today* — with no record of what they used to be (unlike Credit/Maintenance, which are always queried fresh per month by date, and GST, which is a fixed 6% derived from Credit). Fixed by adding `vendor_vehicle_rate_history` (`vendor_vehicle_id` FK, `owner_share_pct`, `parking_charge`, `effective_from DATE`) — seeded with one baseline row per existing `vendor_vehicles` row dated `2026-01-01` (before any real booking data) so the migration itself changed nothing on screen. `computeVendorRow()` now takes an optional 4th `rate` param; `resolveRate(rateHistory, asOfDate)` in `vendorRevenue.js` picks whichever history row's `effective_from` is the latest one on or before the month being calculated. Both `VendorPayouts.js` (statement, resolved per selected month) and `Accounts.js` (Profit/Per-Vehicle-Earn for the selected month, and the vendor-rent trend chart resolved independently per trend month) now resolve rates this way instead of reading `vv.parking_charge`/`vv.owner_share_pct` directly. The Vendor Vehicles edit form gained an "Effective From" date field (default today); saving now both updates `vendor_vehicles`' current fields (for display) and inserts a new `vendor_vehicle_rate_history` row dated from that field — a backdated effective_from also doubles as a way to correct a past month's rate on purpose, though that wasn't the primary ask.
  - Post-ship addition (2026-12-08): `Accounts.js`'s Per Vehicle Earn table gained Parking ₹ and Owner % columns, reading `calc.parking`/`calc.pct` (the rate actually resolved for the selected month, not today's current `vendor_vehicles` value) — gives a direct way to see/verify which rate was used for a given month per vehicle.
  - Post-ship UX simplification (2026-12-11): the team found the "Effective From" date field hard to maintain. Replaced with a **Monthly Rates** grid on `VendorPayouts.js`, tied to the page's existing month picker — one row per active vendor vehicle, Owner % and Parking ₹ pre-filled with whatever already resolves for the selected month (via `resolveRate()`, unchanged), editable inline, saved per-row via `.upsert(..., { onConflict: 'vendor_vehicle_id,effective_from' })` with `effective_from` always set to the first day of the selected month — so staff just pick a month and edit only the vehicles that changed; untouched vehicles keep carrying forward their last saved rate, same as before. Added `UNIQUE (vendor_vehicle_id, effective_from)` to `vendor_vehicle_rate_history` to support the upsert (checked for existing duplicate pairs first — none found). The Vendor Vehicles edit form was pared back to vendor reassignment, attached date, and active/inactive only — Owner %/Parking ₹/Effective From removed from it and from that table's columns, since rate entry now lives exclusively in the Monthly Rates grid.
- Phase 16: Accounts (business-wide expenses, income, profit). **Post-ship fix (2026-11-10):** the Profit Summary fetched a 6-month window of `bookings`/`maintenance_expenses` for the trend charts and reused that same array (filtered client-side) for the selected month's Profit/Per-Vehicle-Earn figures too — at this business's booking volume (~800-900 closed bookings/month), a 6-month window exceeds Supabase's default 1000-row response cap, silently truncating the result and under-counting credit for whichever months lost out, which made October's Profit show falsely negative despite real positive bookings. Fixed by giving the Profit panel/Per-Vehicle-Earn table their own dedicated single-month query (same safe pattern `VendorPayouts.js` already used), and adding an explicit `.limit(10000)` safety margin to the wider window query that now only feeds the 3 trend charts. New `expense_categories` (8 seed rows, admin-extensible via inline "+ Add new category..." — mirrors `VehicleMaster.js`'s `__new__` sentinel pattern), `expenses` (category_id, amount, expense_date, description — no `centre_id`, category names like "Sonagiri Operations"/"RKMP Operations" already encode centre scope where relevant), and `income_records` (`income_type` CHECK IN `('subsidy','other')`, amount, income_date, description — no vehicle linkage) tables. **RLS deviation, explicit and intentional:** unlike every other admin-facing table in this app (`vendors`, `vendor_vehicles`, `rate_groups`, `vehicle_type_rates` all let any authenticated user read), `expenses` and `income_records` have a single `FOR ALL USING (is_super_admin())` policy and **no `read_all` policy** — staff cannot read this data even via a direct Supabase API call, given HR/salary and other financial sensitivity. `expense_categories` keeps the normal read_all pattern (holds no amounts). New `src/pages/Accounts.js` (super_admin only, `BookingSheet.js` nav link + `App.js` routing on `activePage === 'accounts'`): single month-picker, a Profit Summary panel (`BJ Earn (sum) + Govt Subsidy (sum) + Other Income (sum) − All Expenses (sum)`), expense/income entry forms + tables (inline edit, super_admin delete — mirrors `Maintenance.js`'s Phase 12b delete pattern), and 5 charts/tables: Maintenance per month and Vendor Rent (Owner Amt) per month and Govt Subsidy per month are line-chart trends over a trailing 6 months; Expenses by Category is a bar chart for the selected month only; Per-Vehicle Earn is a plain sorted table (not a chart — 57 vehicles is too many bars to read), descending by BJ Earn. "BJ Earn" and "Rent paid to vendor" are not new data — both reuse the exact Phase 15 formula via a new shared `src/utils/vendorRevenue.js` (`buildCreditByReg`, `buildMaintenanceByVehicleId`, `computeVendorRow`), extracted from `VendorPayouts.js` so the two pages don't duplicate the calculation — `VendorPayouts.js`'s own output is unchanged (pure refactor, numerically spot-checked identical before/after).
  - Post-ship fix (2026-11-17): Profit Summary was under-counting. `computeVendorRow()` subtracts GST (6% of Credit) and the vehicle's `parking_charge` from Credit *before* splitting the remainder by `owner_share_pct` into Owner Amt / BJ Earn — correct in that the vendor never gets a share of either, but that also meant neither amount was added back anywhere, so they silently fell out of the Profit formula even though both are money Banjara Ride keeps in full (GST collected from the customer, Parking charged against the vendor's vehicle — owner confirmed both go to Banjara Ride's own accounts, not split with the vendor). Fixed by summing `calc.gst`/`calc.parking` across `perVehicleRows` for the selected month (`gstSum`/`parkingSum`) and adding both into `profit` alongside `bjEarnSum`; Profit Summary panel grew from 4 cards (`br-grid-4`) to 6 (`br-grid-3`) to show GST Collected / Parking Collected as their own line items rather than folding them invisibly into BJ Earn.
- Next: Phase 6b — Employees admin page (hardcoded paidToOptions → DB-driven per centre)

## Key Files
- src/pages/Login.js — Email/password sign-in (signInWithPassword, inline error, no redirect — App.js handles routing)
- src/App.js — Session routing: loading → Login → BookingSheet or VehicleMaster (activePage state; super_admin only for VehicleMaster)
- src/pages/VehicleMaster.js — Vehicle admin: assign centres/rate groups, mark inactive, add registrations, add new vehicle types inline, manage rate cards. Reachable by all logged-in users as of Phase 14 (was super_admin-only) — staff get a reduced edit form (registration + active only) and no Add Vehicle / Rate Cards access
- src/pages/Maintenance.js — Vehicle maintenance/insurance/battery tracking (all users, group-shared RLS)
- src/pages/Dashboard.js — Analytics dashboard with Recharts (super_admin only)
- src/pages/VendorPayouts.js — Vendor revenue-sharing statement + vendor/vendor-vehicle management (super_admin only)
- src/pages/Accounts.js — Business-wide expenses/income, profit summary, trend charts (super_admin only; `expenses`/`income_records` are super_admin-only at the RLS level too, not just the page)
- src/utils/vendorRevenue.js — Shared BJ Earn / Owner Amt calculation, used by both VendorPayouts.js and Accounts.js
- src/data/options.js — All dropdown options including booking types, centreOptions, payment options
- src/utils/calculations.js — Auto-calculation logic (return datetime, rent, KM)
- src/pages/BookingSheet.js — Main booking form; accepts { session, profile } props
- src/supabaseClient.js — Supabase client setup (shared singleton — import everywhere, never create a second client)
- src/index.css — Responsive CSS classes (br-grid-N, br-page, br-header, br-form-card, br-filter, br-login-page, br-login-card, desktop-table, mobile-cards)
- public/manifest.json — PWA manifest
- public/service-worker.js — Network-first service worker (skips supabase.co calls)

## Auth Accounts
4 accounts, all @banjararide.com. Passwords are NOT stored in the repo or chat — owner manages them.
- admin@ — super_admin role, no centre (sees all data)
- sonagiri@ — staff, Sonagiri centre
- ranikamlapati@ — staff, Rani Kamlapati Station centre
- iiser@ — staff, IISER Bhouri centre

## Session / Profile Flow
- App.js fetches the logged-in user's profiles row: `select('*, centres(name)')` — embedded join gives `profile.centres.name`
- BookingSheet receives `profile.role` ('super_admin' or 'staff') and `profile.display_name`
- Header shows display_name + centre (staff) or display_name only (super_admin) + logout button
- Logout: `supabase.auth.signOut()` — onAuthStateChange in App.js redirects to Login automatically

## Supabase Tables

### centres
- id (SERIAL PK), name TEXT UNIQUE, is_franchise BOOLEAN NOT NULL DEFAULT false
- Rows: Sonagiri (1, company), Rani Kamlapati Station (2, company), IISER Bhouri (3, franchise=true)

### profiles
- id UUID PK (matches auth.users.id), display_name, role ('super_admin'/'staff'), centre_id FK → centres

### vehicle_types
- id, name, security_deposit, late_charge_per_hour
- rate_3hr through rate_3months (13 rate columns) — **DEPRECATED as of Phase 14**: still present, still selected by `loadVehiclesAndCentres()` as reference data, but no longer used for any actual rent/deposit calculation. Not dropped — a future phase may remove them once `vehicle_type_rates` is fully trusted.
- 22 rows (21 original + VEHICLE BHAURI)

### rate_groups (Phase 14)
- `id BIGINT PK`, `name TEXT UNIQUE NOT NULL`, `created_at`
- 2 rows: `Company Owned` (id 1), `IISER` (id 2)
- RLS: all authenticated can SELECT; super_admin can write (`super_admin_write` policy, `FOR ALL`)

### vehicle_type_rates (Phase 14)
- `id BIGINT PK`, `vehicle_type_id BIGINT FK → vehicle_types`, `rate_group_id BIGINT FK → rate_groups`, `security_deposit`, `late_charge_per_hour`, `rate_3hr` … `rate_3months` (13 columns, nullable — null = duration unavailable for this type/group)
- `UNIQUE (vehicle_type_id, rate_group_id)` — one rate card per combination
- **This is now the source of truth for all rent/deposit calculations** — `vehicle_types`' own rate columns are deprecated (see above)
- RLS: all authenticated can SELECT; super_admin can write

### vehicles (registrations)
- id, registration_number, vehicle_type_id FK → vehicle_types, centre_id FK → centres, active BOOL, **rate_group_id BIGINT FK → rate_groups NOT NULL (added Phase 14)**
- 58 rows (as of 2026-08-17): 53 at company centres (Sonagiri/Rani Kamlapati), 5 at IISER Bhouri (4 × VEHICLE BHAURI, 1 × Access 125 — MP04SQ7201, which has no IISER rate card yet)

### customers
- id (BIGSERIAL PK — surrogate), mobile TEXT, name TEXT, centre_id INT FK → centres (kept for reference only), created_at
- UNIQUE (mobile) — one customer globally per mobile number
- Upsert target: onConflict 'mobile', no centre_id in payload
- Lookup: .eq('mobile').maybeSingle() — no centre filter; RLS fully open to all authenticated

### maintenance_expenses / insurance_records / battery_records (Phase 11)
- All 3: `id BIGSERIAL PK`, `vehicle_id BIGINT NOT NULL FK → vehicles`, `centre_id BIGINT NOT NULL FK → centres`, `created_at TIMESTAMPTZ DEFAULT now()`. Append-only for staff (no UPDATE policy, no edit feature) — super_admin can delete (Phase 12b), staff cannot.
- `maintenance_expenses`: `expense_date DATE`, `expense_type TEXT` ('Fuel'/'Parts'/'Labour'/'Insurance'/'Battery'/'Other'), `amount NUMERIC`, `description TEXT` (optional)
- `insurance_records`: `last_renewed DATE`, `next_due DATE`, `notes TEXT` (optional). Latest-per-vehicle = row with max `created_at`.
- `battery_records`: `replaced_date DATE`, `next_due DATE` (optional, plain data field only — no badge/bell alert, unlike insurance), `notes TEXT` (optional)
- `centre_id` on insert = the vehicle's own `centre_id` (`selectedVehicle.centre_id`), same value for staff and super_admin — not the logged-in user's own centre

### bookings
- id (BIGINT PK, uses Date.now()), mobile, customer_name, booking_date, booking_time, booking_type
- centre (TEXT name), centre_id (INT FK → centres) NOT NULL
- expected_return, vehicle, vehicle_number, helmet, start_km
- rent_amount, security_deposit (added Phase 9, NUMERIC DEFAULT 0), delivery_charges, full_amount_received, cash, paid_to, mode_of_payment, credit_to, remarks
- status ('start'/'end'), actual_return, end_km, km_driven, helmet_returned
- extra_hours, extra_charge (= Extra Hours Charge in UI), extra_days, extra_days_charge (both added Phase 9, NUMERIC DEFAULT 0), final_rent, deduction, reason_for_deduction, damaged_fine
- refund_amount, refund_status, refund_by, created_at
- Legacy/unused: num_days, num_weeks (TEXT — predate centre restructure, not read or written by current code)

### vendors / vendor_vehicles (Phase 15)
- `vendors`: `id BIGINT GENERATED BY DEFAULT AS IDENTITY PK`, `name TEXT NOT NULL`, `phone TEXT`, `notes TEXT`, `created_at`. 15 rows (external owners; excludes Akash Thakur — 0 vehicles, reassigned to Anita Thakur).
- `vendor_vehicles`: `id BIGINT identity PK`, `vehicle_id BIGINT NOT NULL FK → vehicles`, `vendor_id BIGINT NOT NULL FK → vendors`, `owner_share_pct NUMERIC NOT NULL` (e.g. `0.5` = 50%), `parking_charge NUMERIC NOT NULL DEFAULT 1000`, `attached_date DATE` (nullable — seeded `NULL` for all 57 rows, no source data), `active BOOLEAN NOT NULL DEFAULT true`, `created_at`. `UNIQUE(vehicle_id)` — one vendor per vehicle at a time. 57 rows, one per vehicle on the vendor sheet including the 15 BanjaRide LLP (company-owned, `owner_share_pct = 0`) vehicles.
- Detaching a vehicle from a vendor = set `active = false`, not delete (no delete policy on either table).

### vendor_vehicle_rate_history (added 2026-12-08, post-Phase-15 fix)
- `id BIGINT identity PK`, `vendor_vehicle_id BIGINT NOT NULL FK → vendor_vehicles`, `owner_share_pct NUMERIC NOT NULL`, `parking_charge NUMERIC NOT NULL`, `effective_from DATE NOT NULL`, `created_at`. `UNIQUE (vendor_vehicle_id, effective_from)` (added 2026-12-11, supports the Monthly Rates grid's upsert) — a vehicle can still have many history rows over time, just at most one per calendar date.
- One row upserted per vehicle per Monthly Rates grid save on `VendorPayouts.js` (as of 2026-12-11 — previously inserted from the Vendor Vehicles edit form's now-removed "Effective From" field), dated to the first day of whichever month is selected on the page. Seeded with one baseline row per existing `vendor_vehicles` row at migration time, dated `2026-01-01`.
- Resolution: `resolveRate()` in `src/utils/vendorRevenue.js` picks the row with the latest `effective_from` on or before the month being calculated — this is what keeps a past month's Owner Amt/BJ Earn/Profit from changing when someone edits a vehicle's current parking charge or owner %. `vendor_vehicles.owner_share_pct`/`parking_charge` stay as the "current" cached values for display (Vendor Vehicles table, Add forms) — they are not what `computeVendorRow()` uses once history exists for a vehicle.

### expense_categories / expenses / income_records (Phase 16)
- `expense_categories`: `id BIGINT identity PK`, `name TEXT UNIQUE NOT NULL`, `created_at`. 8 seed rows (Sonagiri Operations, RKMP Operations, Tech/Application, Marketing, Loans and EMI, Damage & Lost, HR/Employee Salary, CA/GST/ITR Expenses), admin-extensible.
- `expenses`: `id BIGINT identity PK`, `category_id BIGINT NOT NULL FK → expense_categories`, `amount NUMERIC NOT NULL`, `expense_date DATE NOT NULL`, `description TEXT`, `created_at`. No `centre_id` (by design — category name encodes centre scope where relevant).
- `income_records`: `id BIGINT identity PK`, `income_type TEXT NOT NULL CHECK IN ('subsidy','other')`, `amount NUMERIC NOT NULL`, `income_date DATE NOT NULL`, `description TEXT`, `created_at`. No vehicle linkage (subsidy is a lump sum, not per-vehicle).
- `expenses`/`income_records` both support super_admin delete (`window.confirm()` then delete, no reload) — see RLS below for why this needed no extra DDL.

## RLS (live as of 2026-11-09)
- Helper functions: `public.get_my_centre_id()`, `public.is_super_admin()`, `public.is_franchise_user()` — security definer, stable, granted to authenticated only
- bookings: staff select/insert/update own centre only; super_admin all; anon blocked
- customers: all authenticated can read/write — global pool, one mobile = one customer across all centres; anon blocked
- vehicles: SELECT — company staff see all company-centre vehicles, franchise (IISER) see only own, super_admin all. INSERT/DELETE — super_admin only. UPDATE (Phase 14) — **two policies, OR'd together**: `vehicles_update_super_admin_only` (`is_super_admin()`, any row) and `vehicles_update_staff_own_centre` (`centre_id = get_my_centre_id()`, both USING and WITH CHECK — staff can update rows in their own centre, and the WITH CHECK stops them changing `centre_id` to a different centre; RLS cannot restrict *which columns* they touch, only which rows — the app UI is what limits staff to Registration Number + Active).
- vehicle_types + centres: all authenticated can select; super_admin can write
- rate_groups / vehicle_type_rates (Phase 14): all authenticated can select; super_admin can write (`FOR ALL`, covers insert/update/delete)
- profiles: each user sees own row; super_admin sees all; no writes via API (service role only)
- maintenance_expenses / insurance_records / battery_records (Phase 11): SELECT + INSERT mirror `vehicles`' group-sharing logic — company staff see/write all company-centre records regardless of which company centre logged them; franchise (IISER) staff see/write only their own centre; super_admin all. No UPDATE policy (no edit feature). DELETE (Phase 12b): `super_admin_delete` policy on all 3 tables, `USING (is_super_admin())` — staff cannot delete. No explicit anon-deny policy needed — RLS enabled + zero anon policies already default-denies, same as bookings/vehicles.
- vendors / vendor_vehicles / vendor_vehicle_rate_history (Phase 15, history table added 2026-12-08): all authenticated can select; super_admin can write (`FOR ALL`, covers insert/update/delete) — simple centre-agnostic policy, unlike the group-sharing pattern above, since vendor payouts aren't scoped by centre.
- expense_categories (Phase 16): normal pattern, all authenticated can select, super_admin can write — holds category names only, no amounts.
- expenses / income_records (Phase 16): **deliberately stricter than every other table in this app** — a single `FOR ALL USING (is_super_admin())` policy and no `read_all` policy at all, so staff cannot read this data even via a direct Supabase API call (not just hidden by the admin-only page). `FOR ALL` with only a `USING` clause (no separate `WITH CHECK` needed beyond matching) already covers DELETE, which is why adding super_admin delete to these tables required zero DDL change — only a UI button.

## Vehicles (22 types, rate groups now per (type, group) — see Phase 14)
Vehicle data is now loaded from the `vehicle_types` + `vehicles` + `vehicle_type_rates` + `rate_groups` Supabase tables at runtime, not from src/data/vehicles.js (that file still exists but is unused).
The rate table below reflects the original (pre-Phase-14) "Company Owned" rates, now living in `vehicle_type_rates`. IISER has its own separate rate cards for the 2 vehicle types it actually uses — VEHICLE BHAURI and Access 125 — both copied verbatim from their old `vehicle_types` rows; real IISER-specific pricing can be adjusted via Vehicle Master's Rate Cards section whenever needed.
Rate groups (deposit / late charge per hour):
- Lectrix EV: ₹800, ₹65/hr — no 3Hr option
- Jupiter BS6 / Activa 6G: ₹800, ₹65/hr
- Activa 5G: ₹800, ₹55/hr
- StarCityPlus / HF Delux: ₹800, ₹55/hr
- Dream Yuga / Splendor+ / TVS Sport / Shine BS4: ₹800, ₹55/hr
- Shine BS6 / Honda SP Old: ₹800, ₹65/hr
- Honda SP New / Pulsar 125 / Gixxer / Shine Digital: ₹800, ₹75/hr
- Access 125: ₹0, ₹70/hr — no security deposit
- Thunderbird: ₹1000, ₹110/hr
- CB 350 / Hunter 350 / Classic 350: ₹1500, ₹120/hr

## Booking Durations
3 Hr / 6 Hr / 12 Hr / 1 Day / 2 Days / 3 Days / 4 Days / 5 Days / 6 Days / 7 Days / 15 Days / 1 Month / 3 Months
Each is a fixed option with a fixed rate — no number picker needed.

## Booking Flow (Two-Phase)
### Phase 1 — Initial Booking (vehicle goes out)
- Vehicle Details section appears FIRST in the form (above Trip Details) — user selects vehicle before seeing Booking Duration
- Lectrix EV: 3 Hr option hidden (null rate in DB)
- Centre field: read-only pre-filled for staff; free dropdown for super_admin
- Centre field: removed for staff (form.centre still set via useEffect; header shows centre); super_admin has dropdown
- Vehicle dropdown: filtered to only types with `registrations.length > 0` — franchise staff (IISER, 0 vehicles) see empty dropdown; types appear automatically once vehicles are assigned in DB
- Vehicle Number: shows amber message "No registrations at this centre" if 0 registrations for selected type (safety-net)
- Mobile Number auto-fills Customer Name for returning customers (global lookup by mobile — no centre filter)
- Status set to 'start' on save

### Phase 2 — Close Booking (vehicle returned)
- Triggered by Close button (only on status='start' rows)
- Fields, in order: Actual Return Date/Time, Helmet Returned, End KM, KM Driven (auto),
  Extra Hours/Days (manual) + charges (auto), Total Extra Charge,
  Deduction, Reason for Deduction, Damage/Fine Description (conditional),
  Actual Rent (auto, **bold**, includes deduction — Phase 13), Refund Amount (auto, TARGET), Refund Status, Refund Cash / UPI / App Payment ₹ with individual Refund By dropdowns; refund match indicator
- Status set to 'end' on save

## Edit Behaviour
- Edit button always visible on every row
- For status='start': opens initial booking form pre-filled
- For status='end': opens BOTH initial form AND return details form pre-filled

## Delete Behaviour (Phase 9, super_admin only)
- Delete button visible only when `isOwner` (super_admin), on every row in both Today's Bookings and Active Bookings, desktop table and mobile cards
- `window.confirm()` before delete — no modal component
- `supabase.from('bookings').delete().eq('id', bookingId)` — customer record untouched
- On success: row removed from local `bookings`/`activeOutBookings` state immediately, no reload
- RLS policy `bookings_delete_super_admin_only` (`using (is_super_admin())`) already enforces this at the DB layer — the `isOwner` UI check is a convenience guard only

## Auto-Calculations
- Expected Return DateTime: Booking Date + Time + Duration hours (local timezone — use getFullYear/getMonth/getDate, NEVER toISOString)
- Full Amount Received: Rent + Security Deposit + Delivery Charges
- Extra Hours Charge: Extra Hours × vehicle.lateChargePerHour (from DB)
- Extra Days Charge: Extra Days × vehicle rate_1day (from DB)
- Total Extra Charge: Extra Hours Charge + Extra Days Charge
- Actual Rent: Base Rent + Total Extra Charge + Deduction (Phase 13 — deduction folded in; was a separate subtraction at the refund stage before)
- Refund Amount: Full Amount Received − Actual Rent
- KM Driven: End KM − Start KM
- **Phase 9:** Rent Amount, Security Deposit, Extra Hours Charge, Extra Days Charge, Total Extra Charge, Actual Rent, and Refund Amount are all editable (not readOnly). Each still auto-fills on its trigger event, but a manual edit is never silently overwritten — `recalculate()`/`recalculateFinal()` take a `triggerField` param and skip auto-setting whichever field the user just typed into. Downstream fields still recalculate from the edited value (e.g. editing Actual Rent recalculates Refund Amount).
- **Phase 13:** Deduction is manual-only (never auto-filled), so it needs no `triggerField` guard of its own — any trigger other than `'rentAmount'` already re-derives Actual Rent (now including deduction), which naturally fires on a deduction change too.

## Payment Rules
- Three payment fields: Cash ₹, UPI ₹, App Payment ₹ (any combination allowed)
- Full Amount Received = auto-calculated (Rent + Deposit + Delivery), editable — this is the TARGET
- Payment match indicator shows when any payment field is filled: green=match, amber=under, red=over
- Cash Paid To: shows when Cash > 0. Centre-scoped: IISER → Banjara Ride only; others → full staff list
- UPI Paid To: shows when UPI > 0. Same centre-scoped options
- Mode of Payment and Credit To: removed from UI (DB columns kept for historic data)
- Refund By (single): removed from UI (Phase 7b). DB column kept for historic data.
- Refund split: Refund Cash ₹ → Cash Refund By (when > 0) → Refund UPI ₹ → UPI Refund By (when > 0) → Refund App Payment ₹
- Refund match indicator: same green/amber/red logic as payment indicator, compares Refund Amount vs sum of split refund fields
- Staff list (Paid To / Refund By): Lokendra, Rizwan, Risabh Tiwari, Manish, Guard, Nazim, Amaan, Rajkumar, Banjara Ride
- Booking form has autoComplete="off"; Login form does NOT (allows browser to save centre passwords)

## Date Filter & Search
- Date filter at top: ‹ › navigation + date picker + Today button. Default = today.
- Search box: searches ALL bookings (all dates) by mobile number or vehicle number (partial match)
- Search and date filter are mutually exclusive
- RLS transparently scopes search results to staff's own centre — no app-level centre filter needed

## CSV Export (Phase 10, super_admin only)
- From/To date pickers + Export button in the filter bar, visible only for super_admin
- Independent Supabase query (`.gte('booking_date', from).lte('booking_date', to)`) — not limited to whatever's currently on screen
- Respects the centre switcher: "All Centres" exports every centre in range; a specific centre tab exports only that centre
- Every actively-used booking field (initial + close), one column each, raw values (not the merged/formatted strings the table displays) — includes legacy `mode_of_payment`/`credit_to`/`refund_by` since they hold real data on pre-Phase-7 bookings. Excludes `num_days`/`num_weeks` (confirmed empty, unused) and `centre_id` (redundant with `centre` name).
- CSV built with plain JS (`csvEscape`/`buildCSV`) and downloaded via `Blob` + temporary `<a download>` — no new dependency, no `.xlsx` library
- Empty date range shows an alert, does not download a broken file

## Return Reminders & Bell Icon
- Checks every 60 seconds for active bookings with expected return ≤ 15 min
- Yellow alert banner appears — has ✕ dismiss button. Dismissed per-booking via ref.
- 🔔 Bell icon in header: red badge count for urgent returns. Click opens dropdown of all active bookings today sorted by expected return time. Overdue = red, due soon = amber.

## Responsive UI & PWA
- CSS classes in src/index.css handle responsive layout (not inline styles)
- Tablet (≤768px): 4/3-col grids → 2-col, header stacks, filter bar stacks
- Phone (≤480px): all grids → 1-col, bookings shown as cards instead of wide table
- Mobile card view: .mobile-cards shown, .desktop-table hidden at ≤768px
- PWA: installable via browser "Add to Home Screen" on Android (Chrome) and iPhone (Safari)

## Code Minimisation — Ponytail (lazy senior dev mode)

Before writing any code, stop at the first rung that holds:

1. Does this need to be built at all? (YAGNI)
2. Does it already exist in this codebase? Reuse the helper, util, or pattern that's already here.
3. Does the standard library already do this? Use it.
4. Does a native platform/React/Supabase feature cover it? Use it.
5. Does an already-installed dependency solve it? Use it.
6. Can this be one line? Make it one line.
7. Only then: write the minimum code that works.

The ladder runs **after** understanding the problem — read the task and trace the real flow end to end, then climb.

Rules:
- No abstractions that weren't explicitly requested.
- No new dependency if it can be avoided.
- No boilerplate nobody asked for.
- Deletion over addition. Boring over clever. Fewest files possible.
- Shortest working diff wins, but only once you understand the problem.
- Question complex requests: "Do you actually need X, or does Y cover it?"

Not lazy about: input validation at trust boundaries, error handling that prevents data loss, security, accessibility, anything explicitly requested.

---

## CI Build Check
`.github/workflows/build.yml` runs `npm ci && npm run build` on every push to `main` and every PR into it — catches a broken build (Vercel treats ESLint warnings as build errors) automatically, independent of who's pushing. Pinned to `node-version: 24` (not 20 — 20's bundled npm failed `npm ci` against the committed lock file despite the lock file being genuinely valid; every run failed from the workflow's first commit until this was caught and fixed, 2026-11-10). **After adding or changing this workflow, verify the actual run result with `gh run watch` — don't assume it passed.**

## Development Approach
- Requirements first, then build — step by step, one feature at a time
- Owner reviews specs before building; approves each migration step individually
- Always use local date components (never toISOString) for IST timezone correctness
- When adding new table columns, also update the mobile card view
- New layout sections use className from index.css, not inline style
- RLS + login code must always ship atomically — never enable RLS without a login page deployed
- Never commit .mcp.json or .claude/settings.json (contain Supabase access token)
- Passwords for auth accounts must never appear in chat, spec files, commit messages, or any repo file
