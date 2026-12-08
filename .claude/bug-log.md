# Banjara Ride — Bug Log

All known bugs, root causes, fixes, and flow impact. Updated as bugs are found and fixed.

---

## BUG-001 — Date showing previous day in morning (IST timezone)

**Status:** Fixed  
**Found:** 2026-07-08  
**File:** `src/utils/calculations.js`

### What happened
Booking date and expected return datetime showed the previous day's date when used before ~5:30 AM IST.

### Root cause
`toISOString()` converts the local time to UTC before formatting. India is UTC+5:30, so before 5:30 AM IST, `new Date().toISOString()` returns yesterday's date in UTC.

### Fix
Replaced all date formatting with local date components:
```js
// Before (wrong)
new Date().toISOString().split('T')[0]

// After (correct)
`${d.getFullYear()}-${(d.getMonth()+1).toString().padStart(2,'0')}-${d.getDate().toString().padStart(2,'0')}`
```

### Why it occurred
`toISOString()` is the most common JavaScript date-to-string method and looks correct until tested across midnight in a non-UTC timezone.

### Flow impact
None — purely a display/storage fix. All date values now correctly reflect IST. No data migration needed (historic bookings stored dates at the time they were entered, which was already the correct date from the user's perspective).

---

## BUG-002 — Full Amount Received excluded Delivery Charges

**Status:** Fixed  
**Found:** 2026-07-08  
**File:** `src/pages/BookingSheet.js`

### What happened
Full Amount Received was calculated as `Rent + Security Deposit`, leaving out Delivery Charges. Staff were collecting the correct amount from customers but the system showed a lower figure.

### Root cause
Delivery Charges was added as a field after the Full Amount formula was written. The formula was not updated.

### Fix
```js
// Before
fullAmount = rent + securityDeposit

// After
fullAmount = rent + securityDeposit + deliveryCharges
```
Delivery charge field change now triggers a recalculation of Full Amount.

### Why it occurred
Field added incrementally without auditing all dependent calculations.

### Flow impact
Full Amount Received now matches what is actually collected. Refund Amount (derived from Full Amount) is also now correct.

---

## BUG-003 — Booking Duration reset silently when vehicle changed

**Status:** Fixed (UX prevention)  
**Found:** 2026-07-08  
**File:** `src/pages/BookingSheet.js`

### What happened
If a user selected a Booking Duration first, then changed the Vehicle, the duration would reset silently (because some durations like "3 Hr" are not available for Lectrix EV). User had no feedback that their selection was lost.

### Root cause
Vehicle change resets `bookingType` in `handleChange`. If the user had already picked a duration, it was wiped with no warning.

### Fix
Disabled Booking Duration dropdown until a vehicle is selected. Placeholder text reads "Select vehicle first". Vehicle Details section moved above Trip Details so the user reaches Vehicle first naturally.

### Why it occurred
Form fields were added in logical grouping order, not in user interaction order.

### Flow impact
Users must now select vehicle before duration. This is the correct flow — duration options depend on the vehicle type (Lectrix EV has no 3 Hr rate).

---

## BUG-004 — IISER staff could see all 18 vehicle types in dropdown

**Status:** Fixed  
**Found:** 2026-07-16  
**File:** `src/pages/BookingSheet.js`

### What happened
IISER Bhouri staff could see all 18 vehicle types in the Vehicle dropdown, even though IISER had 0 vehicles assigned to it.

### Root cause
`vehicle_types` is shared reference data with no RLS centre filter. The code loaded all types separately from registrations, then merged them. The dropdown rendered all types without checking if any registrations existed.

### Fix
```js
// Before
vehicles.map(v => <option key={v.id}>{v.type}</option>)

// After
vehicles.filter(v => v.registrations.length > 0).map(v => <option key={v.id}>{v.type}</option>)
```

### Why it occurred
RLS correctly blocked IISER from seeing company-owned vehicle *registrations*, but `vehicle_types` was intentionally open (shared metadata). The filter between "types with registrations" and "types without" was missing in the UI layer.

### Flow impact
IISER staff now see an empty vehicle dropdown (correct — no vehicles assigned yet). Vehicle types appear automatically the moment a registration is assigned via Vehicle Master — no code change needed. Company centre staff unaffected.

---

## BUG-005 — Centre filter tab applied with 1-click delay

**Status:** Fixed  
**Found:** 2026-07-16  
**File:** `src/pages/BookingSheet.js`

### What happened
When super_admin clicked a centre tab, the booking list did not update to that centre immediately. It updated only on the *next* action (e.g. next tab click or date change).

### Root cause
Classic React async state closure issue:
```js
// Wrong — loadBookings reads the OLD centreFilter from its closure
setCentreFilter(val);
loadBookings(filterDate); // still sees old centreFilter
```
`setCentreFilter` schedules a re-render; `loadBookings` runs immediately and reads the pre-update value.

### Fix
Pass the new value explicitly as a parameter instead of relying on state:
```js
// Correct
setCentreFilter(val);
loadBookings(filterDate, val); // val passed directly, no closure dependency
```
Both `loadBookings(date, cf = centreFilter)` and `handleSearch(cf = centreFilter)` accept an explicit `cf` parameter with the current state as default — so all existing call sites work unchanged.

### Why it occurred
React state updates are batched and asynchronous. Reading state immediately after setting it in the same synchronous block always gives the old value.

### Flow impact
None. Tab click now immediately loads the correct centre's bookings. Default parameter means all other `loadBookings()` calls (date nav, search clear, page load) continue to use `centreFilter` state as normal.

---

## BUG-006 — super_admin header showed centre name incorrectly

**Status:** Fixed  
**Found:** 2026-07-16  
**File:** `src/pages/BookingSheet.js`

### What happened
The header identity line was supposed to show `display_name · centre` for staff and `display_name` only for super_admin. Instead, super_admin also saw a centre name (or "undefined").

### Root cause
```js
// Wrong — 'owner' is never a role value in the DB
{profile.role !== 'owner' && <span> · {profile.centres?.name}</span>}

// The actual role value is 'super_admin', so this condition was always true
```

### Fix
```js
// Correct — isOwner is already defined as profile.role === 'super_admin'
{!isOwner && <span> · {profile.centres?.name}</span>}
```

### Why it occurred
The role was originally named `owner` during design but was set to `super_admin` when the DB was created. The header condition was written with the old name and never caught because `profile.centres` is null for super_admin, so it showed "undefined" rather than crashing.

### Flow impact
Visual only. Staff header unchanged. Super_admin header now correctly shows display_name with no centre suffix.

---

## BUG-007 — New customer save fails with NOT NULL constraint on centre_id

**Status:** Fixed  
**Found:** 2026-07-18  
**File:** `src/pages/BookingSheet.js`

### What happened
Saving a booking for a **new customer** (mobile number not seen before) failed with:
> `Failed to save customer: null value in column "centre_id" of relation "customers" violates not-null constraint`

Bookings for returning customers (mobile already in DB) worked fine.

### Root cause
The customer upsert payload did not include `centre_id`:
```js
supabase.from('customers').upsert(
  { mobile: form.mobileNumber, name: form.customerName },
  { onConflict: 'mobile' }
)
```
When this is a new mobile number, Supabase runs an INSERT. The `customers` table has `centre_id NOT NULL`, so the insert is rejected. On conflict (existing customer), Supabase runs an UPDATE — which doesn't touch unspecified columns, so it succeeded.

### Fix
```js
supabase.from('customers').upsert(
  { mobile: form.mobileNumber, name: form.customerName, centre_id: centreId },
  { onConflict: 'mobile' }
)
```
`centreId` was already computed on the line directly above the upsert.

### Why it occurred
During Phase 5a (customer globalisation), the upsert was redesigned to remove per-centre filtering. The intent was correct (customers are global by mobile), but the `centre_id NOT NULL` DB constraint was not relaxed, and `centre_id` was silently dropped from the payload.

### Flow impact
New customers can now be saved. For returning customers (conflict on mobile), `centre_id` is now overwritten to the current booking's centre — this is acceptable since `centre_id` on the customers table is kept for reference only and is not used in any RLS policy or business logic calculation.

---

---

## BUG-008 — Blank page when closing a booking from Active Bookings section

**Status:** Fixed  
**Found:** 2026-07-21  
**File:** `src/pages/BookingSheet.js`

### What happened
Clicking the Close button on any row in the Active Bookings card navigated to a completely blank page — only the header was visible. No form appeared.

### Root cause
`returningBooking` was derived as:
```js
const returningBooking = bookings.find(b => b.id === returningId);
```
`bookings` state holds only today's date-filtered bookings. Active Bookings (previous-day `status='start'`) are stored in a separate `activeOutBookings` state. So `returningBooking` resolved to `undefined` for any booking from the Active Bookings section.

Two things happened simultaneously:
1. `startReturn(booking)` set `returningId` → making `formOpen = true` → hiding the filter bar and all booking sections
2. The Close Booking form gate `{returningBooking && ...}` evaluated to `false` → form did not render

Result: everything hidden, nothing rendered → blank page.

### Fix
```js
// Before
const returningBooking = bookings.find(b => b.id === returningId);

// After
const returningBooking = bookings.find(b => b.id === returningId)
  || activeOutBookings.find(b => b.id === returningId);
```

### Why it occurred
Phase 8b introduced `activeOutBookings` as a separate state alongside `bookings`. The `returningBooking` lookup was not updated to search both. The bug only manifests when closing from the Active Bookings section; closing from Today's Bookings was unaffected.

### Flow impact
Close Booking form now opens correctly for bookings from both Today's Bookings and Active Bookings. After closing, the booking is removed from `activeOutBookings` via filter and the form is dismissed.

---

## BUG-009 — Editing a booking from Active Bookings doesn't update the displayed row

**Status:** Fixed
**Found:** 2026-07-29
**File:** `src/pages/BookingSheet.js`

### What happened
Editing a booking that appears in the Active Bookings section (a previous-day `status='start'` booking) saved correctly to the DB, but the row shown in Active Bookings still displayed the old, pre-edit values until a full page reload.

### Root cause
`handleSubmit`'s update branch only patched the `bookings` state:
```js
setBookings(prev => prev.map(b => b.id === editingId ? data : b));
```
A booking from Active Bookings lives in `activeOutBookings`, not `bookings` (`bookings` is scoped to the selected date filter, which defaults to today; Active Bookings are from previous days). The `.map()` over `bookings` found no matching id and was a no-op, so `activeOutBookings` never got the fresh `data` returned by the update.

Same root cause class as BUG-008 (Phase 8b introduced a second booking-list state; a code path that only touches `bookings` silently misses rows that live in `activeOutBookings`), but on the edit-save path this time instead of the close path.

### Fix
```js
setBookings(prev => prev.map(b => b.id === editingId ? data : b));
setActiveOutBookings(prev => prev.map(b => b.id === editingId ? data : b));
```
Both state arrays are updated on every save; `.map()` is a no-op on whichever array doesn't contain the edited id, so this is safe to call unconditionally regardless of which section the booking came from.

### Why it occurred
Same lesson as BUG-008: any code path that mutates a booking by id must update **both** `bookings` and `activeOutBookings`, not just one. `handleFinalSubmit` (close booking) already did this correctly; `handleSubmit` (plain edit) did not.

### Flow impact
Editing a booking from Active Bookings now updates the displayed row immediately, matching the existing behavior for edits from Today's Bookings.

---

## BUG-010 — Creating a new vehicle type fails with NOT NULL violation

**Status:** Fixed
**Found:** 2026-08-17
**File:** `src/pages/VehicleMaster.js`

### What happened
Saving a new vehicle type via either the Add Vehicle form's "+ Add new type..." flow or the Rate Cards "+ Add new type..." flow failed with:
> `null value in column "late_charge_per_hour" of relation "vehicle_types" violates not-null constraint`

### Root cause
Phase 14 made `vehicle_type_rates` the real source of truth for rates, and marked `vehicle_types.security_deposit`/`late_charge_per_hour`/rate columns as deprecated reference-only data. The Phase 14 rewrite of both new-type insert flows followed that framing literally and only sent `name` to the `vehicle_types` insert — but the live DB columns were never relaxed, so `security_deposit`/`late_charge_per_hour` are still `NOT NULL`.

### Fix
Both insert flows now also populate `security_deposit`/`late_charge_per_hour` on the `vehicle_types` insert, using the same values entered for the real `vehicle_type_rates` card.

### Why it occurred
"Deprecated, kept as reference" was read as "no longer constrained" without checking the live column definition. Been broken in the Add Vehicle form since the Phase 14 push itself — nobody had tried adding a new type through the UI until this bug surfaced it, 3 weeks later.

### Flow impact
New vehicle type creation now works via both entry points. No data correction needed — the bug blocked the insert entirely, so no bad rows exist.

---

## BUG-011 — Booking form blanks to a white screen on selecting a vehicle

**Status:** Fixed
**Found:** 2026-08-17
**File:** `src/pages/BookingSheet.js`

### What happened
Selecting a vehicle (immediately for single-registration types; on picking the registration for multi-registration types) blanked the entire booking page to white, with no visible error in the UI.

### Root cause
`RATE_COLUMN_TO_LABEL` was declared with `const` partway through the component body (~line 217), but `rateCardToVehicle()` — called from a derived `const` near the top of the component (~line 202), which runs on every render — reads that object whenever a valid rate card is found. A classic temporal-dead-zone `ReferenceError`: the binding exists (hoisted to the top of the function's scope) but is uninitialized at the point it's read, since the component hadn't reached its declaration line yet in that render pass.

This broke virtually every real vehicle+registration selection that resolved to a valid rate card — live since the Phase 14 push itself (same day), undetected until the owner tested live and reported it with the browser console error.

### Fix
Moved `RATE_COLUMN_TO_LABEL` to module scope, above the component — it's a static mapping, not per-render state, so it never needed to live inside the component body.

### Why it occurred
Diagnosed by matching the exact minified production bundle hash from the pasted console stack trace to a local `npm run build` (identical hash confirms identical source), then resolving the minified stack trace lines back to real source locations using the build's own `.js.map` file. Worth reusing this technique any time a user pastes a minified browser error — there's no direct browser/DevTools access in this environment otherwise.

### Flow impact
Booking creation/editing works normally again for every vehicle type. No data was affected — this was a pure render crash, nothing was ever saved incorrectly as a result.

---

## BUG-012 — Vendor Payouts statement table hides a row and overlaps on scroll

**Status:** Fixed
**Found:** 2026-08-31
**File:** `src/pages/VendorPayouts.js`

### What happened
The statement table appeared to be missing a vendor's first vehicle row (only the subtotal row showed), and the header visibly overlapped table content when scrolling.

### Root cause
The table reused the `.desktop-table` CSS class's sticky-header rules (`src/index.css`), which are built specifically for `BookingSheet.js`'s two-row `<thead>` — a `:first-child` row sticky at `top:0` and a `:last-child` row sticky at `top:40px`. `VendorPayouts.js`'s table has only one header row, so both selectors matched the same `<tr>`, and the later rule (`top:40px`) won — pushing the single header down 40px and visually covering whatever row sat directly beneath it.

### Fix
Restructured into one bordered card per vendor (name + Owner/BJ Earn subtotal in the card header, a small `overflowX:auto` table of that vendor's vehicles underneath) instead of one flat table with interleaved subtotal rows. No sticky header needed at all with this shape.

### Why it occurred
`.desktop-table`'s sticky-header CSS is not a generic "nice scrollable table" utility — it's coupled to one specific page's header shape. Any new page needing a scrollable table with a single header row should use plain `overflowX:auto` instead (as `VehicleMaster.js` already did, and `VendorPayouts.js` now does) — this is now called out directly in `CLAUDE.md`/`CLAUDE_HANDOFF.md` to prevent a repeat.

### Flow impact
Visual only — no data was ever actually missing, it was hidden under the mispositioned header. All vendor rows display correctly now.

---

## BUG-013 — Profit Summary showed a falsely negative figure for high-volume months

**Status:** Fixed
**Found:** 2026-11-10
**File:** `src/pages/Accounts.js`

### What happened
The owner reported October's Profit figure showing negative, despite October having real, substantial bookings (849 closed bookings, ₹486,212 total rent).

### Root cause
`loadAll()` fetched one 6-month trailing window of `bookings`/`maintenance_expenses` (needed for the 3 trend charts) and reused that same array — filtered client-side down to the selected month — for the Profit Summary panel and Per Vehicle Earn table too. At this business's booking volume (~800-900 closed bookings a month), a 6-month window comfortably exceeds Supabase's default 1000-row response cap per request (confirmed: 2645 rows fell in the May–October window). The request silently returns a truncated subset rather than erroring, so whichever months lost out in that truncation showed under-counted credit — deflating BJ Earn enough to flip October's Profit negative even though the real underlying numbers were strongly positive.

### Fix
The Profit panel and Per Vehicle Earn table now run a dedicated single-month query for `bookings`/`maintenance_expenses` (same safe pattern `VendorPayouts.js` already used — a single month's volume is comfortably under the row cap). The wider 6-month window fetch is kept only for the 3 trend charts (lower stakes than the Profit figure itself), with an explicit `.limit(10000)` added as a safety margin against the same truncation risk as booking volume keeps growing.

### Why it occurred
Supabase/PostgREST silently caps `.select()` results at 1000 rows by default instead of erroring — a well-known but easy-to-miss gotcha. The bug was introduced by reusing one fetch for two purposes with very different accuracy requirements (an approximate trend line vs. an exact financial total) without considering that the larger one could silently drop data for the smaller one.

### Flow impact
Profit, BJ Earn, and Per Vehicle Earn are now accurate for every month regardless of booking volume. Trend charts still carry the same (now explicitly bounded, currently generous) row-cap risk as the business's booking volume grows further — revisit the `.limit(10000)` ceiling if it's ever approached.

---

## BUG-014 — Profit Summary silently dropped GST and Parking charges collected

**Status:** Fixed
**Found:** 2026-11-17
**File:** `src/pages/Accounts.js`

### What happened
Owner flagged that Parking charges and the 6% GST on Credit belong entirely to Banjara Ride's own accounts — they're never shared with the vendor — and asked whether the Profit Summary actually accounted for that money.

### Root cause
`computeVendorRow()` (`src/utils/vendorRevenue.js`) subtracts GST and the vehicle's `parking_charge` from Credit *before* splitting the remainder by `owner_share_pct` into Owner Amt / BJ Earn. That correctly keeps the vendor from getting any share of either amount, but it also meant neither amount was ever added back into anything — `profit` was computed as `bjEarnSum + subsidySumThisMonth + otherSumThisMonth − expensesSum`, which only reflects the post-split company share (BJ Earn) and silently excludes the GST and Parking money collected, even though that cash sits in Banjara Ride's own accounts.

### Fix
Added `gstSum`/`parkingSum` — each a sum of `calc.gst`/`calc.parking` across `perVehicleRows` for the selected month — and included both in `profit`. Also surfaced them as their own cards ("GST Collected", "Parking Collected") in the Profit Summary panel (grew from 4 cards/`br-grid-4` to 6/`br-grid-3`) rather than folding them invisibly into the BJ Earn figure.

### Why it occurred
The GST/Parking deduction step was written correctly for the Owner/Vendor split (Phase 15) but the Profit formula (Phase 16) was written assuming BJ Earn alone represented "the company's share" of the vehicle's revenue — missing that GST and Parking are also fully the company's money, just accounted for outside the split rather than inside it.

### Flow impact
Profit on the Accounts page now includes GST and Parking collected across all vendor-attached vehicles for the selected month, in addition to BJ Earn, Subsidy, and Other Income. `VendorPayouts.js`'s own per-vehicle statement is unchanged — it already showed GST and Parking as line items per vehicle; this fix only changes how the company-wide Profit *total* on the Accounts page is built.

---

## BUG-015 — Editing a vehicle's parking charge or owner % retroactively changed past months' figures

**Status:** Fixed
**Found:** 2026-12-08 (reported by team)
**Files:** `src/utils/vendorRevenue.js`, `src/pages/VendorPayouts.js`, `src/pages/Accounts.js`

### What happened
Team reported that changing a vehicle's parking charge or owner-share % also changed already-closed past months' Owner Amt / BJ Earn / Profit figures — not just the current/future ones intended.

### Root cause
`computeVendorRow()` read `vv.parking_charge`/`vv.owner_share_pct` straight off the `vendor_vehicles` row every time it was called, for any month — there was no record of what those values used to be. Every other input to the formula is naturally month-scoped (Credit and Maintenance are queried fresh per month by date; GST is just a fixed 6% derived from Credit; Deduction is already baked into Credit at booking-close time), but parking charge and owner % were plain "current settings" with no history, so a today's-date edit reached backward into every past month's recomputation too.

### Fix
Added `vendor_vehicle_rate_history` (`vendor_vehicle_id`, `owner_share_pct`, `parking_charge`, `effective_from DATE`) — one row per rate change, seeded with a `2026-01-01`-dated baseline row per existing `vendor_vehicles` row so the migration itself changed nothing on screen. `computeVendorRow()` gained an optional 4th `rate` param; new `resolveRate(rateHistory, asOfDate)` picks the latest history row with `effective_from` on or before the month being calculated. `VendorPayouts.js`'s statement and `Accounts.js`'s Profit/Per-Vehicle-Earn table (for the selected month) and vendor-rent trend chart (independently, per trend month) now resolve rates this way. The Vendor Vehicles edit form gained an "Effective From" date field (default today); saving inserts a new history row dated from it, alongside the existing `vendor_vehicles` UPDATE (kept as the "current" cached display value).

### Why it occurred
Phase 15 modeled parking charge and owner % as simple mutable settings, the same shape as e.g. a vendor's phone number — reasonable for most fields, but wrong for anything that feeds a financial calculation across multiple months. The bug only surfaced once someone actually edited a live vehicle's rate after real booking history existed under the old rate.

### Flow impact
Past months' statements and Profit figures are now stable once closed, regardless of later vehicle-setting edits. A backdated "Effective From" also doubles as a way to deliberately correct a past month's rate, though that wasn't the primary ask. `VendorPayouts.js`'s Vendor Vehicles table gained an "Effective From" column (input only, no change to the read-only display columns).

---

*Last updated: 2026-12-08*
