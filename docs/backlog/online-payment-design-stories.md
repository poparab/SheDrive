# Online card payment — design stories

> In ADO, area SheDrive\Design Team, tag Online payment: #8340, #8341, #8343, #8345. Everything is in the Description; Acceptance Criteria is empty.
> 2026-12-22: merged from seven to four (#8339 → #8340, #8342 → #8341, #8344 → #8345, set to Removed). Every preview link opens its state directly.
> Figma check (2026-12-13): no card-payment frame exists, so every screen below is new design work.
> Dev stories: rider #8016–#8019, #8330–#8332; driver #8020, #8333; API #8021–#8025, #8334–#8337; admin #8026, #8027, #8338.

---

## [Rider] Payment Method and Home — cards, Pay with and the card hold — #8340
**Design Feature:** #1844

Change to Payment Method & Outstanding Fees (#3974) and Rider Home (#1518). Dev: #8016, #8017, #8330, #8332.

### Sections
- **Payment Method**: card rows under Cash (brand, •••• 4242, expiry, Remove, Default / Expired badges), Add card (hidden at 3) and its provider form, Remove confirmation
- **Unpaid card charge** row in Fee History, counted in Outstanding Fees
- **Home**: Pay with row under the estimate with Change and its sheet; hold note on a card (“We'll hold EGP 66 on your card…”); Request Ride while reserving
- **Home result sheets**: card declined · confirm with your bank · card payment unavailable

### States
- No cards · 1 card · 3 cards · card payment off (Cash only, no Change)
- Card refused on the add sheet
- Toasts: card added, card removed, can't remove during a trip

### Preview Links
- [Card refused](https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/payments.html?card=declined)
- [Unpaid card charge](https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/payments.html?fees=card-unpaid)
- [Card declined](https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/home.html?state=fare&hold=declined)
- [Confirm with your bank](https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/home.html?state=fare&hold=verify)

---

## [Rider] Trip screens and Trip Completed — pay cash instead, cancel, paid by card — #8341
**Design Feature:** #1846

Change to Finding Driver (#1690), Cancel Trip (#1852), Trip Complete (#1693) and Trip History detail (#1694). Cash versions unchanged. Dev: #8018, #8019, #8330, #8331.

### Sections
- **Payment chip** next to the fare; **Pay cash instead** button (card trips, after acceptance) and its sheet: Pay cash / Keep card
- **Card lines** on the Cancel sheet (hold released, or fee charged) and on No Driver Found
- **Trip Completed**: Paid with line and “Card” tile, then one line: amount released · extra charged · couldn't charge (warning) · confirming (spinner)
- **Trip Details**: Payment method row “Card · Visa •••• 4242”
- **Toasts**: switched to cash · too late · fee charged · fee couldn't be charged

### States
- Card trip · after switching (chip Cash, no button)
- Cancel free · with a fee · no driver found
- Part released · whole hold charged · extra charged · extra failed · whole charge failed (no Paid with line) · confirming

### Preview Links
- [Pay cash instead](https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/active-trip.html?pay=card&sheet=pay-cash)
- [Cancel with a fee](https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/active-trip.html?pay=card&state=arrived&sheet=cancel)
- [Couldn't charge](https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/trip-complete.html?pay=card&charge=extra-failed)
- [Confirming](https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/trip-complete.html?pay=card&charge=pending)

---

## [Driver] Payment badge, Paid by card and rider switched to cash — #8343
**Design Feature:** #1840

Change to New Request (#1704), trip screens (#1706, #1709) and Cash Collection (#3981). Dev: #8020, #8333.

### Sections
- **Payment badge**: Cash or “Card — paid in the app”
- **Paid by card** end screen: don't collect cash, fare paid in the app, net earnings, Done; with a rider fee, the breakdown
- **Rider switched to cash** message; badge turns Cash, trip ends on the cash screen
- **Trip Details**: Payment method “Card”

### States
- Cash (unchanged) · card · card with rider fee · switched to cash

### Preview Links
- [New Request, card](https://shedrive-web.abdelrahman-arcorp.workers.dev/driver/request.html?pay=card&state=push)
- [Rider switched to cash](https://shedrive-web.abdelrahman-arcorp.workers.dev/driver/trip.html?pay=card&switched)
- [Paid by card](https://shedrive-web.abdelrahman-arcorp.workers.dev/driver/cash-collection.html?pay=card)
- [Paid by card, rider fee](https://shedrive-web.abdelrahman-arcorp.workers.dev/driver/cash-collection.html?pay=card&riderfee=20)

---

## [Admin] Card payment setting, trip Payment panel and unpaid card charge — #8345
**Design Feature:** #2854

Change to Global policies Finance tab (#6269), Trip detail (#2863) and rider balance detail (#5638). Dev: #8026, #8027, #8338.

### Sections
- **Finance tab**: Card payment switch and Hold buffer (%) with helpers and errors, in the tab's approval flow (Before → After on the request page)
- **Payment panel** on trip detail: Method, Card, Held by, Status, Held / Charged / Released with times
- **Extra rows**: Extra charged (or “Charge failed · time”), Added to rider balance; switched to cash shows “Switched from Visa •••• 4242 during the trip”
- **Rider balance**: “Unpaid card charge” entry linking to its trip

### States
- Finance tab: editable (Financial lead) · read-only · locked while a request is pending
- Trip: cash · on hold · charged · released · fee charged · extra charged · unpaid · switched to cash

### Preview Links
- [Finance tab](https://shedrive-web.abdelrahman-arcorp.workers.dev/admin-v2/pricing-policies.html?as=fin_lead&tab=finance)
- [Trip, unpaid](https://shedrive-web.abdelrahman-arcorp.workers.dev/admin-v2/trip-detail.html?id=TRP-24133)
- [Trip, switched to cash](https://shedrive-web.abdelrahman-arcorp.workers.dev/admin-v2/trip-detail.html?id=TRP-24024)
- [Rider balance](https://shedrive-web.abdelrahman-arcorp.workers.dev/admin-v2/rider-balance-details.html?id=1025)

---
