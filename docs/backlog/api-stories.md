# SheDrive — API Stories
> Canonical backlog for all [API] stories. Organized by sprint and feature.
> Last updated: 2026-12-20 (#8021–#8025 rewritten scenario-led; online card payment edge cases #8334–#8337: charge above the hold, failed or late charge, switch to cash, driver told of the switch, bank verification and provider unavailable)
> Stories with changes from original are marked ✏️ | New stories marked 🆕

---

## Sprint 1

### Feature 4 — Authentication API (Shared — Rider & Driver)

---

## [API] #1621 — User registers with OTP verification ✏️
**Feature:** Feature 4 — Authentication API | **Sprint:** 1

**Description:** As a developer, I want the registration endpoint to verify the submitted OTP and create a new user account with the submitted identity details so that riders and drivers can register securely without a password, receiving a session token and their role on success so the mobile app can route each user type to the correct starting screen.

This registration endpoint is shared by the rider and driver apps. Rider registrations (#1545) submit phone, OTP, and full name only. Driver registrations (#1569) additionally submit a date of birth (age ≥ 18), a 14-digit National ID, and a background-check consent flag, all stored on the driver's profile. Identity fields beyond full name are required for driver registrations and are not expected for rider registrations.

**Scenario 1 — Successful registration creates account and returns session token**
- Given a valid phone, a correct and unexpired OTP, and a valid full name are submitted
- When the endpoint processes the request
- Then a new user account is created with the provided phone and name
- And a session token is returned that is accepted by #1619
- And the response includes the user’s role (rider or driver)
- And the OTP record is consumed and cannot be reused

**Scenario 2 — Phone number already registered auto-logs the user in**
- Given a phone number that is already linked to an existing account is submitted
- When the endpoint processes the request
- Then a user_registered status is returned indicating the number is already registered
- And no duplicate account is created
- And the user is auto logged in with a session token for the existing account

**Scenario 3 — Expired OTP is rejected**
- Given a valid phone and a correct OTP that has passed its 5-minute expiry window
- When the endpoint processes the request
- Then a validation error is returned: OTP has expired, a new code must be requested via #1620
- And no account is created

**Scenario 4 — Wrong OTP increments attempt counter**
- Given a valid phone and an incorrect OTP are submitted
- When the endpoint processes the request
- Then a validation error is returned: OTP is incorrect
- And the wrong-attempt counter for that OTP is incremented by 1

**Scenario 5 — OTP exhausted after 3 wrong attempts**
- Given a phone’s OTP has already accumulated 3 consecutive wrong attempts
- When another registration attempt is made for that phone
- Then an error is returned indicating the code is invalidated and a new one must be requested via #1620
- And no account is created
- And when the user requests a new OTP via #1620 (resend), the new OTP starts with a fresh wrong-attempt counter of 0

**Scenario 6 — Full name validation rules are enforced**
- Given a name containing fewer than 2 characters, more than 50 characters, or containing digits or special characters (e.g. "Fatma2" or "Nadia@")
- When the endpoint processes the request
- Then a validation error is returned identifying the name field and the rule violated
- And the account is not created

**Scenario 7 — Missing or malformed payload fields are rejected**
- Given a request with a missing phone, an OTP that is not 6 digits, or an absent name field
- When the endpoint processes the request
- Then a validation error is returned listing each failing field
- And no account is created

**Scenario 8 — Driver registration response signals onboarding routing**
- Given a driver successfully registers via this endpoint
- When the response is returned
- Then the role field in the response is "driver"
- And the mobile app uses this to route the driver to the onboarding flow rather than the rider home screen

**Scenario 9 — Public endpoint processes unauthenticated requests normally**
- Given no Authorization header is present (this endpoint is public)
- When the endpoint receives the request
- Then the request is processed normally without an authentication check

**Scenario 10 — OTP resend resets the wrong-attempt counter**
- Given a user has made one or more wrong OTP attempts (including reaching the 3-attempt limit)
- When she requests a new OTP via #1620 (resend)
- Then the old OTP is invalidated and can no longer be submitted
- And a new OTP is issued with a wrong-attempt counter of 0
- And the user has a full 3 fresh attempts on the new code

**Scenario 11 — Driver registration stores date of birth, National ID, and consent**
- Given a driver registration with a valid phone, a correct OTP, a valid full name, a date of birth (age ≥ 18), a 14-digit National ID, and background-check consent = true
- When the endpoint processes the request
- Then a new account is created and the date of birth, National ID, and consent are stored on the driver's profile
- And a session token and role "driver" are returned

**Scenario 12 — Driver registration missing an identity field is rejected**
- Given a driver registration missing the date of birth, the National ID, or the consent flag
- When the endpoint processes the request
- Then a validation error is returned identifying each missing field
- And no account is created

**Scenario 13 — Date of birth must be 18 or older**
- Given a driver registration whose date of birth corresponds to an age under 18
- When the endpoint processes the request
- Then a validation error is returned indicating the minimum age is 18
- And no account is created

**Scenario 14 — National ID must be exactly 14 digits**
- Given a driver registration with a National ID that is not exactly 14 digits or contains non-digit characters
- When the endpoint processes the request
- Then a validation error is returned identifying the National ID field
- And no account is created

**Scenario 15 — Rider registration does not require identity fields**
- Given a rider registration with a valid phone, a correct OTP, and a valid full name only
- When the endpoint processes the request
- Then the account is created without requiring a date of birth, National ID, or consent

---

## [API] #1622 — User logs in with OTP verification ✏️
**Feature:** Feature 4 — Authentication API | **Sprint:** 1

**Description:** As a developer, I want the login endpoint to verify the submitted OTP for a registered phone number and return a session token so that returning riders and drivers are authenticated, with the response including role and — for drivers — onboarding status so the mobile app can route each user to the correct screen.

**Scenario 1 — Successful login returns session token and role**
- Given a registered phone number and a correct, unexpired OTP are submitted
- When the endpoint processes the request
- Then a session token is returned that is accepted by #1619
- And the response includes the user’s role (rider or driver)

**Scenario 2 — Driver login response includes onboarding status for routing**
- Given a registered driver submits a valid phone and correct OTP
- When authentication succeeds
- Then the response includes the driver’s onboarding status: pending, approved, or rejected
- And an approved status allows the mobile app to route the driver to the home screen
- And a pending or rejected status routes the driver to the status screen (#1576)

**Scenario 3 — Phone number not registered returns not-found**
- Given a phone number that has no registered account is submitted
- When the endpoint processes the request
- Then a not-found error is returned
- And no session token is issued

**Scenario 4 — Expired OTP is rejected**
- Given a registered phone and an OTP that has passed its 5-minute expiry
- When the endpoint processes the request
- Then a validation error is returned: OTP has expired, a new code must be requested
- And no session token is issued

**Scenario 5 — Wrong OTP increments attempt counter**
- Given a registered phone and an incorrect OTP are submitted
- When the endpoint processes the request
- Then a validation error is returned: OTP is incorrect
- And the wrong-attempt counter for that OTP is incremented by 1

**Scenario 6 — OTP exhausted after 3 wrong attempts**
- Given a phone’s OTP has accumulated 3 consecutive wrong attempts
- When another login attempt is made for that phone
- Then an error is returned indicating the code is invalidated and a new one must be requested via #1620
- And when the user requests a new OTP via #1620 (resend), the new OTP starts with a fresh wrong-attempt counter of 0

**Scenario 7 — Missing or malformed fields are rejected**
- Given a request with a missing or empty phone field, or a missing or non-6-digit OTP
- When the endpoint processes the request
- Then a validation error is returned identifying each failing field

**Scenario 8 — Public endpoint processes unauthenticated requests normally**
- Given no Authorization header is present (this endpoint is public)
- When the endpoint receives the request
- Then the request is processed normally without an authentication check

**Scenario 9 — OTP resend resets the wrong-attempt counter**
- Given a user has made one or more wrong OTP attempts (including reaching the 3-attempt limit)
- When she requests a new OTP via #1620 (resend)
- Then the old OTP is invalidated and can no longer be submitted
- And a new OTP is issued with a wrong-attempt counter of 0
- And the user has a full 3 fresh attempts on the new code

---

## [API] #1623 — User retrieves own profile
**Feature:** Feature 4 — Authentication API | **Sprint:** 1

**Description:** As the rider app or driver app, I want to call an authenticated endpoint to retrieve the current user's profile so that the app can display the user's name, phone, and role.

### Background

This authenticated endpoint returns the profile data of the user identified by the session token in the Authorization header. It requires no request body. The response includes the user's full name, phone number, role (rider or driver), and registration date. It is called on app launch or when the profile screen is opened to ensure displayed data is up to date.

### Acceptance Criteria

**Scenario 1 — Authenticated user retrieves profile**
- Given a valid session token is present in the Authorization header
- When the endpoint is called with no request body
- Then the response includes the authenticated user's full name, phone number, role (rider or driver), and account registration date

**Scenario 2 — Unauthenticated request is rejected**
- Given no Authorization header or an invalid token is present
- When the endpoint receives the request
- Then the request is rejected by #1619 auth middleware before the profile is accessed

### Out of Scope
- Profile editing (name or phone update)
- Profile photo upload
- Driver-specific profile fields (covered by onboarding stories)
- SOS/emergency features

### Dependencies
- #1619 — Auth middleware validates session tokens on all protected endpoints (must be live)

---

## [API] #4475 — Rider profile is served in one call and its editable parts are saved 🆕
**Feature:** Feature 4 — Authentication API (#1600) | **Sprint:** Sprint 5 last (phase 1)

**Description:** As the rider app, I want a single endpoint that returns everything on the rider's profile screen and accepts the changes she is allowed to make to it, so that she can see who she is on the platform, how she is rated and how long she has been riding, and manage her photo and her saved places without a screenful of separate calls.

### Background

The rider profile screen shows her photo, her name and phone, three headline figures — trips, rating and the year she joined — and her saved places. This story serves all of that in **one read**, and accepts the two things she is allowed to change: her profile photo and her saved places. The payment method row (always cash, #3992), the emergency contacts row (#1787) and her language preference, which the app stores on the device, are not part of this response.

**It aggregates, it does not re-own.** The rating is computed by #2978. This endpoint reads those and returns them alongside its own fields; it never recalculates them and it is never the place they are edited. It supersedes the thin shared profile read (#1623) for the rider app.

**Her name and phone number are read-only here.** The phone is the identity she signs in with, and the name is the one she registered with (#1545); neither is changed through this endpoint.

**Her photo is hers alone.** A rider photo is optional, is never used for verification, and is visible only to her — unlike the driver photo, which exists for gender verification (#1633). It is never returned to a driver and never appears on a trip payload.

**Saved places are shortcuts, not addresses of record.** At most one `home` and one `work`, plus custom labels, to a total of ten. Each one resolves through the same address service the booking screen uses (#1601), so a saved place can always be used as a pickup or a destination.

### What the read returns

| Field | Source | Notes |
|---|---|---|
| Profile photo URL | This story | Null when she has never uploaded one — the app renders its own placeholder |
| Full name | #1545 registration | Read-only here |
| Phone number | #1545 registration | Read-only here; it is her sign-in identity |
| Account status | #1687 / #1740 | `active`, `under_review` or `suspended` — drives the badge on her avatar |
| Total completed trips | Trip records | Completed trips only; cancelled and expired trips are never counted |
| Aggregate rating | #2978 | Null until she has been rated at least once — never 0.0 |
| Member since | #1545 registration date | The registration date; the app shows the year |
| Saved places | This story | Each with its label and address; home and work first, then the rest newest-first |

### Field Validation — the editable fields

| Field | Required | Type / Format | Accepted values | Min | Max | Error — empty | Error — invalid |
|---|---|---|---|---|---|---|---|
| Profile photo | No | Image file | JPEG or PNG | — | 10 MB | — | Choose a JPEG or PNG under 10 MB / اختاري صورة JPEG أو PNG أقل من 10 ميجا |
| Saved place label | Yes | Enum or free text | `home`, `work`, or a custom label | 1 char | 30 chars | Name this place / سمي هذا المكان | — |
| Saved place address | Yes | Address + coordinates | A resolvable address inside the service area (#1601) | — | — | Choose an address / اختاري عنوانًا | This address is outside our service area / هذا العنوان خارج نطاق الخدمة |

### Acceptance Criteria

**Scenario 1 — The whole profile comes back in one call**
- Given an authenticated rider with a photo, 128 completed trips, an aggregate rating of 4.9 and two saved places
- When the app calls the profile endpoint
- Then a single response returns her photo URL, full name, phone number, account status, 128 completed trips, a rating of 4.9, her registration date, and both saved places with their labels and addresses
- And no second call is needed to render the header, the stats or the saved places

**Scenario 2 — A brand-new rider returns empty, not zero**
- Given a rider who registered today, has taken no trips, has never been rated and has saved no places
- When the app calls the profile endpoint
- Then the photo URL is null, the completed trip count is 0, the rating is null rather than 0.0 and the saved places list is empty
- And her member-since date is today's registration date

**Scenario 3 — Only completed trips are counted**
- Given a rider with 128 completed trips, 4 trips she cancelled and 2 that expired unmatched
- When the app calls the profile endpoint
- Then the completed trip count returned is 128

**Scenario 4 — The rating matches the aggregate and appears only once she has one**
- Given a rider who has never been rated by a driver
- When the app calls the profile endpoint
- Then the rating is returned as null
- And once a driver rates her for the first time (#2978), a later call returns the aggregate rating that story maintains, to one decimal place

**Scenario 5 — Account status is returned and reflects a review**
- Given a rider whose account has been placed under review after a gender-mismatch report (#1687)
- When the app calls the profile endpoint
- Then the account status returned is under_review
- And a suspended rider (#1740) returns suspended, and every other rider returns active

**Scenario 6 — She uploads a profile photo for the first time**
- Given a rider with no profile photo
- When she uploads a JPEG under 10 MB
- Then the upload succeeds and a later read returns a photo URL for that image
- And the image is served over the same authenticated media path the app already uses

**Scenario 7 — She replaces her profile photo**
- Given a rider who already has a profile photo
- When she uploads a different image
- Then a later read returns the new image and the previous one is no longer served

**Scenario 8 — She removes her profile photo**
- Given a rider with a profile photo
- When she removes it
- Then a later read returns a null photo URL, exactly as for a rider who never uploaded one

**Scenario 9 — An unsupported or oversized image is refused**
- Given a rider uploading a profile photo
- When the file is not a JPEG or PNG, or is larger than 10 MB
- Then the upload is refused with the validation error above and her existing photo, if any, is unchanged

**Scenario 10 — Her name and phone number cannot be changed here**
- Given an authenticated rider
- When a request attempts to change her name or her phone number through this endpoint
- Then the request is refused and both are unchanged

**Scenario 11 — She saves a place**
- Given a rider with no saved places
- When she saves an address with the label home
- Then a later read returns that saved place with its label and address
- And it can be selected as a pickup or a destination on the booking screen (#1601)

**Scenario 12 — One home and one work at most**
- Given a rider who already has a place saved as home
- When she saves a different address as home
- Then the existing home is replaced rather than duplicated, and a read returns exactly one home
- And the same rule holds for work, while custom labels may repeat

**Scenario 13 — She edits and deletes a saved place**
- Given a rider with a saved place
- When she changes its label or its address, a later read returns the updated place
- And when she deletes it, a later read no longer returns it and her other saved places are untouched

**Scenario 14 — Saved places are capped at ten**
- Given a rider with ten saved places
- When she tries to save an eleventh
- Then the request is refused with a message telling her to delete one first, and her ten places are unchanged

**Scenario 15 — An address outside the service area is refused**
- Given a rider saving a place
- When the address falls outside the service area (#1601)
- Then the request is refused with the stated error and nothing is saved

**Scenario 16 — A rider photo is never exposed to anyone else**
- Given a rider with a profile photo who is on an active trip
- When the driver app retrieves that trip and its rider details
- Then no rider photo URL is present in the response

**Scenario 17 — Requests without a valid session are refused**
- Given any read or write on this endpoint
- When the request arrives with no session token or an expired one
- Then it is rejected with an authentication error before any profile data is read or changed
- And a driver session token is refused on the rider profile endpoint

### Out of Scope
- Editing her name — it stays as registered (#1545)
- Changing her phone number — it is her sign-in identity and belongs to an authentication story
- Her emergency contacts, including how many she has — they are served by their own endpoint (#1787)
- Computing the aggregate rating (#2978)
- The trip history list behind the trip count (Feature #1605)
- Her language preference — the app stores it on the device; no API is needed for it
- Her payment method — always cash in Phase 1 and not part of this response (#3992)
- Showing the rider's outstanding balance on the profile screen — she is told by the home-screen banner (#3995)
- Deleting her account (Phase 2)
- Any rider photo used for verification — the rider photo is decorative and is never checked against anything

### Dependencies
- #1619 — Auth middleware validates session tokens (must be live)
- #1623 — User retrieves own profile (this story supersedes it for the rider app)
- #1545 — Rider registration (supplies name, phone and registration date)
- #2978 — Driver submits rider rating (supplies the aggregate rating)
- #1601 — Rider Address, Map & Fare Estimate API (resolves and validates saved-place addresses)
- #1687 / #1740 — Rider placed under review / rider suspension (supply the account status)

---


## [API] #1624 — User session is invalidated on logout
**Feature:** Feature 4 — Authentication API | **Sprint:** 1

**Description:** As a developer, I want the logout endpoint to invalidate the caller's session token and deregister the device push token so that the user's account is secured after logout, with online drivers automatically set to offline before the session is invalidated.

**Scenario 1 — Session is invalidated and push token is deregistered**
- Given a valid session token is present in the Authorization header
- When the logout endpoint is called
- Then the session token is marked as invalidated in the session store
- And the push notification device token associated with this session is removed
- And a success response is returned

**Scenario 2 — Online driver is automatically set offline before session invalidation**
- Given the authenticated user is a driver whose availability status is online
- When the logout endpoint is called
- Then the platform first sets the driver's availability status to offline via the same logic as #1645
- And only after the status update succeeds is the session token invalidated
- And a success response is returned

**Scenario 3 — Already-offline driver logs out cleanly**
- Given the authenticated user is a driver whose availability status is already offline
- When the logout endpoint is called
- Then no availability change is made
- And the session is invalidated and push token deregistered normally

**Scenario 4 — Subsequent requests with the invalidated token are rejected**
- Given a session has been invalidated by this endpoint
- When any subsequent request to a protected endpoint is made using the same token
- Then #1619 auth middleware rejects the request



**Scenario 5 — Unauthenticated request is rejected**
- Given no Authorization header or an invalid token is present
- When the endpoint receives the request
- Then the request is rejected by #1619 auth middleware before any logout action is taken

---

## [API] #6702 — Rider profile returns and saves her email address 🆕
**Feature:** Feature 4 — Authentication API (#1600) | **Sprint:** —

**Description:** As the rider app, I want the profile endpoint to return the rider's email address and accept a change to it from Edit Profile so that she can add, change or remove her email.

### Rules
- The profile read (#4475) adds the rider's **email** — or null when she has none.
- The profile save accepts the email with her other editable fields. An empty value removes it.
- Email is optional and is not a sign-in identity: the phone stays her only identity (#1545), there is no verification step, and two riders may give the same email.
- Her email is never returned to a driver or on any trip payload.

### Field Validation

| Field | Required | Type / Format | Accepted values | Min | Max | Error — empty | Error — invalid |
|---|---|---|---|---|---|---|---|
| Email | No | Email address | name@domain.tld; spaces at the ends are trimmed, stored in lower case | — | 254 chars | — (empty removes the email) | Enter a valid email address / أدخلي بريدًا إلكترونيًا صحيحًا |

### Acceptance Criteria

**Scenario 1 — She adds an email**
- Given a rider with no email
- When the app saves "  Mona.Adel@Gmail.com "
- Then it is stored as "mona.adel@gmail.com" and the next profile read returns it

**Scenario 2 — She removes it**
- Given a rider whose email is mona.adel@gmail.com
- When the app saves an empty email
- Then the email is removed and the profile read returns null

**Scenario 3 — Invalid email**
- When the app saves "mona.adel@"
- Then the save is refused with the invalid-email error, and nothing in her profile changes

### Out of Scope
- Email verification or sign-in by email
- Sending her anything by email (receipts, alerts)
- Driver email

### Dependencies
- #4475 Rider profile is served in one call and its editable parts are saved (this story adds email to it)
- #1724 Rider views and manages her profile (Mobile)
- #5036 Rider account deletion (email is deleted with the account)

### Mockup (ADO comment)
- Rider Edit Profile (Email field): https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/profile.html

---

## [API] #1800 — Driver retrieves her profile 🆕
**Feature:** Feature 4 — Authentication API | **Sprint:** 2

**Description:** As the driver app, I want to retrieve the authenticated driver's verified profile so that the driver can view her personal, vehicle, and account details.

### Background

This is a read-only GET on the driver profile endpoint. It returns the driver's profile photo URL, full name, phone number, date of birth, masked National ID (last 4 digits only), vehicle details (make, model, year, color, plate number, vehicle type), onboarding/account status, aggregate rating summary, and language preference. There is no update operation in this phase: profile and vehicle data are verified during onboarding and are immutable from the app; corrections are handled operationally. The endpoint requires a valid driver session (#1744). The National ID is always returned masked; the full value is never exposed to the app.

### Acceptance Criteria

**Scenario 1 — GET: driver retrieves her profile**
- Given an authenticated driver sends a GET request to the driver profile endpoint
- When the endpoint is called
- Then the response includes profile photo, full name, phone number, date of birth, National ID, and vehicle details (make, model, year, color, plate, type)
- And the onboarding/account status and aggregate rating summary are included



**Scenario 2 — No update operation is exposed**
- Given a PATCH or PUT request is sent to the driver profile endpoint
- When the endpoint processes it
- Then the request is rejected as unsupported in this phase
- And no profile or vehicle field is changed

**Scenario 3 — Language preference is included**
- Given the driver has a stored language preference
- When she retrieves her profile
- Then the response includes her language preference (defaulting to "ar" when unset)

**Scenario 4 — Unauthenticated request is rejected**
- Given a request arrives without a valid session token
- When it targets this endpoint
- Then the platform rejects the request via #1744

### Out of Scope
- Profile or vehicle field updates
- Document re-upload
- Phone number change
- Returning the full unmasked National ID to the app

### Dependencies
- #1744 — Auth middleware validates session tokens (must be live)
- #1786 — Driver retrieves her aggregate rating summary (rating data, related)

---

## [API] #5036 — Rider account deletion is requested, restored and completed 🆕
**Feature:** Feature 4 — Authentication API (Shared — Rider & Driver) | **Sprint:** Backlog (not scheduled)

**Description:** As the rider app, I want the platform to take a rider's deletion request, hold it for 30 days while she can restore it, and then delete her personal data, so that SheDrive meets the App Store and Google Play rules while keeping the records the law and safety require.

### Background

The App Store and Google Play reject an app that has no in-app account deletion. This story is the backend for the rider app (#5038).

**How it works.**
1. **Request.** She confirms her registered number with a one-time code whose purpose is `account_deletion`, so a sign-in code can never confirm a deletion. Length, expiry, attempts, resend and rate limits are the same as sign-in (#1622).
2. **Window.** When the code is verified and nothing blocks the request, the account is marked `pending_deletion` with `deletion_due_at` 30 days later. She is signed out on every device and her push tokens are removed, as on logout (#1624). A text message in her language gives the deletion date.
3. **Status is untouched.** Pending deletion sits on top of the account's status (active, under review or suspended); it does not replace it. Admins can still act on the account during the window — decide a report, suspend or reinstate — and the due date does not move.
4. **Restore.** Signing in during the window returns `pending_deletion`, the due date and a restore-only token instead of a session. The token expires after 5 minutes, like a sign-in code. Restoring clears the due date; the account keeps whatever status it has at that moment, including any admin decision taken during the window.
5. **Completion.** A scheduled job completes every deletion whose due date has passed. From then on the number can never sign up to the rider app again.
6. **Sign-in and registration.** Sign-in (#1622) and registration (#1621) are closed stories. The two changes this story makes to them — the restore response during the window (Scenario 6) and the `number_deleted` refusal after completion (Scenario 9) — are built and tested here.

**What blocks a request.**

| Situation | Result |
|---|---|
| A trip of hers that is not yet completed or cancelled — including a request still searching for a driver, and a card-paid trip whose payment has not settled (#1734) | Refused with `active_trip`; nothing changes |
| An outstanding cancellation fee (#4004) | Allowed. A fee can only be paid by taking a ride, and "take a ride to delete your account" is the deadlock that got the rider booking gate rejected |
| Suspended (#1740), under gender-mismatch review (#1687), or part of an open SOS incident or safety report | Allowed. A suspended or under-review rider still signs in — only a ride request is refused — so she reaches Delete account from her profile like anyone else. The stores do not let deletion be withheld. Case records are kept, and the number can never come back |

The app reads the fee from #4004 to show it on the Review step; this API only enforces the rules above.

**What happens at completion.**

| Data | Result |
|---|---|
| Name, photo, email, saved places, emergency contacts, notifications and their settings, push tokens | Deleted. Emergency contacts stop receiving anything from SheDrive |
| Saved payment cards (#1732) | Removed at the payment provider, so no card of hers can be charged again |
| Trips, ledger entries (including any unpaid fee), ratings she gave | Kept for the legal and financial retention periods. Egypt's ride-hailing law (Law 87 of 2018) obliges operators to keep user and trip data available to the authorities, so trips stay linked to her identity for as long as that law requires, and only then are anonymised. They are hidden from everyone else straight away: drivers see "Deleted rider" |
| Safety reports, SOS incidents and gender-mismatch reports involving her | Kept with the identity details the case needs for the safety retention period, then deleted |

**A deleted number can never sign up again.** Registering in the rider app with the number of a completed deletion is refused with `number_deleted`, whatever state the account was in. This also stops a suspended or reported rider coming back under the same number. Apart from that hash and the records above, nothing that identifies her is kept.

Retention periods, and exactly which trip data Law 87 of 2018 requires to stay identifiable, are set by SheDrive's legal counsel.

### Field Validation

| Field | Required | Format | Min | Max | Error — empty | Error — invalid |
|---|---|---|---|---|---|---|
| Deletion code | Yes | 6 digits, purpose `account_deletion` | 6 | 6 | أدخلي الأرقام الستة للرمز / Enter all 6 digits of the code | الرمز غير صحيح / Incorrect code (same wording and attempt limit as #1622) |

### Acceptance Criteria

**Scenario 1 — A deletion code is sent**
- Given a signed-in rider with no trip in progress
- When the app asks for a deletion code
- Then an `account_deletion` code is sent to her registered number
- And the response carries the number masked

**Scenario 2 — The correct code starts the 30-day window**
- Given she has received a deletion code
- When the app submits the correct code
- Then the account is marked `pending_deletion` with `deletion_due_at` 30 days from now, and the response returns that date
- And the account's status (active, under review or suspended) is unchanged
- And every session and push token of hers is removed, so any later call with one of those sessions is rejected as unauthenticated
- And a text message in her language states the deletion date
- And an outstanding fee does not stop any of this, and her ledger entries are untouched

**Scenario 3 — A trip in progress blocks the request**
- Given she has a trip that is not yet completed or cancelled — including a request still searching for a driver, or a card payment that has not settled
- When the app asks for a code or submits one
- Then it is refused with `active_trip`, no code is sent and nothing changes

**Scenario 4 — Wrong code, expired code and too many requests**
- Given she has asked for a deletion code
- When she submits a wrong or expired code, or asks for codes too often
- Then the same errors, attempt limit and rate limits as sign-in (#1622) apply
- And the account is unchanged

**Scenario 5 — A repeated confirmation changes nothing**
- Given the account is already `pending_deletion`
- When the same confirmation arrives again, for example a retry after a network error
- Then the existing due date is returned and the window does not restart

**Scenario 6 — Signing in during the window offers only a restore**
- Given the account is `pending_deletion`
- When she signs in with a correct code (#1622)
- Then the response is `pending_deletion`, the due date and a restore-only token, never a normal session and never the new-rider name step
- And every endpoint except restore rejects that token
- And the token expires after 5 minutes; if she does not restore, the deletion keeps its date

**Scenario 7 — Restoring clears the due date and keeps the current status**
- Given she holds a restore-only token
- When the app calls restore
- Then the deletion is cancelled and the account keeps the status it has now, with her profile, saved places, emergency contacts and trip history unchanged
- And the response is a normal sign-in session
- And an under-review or suspended rider is still refused when she requests a ride, exactly as before (#1687, #1740)

**Scenario 8 — The deletion completes on its due date**
- Given an account whose `deletion_due_at` has passed
- When the scheduled job runs
- Then her data is deleted, kept or hidden exactly as listed in Background, and any saved card is removed at the payment provider
- And running the job again changes nothing, and a run that stops part-way finishes the account on the next run

**Scenario 9 — A deleted number can never sign up to the rider app again**
- Given a rider's deletion has completed, whatever state her account was in
- When the same number verifies a sign-in code and tries to register (#1621)
- Then registration is refused with `number_deleted` and no account is created
- And the refusal is only returned after the code is verified, like every other account check

**Scenario 10 — An admin decision during the window is kept**
- Given the account is `pending_deletion`
- When an admin suspends the account (#1740), reinstates it, or decides a report on it during the window
- Then the status changes as it would for any account, and the due date does not move
- And if she then restores, she keeps the new status

**Scenario 11 — A suspended or under-review rider can still delete**
- Given her account is suspended (#1740) or under review (#1687)
- When she asks for a deletion code from her profile
- Then the code is sent and the request goes ahead exactly as for an active rider

### Out of Scope
- An admin deleting an account on someone's behalf
- Showing a pending deletion in the admin portal — a follow-up [Admin] story
- Downloading a copy of her data before deleting
- Shortening or skipping the 30-day window
- Changing her phone number instead of deleting the account
- Releasing a deleted number for reuse, for example when the carrier has given it to someone new — a support follow-up
- A public web page for requesting deletion without the app — removed from scope

### Dependencies
- #1622 — User logs in with OTP verification (closed; the restore response is built here, Scenario 6)
- #1621 — User registers with OTP verification (closed; the `number_deleted` refusal is built here, Scenario 9)
- #1624 — User session is invalidated on logout (the same sign-out, applied to every session)
- #4004 — Rider retrieves her outstanding balance (the fee shown on the Review step)
- #1732 — Rider selects a payment method; #1734 — Rider completes online card payment at trip end (saved cards removed at completion; an unsettled card payment blocks)
- #1687 — Rider account is placed under review after a gender mismatch report; #1740 — Operations admin suspends a rider account
- #5038 — [Mobile] Rider deletes her account; #5014 — [Rider] Delete Account (design)

---

## [API] #5037 — Driver account deletion is requested, restored and completed 🆕
**Feature:** Feature 4 — Authentication API (Shared — Rider & Driver) | **Sprint:** Backlog (not scheduled)

**Description:** As the driver app, I want the platform to take a driver's deletion request the same way it takes a rider's, taking her offline and settling money first, so that SheDrive meets the store rules without losing the financial and safety records it must keep.

In admin we will not see the driver in the drivers list. there will be a pending deletion in the driver profile .

### Background

This story is the backend for the driver app (#5039).

**How it works.**
1. **Request.** She confirms her registered number with a one-time code whose purpose is `account_deletion`, so a sign-in code can never confirm a deletion. Length, expiry, attempts, resend and rate limits are the same as sign-in (#1622). The checks under What blocks a request run before a code is sent and again when it is submitted.
2. **Offline first.** When the code is verified and nothing blocks the request, she is set offline first, using the same logic as logout (#1624), so she receives no further trip requests.
3. **Window.** The account is then marked `pending_deletion` with `deletion_due_at` 30 days later. She is signed out on every device and her push tokens are removed, as on logout (#1624). A text message in her language gives the deletion date.
4. **Status is untouched.** Pending deletion sits on top of the account's status; it does not replace it. Admins can still act on the account during the window — decide a report, suspend or reinstate — and the due date does not move.
5. **Restore.** Signing in during the window, in Login or Register, returns `pending_deletion`, the due date and a restore-only token instead of a session. The token expires after 5 minutes, like a sign-in code. Restoring clears the due date; the account keeps whatever status it has at that moment. Restoring never sets her online; she goes online herself as usual.
6. **Completion.** A scheduled job completes every deletion whose due date has passed, as listed under What happens at completion. From then on the number can never sign up to the driver app again.
7. **Sign-in and registration.** The restore response and the `number_deleted` refusal are built once in #5036 (Scenarios 6 and 9) and work the same way in the driver app.

The code's field validation and #5036's scenarios apply here too. The tables below list only what is different for a driver.

**What blocks a request.**

| Situation | Result |
|---|---|
| A trip she has accepted that is not yet completed or cancelled | Refused with `active_trip`; nothing changes |
| She owes SheDrive money (#1781) | Refused with `balance_owed` and the amount, both when she asks for a code and when she submits one. Unlike a rider's fee, she has a way through: she settles, and the refusal lifts as soon as the settlement is recorded (#4379) |
| SheDrive owes her money | Allowed. Finance can still record the payout (#4001) during the window and after completion |
| Suspended (#1742) | Not possible while suspended: a suspended driver cannot sign in (#1742), so she cannot reach Delete account. She can delete once she is reinstated. A deletion she requested before she was suspended goes ahead on its date (#5036 Scenario 10). Accepted gap for now |
| Part of an open SOS incident or safety report | Allowed. Case records are kept, the number can never come back, and the national-ID block below applies |

The app reads her balance from #1781 to show it on the Review step; this API only enforces the rules above.

**What happens at completion** — as for a rider (#5036), with these differences.

| Data | Result |
|---|---|
| Vehicle details, vehicle photos, national ID, driving licence, vehicle registration, verification selfie | Deleted |
| Trips she drove, driver ledger (commission, settlements, payouts), ratings she gave | Kept for the legal and financial retention periods, linked to her identity for as long as Law 87 of 2018 requires, as for a rider. Hidden from everyone else straight away: riders see "Deleted driver", without name, photo or plate |
| Phone number and payout details | Removed from the account. As for a rider, a hash keeps the number from ever signing up to the driver app again. If SheDrive still owes her money, the number and her payout details stay on her ledger until finance records the payout (#4001), then are removed |

**National ID block.** If, at completion, she was suspended or the subject of an open safety report, a one-way hash of her national ID number is also kept. A new driver application (#1642) with that ID is then refused with `national_id_blocked`, even from a new phone number. #1642 is a closed story; this refusal is built and tested here (Scenario 7).

### Field Validation

Same as the rider story (#5036).

### Acceptance Criteria

Scenarios 1–11 of #5036 also apply to a driver account. The scenarios below cover only what is different.

**Scenario 1 — Confirming takes her offline first**
- Given she is online and has received a deletion code
- When the app submits the correct code
- Then she is set offline before the account becomes `pending_deletion`
- And she receives no further trip requests

**Scenario 2 — A trip in progress blocks the request**
- Given she has accepted a trip that is not yet completed or cancelled
- When the app asks for a code or submits one
- Then it is refused with `active_trip` and nothing changes

**Scenario 3 — Money she owes blocks the request until she settles**
- Given she owes SheDrive 245 EGP
- When the app asks for a deletion code, or submits one
- Then it is refused with `balance_owed` and the amount 245, no code is sent and nothing changes
- And once a settlement clearing the balance is recorded (#4379), asking again sends the code

**Scenario 4 — Money SheDrive owes her does not block, and she can still be paid**
- Given SheDrive owes her 320 EGP
- When she requests deletion
- Then the request goes ahead
- And finance can record the payout (#4001) during the window or after completion
- And after completion her phone number and payout details stay on her ledger until that payout is recorded, then are removed

**Scenario 5 — Restoring does not put her back online**
- Given she restores during the window
- Then the account keeps its current status, with her vehicle, documents and history unchanged
- And she is offline until she goes online herself

**Scenario 6 — Completion deletes her vehicle and documents**
- Given her deletion has completed
- Then her vehicle details and photos, national ID, driving licence, vehicle registration and verification selfie are deleted
- And a rider who opens a trip with her sees "Deleted driver", without name, photo or plate

**Scenario 7 — A suspended or reported driver cannot return with a new number**
- Given her deletion completed while she was suspended or the subject of an open safety report
- When a new driver application (#1642) uses her national ID number from a different phone number
- Then the application is refused with `national_id_blocked` and nothing is created

### Out of Scope
- An admin deleting a driver account on her behalf
- Showing a pending deletion in the admin portal — a follow-up [Admin] story
- Paying out what SheDrive owes her — finance records it as today (#4001)
- Downloading a copy of her data
- Deleting an account while the onboarding application is in review or rejected — she is not a driver yet and has no profile to reach Delete account from (#1576)
- A suspended driver deleting her account while suspended — she cannot sign in (#1742); accepted gap for now

### Dependencies
- #5036 — Rider account deletion (the shared mechanism: code, window, restore, completion)
- #1642 — Driver submits onboarding application (closed, so the `national_id_blocked` refusal is built here, Scenario 7)
- #1781 — Driver retrieves her balance and statement (the balance checked in Scenario 3)
- #4379 — Admin records a driver settlement; #4001 — Admin records a payout sent to a driver
- #1742 — Operations admin suspends a driver account (a suspended driver cannot sign in, so cannot delete while suspended)
- #5039 — [Mobile] Driver deletes her account; #5015 — [Driver] Delete Account (design)

---

## [API] #5722 — Rider notification inbox is listed and marked read 🆕
**Feature:** #1600 Authentication API — Shared | **Sprint:** — | **Tag:** Notification inbox

**Description:** As the rider app, I want to fetch the rider's notifications, her unread count, and mark them read so that the rider has a lasting record of every notification and can open what each one is about.

### Rules
- The inbox rules below apply to both apps; the driver side (#5723) adds only what is different.
- **Every notification the platform sends is stored as an inbox item first; the push is a copy of it** and carries the item's ID. An item is stored even if the push fails, the phone has no push token, or notifications are off on the phone. Trip chat messages are never stored as items (#5680).
- Each item has: ID, type, category, title and body in the language the app asks for (Arabic or English, so older items switch language too), created time, read flag, and its target (the screen and record it opens, e.g. trip T-1042).
- **Rider types:** driver found, driver arrived, trip started, trip completed (with fare), trip cancelled, cancellation fee added, emergency contact added or removed, SheDrive announcement, welcome.
- **List:** newest first, 20 per page, filter All or Unread. Items are kept for 7 days, then deleted.
- **Unread count** is returned with the list and on its own for the bell.
- **Mark read:** one item, or all — "all" marks only items created up to that moment. Marking an item already read changes nothing.
- A rider sees only her own items. Announcements sent to all riders (#4800) create one item per rider.
- Items are deleted with the account (#5036).

### Acceptance Criteria
**Scenario 1 — Push failed, item kept**
- Given the rider's push token is out of date
- When trip T-1042 completes with a 55 EGP fare
- Then the push fails, the item "trip completed" is still stored unread, and the unread count goes up by 1

**Scenario 2 — Paging**
- Given she has 47 items
- When the app asks for page 3
- Then items 41–47 are returned, newest first

**Scenario 3 — Mark all while a new one arrives**
- Given she has 4 unread items and marks all read at 18:00:00
- When "driver arrived" is created at 18:00:01
- Then the 4 are read and the new one stays unread, so the count is 1

**Scenario 4 — Language switch**
- Given an item created while her app was in Arabic
- When the app asks in English
- Then its title and body come back in English

**Scenario 5 — Someone else's item**
- When the rider marks read an item ID that belongs to another rider
- Then it is refused as not found and nothing changes

**Scenario 6 — Unauthenticated request is rejected**
- Given a request without a valid rider session
- Then it is rejected and nothing is returned

### Out of Scope
- Notification preferences or muting a type
- Deleting single items
- Showing inbox items in the admin portal

### Dependencies
- #5720 [Mobile] Rider sees her notifications and opens what each one is about
- #5723 [API] Driver notification inbox is listed and marked read — the driver side
- #5036 Rider account deletion — items are deleted with the account

### Mockup (ADO comment)
- Rider inbox: https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/notifications.html
- Figma — Notifications: https://www.figma.com/design/KKPU4knlJ3AnrCfwjapyg9/SheDrive-App?node-id=2563-993

---

## [API] #5723 — Driver notification inbox is listed and marked read 🆕
**Feature:** #1600 Authentication API — Shared | **Sprint:** — | **Tag:** Notification inbox

**Description:** As the driver app, I want to fetch the driver's notifications, her unread count, and mark them read so that the driver has a lasting record of her earnings, balance, document and trip notifications.

### Rules
- The inbox rules in #5722 apply to the driver unchanged: stored first and pushed as a copy, item fields and language, 20 per page, kept 7 days, unread count, mark read, own items only, deleted with the account (#5037).
- **Driver types:** application approved or rejected, settlement received, payout sent, payout failed, close to the balance limit, trips blocked until settlement, driving licence or vehicle registration expiring, new rating, trip cancelled by the rider, cancellation fee applied, SheDrive announcement.
- **Trip requests are never stored as items**; they keep their own push (#1581).
- Announcements sent to all drivers (#4800) create one item per driver.

### Acceptance Criteria
**Scenario 1 — Settlement recorded**
- Given an admin records a 250 EGP settlement for the driver at 10:05
- Then a "settlement received" item targeting her Balance is stored unread and pushed

**Scenario 2 — Trip request is not an item**
- Given a trip request is sent to her at 14:00
- Then she gets the request push and no inbox item is created

**Scenario 3 — Payout failed**
- Given her 245.50 EGP payout to Vodafone Cash fails
- Then a "payout failed" item targeting Payout method is stored unread

**Scenario 4 — Unauthenticated request is rejected**
- Given a request without a valid driver session
- Then it is rejected and nothing is returned

### Out of Scope
- As in #5722

### Dependencies
- #5721 [Mobile] Driver sees her notifications and opens what each one is about
- #5722 [API] Rider notification inbox is listed and marked read — the shared inbox rules
- #5037 Driver account deletion — items are deleted with the account

### Mockup (ADO comment)
- Driver inbox: https://shedrive-web.abdelrahman-arcorp.workers.dev/driver/notifications.html
- Figma — Notifications: https://www.figma.com/design/KKPU4knlJ3AnrCfwjapyg9/SheDrive-App?node-id=2585-3358

---

### Feature 7 — Rider Home, Address Search & Fare Estimate

---

## [API] #1628 — Fare calculation engine (zone rate card + base/per-km/per-min + minimum fare)
**Feature:** Feature 7 — Rider Home, Address Search & Fare Estimate | **Sprint:** 1

**Description:** As the SheDrive fare service, I want a single fare-calculation engine that resolves a pickup location to its zone rate card, applies the base + per-km + per-minute formula, and enforces the zone minimum fare, so that every fare estimate and confirmed trip is priced consistently and correctly.

### Background

This is the internal fare-calculation engine used by the fare estimate (#1627) and the trip-completion fare finalization (#1636). Pricing is zone-based: the engine first resolves the pickup coordinates to a service zone and its rate card, then applies the formula **fare = base_fare + (distance_km × per_km_rate) + (duration_min × per_min_rate)**, then enforces the zone minimum fare as a floor. If coordinates fall outside all zones, the trip is blocked (no fallback zone); resolution when coordinates fall inside overlapping zones is handled separately by #1829. All rate-card values (base fare, per-km, per-min, minimum fare, cancellation fee) are VAT-inclusive and admin-configurable without a code deployment. The engine returns a VAT-inclusive total in EGP rounded to 2 decimal places.

### Acceptance Criteria

**Scenario 1 — Coordinates match a single zone**
- Given pickup coordinates that fall within exactly one defined zone
- When the engine resolves the zone
- Then it uses that zone's rate card (base fare, per-km, per-min, minimum fare, cancellation fee)

**Scenario 2 — Coordinates outside all zones**
- Given pickup coordinates outside every defined zone
- Then the request is rejected with HTTP 422 and error code PICKUP_OUTSIDE_SERVICE_AREA

**Scenario 3 — Zone exists but has no rate card**
- Given coordinates that match a zone with no rate card configured
- Then the request is rejected with HTTP 422 and error code ZONE_RATE_CARD_MISSING

**Scenario 4 — Coordinates missing or malformed**
- Given a request with missing or non-numeric lat/lng values
- Then the request is rejected with HTTP 400 and a validation error

**Scenario 5 — Fare computed from the rate card**
- Given a resolved rate card and a trip distance and duration
- When the fare is calculated as base_fare + (distance_km × per_km_rate) + (duration_min × per_min_rate)
- Then the formula result is produced before the minimum-fare floor is applied

**Scenario 6 — Zero distance or duration (edge case)**
- Given distance = 0 km and duration = 0 minutes
- Then the formula result equals the base fare only and no error occurs

**Scenario 7 — Formula result is below the minimum fare**
- Given a short trip whose formula result is less than the zone minimum fare
- Then the minimum fare is charged instead and minimum_fare_applied = true

**Scenario 8 — Formula result at or above the minimum fare**
- Given a trip whose formula result is greater than or equal to the minimum fare
- Then the formula result is returned and minimum_fare_applied = false

**Scenario 9 — Fare is VAT-inclusive**
- Given any calculated fare
- Then the returned amount is the total the rider pays with no VAT added on top, labelled VAT-inclusive

**Scenario 10 — Rates are configurable without code change**
- Given an admin updates a rate-card value (#1757)
- When the next fare calculation runs
- Then the new value is used without a code deployment

**Scenario 11 — Identical fare in estimate and completion**
- Given the same zone, distance, and duration are passed during fare estimate (#1627) and trip completion (#1636)
- Then the calculated fare is identical in both contexts

**Scenario 12 — Fare response format**
- The response includes: total_fare (EGP, 2 decimal places), zone_id, zone_name, distance_km, duration_min, minimum_fare_applied (boolean)

### Out of Scope
- Overlapping-zone resolution — smallest-zone selection (see #1829)
- Surge pricing or dynamic rate multipliers
- Time-of-day multipliers
- Discount codes or promotions
- Per-vehicle-type rate differentiation (future sprint)
- Itemised fare breakdown shown to the rider (total only per design decision)
- Adding VAT on top of rate-card values

### Dependencies
- #1756 — Super admin manages service zones (must be live)
- #1757 — Super admin configures zone rate card (must be live)
- #1829 — Fare engine resolves overlapping service zones to the smallest zone

---

## [API] #7038 — Rider's recent places are saved and returned 🆕
**Feature:** #1601 Rider Address, Map & Fare Estimate API | **Sprint:** TBD | **Tag:** API

**Description:** As the rider app, I want to save each place the rider picks and get her latest places back so that the search screen can offer her recent places on any phone she signs in on.

### Rules
- **Save:** the app sends a place each time she picks one on the search screen (#1549) as her pickup or destination — a suggestion, a saved place, a recent place or a pin on the map. It sends name, address, latitude and longitude.
- A place within 20 m of one already in her list is not added again: that entry moves to the top with its new name and address.
- She keeps her 5 newest places; saving a sixth drops the oldest.
- **Retrieve:** returns her places newest first: name, address, latitude, longitude, last used at.
- When the app sends her current position, each place also returns its distance (km, one decimal) and driving time (whole minutes) from there; otherwise both are null.
- The list belongs to her account, not the phone, and only she can read or change it.

### Field Validation
| Field | Required | Type / Format | Accepted values | Error |
|---|---|---|---|---|
| name | Yes | Text | 1–100 characters, Arabic or Latin | 400 — nothing saved |
| address | Yes | Text | 1–300 characters | 400 — nothing saved |
| latitude / longitude | Yes | Decimal degrees | Latitude −90 to 90, longitude −180 to 180 | 400 — nothing saved |

### Acceptance Criteria

**Scenario 1 — Her latest places with distance**
- Given she has picked 7 places in the past
- When the app asks for her recent places and sends her current position
- Then the 5 newest come back, newest first, each with distance and driving time (for example 3.4 km, 12 min)

**Scenario 2 — The same place again**
- Given "City Stars" is third in her list
- When she picks City Stars again as her destination
- Then it moves to the top and the list still holds 5 places

**Scenario 3 — New phone**
- Given she picked places on one phone
- When she signs in on another phone
- Then the same places come back

**Scenario 4 — No location**
- When the app asks without her current position
- Then the places come back with distance and driving time null

**Scenario 5 — New rider**
- Given she has never picked a place
- Then the list is empty

**Scenario 6 — Unauthenticated request is rejected**
- Given a save or retrieve arrives without a valid rider token
- Then the platform rejects it via #1619

### Out of Scope
- Clearing or editing the list
- Places taken from her trip history
- Saved places (Home, Work, custom) — #4475

### Dependencies
- #1549 — [Mobile] Rider searches address with autocomplete (the Recent Places section)
- #1550 / #1551 — [Mobile] Rider sets pickup / destination
- #1619 — Auth middleware

### Mockup (ADO comment)
- Rider home — tap Pickup or Destination to open the search screen: https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/home.html
- Figma screens (attached): Rider - Home - Select Pickup.png, Rider - Home - Select Destination.png (`docs/design/figma-rider/`)

---

### Feature 5 — Driver Onboarding API

---

## [API] #1642 — Driver submits onboarding application ✏️
**Feature:** Feature 5 — Driver Onboarding & Admin Approval | **Sprint:** 1

**Description:** As a developer, I want the onboarding submission endpoint to accept the driver's complete application payload — personal details, vehicle details, background-check consent, four document files, the driving licence number, the driving licence expiry date, the vehicle registration expiry date, vehicle photo, and profile photo — and create a pending application record so that the admin can review and approve or reject the driver before she can go online.

**Scenario 1 — Valid application creates a pending record**
- Given an authenticated driver with no existing application submits a complete, valid multipart payload including all required fields and files
- When the endpoint processes the request
- Then an application record is created with status = pending
- And the response includes the application ID and status

**Scenario 2 — Personal details validation — name rules enforced**
- Given the driver submits a name shorter than 2 characters, longer than 50 characters, or containing digits or special characters
- When the endpoint processes the request
- Then a validation error is returned identifying the name field and the rule violated
- And no application record is created

**Scenario 3 — Personal details validation — driver must be at least 18 years old**
- Given the driver submits a date of birth that makes her younger than 18 years old at the time of submission
- When the endpoint processes the request
- Then a validation error is returned: driver must be at least 18 years old

**Scenario 4 — Personal details validation — National ID must be exactly 14 digits**
- Given the driver submits a National ID that is not exactly 14 numeric digits
- When the endpoint processes the request
- Then a validation error is returned identifying the NID field

**Scenario 5 — Vehicle details validation — required fields enforced**
- Given the driver submits a payload missing vehicle make, model, plate number, color, or vehicle type
- When the endpoint processes the request
- Then a validation error is returned identifying each missing field

**Scenario 6 — Vehicle year must be between 2010 and the current year**
- Given the driver submits a vehicle year before 2010 or after the current calendar year
- When the endpoint processes the request
- Then a validation error is returned: vehicle year is out of the accepted range

**Scenario 7 — Vehicle type must be one of the accepted values**
- Given the driver submits a vehicle type other than Sedan, SUV, or Minivan
- When the endpoint processes the request
- Then a validation error is returned listing the accepted vehicle types

**Scenario 8 — File too large returns error identifying the offending field**
- Given the driver submits any file (document, vehicle photo, or profile photo) exceeding 10 MB
- When the endpoint processes the request
- Then a validation error is returned naming the offending file field
- And no application record is created

**Scenario 9 — Invalid file type returns error for the specific field**
- Given the driver submits a document file that is not JPEG, PNG, or PDF, or a photo that is not JPEG, PNG, or HEIC
- When the endpoint processes the request
- Then a validation error is returned naming the invalid-type field

**Scenario 10 — Profile photo is required for gender verification**
- Given the driver submits the application payload without a profile photo
- When the endpoint processes the request
- Then a validation error is returned: profile photo is required
- And no application record is created

**Scenario 11 — Duplicate submission returns conflict**
- Given a driver who has already submitted an application attempts to submit again
- When the endpoint processes the request
- Then a conflict error is returned: an application already exists for this account
- And no second application record is created

**Scenario 12 — Unauthenticated request is rejected**
- Given a request arrives without a valid session token
- Then the request is rejected and no application record is created

**Scenario 13 — Background-check consent must be accepted**
- Given the driver submits the application payload without the background-check consent flag set to accepted
- When the endpoint processes the request
- Then a validation error is returned: background-check consent is required
- And no application record is created

**Scenario 14 — Driving licence number is required and length-checked**
- Given the driver submits a payload with a missing driving licence number, or one shorter than 6 or longer than 20 characters
- When the endpoint processes the request
- Then a validation error is returned identifying the driving licence number field
- And no application record is created

**Scenario 15 — Driving licence expiry is required and must be a future date**
- Given the driver submits a payload with a missing driving licence expiry date, or an expiry date that is today or in the past
- When the endpoint processes the request
- Then a validation error is returned: the driving licence is missing an expiry date or has expired
- And no application record is created

**Scenario 16 — Vehicle registration expiry is required and must be a future date**
- Given the driver submits a payload with a missing vehicle registration expiry date, or an expiry date that is today or in the past
- When the endpoint processes the request
- Then a validation error is returned: the vehicle registration is missing an expiry date or has expired
- And no application record is created

---

## [API] #1643 — Driver queries onboarding status
**Feature:** Feature 5 — Driver Onboarding & Admin Approval | **Sprint:** 1

**Description:** As a developer, I want the onboarding status endpoint to return the driver's current application status so that the mobile app can route the driver to the correct screen on every app open — onboarding flow, pending screen, home screen, or rejection notice.

**Scenario 1 — Status is pending**
- Given an authenticated driver whose application status is pending
- When the app calls this endpoint
- Then the server returns status = "pending"
- And the mobile app routes the driver to the "Application under review" screen
- And no driver home, map, or trip UI is accessible

**Scenario 2 — Status is approved**
- Given an authenticated driver whose application has been approved
- When the app calls this endpoint
- Then the server returns status = "approved"
- And the mobile app routes the driver to the driver home screen

**Scenario 3 — Status is rejected**
- Given an authenticated driver whose application has been rejected
- When the app calls this endpoint
- Then the server returns status = "rejected" and the rejection reason text
- And the mobile app routes the driver to the rejection notice screen where the reason is visible

**Scenario 4 — No application exists**
- Given an authenticated driver who has not yet submitted an application
- When the app calls this endpoint
- Then a not-found response is returned
- And the mobile app keeps the driver in the onboarding wizard

**Scenario 5 — Pending driver cannot bypass status check to reach home screen**
- Given a driver with application status = pending navigates to the home screen
- When the app checks status via this endpoint on every open
- Then she is routed to the pending screen regardless of her navigation attempt

**Scenario 6 — Unauthenticated request is rejected**
- Given a request arrives without a valid session token
- Then the request is rejected

---

## [API] #1644 — Driver onboarding decision — go-online gate + approval/rejection push
**Feature:** Feature 5 — Driver Onboarding & Admin Approval | **Sprint:** 1

**Description:** As a developer, I want the availability endpoint to reject any attempt by a non-approved driver to set her status to online so that only verified, approved drivers can receive trip requests and unverified drivers cannot bypass the onboarding gate.

**Scenario 1 — Pending driver cannot go online**
- Given an authenticated driver whose application status is pending
- When she sends a request to set status = "online" (#1645)
- Then the server returns a forbidden error: application not yet approved
- And her availability remains offline
- And the mobile app shows a message explaining she must wait for approval

**Scenario 2 — Rejected driver cannot go online**
- Given an authenticated driver whose application status is rejected
- When she sends a request to set status = "online"
- Then the server returns a forbidden error: application was not approved
- And the mobile app shows the rejection notice with the admin's reason

**Scenario 3 — Approved driver can go online without obstruction**
- Given an authenticated driver whose application status is approved
- When she sends a request to set status = "online"
- Then this guard does not block the request
- And the availability endpoint (#1645) processes it normally

**Scenario 4 — No application — driver cannot go online**
- Given an authenticated driver who has submitted no application at all
- When she attempts to go online
- Then the server returns a forbidden error

**Scenario 5 — Suspended driver cannot go online**
- Given an authenticated driver whose account status is suspended
- When she sends a request to set status = "online" (#1645)
- Then the server returns a forbidden error: account suspended
- And her availability remains offline
- And the mobile app shows a message that her account is suspended, including the admin's reason when available

**Scenario 6 — Unauthenticated request is rejected**
- Given a request arrives without a valid session token
- Then the request is rejected

**Scenario 7 — Going offline is never blocked by the onboarding gate**
- Given an authenticated driver whose application status is pending, rejected, approved, or not yet submitted
- When she sends a request to set status = "offline" (#1645)
- Then this guard does not block the request
- And the availability endpoint (#1645) processes the offline request normally

**Scenario 8 — Suspended driver can still go offline**
- Given an authenticated driver whose account status is suspended
- When she sends a request to set status = "offline"
- Then this guard does not block the request
- And her availability is set to offline



### Dependencies
- #1618 — Push notification service
- #1645 — Driver sets availability status (the gate protects this)
- #1643 — Driver queries onboarding status (fallback when push is missed)

---

### Feature 6 — Driver Home & Availability API

---

## [API] #1646 — Driver updates GPS location
**Feature:** Feature 6 — Driver Home & Availability | **Sprint:** 1

**Description:** As a developer, I want the GPS location update endpoint to accept the driver's current coordinates every 5 seconds while she is online so that the platform can use her live position for matching and the rider can track her approach in real time.

**Scenario 1 — Valid coordinates update the driver's live position**
- Given an authenticated, online driver
- When she sends valid latitude (−90 to 90) and longitude (−180 to 180)
- Then the server updates her live position record
- And returns a success response
- And the position is immediately available to the matching engine and to the rider's live trip screen

**Scenario 2 — Location updates every 5 seconds while online**
- Given the driver is online with GPS signal available
- When the mobile app sends a location update
- Then the server stores the new coordinates against the driver's live position record
- And the rider app polling via #1633 reflects the new position within 5 seconds

**Scenario 3 — Missing latitude or longitude returns validation error**
- Given the driver sends a request with latitude or longitude absent
- Then the server returns a validation error identifying the missing field

**Scenario 4 — Out-of-range coordinate is rejected**
- Given the driver sends a latitude greater than 90 or less than −90, or a longitude outside −180 to 180
- Then the server returns a validation error

**Scenario 5 — GPS signal lost — mobile app pauses updates**
- Given the driver is online but GPS signal is lost or accuracy falls below the acceptable threshold
- When the mobile app detects signal loss
- Then it pauses sending updates to this endpoint
- And displays a warning to the driver
- And resumes sending updates automatically when the signal is restored

**Scenario 6 — Driver goes offline — updates stop**
- Given the driver is online and sending GPS updates
- When she goes offline (#1645)
- Then the mobile app stops calling this endpoint immediately
- And no further position updates are stored against that driver session

**Scenario 7 — Unauthenticated request is rejected**
- Given a request arrives without a valid driver session token
- Then the request is rejected

---

## [API] #3996 — Driver go-online is blocked while her outstanding balance is over the limit 🆕
**Feature:** Feature 6 — Driver Home & Availability API | **Sprint:** Phase 1

**Description:** As the availability service, I want to refuse to put a driver online while she owes the platform more than the configured limit so that the platform's uncollected cash exposure per driver is capped and settlement actually happens.

### Background

On cash trips the driver keeps the fare and owes the platform its commission (#4378). Without a ceiling that debt grows indefinitely. This story adds a **balance gate** to the existing go-online check: it compares her **outstanding** balance against the outstanding balance limit configured in #3994 and, when the outstanding amount is **at or above** the limit, refuses to set her online, returning the amount owed and the limit so the app can explain the block (#3988). Setting the limit to zero disables the gate entirely.

**This gate is additive.** It runs after the existing approval gate (#1644) — an unapproved driver is still blocked for that reason first, and the response names only one blocking reason, approval taking precedence.

**A driver already online is never knocked offline mid-trip:** the gate is evaluated when she asks to go online, not continuously. If her balance crosses the limit while she is online, she completes the trip in hand and is refused the next time. **Settling unblocks immediately** — the gate reads the live balance, so the moment a settlement is recorded (#4379) and brings her below the limit, her next go-online attempt succeeds with no admin action.

### Acceptance Criteria

**Scenario 1 — Driver below the limit goes online normally**
- Given the outstanding balance limit is 500 EGP and the driver owes 120 EGP
- When she requests to go online (#1645)
- Then she is set online and no balance warning is returned

**Scenario 2 — Driver at or above the limit is blocked**
- Given the limit is 500 EGP and the driver owes 500 EGP
- When she requests to go online
- Then the request is refused, her status stays offline, and the response returns the amount owed, the limit, and a balance-limit-reached reason

**Scenario 3 — Limit of zero disables the gate**
- Given the outstanding balance limit is configured as 0
- When any driver requests to go online regardless of what she owes
- Then the balance gate does not block her

**Scenario 4 — A positive balance never blocks**
- Given the platform owes the driver 400 EGP
- When she requests to go online
- Then the balance gate does not block her — only an outstanding amount can

**Scenario 5 — Approval gate takes precedence**
- Given a driver who is not yet approved and also over the balance limit
- When she requests to go online
- Then she is refused for the approval reason (#1644) and only that reason is returned

**Scenario 6 — Driver already online is not knocked offline**
- Given an online driver whose outstanding balance crosses the limit mid-shift
- Then she is not forced offline and any trip in progress continues to completion
- And her next go-online request is refused by the gate

**Scenario 7 — Settlement unblocks the driver immediately**
- Given a blocked driver owes 500 EGP against a 500 EGP limit
- When Finance records a 200 EGP settlement (#1813)
- Then her next go-online request succeeds with no further admin action

**Scenario 8 — Blocked driver receives no trip offers**
- Given a driver was refused go-online by the balance gate
- Then she remains offline and the matching engine does not dispatch trips to her (#1630)

**Scenario 9 — Limit change applies to the next attempt**
- Given the admin lowers the limit (#3994) while a driver is offline and below the old limit
- When she next requests to go online
- Then the new limit is applied

**Scenario 10 — Unauthenticated request is rejected**
- Given a request without a valid driver session token
- Then it is rejected

### Out of Scope
- The driver-facing blocked screen and its copy (#3988)
- Forcing an online driver offline when she crosses the limit
- Automatic suspension of a driver who stays over the limit (Phase 2)
- In-app settlement payment by the driver
- Per-driver or per-zone balance limits — the limit is a single global value (#3994)

### Dependencies
- #1813 — Admin reconciles driver balances and records settlements (must be live — supplies the outstanding amount)
- #3994 — Admin configures balance and fee policy (must be live — supplies the limit)
- #1645 — Driver availability status (the go-online request this gate runs inside)
- #1644 — Driver onboarding decision — go-online gate (approval gate, evaluated first)

---

## Sprint 2

### Feature 8 — Trip Request & Matching API

---

## [API] #1629 — Rider creates trip request
**Feature:** Feature 8 — Trip Request & Matching | **Sprint:** 2

**Description:** As a developer, I want the trip request creation endpoint to accept the rider's confirmed pickup and destination and create a searchable trip record so that the matching engine can begin finding a nearby available driver immediately.

**Scenario 1 — Valid request creates a trip record in searching state**
- Given an authenticated rider submits a valid pickup coordinate, destination coordinate, estimated fare, and distance
- When the endpoint processes the request
- Then a trip record is created with status = searching
- And the response includes the trip ID so the rider app can begin polling via #1633
- And the matching engine begins searching for a nearby available driver

**Scenario 2 — Missing pickup or destination returns validation error**
- Given the rider submits a request without a pickup coordinate or without a destination coordinate
- When the endpoint processes the request
- Then a validation error is returned identifying the missing field
- And no trip record is created



**Scenario 3 — Rider already has an active trip**
- Given the rider already has a trip in searching, matched, or in-progress state
- When she attempts to create another trip
- Then a conflict error is returned: an active trip already exists for this account
- And no second trip record is created



**Scenario 4 — Unauthenticated request is rejected**
- Given a request arrives without a valid rider session token
- Then the request is rejected and no trip record is created

**Trip-request validation guards — merged from #1763**

Two pre-acceptance guards protect the trip-request flow. **Service-area guard:** there is no fallback zone — if pickup coordinates fall outside every configured zone the request is blocked at both the fare-estimate and confirmation steps using the same error code. **Operating-hours guard:** SheDrive operates daytime-only in Phase 1 (open decision OD-001); requests outside the configured window are rejected with a localizable service-closed reason and the next opening time. Both windows are configuration-driven. A trip already in progress is never interrupted; only new requests are blocked.

**Scenario 5 — Out-of-zone pickup blocked at fare estimate**
- Given a rider submits a pickup outside all service zones
- When the fare estimate endpoint is called
- Then the response is HTTP 422 with error code PICKUP_OUTSIDE_SERVICE_AREA and the app shows an out-of-area message

**Scenario 6 — Out-of-zone pickup blocked at confirmation**
- Given a rider confirms a trip with a pickup outside all service zones
- When the trip creation endpoint is called
- Then the response is HTTP 422 with error code PICKUP_OUTSIDE_SERVICE_AREA and the trip is not created

**Scenario 7 — In-zone pickup proceeds**
- Given a pickup inside a valid, configured zone
- Then the fare estimate or trip creation proceeds normally with no zone error

**Scenario 8 — Zone deleted while rider is on the booking screen**
- Given a rider has a valid estimate for a zone that is then deleted by an admin
- When the rider confirms the trip
- Then trip creation returns HTTP 422 PICKUP_OUTSIDE_SERVICE_AREA and the app handles it with a user-visible message

**Scenario 9 — Request inside operating hours is accepted**
- Given the current time is inside the operating window
- When a rider submits a trip request
- Then the request proceeds normally

**Scenario 10 — Request outside operating hours is rejected**
- Given the current time is outside the operating window
- When a rider submits a trip request
- Then the request is rejected with a service-closed reason and the next opening time, and no trip is created

**Scenario 11 — In-progress trip not affected by window close**
- Given a trip is already in progress when the operating window closes
- Then the trip continues uninterrupted and only new requests are blocked

**Scenario 12 — Operating window is configuration-driven**
- Given operations updates the operating-hours configuration
- Then the new window is applied without a code change

**Scenario 13 — Boundary at open and close is deterministic**
- Given a request arrives exactly at the opening or closing minute
- Then the accept/reject decision is applied deterministically per the configured boundary rule

### Out of Scope
- Destination-based zone blocking (origin zone only)
- Per-zone operating hours (all zones share one window at MVP)
- Scheduled rides (handled by #1738)
- 24/7 operation

### Dependencies
- #1628 — Fare calculation engine / zone resolution (must be live)
- #1756 — Super admin manages service zones (must be live)
- #1630 — Driver-matching engine (triggered on creation)
- Open decision OD-001 — operating hours

---

## [API] #1630 — Driver-matching engine (nearest-by-ETA dispatch + reassignment on reject/timeout) ✏️
**Feature:** Feature 8 — Trip Request & Matching | **Sprint:** 2

**Description:** As the SheDrive platform, I want to automatically match a trip request to the available driver with the shortest ETA to the pickup point and, when she rejects or times out, reassign it to the next driver in ETA order, so that the rider is connected as quickly as possible and no request is abandoned silently.

### Background

This is the internal matching/dispatch engine, triggered immediately after a trip request is created (#1629). It is not called directly by any client app.

**Candidate pool.** For each searching trip the engine builds a candidate pool: drivers who are online, approved, and not currently assigned to a trip, whose estimated driving time (ETA) to the pickup point is 15 minutes or less. Candidates are ranked ascending by ETA (shortest first) and the pool is capped at the 20 lowest-ETA drivers. ETA is computed once at pool construction and is not recomputed mid-search.

**Proximity is measured in time, never in distance.** Both the eligibility filter and the ranking use estimated driving time (ETA) to the pickup point — the traffic-aware duration from the routing service (#1747 / #1617). Straight-line or road distance in km is never used to decide who gets offered a trip, and "nearest driver" throughout this backlog always means *lowest ETA to pickup*, not *fewest kilometres away*.

**Dispatch loop.** The engine walks the ranked list from the top, dispatching the trip to one driver at a time via #1648 with an acceptance window equal to the value configured by the super admin (#1759, default 30 seconds). On rejection (#1650) or expiry of that window, the engine advances to the next driver in the list. There is no separate "tried" list — the engine simply moves down the ranked list in order; a driver who rejects or times out is passed over and stays online and eligible for other trips.

**A driver may be on multiple pools at once.** While a driver has no assigned trip she can appear in the candidate pools of several pending trips at the same time, and more than one trip may be attempting her concurrently. The first trip she accepts wins: the moment she accepts (#1649) and is assigned, she is removed from the candidate pool of every other pending trip, and any in-flight dispatch to her on another trip is cancelled so that trip advances to its next candidate.

**Expiry is list-driven, not time-driven.** A trip is marked expired only when the engine reaches the end of its candidate list with no acceptance, or the pool was empty at construction. There is no overall search timer. Once expired, the rider sees status "expired" on her next poll (#1631) and the matching screen shows the no-driver state.

**Rider transparency.** While searching, the engine publishes the driver currently being attempted so the rider app can show "trying with [driver]" via #1631 / #1554.

### Acceptance Criteria

**Scenario 1 — Candidate pool is built by ETA to pickup (cap 20)**
- Given a trip request enters "searching" status
- When the engine builds the candidate pool
- Then only online, approved drivers not currently assigned to a trip are considered
- And each candidate's ETA to the pickup point is computed
- And any driver whose ETA to pickup is greater than 15 minutes is excluded
- And the remaining drivers are ranked ascending by ETA (shortest first) and the pool is capped at the 20 lowest-ETA drivers
- And distance in kilometres is not used for either the filter or the ranking

**Scenario 2 — Nearest-by-ETA driver is dispatched first**
- Given a candidate pool exists
- When the engine begins dispatching
- Then the trip is dispatched to the driver at the top of the ranked list (#1648) with an acceptance window equal to the configured value (#1759, default 30 seconds)

**Scenario 2a — A closer-in-km driver with a worse ETA is not preferred**
- Given driver A is 2 km from the pickup with an ETA of 12 minutes and driver B is 6 km away with an ETA of 7 minutes
- When the engine ranks the candidate pool
- Then driver B is ranked above driver A and is dispatched first, because ranking is by ETA and not by distance

**Scenario 3 — Each attempted driver is published to the rider's app**
- Given the engine dispatches the trip to a driver
- Then the driver currently being attempted is made available to the rider app (via #1631) and can be shown on the matching screen (#1554)
- And when the engine moves to the next driver, the updated driver-being-attempted is published

**Scenario 4 — Driver rejects — engine advances to the next driver**
- Given the dispatched driver rejects the trip (#1650)
- Then the engine immediately dispatches to the next driver in the ranked list (#1648)

**Scenario 5 — Acceptance window elapses — engine advances to the next driver**
- Given the configured acceptance window (default 30 seconds) elapses with no Accept or Reject
- When the server-side timer expires
- Then the engine dispatches to the next driver in the ranked list (#1648)

**Scenario 6 — Rejecting or timed-out driver stays online**
- Given a driver rejected or timed out on a trip
- Then her availability remains online and she stays eligible for other trips and pools

**Scenario 7 — A driver may appear on multiple trips' pools at once**
- Given a driver is online, approved, and has no assigned trip
- When more than one pending trip is searching and she is within 15 minutes ETA of each pickup
- Then she may be included in the candidate pool of each of those trips
- And more than one trip may attempt her at the same time

**Scenario 8 — Driver accepts one trip — removed from all other pools**
- Given a driver is a candidate (or is being attempted) on more than one pending trip
- When she accepts one trip (#1649) and is assigned to it
- Then she is removed from the candidate pool of every other pending trip
- And any in-flight dispatch to her on another trip is cancelled and that trip advances to its next candidate

**Scenario 9 — Assigned driver is not eligible for new pools**
- Given a driver is assigned to or on an active trip
- When the engine builds a candidate pool for any new trip
- Then she is not included

**Scenario 10 — Empty candidate pool — trip expired immediately**
- Given no online, approved, unassigned driver has an ETA to pickup within 15 minutes (the pool is empty at construction)
- Then the trip is marked expired immediately
- And the rider sees status "expired" on her next poll (#1631)

**Scenario 11 — End of candidate list reached — trip expired (list-driven)**
- Given the engine has dispatched to the last driver in the ranked list and none accepted (all rejected or timed out)
- Then the trip is marked expired
- And the rider sees status "expired" on her next poll (#1631)
- And no time-based ceiling is applied — expiry occurs only on list exhaustion

**Scenario 12 — Pool capped at 20 drivers**
- Given more than 20 eligible drivers have an ETA to pickup within 15 minutes
- Then only the 20 drivers with the lowest ETA are included in the pool
- And drivers beyond the top 20 are not attempted for that trip

**Scenario 13 — Acceptance window change applies to new dispatches only**
- Given the super admin changes the acceptance window from 30 to 45 seconds (#1759)
- When the change is saved while a dispatch is already in flight
- Then the in-flight dispatch keeps the window it was issued with
- And every dispatch issued after the change uses the new window

### Out of Scope
- Driver preference filters (gender, vehicle type)
- Surge pricing
- Batch matching for multiple simultaneous requests
- SOS trip prioritization
- Real-time ETA recomputation mid-search (ETA is computed once at pool construction)
- Any time-based trip expiry or stuck-trip watchdog (expiry is purely list-driven)
- Distance-based (km) candidate filtering or ranking — proximity is always measured as ETA
- Per-zone or per-driver acceptance windows (the window is a single global setting)

### Dependencies
- #1629 — Rider creates trip request (triggers the engine)
- #1645 — Driver online status and location tracking — supplies driver location/ETA inputs (must be live)
- #1747 — Platform selects fastest traffic-aware route (supplies the ETA used for filtering and ranking)
- #1759 — Super admin configures the driver acceptance window (supplies the dispatch window duration)
- #1648 — Driver retrieves pending trip request / dispatch to driver (must be live)
- #1649 — Driver accepts trip — assignment removes her from all other pools (must be live)
- #1650 — Driver rejects trip (must be live)
- #1631 — Rider polls for match status — surfaces the driver being attempted and the expired result

---

## [API] #1631 — Rider polls for match status ✏️
**Feature:** Feature 8 — Trip Request & Matching API (#1602) | **Mobile:** #1554, #1557

> Restored 2026-10-19 — removed 2026-06-22 with no comment, but #1554, #1630 and #1633 still depend on it. Expiry is list-driven per #1630.

**Description:** As the rider app, I want to ask the platform how the search for my driver is going, so that the rider sees the search, her matched driver or the no-driver state at the right moment without doing anything.

### Rules
- Polled from trip creation (#1629) until matched, expired or cancelled; after matched, #1633.
- Statuses: searching, matched, expired, cancelled. Never goes back.
- matched carries the driver card (#1555): full name, photo URL, vehicle make, model, colour, plate, average rating, ETA to pickup.
- expired: candidate list ended with no acceptance or was empty (#1630); no time window. Feeds #1557.
- cancelled: the rider cancels the search (#1715).

### Acceptance Criteria
**Scenario 1 — Still searching**
- Given the trip was created 20 seconds ago and no driver has accepted
- When the rider app polls
- Then the response is searching

**Scenario 2 — Driver accepts**
- Given a driver accepts (#1649)
- When the rider app next polls
- Then the response is matched with the driver card, e.g. ETA 6 min

**Scenario 3 — No ETA or photo**
- Given the matched driver has no photo and the ETA cannot be computed
- Then the response is matched with the photo URL and ETA set to null

**Scenario 4 — No driver found**
- Given the matching engine reached the end of its candidate list
- When the rider app next polls
- Then the response is expired

**Scenario 5 — Late poll after acceptance**
- Given the trip is already en_route_pickup
- When the rider app polls this endpoint
- Then the response is matched, never searching

**Scenario 6 — Another rider's trip**
- Given the trip ID belongs to another account or does not exist
- Then the response is not found or forbidden

**Scenario 7 — Unauthenticated request is rejected**
- Given a request has no valid rider session token
- Then it is rejected

### Out of Scope
- Push for match or no-driver (polling only)
- Trip progress after acceptance (#1633)
- Showing which driver is currently being offered the trip

### Dependencies
- #1629 — Rider creates trip request
- #1630 — Driver-matching engine
- #1649 — Driver accepts trip
- #1715 — Rider cancels a trip
- Mobile: #1554, #1555, #1557

### Mockup (ADO comment)
- Searching: https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/matching
- Driver found: https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/matching?state=confirmed
- No driver available: https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/matching?state=no-driver

---

## [API] #1785 — Booking is open only inside operating hours ✏️
**Feature:** Feature 8 — Trip Request & Matching API (#1602) | **Mobile:** #1791

> Restored 2026-10-19 as the counterpart of [Mobile] #1791. Now also returns the open/closed status so the app can show the closed state before a request. #1629 Scenarios 9–13 describe the same refusal; this story owns it.

**Description:** As the rider app, I want to know whether booking is open now and when it next opens, and to have requests outside the operating window refused, so that riders only book while SheDrive is serving.

### Rules
- There is one daily operating window in Africa/Cairo time, set by the Operations lead on Global policies (#6268). A change applies without a release.
- A status read returns `open` or `closed` and, when closed, the next opening date and time. The rider app reads it when the home screen opens or returns to the foreground (#1791).
- Trip creation (#1629) outside the window is refused with `service_closed` and the next opening time; no trip is created.
- The window includes its opening minute and excludes its closing minute.
- Only new requests are refused: a trip created before closing keeps searching and runs to its end.

### Acceptance Criteria
**Scenario 1 — Open**
- Given the window is 07:00–23:00 and it is 10:00
- When the app reads the status
- Then it is open

**Scenario 2 — Closed late at night**
- Given it is 23:30
- When the app reads the status
- Then it is closed, opening tomorrow at 07:00

**Scenario 3 — Closed early morning**
- Given it is 05:00
- When the app reads the status
- Then it is closed, opening today at 07:00

**Scenario 4 — Boundaries**
- Given a request arrives at 07:00:00, it is accepted
- Given a request arrives at 23:00:00, it is refused with service_closed

**Scenario 5 — Search running at closing time**
- Given a trip was created at 22:59 and is still searching at 23:00
- Then matching continues (#1630)

**Scenario 6 — Hours changed**
- Given operations moves closing from 23:00 to 22:00
- When the app reads the status at 22:30
- Then it is closed

**Scenario 7 — Unauthenticated request is rejected**
- Given a request has no valid rider session token
- Then it is rejected

### Out of Scope
- Different hours per zone
- Holidays and one-off closures

### Dependencies
- #1629 — Rider creates trip request
- #1630 — Driver-matching engine
- Mobile: #1791 — Rider cannot book outside operating hours
- #6268 — Operations lead sets the daily operating hours (admin screen)
- Open decision OD-001 — the starting hours

---



### Feature 9 — Driver Trip Acceptance API

---

## [API] #1649 — Driver accepts trip
**Feature:** Feature 9 — Driver Trip Acceptance | **Sprint:** 2

**Description:** As a developer, I want the trip acceptance endpoint to confirm the driver's acceptance within the configured acceptance window so that the trip status advances to accepted, the rider is notified, and the driver is directed to the active trip flow.

**Scenario 1 — Successful acceptance within window**
- Given the driver taps Accept and the request reaches the server within the acceptance window (#1759, default 30 seconds)
- When the endpoint processes the acceptance
- Then the trip status is updated to accepted
- And a match-confirmation push notification is sent to the rider via #1634
- And the response directs the driver app to the active trip / navigation-to-pickup screen

**Scenario 2 — Acceptance after server-side window expiry**
- Given the driver taps Accept but the server has already expired the window due to elapsed time or network delay
- When the endpoint processes the request
- Then a conflict error is returned: the acceptance window has expired
- And the driver app shows "This request has expired" and returns the driver to her home screen

**Scenario 3 — Trip already accepted by another driver**
- Given the trip was reassigned and accepted by a different driver before this acceptance arrived
- When the endpoint processes this request
- Then a conflict error is returned
- And the driver app shows the expired message and returns the driver to her home screen

**Scenario 4 — Double-tap prevention**
- Given the driver taps Accept and the request is already in flight
- When a duplicate acceptance request arrives for the same trip and driver
- Then the server is idempotent: a second acceptance for the same trip-driver pair does not create duplicate records or send duplicate notifications

**Scenario 5 — Unauthenticated request is rejected**
- Given a request arrives without a valid driver session token
- Then the request is rejected

**Retrieve dispatched trip request details — merged from #1648**

Before accepting or rejecting, the driver app fetches the dispatched trip's details with the remaining acceptance-window seconds.

**Scenario 6 — Trip request details returned in full**
- Given an authenticated driver has been dispatched a trip and the acceptance window has not yet expired
- When the driver app requests the trip details by ID
- Then the response includes the pickup address, destination summary, estimated distance, estimated fare, and the remaining seconds in the acceptance window
- And the driver app displays all fields with the countdown timer visible

**Scenario 7 — Trip request has already expired**
- Given the acceptance window (default 30 seconds) has already elapsed
- When the driver app requests the details
- Then the server returns a not-found or expired response
- And the driver app shows "Request expired" and returns the driver to her home screen

**Scenario 8 — Trip not dispatched to this driver**
- Given the driver requests details for a trip dispatched to a different driver
- Then the server returns a forbidden or not-found response

**Scenario 9 — Both Accept and Reject actionable while window is open**
- Given the trip details are returned and the window has not expired
- Then both the Accept and Reject (#1650) endpoints are valid targets
- And the app renders both buttons in an active, tappable state

### Dependencies
- #1630 — Driver-matching engine (dispatches the request)
- #1650 — Driver rejects trip
- #1634 — Match-confirmation push to rider
- #1759 — Super admin configures the driver acceptance window (defines the window this endpoint enforces)

---

## [API] #1650 — Driver rejects trip
**Feature:** Feature 9 — Driver Trip Acceptance | **Sprint:** 2

**Description:** As a developer, I want the trip rejection endpoint to record the driver's rejection within the acceptance window so that the trip is returned to the platform for reassignment and the driver's availability is immediately restored.

**Scenario 1 — Successful rejection within window**
- Given the driver taps Reject and the request reaches the server within the acceptance window (#1759, default 30 seconds)
- When the endpoint processes the rejection
- Then the trip is returned to the platform for reassignment via #1651
- And the driver's availability status is set back to online
- And the response directs the driver app to her home screen immediately

**Scenario 2 — Rejection after server-side window expiry**
- Given the driver taps Reject but the server has already expired the window
- When the endpoint processes the request
- Then a conflict error is returned: the acceptance window has already expired
- And the driver app shows a brief "Request already expired" message and returns the driver to her home screen

**Scenario 3 — No penalty applied**
- Given the driver has successfully rejected the trip
- When the platform records the rejection
- Then her online status is preserved
- And no rejection penalty, strike, or negative notification is generated
- And she remains eligible for the next dispatched trip

**Scenario 4 — Double-tap prevention**
- Given the driver taps Reject and the request is already in flight
- When a duplicate rejection arrives for the same trip and driver
- Then the server is idempotent and does not create duplicate records or trigger duplicate reassignments

**Scenario 5 — Unauthenticated request is rejected**
- Given a request arrives without a valid driver session token
- Then the request is rejected

---

### Feature 10 — Active Trip API

---

## [API] #1633 — Rider tracks her active trip: on the way → arrived → in trip → ended ✏️
**Feature:** Feature 10 — Active Trip | **Sprint:** 2

**Description:** As a rider, I want my active trip screen to follow the driver's real progress on its own — showing her coming, telling me when she has arrived, tracking us to the destination, and taking me to my fare at the end — so that I always know what is happening without refreshing anything or asking the driver.

### Background

This is the single endpoint the rider app polls for the whole active trip. Every screen the rider sees between "driver accepted" and "trip finished" is driven by its response — the app never decides the step on its own, it renders whatever step this endpoint reports.

**Where it starts.** #1631 owns the search: it runs from request until a driver accepts. The moment a driver accepts (#1649), the rider app stops polling #1631 and starts polling this endpoint, whose first status is `en_route_pickup`.

**Each status is a driver action, and each status is a rider screen.** Nothing here is abstract — every status in the table below is written into the trip by a driver tapping a button, and every status has exactly one rider screen that must appear when it does:

| Trip status | The driver step that sets it | What this endpoint returns | The rider screen it drives |
|---|---|---|---|
| `en_route_pickup` | Driver accepted and is driving to the pickup (#1649, #1586) | status, driver coordinates, ETA to pickup | "Your driver is on the way" — her dot moves toward the pickup pin (#1555, #1561) |
| `arrived_pickup` | Driver taps **"I've Arrived"** (#1587) | status + `arrived_at` timestamp, driver coordinates | "Your driver has arrived" — waiting counter running from `arrived_at` (#1559) |
| `trip_started` | Driver confirms the rider has boarded and starts the trip (#1589) | status + `started_at`, driver coordinates | In-trip screen — her dot moves toward the destination, waiting counter stopped (#1561) |
| `trip_ended` | Driver taps **"End Trip"** at the destination (#1591) | status + `ended_at`, final fare ready | Trip summary with the cash fare (#1564) |
| `cancelled` | Rider (#1715) or driver (#1720) cancels | status + `cancelled_by` + reason | Cancellation notice, then back to home (#1719) |

**Every transition is automatic.** The rider never taps anything to move between these screens. When the status in the response changes, the screen changes — no manual refresh, no pull-to-refresh, no rider action of any kind.

**Timestamps, not local timers.** The waiting counter is computed from `arrived_at`, not from when the rider's screen happened to load. If she force-quits and reopens the app while the driver is waiting, the counter resumes at the true elapsed time instead of restarting at 0:00.

**Driver position stays live throughout.** The driver streams GPS every 5 seconds from acceptance to completion (#1646, #1653); this endpoint always returns her most recent fix, so her dot on the rider's map is never more than 5 seconds stale in any status.

### Acceptance Criteria

**Scenario 1 — Polling starts at acceptance and reports en_route_pickup**
- Given a driver has just accepted the rider's trip request
- When the rider app switches from #1631 to this endpoint and polls
- Then the response returns status `en_route_pickup` with the driver's latest coordinates and her ETA to the pickup point
- And the rider app shows the "driver on the way" screen with the driver's dot moving toward the pickup pin

**Scenario 2 — Driver taps "I've Arrived" — rider screen switches itself to the arrived state**
- Given the rider is on the "driver on the way" screen
- When the driver taps "I've Arrived" (#1587) and the rider app next polls
- Then the response returns status `arrived_pickup` together with the `arrived_at` timestamp
- And the rider app transitions to the "Your driver has arrived" screen with no rider action and no manual refresh

**Scenario 3 — Waiting counter runs from arrived_at, not from screen load**
- Given the trip is in `arrived_pickup` and the driver has been waiting for 4 minutes
- When the rider force-quits the app and reopens it, then polls
- Then the response still carries the original `arrived_at` timestamp
- And the waiting counter resumes at 4:00 rather than restarting at 0:00

**Scenario 4 — Driver starts the trip — rider moves to the in-trip screen and the counter stops**
- Given the trip is in `arrived_pickup` with the waiting counter running
- When the driver confirms the rider has boarded and starts the trip (#1589) and the rider app next polls
- Then the response returns status `trip_started` with the `started_at` timestamp and the driver's latest coordinates
- And the rider app switches to the in-trip screen, stops the waiting counter, and shows the driver's dot moving toward the destination

**Scenario 5 — Driver ends the trip — rider is taken to her fare**
- Given the trip is in `trip_started`
- When the driver taps "End Trip" at the destination (#1591) and the rider app next polls
- Then the response returns status `trip_ended` with the `ended_at` timestamp
- And the rider app navigates automatically to the trip summary screen showing the cash fare (#1564)

**Scenario 6 — Trip is cancelled mid-flight — the rider finds out on her next poll**
- Given the trip is in `en_route_pickup` or `arrived_pickup`
- When the driver cancels (#1720) and the rider app next polls
- Then the response returns status `cancelled` with `cancelled_by` and the recorded reason
- And the rider app leaves the active trip screen and shows the cancellation outcome

**Scenario 7 — Driver's position is never more than 5 seconds stale**
- Given the driver is streaming GPS every 5 seconds (#1646, #1653)
- When the rider app polls in any active status
- Then the coordinates returned are the driver's most recent fix
- And their age does not exceed 5 seconds from her last update

**Scenario 8 — Status is reported in order and never goes backwards**
- Given the trip has advanced to a later status
- When the rider app polls
- Then the response never returns an earlier status than one it has already reported for that trip
- And the rider app is never sent back to a screen the trip has already moved past

**Scenario 9 — Driver's GPS is temporarily unavailable**
- Given the driver's device has lost its GPS fix
- When the rider app polls
- Then the current status is still returned so the screen stays correct
- And the driver's last known coordinates are returned with their timestamp so the rider app can show the position as stale rather than blank

**Scenario 10 — Trip not found or not belonging to this rider**
- Given the rider polls with a trip ID that does not exist or belongs to another account
- Then the server returns a not-found or forbidden response

**Scenario 11 — Unauthenticated request is rejected**
- Given a request arrives without a valid rider session token
- Then the request is rejected

### Out of Scope
- Writing the trip status — this endpoint only reports it; the driver's actions set it
- The search/matching phase before acceptance (#1631)
- Fare calculation at trip end (#1636) — this endpoint reports that the trip ended, not what it cost
- Cancellation fee logic (#1764) — the reason and `cancelled_by` are reported, the money is not
- Push notifications for these transitions (#1634) — polling and push are separate paths to the same state

### Dependencies
- #1649 — Driver accepts trip (hands the rider app over from #1631 to this endpoint)
- #1587 / #1589 / #1591 — Driver arrival, trip start, and trip end (the driver actions that set each status)
- #1646 — Driver updates GPS location (supplies the live driver coordinates)
- #1653 — Driver streams GPS from acceptance to completion (continuous coordinates through every trip phase)
- #1715 / #1720 — Rider and driver cancellation (set the `cancelled` status this endpoint reports)

> **Open dependency:** the API story that *writes* the `arrived_pickup` and `trip_started` transitions was #1652, which is now **Removed** in ADO with no replacement. This endpoint reads statuses that currently have no owning write story — see the trip-state-transition gap.

---

## [API] #1653 — Driver streams GPS from acceptance to completion
**Feature:** Feature 10 — Active Trip | **Sprint:** 2

**Description:** As a developer, I want the driver GPS update endpoint to accept coordinates continuously from the moment the driver accepts a trip through trip completion so that the rider can see the driver's real-time position at every stage of the journey via the live trip polling endpoint (#1633).

**Scenario 1 — GPS updates accepted during en_route_pickup**
- Given the trip is in en_route_pickup state and the driver is streaming GPS every 5 seconds
- When the driver's app sends valid coordinates
- Then the server updates the driver's live position record
- And those coordinates are immediately available to the rider app via #1633
- And the rider sees the driver's dot moving toward the pickup location

**Scenario 2 — GPS updates accepted during trip_started**
- Given the trip is in trip_started state
- When the driver's app sends valid coordinates
- Then the server updates the driver's live position record
- And the rider sees the driver's dot moving toward the destination via #1633

**Scenario 3 — GPS updates stop after trip_ended**
- Given the trip has advanced to trip_ended
- When the driver's app attempts to send further GPS updates for that trip
- Then the server does not store new coordinates against the closed trip
- And no error is returned to the driver app (silent discard)

**Scenario 4 — Valid coordinate ranges enforced**
- Given the driver sends a latitude outside −90 to 90 or a longitude outside −180 to 180
- Then the server returns a validation error
- And the driver's stored position is not updated

**Scenario 5 — GPS signal lost during active trip — app pauses updates**
- Given the driver is on an active trip but GPS signal is lost or accuracy falls below threshold
- When the mobile app detects signal loss
- Then it pauses sending updates to this endpoint
- And displays a warning to the driver
- And resumes sending updates automatically when the signal is restored

**Scenario 6 — Unauthenticated request is rejected**
- Given a request arrives without a valid driver session token
- Then the request is rejected

---

## [API] #5680 — Rider sends and receives trip chat messages 🆕
**Feature:** #1603 Active Trip — Rider API | **Sprint:** — | **Tag:** Trip chat

**Description:** As the rider app, I want to send and receive chat messages with the driver of my current trip so that the rider can coordinate pickup without sharing her phone number.

### Rules
- The conversation rules below apply to both sides of the chat; the driver side (#5683) adds only what is different for the driver.
- One conversation per trip. Only the trip's rider and its assigned driver can read it or send to it.
- Open from the moment the driver accepts until the trip is completed or cancelled. After that, sending is refused and the trip's messages are deleted: they are not kept and are not available to admins.
- A message is either text (1–300 characters after trimming) or a quick-reply key. The rider may send only the rider keys in #5678; any other key is refused.
- **Phone numbers are hidden on the server**, so no app can bypass it: any run of 7 or more digits (Latin or Arabic-Indic), including spaces, dashes, dots, brackets or a leading +, is replaced by ••••• before the message is stored or delivered. The response says when something was hidden.
- Messages are returned in the order sent. When the reader opens the chat they are marked read, and the sender sees Seen.
- When the recipient's app is not showing the chat, she gets a push: title = the sender's first name, body = the message text (numbers hidden) or the quick reply in the recipient's language. Unread messages of one trip collapse into one push with a count. Chat messages are never written to the notification inbox.
- A resent message with the same client message ID is stored once.
- More than 20 messages a minute from one sender are refused.

### Acceptance Criteria
**Scenario 1 — A number is hidden by the server**
- Given the rider app sends "Call me 0100 123 4567"
- Then the stored and delivered text is "Call me •••••" and the response says a number was hidden

**Scenario 2 — The trip is over**
- Given trip T-1042 was completed at 18:40
- When the rider sends a message at 18:41
- Then it is refused with "chat closed", and the trip's messages are no longer returned

**Scenario 3 — Not her trip**
- Given a rider who is not on trip T-1042
- When she asks for its messages
- Then the request is refused

**Scenario 4 — A driver-only quick reply**
- When the rider app sends the key "onMyWay"
- Then it is refused

**Scenario 5 — Retry after a timeout**
- Given the rider app sent message ID c-77 and timed out
- When it sends c-77 again
- Then there is still one message

**Scenario 6 — Several messages while her app is closed**
- Given the rider's app is closed
- When the driver sends 3 messages
- Then the rider has one push showing the latest message and "and 2 more"

**Scenario 7 — Unauthenticated request is rejected**
- Given a request without a valid rider session
- Then it is rejected and nothing is sent

### Out of Scope
- Attachments, typing indicator, editing or deleting messages
- Translating typed text
- Reporting messages

### Dependencies
- #5678 [Mobile] Rider chats with her driver during the trip
- #5683 [API] Driver sends and receives trip chat messages — the other side of the same conversation
- #1633 Rider tracks her active trip — the trip states that open and close the chat

### Mockup (ADO comment)
- Rider chat: https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/chat.html?state=arrived&thread=sample
- Driver chat, driving mode: https://shedrive-web.abdelrahman-arcorp.workers.dev/driver/chat.html?state=in-ride&thread=sample

---

## [API] #5683 — Driver sends and receives trip chat messages 🆕
**Feature:** #1609 Active Trip — Driver API | **Sprint:** — | **Tag:** Trip chat

**Description:** As the driver app, I want to send and receive chat messages with the rider of my current trip so that the driver can coordinate pickup without sharing her phone number.

### Rules
- The conversation rules in #5680 apply to the driver unchanged: one conversation per trip, open from acceptance until the trip ends, messages deleted afterwards, text up to 300 characters, phone numbers hidden on the server, order and Seen, push, duplicate sends and the rate limit.
- Only the driver assigned to the trip can read or send as its driver.
- The driver may send only the driver keys in #5679; any other key is refused.
- **No typing while driving:** once the trip has started, typed text from the driver is refused; her quick replies are accepted.
- Her pushes arrive while the driver app is in the background, for example while she navigates in Google Maps or Waze.

### Acceptance Criteria
**Scenario 1 — Typing in ride is refused**
- Given trip T-1042 has started
- When the driver sends typed text
- Then it is refused with "quick replies only while driving", and the quick reply "almostThere" is accepted

**Scenario 2 — Typing before boarding**
- Given trip T-1042 is in arrived_pickup
- When the driver sends "I'm at the side gate, white Corolla"
- Then it is accepted and delivered to the rider

**Scenario 3 — A rider-only quick reply**
- When the driver app sends the key "comingNow"
- Then it is refused

**Scenario 4 — Push while she navigates**
- Given the driver app is in the background behind Waze
- When the rider sends "Please wait 2 minutes"
- Then the driver gets a push from the rider with that text

**Scenario 5 — Not her trip**
- Given a driver who is not assigned to trip T-1042
- When she asks for its messages
- Then the request is refused

**Scenario 6 — Unauthenticated request is rejected**
- Given a request without a valid driver session
- Then it is rejected and nothing is sent

### Out of Scope
- As in #5680

### Dependencies
- #5679 [Mobile] Driver chats with her rider during the trip
- #5680 [API] Rider sends and receives trip chat messages — the shared conversation rules
- #1653 Driver streams GPS from acceptance to completion — the trip states the driver app runs through

### Mockup (ADO comment)
- Driver chat, before boarding: https://shedrive-web.abdelrahman-arcorp.workers.dev/driver/chat.html?state=en-route&thread=sample
- Driver chat, driving mode: https://shedrive-web.abdelrahman-arcorp.workers.dev/driver/chat.html?state=in-ride&thread=sample

---

### Feature 11 — Trip Completion & Cash Payment API

---

## [API] #1636 — Trip settlement (final fare + platform commission on completion)
**Feature:** Feature 11 — Trip Completion & Cash Payment | **Sprint:** 2

**Description:** As the trip-completion service, I want to calculate the final fare from the actual route and duration and deduct the platform commission when the driver ends the trip, so that a single settled fare is recorded for the trip and driver net earnings and platform revenue are accurate.

### Background

When the driver advances the trip to *trip_ended* (#1652), the platform settles the trip: the final fare is computed by the fare-calculation engine (#1628) from the actual trip distance and duration, the platform commission is deducted, and the driver's net earnings are recorded. Gross fare, the three fare line items, commission rate, commission amount, and driver net earnings are all stored on the trip record.

**This story ends at storage.** It computes and persists the settlement figures; it does not serve them to any app. Returning the fare to the rider's trip summary and to the driver's cash-collection screen, and recording the driver's cash-collected confirmation, are covered by #3058.

**Commission is a single global percentage** (configured via #1759), and the rate snapshot taken at acceptance time applies — not the rate in force at completion.

**The fare is settled once.** After the settlement figures are stored they are immutable, which is what guarantees that the rider and the driver are later served the same amount.

### Acceptance Criteria

**Scenario 1 — Final fare calculated on trip end**
- Given the driver advances the trip to trip_ended (#1652)
- When the platform processes the state change
- Then the final fare is calculated immediately by the fare engine (#1628) from the actual distance and duration
- And the total fare and its three line items (base fee, distance charge, time charge) are stored on the trip record

**Scenario 2 — Fare is immutable after settlement**
- Given the fare has been calculated and stored
- When any later request attempts to recalculate or overwrite it
- Then the server rejects the modification and the stored fare stands

**Scenario 3 — Fare never falls below the floor**
- Given a trip with zero or near-zero distance and duration
- Then the fare is at least the minimum fare (per #1628) and never zero or negative

**Scenario 4 — Commission calculated and stored on completion**
- Given a trip completes with total fare 100 EGP and commission rate 20%
- Then the trip record stores total_fare=100, commission_rate=20, commission_amount=20, driver_net_earnings=80

**Scenario 5 — Commission rate snapshot taken at acceptance time**
- Given the commission rate is 20% when the driver accepts the trip
- And the super admin changes it to 25% before completion (#1759)
- When the trip completes
- Then commission is calculated at 20% — the rate at acceptance

**Scenario 6 — Commission is not deducted from a cancellation fee**
- Given a trip cancelled with a fee charged
- Then commission is NOT deducted from the cancellation fee — the whole fee reaches the driver, credited to her in full (#1764)

**Scenario 7 — Settlement runs only from trip_ended**
- Given a trip that has not reached trip_ended
- When settlement is invoked for it
- Then no fare or commission is calculated or stored, and a conflict or not-ready error is returned

**Scenario 8 — Unauthenticated request is rejected**
- Given a request without a valid session token
- Then it is rejected

### Out of Scope
- Serving the fare and trip summary to the rider (#3058)
- Serving the cash-collection amount to the driver and recording her cash-collected confirmation, including the reset of her availability (#3058)
- Payout disbursement to drivers (wallet/bank integration)
- Commission reporting dashboard (separate admin story)
- Trip-completion push notification
- Receipt generation for the driver
- Fare dispute workflow

### Dependencies
- #1628 — Fare calculation engine (must be live)
- #1652 — Driver advances trip state machine (must be live — supplies the trip_ended trigger)
- #1759 — Super admin configures platform commission (must be live — supplies the commission rate)

---

## [API] #3058 — Completed-trip fare is served to rider and driver (trip summary + cash collection)
**Feature:** Feature 11 — Trip Completion & Cash Payment | **Sprint:** 2

**Description:** As the SheDrive platform, I want to serve the stored final fare and trip details to the rider's trip summary and to the driver's cash-collection screen, and to record the driver's cash-collected confirmation, so that both sides see exactly the same amount and the driver is returned to available for her next trip.

### Background

Once a trip reaches *trip_ended* and settlement has run (#1636), the final fare, its line items, and the driver's net earnings are already stored on the trip record. This story covers the two read endpoints that expose those stored values — the rider's completed-trip summary and the driver's cash-collection amount — plus the driver's confirmation that cash was collected.

**No calculation happens here.** Both endpoints return the amount exactly as stored; nothing is recalculated at retrieval time, so the rider and the driver always see the same figure.

**The rider sees the total, never the commission.** Her summary returns the total fare, its three line items (base fee, distance charge, time charge), the trip metadata, and any rating she already submitted. Commission amount, commission rate, and driver net earnings are never included in the rider response.

**The driver's confirmation closes the trip.** When the driver confirms she collected the cash, her availability is reset to available (#1645) and she becomes eligible for the next trip request.

### Acceptance Criteria

**Rider trip summary**

**Scenario 1 — Total fare and three line items returned**
- Given a trip is in trip_ended state with a settled fare
- When the rider app calls the completed-trip endpoint
- Then the response includes the total fare in EGP
- And three fare line items are included: base fee, distance charge (per-km), and time charge (per-minute)
- And the three line items sum to the total fare
- And the amount is the value stored by settlement, with no recalculation at retrieval time

**Scenario 2 — Full trip metadata included**
- Given the trip is complete and the rider requests the summary
- Then the response includes: total distance (km), trip duration (minutes), pickup address, destination address, driver full name, and vehicle make, model, colour, and plate number

**Scenario 3 — Previously submitted rating is included**
- Given the rider has submitted a star rating for this trip (#1639)
- Then the star value (1–5) and any selected tags are included in the response

**Scenario 4 — No rating submitted — rating field is absent or null**
- Given the rider has not submitted a rating (skipped or not yet rated)
- Then the rating field is null or absent and the rider app shows a placeholder

**Scenario 5 — Commission is never exposed to the rider**
- Given a settled trip where a commission was deducted
- When the rider retrieves her summary
- Then the response contains no commission rate, no commission amount, and no driver net earnings — only the total fare and its three line items

**Scenario 6 — Trip not found or not belonging to this rider**
- Given the rider requests a trip ID that does not exist or does not belong to her account
- Then the server returns a not-found or forbidden response

**Scenario 7 — Unauthenticated rider request is rejected**
- Given a request arrives without a valid rider session token
- Then the request is rejected

**Driver cash collection**

**Scenario 8 — Driver retrieves the fare for a completed trip**
- Given an authenticated driver has a trip in trip_ended state
- When she calls the driver fare endpoint
- Then the response includes the final fare amount in EGP exactly as stored on the trip record, with no recalculation at retrieval time
- And the amount populates the cash-collection screen

**Scenario 9 — Rider and driver are served the same amount**
- Given the same settled trip
- When the rider retrieves her trip summary and the driver retrieves her cash-collection amount
- Then both are served exactly the same total fare

**Scenario 10 — Driver confirms cash collected and returns to available**
- Given the driver has viewed the cash-collection screen and confirms the cash was collected
- When the confirmation is submitted
- Then the collection is recorded against the trip
- And the driver's availability status is reset to available (#1645)
- And she is eligible to receive the next trip request

**Scenario 11 — Trip is not in trip_ended state**
- Given the driver calls the fare endpoint for a trip that has not reached trip_ended
- Then a conflict or not-ready error is returned and no fare data is returned

**Scenario 12 — Trip not found or belongs to a different driver**
- Given the driver requests a trip ID that does not exist or belongs to a different driver
- Then a not-found or forbidden error is returned

**Scenario 13 — Unauthenticated driver request is rejected**
- Given a request arrives without a valid driver session token
- Then the request is rejected

### Out of Scope
- Calculating the final fare or applying the minimum-fare floor (#1636)
- Calculating or storing commission, the acceptance-time rate snapshot, and driver net earnings (#1636)
- Rating submission itself (#1639)
- Trip-completion push notification
- Receipt generation or PDF export for either side
- Payout disbursement to drivers (wallet/bank integration)
- Fare dispute workflow

### Dependencies
- #1636 — Trip settlement stores the final fare, line items, and net earnings (must be live — it is the only source of the amounts served here)
- #1652 — Driver advances trip state machine (supplies the trip_ended state these endpoints require)
- #1645 — Driver availability status (reset to available on cash-collected confirmation)
- #1639 — Rider submits driver rating (supplies the rating shown in the summary)

---

## [API] #3997 — Trip completion posts to the ledger according to fare custody 🆕
**Feature:** Feature 11 — Trip Completion & Cash Payment | **Sprint:** Phase 1

**Description:** As the trip-completion service, I want to post the correct ledger entry for a completed trip based on its custody value — which records who is holding the fare — so that a driver's balance always reflects who actually has the money, and the ledger never has to assume how a fare was collected.

### Background

Every completed trip settles to the same three numbers (#1636): fare F, platform commission C, and driver net earnings N, where F = C + N. What those numbers do not say is **who physically holds F**. That fact is captured on the trip as its **custody** value, `driver` or `platform`, set when the trip is created. In Phase 1 it is always `driver`, because the rider hands the fare to the driver at the end of the ride.

**Custody decides the ledger entry.** When `custody = driver`, she holds the fare, so she owes the platform its commission — a `trip_commission` debit of C is posted against her (#4378). When `custody = platform`, the platform holds the fare, so it owes her the net — a `trip_earnings` credit of N is posted for her. Both land on the same economic position: she is entitled to N. This story is the **one and only place** in the platform that reads custody and branches on it to choose a ledger entry.

**Why the branch exists at all.** A ledger that assumes the driver always holds the fare is correct only for as long as that assumption holds, and it fails silently the day it stops. No Phase 1 flow produces `custody = platform`; the branch is defined and tested so that the ledger, the balance and every downstream report stay right without being rewritten. **No calculation happens here** — the fare, commission and net earnings are read exactly as stored by settlement (#1636).

### Acceptance Criteria

**Scenario 1 — Cash trip (custody = driver) posts a commission debit**
- Given a trip completes with custody = driver, total fare 100 EGP and commission 20 EGP (#1636)
- Then a `trip_commission` entry of −20.00 EGP is posted to the driver's ledger (#1813), referencing the trip id
- And no `trip_earnings` entry is posted for that trip

**Scenario 2 — A platform-custody trip posts an earnings credit (verified by unit test, not acceptance test)**
- Given a trip completes with custody = platform, total fare 100 EGP and driver net earnings 80 EGP (#1636)
- Then a `trip_earnings` entry of +80.00 EGP is posted to the driver's ledger (#1813)
- And no `trip_commission` entry is posted for that trip
- **Verified by unit test, not acceptance test** — no Phase 1 flow produces `custody = platform`, so a tester cannot reach this scenario through the product

**Scenario 3 — The branch reads custody, never the payment method**
- Given a trip record whose custody value is platform
- When settlement completes
- Then a `trip_earnings` entry is posted, exactly as it would be for any other custody = platform trip
- And nothing other than the custody value plays any part in choosing which entry is posted

**Scenario 4 — Phase 1 always writes custody = driver**
- Given a Phase 1 trip, where the rider hands the fare to the driver
- When any trip is created
- Then its custody value is driver
- And every completed trip in Phase 1 therefore posts a `trip_commission` debit, never a `trip_earnings` credit

**Scenario 5 — A mixed-custody driver nets to one correct balance (verified by unit test, not acceptance test)**
- Given a driver completes a driver-custody trip (fare 100 EGP, commission 20 EGP) and, on a later date, a platform-custody trip (fare 100 EGP, net earnings 80 EGP)
- Then her ledger holds a −20.00 EGP `trip_commission` entry and a +80.00 EGP `trip_earnings` entry
- And her balance is the sum of both, +60.00 EGP, with no special-case handling for the mix — what she owes is cancelled by what she is owed automatically
- **Verified by unit test, not acceptance test** — no Phase 1 flow produces a platform-custody trip, so a tester cannot reach this scenario through the product

**Scenario 6 — Entitlement is identical under both custody values**
- Given the same trip figures — fare 100 EGP, commission 20 EGP, net earnings 80 EGP — settled once under custody = driver and, hypothetically, once more under custody = platform
- Then the driver is entitled to the same 80 EGP net earnings under both paths — as a positive earnings credit under platform custody, or as an 80 EGP reduction in what she must hand back under driver custody
- And no screen, report, or downstream story treats the two paths differently

**Scenario 7 — Posting happens once, at settlement**
- Given a trip has not yet reached trip_ended and settlement (#1636)
- When any request asks this story to post a ledger entry for it
- Then nothing is posted and a not-ready error is returned

**Scenario 8 — Posting is idempotent**
- Given a trip's settlement is retried or replayed
- Then at most one `trip_commission` or `trip_earnings` entry exists for that trip, keyed by trip id and party id (#1813)

**Scenario 9 — Fare, commission and net earnings are read, not recalculated**
- Given the fare, commission and net earnings already stored by settlement (#1636)
- When this story posts the ledger entry
- Then it uses those stored figures exactly — it performs no fare or commission calculation of its own

**Scenario 10 — Exactly one of the two entries is posted per trip**
- Given a completed trip
- Then exactly one of `trip_commission` or `trip_earnings` is posted for it — never both, and never neither

**Scenario 11 — Cancelled trips post nothing here**
- Given a trip ends in cancelled rather than completed status
- Then this story posts no `trip_commission` or `trip_earnings` entry — a cancellation's own fee logic belongs to #1764

### Out of Scope
- Calculating the fare, commission, or net earnings themselves (#1636)
- The ledger itself, its entry types, and its posting guarantees (#1813)
- Cancellation-fee ledger entries (#1764)
- Recovering a rider's outstanding fee as a surcharge on this trip (#4000) — a separate, additional posting layered onto the same trip-completion event when a surcharge applies
- Producing `custody = platform` from any live flow — no Phase 1 flow does; this story only makes the branch exist and default correctly
- Serving the fare or earnings to the rider or driver apps (#3058)
- Surge and dynamic pricing, promo codes, referral credits, tips, driver bonuses and incentives

### Dependencies
- #1636 — Trip settlement (must be live — supplies the settled fare, commission, net earnings, and the trip's custody value)
- #1813 — Admin reconciles driver balances and records settlements (must be live — owns the driver ledger this story posts into)
- #1652 — Driver advances trip state machine (supplies the trip_ended trigger)

---

## [API] #1639 — Rider submits driver rating
**Feature:** Feature 11 — Trip Completion & Cash Payment | **Sprint:** 2

**Description:** As a developer, I want the rating submission endpoint to accept a star value between 1 and 5 and an optional set of predefined tags for a completed trip so that the driver's average star rating is updated and the feedback is stored permanently on the trip record.

**Scenario 1 — Valid rating submitted — stored on trip and driver average updated**
- Given an authenticated rider submits a star value between 1 and 5 for a completed trip
- When the endpoint processes the request
- Then the rating is stored on the trip record
- And the driver's overall average star rating is recalculated to include this submission
- And a success response is returned

**Scenario 2 — Star rating is required — missing value returns validation error**
- Given the rider submits a rating request without a star value
- When the endpoint processes the request
- Then a validation error is returned: star rating is required
- And no rating is stored

**Scenario 3 — Star value must be an integer from 1 to 5**
- Given the rider submits a star value of 0, 6, or a non-integer
- When the endpoint processes the request
- Then a validation error is returned: star value must be between 1 and 5

**Scenario 4 — Tags are optional — submission without tags accepted**
- Given the rider submits a star value with no tags
- When the endpoint processes the request
- Then the rating is stored with an empty tags list
- And a success response is returned

**Scenario 5 — Only predefined tags are accepted**
- Given the rider submits a tag key not in the predefined set ("سائق آمن", "سيارة نظيفة", "وديةٌ/ودود")
- When the endpoint processes the request
- Then a validation error is returned naming the unknown tag

**Scenario 6 — Rating already submitted — conflict returned**
- Given the rider has already submitted a rating for this trip
- When she attempts to submit another rating for the same trip
- Then a conflict error is returned: a rating has already been submitted for this trip
- And the original rating is not overwritten

**Scenario 7 — Trip not found or not belonging to this rider**
- Given the rider submits a rating for a trip ID that does not exist or does not belong to her
- Then the server returns a not-found or forbidden response

**Scenario 8 — Unauthenticated request is rejected**
- Given a request arrives without a valid rider session token
- Then the request is rejected

**Scenario 9 — Rider skips rating — trip finalized as rating-skipped**
- Given a completed trip is awaiting a rating
- When the rider leaves the rating flow without submitting (skip)
- Then the trip is marked rating_skipped and finalized
- And the rider cannot return to rate this trip later
- And a later rating submission for the same trip is rejected because the trip is already finalized

---

## [API] #1654 — Driver aggregate rating is updated
**Feature:** Feature 11 — Trip Completion & Cash Payment | **Sprint:** 2

**Description:** As the SheDrive platform, I want to recalculate the driver's average rating after each new rating is submitted so that the driver's profile always reflects her current standing.

### Background

This is an internal platform process triggered after a rating is successfully stored by #1639. The platform recalculates the driver's average star rating across all rated trips (excluding skipped trips). The updated average is written to the driver's profile record. All driver-detail endpoints reflect the new average immediately on their next call. No app-to-platform call initiates this — it is triggered internally by the rating submission flow.

### Acceptance Criteria

**Scenario 1 — Aggregate rating is recalculated after a new rating**
- Given a rider has successfully submitted a rating for a driver
- When #1654 is triggered by #1639
- Then the driver's average star rating is recalculated across all rated trips
- And the updated average is stored on the driver's profile record

**Scenario 2 — Updated average is reflected immediately**
- Given the driver's aggregate rating has been updated
- When any driver-detail endpoint is called
- Then the new average is returned in the response

**Scenario 3 — Skipped trips do not affect the aggregate**
- Given a trip was completed with a skipped rating (rating_status = skipped)
- When the driver's aggregate is calculated
- Then that trip is excluded from the average calculation
- And only trips with submitted ratings are counted

**Scenario 4 — First rating sets the aggregate correctly**
- Given a driver has no prior ratings
- When the first rating (e.g., 4 stars) is submitted
- Then the driver's aggregate rating is set to 4.0

### Out of Scope
- Weighted or time-decayed rating formulas
- Exposing individual rating breakdowns to the driver
- Minimum rating threshold enforcement

### Dependencies
- #1639 — Rider submits driver rating (must be live)

---

## [API] #2978 — Driver submits rider rating 🆕
**Feature:** Feature 11 — Trip Completion & Rating | **Sprint:** 2

**Description:** As a developer, I want the rider-rating endpoint to accept a star value between 1 and 5 from the driver for a completed trip so that the rating is stored on the trip record and the rider's average star rating is kept up to date.

### Background

This is the driver-side mirror of #1639 (rider submits driver rating). It accepts a star value from 1 to 5 submitted by the authenticated driver against a completed trip she drove, stores it on the trip record, and recalculates the rider's average star rating — the same way #1654 maintains the driver's aggregate. Rating is optional: a trip that the driver never rates is simply left unrated and is never held open waiting for one, and the driver's availability is never gated on it.

The rider's aggregate rating is maintained here rather than in a separate story, mirroring what #1654 does for drivers. It is consumed by the admin rider profile (#1662) and by the driver's Rate Passenger screen (#2977), which shows the passenger's current rating before the driver rates her.

### Acceptance Criteria

**Scenario 1 — Valid rating stored and rider average updated**
- Given an authenticated driver submits a star value between 1 and 5 for a trip she completed
- When the endpoint processes the request
- Then the rating is stored on the trip record as the driver's rating of the rider
- And the rider's overall average star rating is recalculated to include this submission
- And a success response is returned

**Scenario 2 — Star value is required**
- Given the request arrives with no star value
- Then a validation error is returned: star rating is required
- And no rating is stored

**Scenario 3 — Star value must be an integer from 1 to 5**
- Given the driver submits 0, 6, or a non-integer
- Then a validation error is returned: star value must be between 1 and 5
- And no rating is stored

**Scenario 4 — Rating already submitted for this trip**
- Given the driver has already rated the rider for this trip
- When she submits another rating for the same trip
- Then a conflict error is returned and the original rating is not overwritten

**Scenario 5 — Trip must be completed**
- Given the driver submits a rating for a trip that is not yet in trip_ended
- Then the request is rejected — a rider can only be rated once the trip is complete

**Scenario 6 — Trip not found or not driven by this driver**
- Given the driver submits a rating for a trip ID that does not exist, or for a trip she did not drive
- Then the server returns a not-found or forbidden response

**Scenario 7 — Cancelled trips cannot be rated**
- Given the trip was cancelled by either party (#1715 / #1720)
- When a rating is submitted for it
- Then the request is rejected

**Scenario 8 — Skipping is not an error**
- Given a completed trip that the driver never rates
- Then the trip remains valid and finalized with no rider rating recorded
- And the rider's average is unaffected
- And nothing about the driver's availability or next dispatch depends on it

**Scenario 9 — Rider with no ratings yet**
- Given a rider who has never been rated
- When her rating is requested (e.g. by #2977 or the admin rider profile)
- Then a clear no-rating-yet value is returned rather than a zero or a null that reads as 0 stars

**Scenario 10 — Rating average is computed the same way as the driver aggregate**
- Given a rider with several ratings
- Then her average is the mean of all submitted star values, exposed to one decimal place, with the total count of ratings — consistent with #1654

**Scenario 11 — Unauthenticated request is rejected**
- Given a request arrives without a valid driver session token
- Then the request is rejected

**Scenario 12 — The rider is never shown who rated her or how**
- Given a driver has rated a rider
- Then no endpoint exposes that individual rating to the rider, only her own aggregate where applicable

### Out of Scope
- Predefined feedback tags or free-text comments on the rider
- Suspending or blocking a rider on the basis of a low rating (suspension is #1740 / #1687)
- Using the rider rating in matching or dispatch decisions
- Surfacing the rider's rating in the rider's own app
- Editing or deleting a submitted rating

### Dependencies
- #2977 — Driver rates the rider after trip completion (Mobile counterpart)
- #1636 — Trip settlement (the trip must be completed before it can be rated)
- #1654 — Driver aggregate rating is updated (the pattern this mirrors for riders)
- #1662 — Admin views rider profile (consumer of the rider aggregate rating)

---

### Feature 12 — Trip History API

---

## [API] #1641 — Rider retrieves trip history
**Feature:** Feature 12 — Trip History | **Sprint:** 2

**Description:** As a developer, I want the rider trip history endpoints to return a paginated list of the rider's completed trips and the full detail of any individual trip so that the rider app can display history summaries in a list and allow the rider to drill into the full fare breakdown and driver details for any past trip.

**Scenario 1 — Rider has completed trips — paginated list returned most recent first**
- Given an authenticated rider has at least one completed trip
- When the rider app calls the history list endpoint
- Then the response returns a paginated list of trips sorted most recent first
- And each entry includes: trip date, destination name or address, total fare paid (EGP), and status = "Completed"

**Scenario 2 — Rider has no trips — empty list returned**
- Given an authenticated rider has never completed a trip
- When the rider app calls the history list endpoint
- Then the response returns an empty list
- And the rider app shows an empty state message

**Scenario 3 — Pagination works correctly**
- Given the rider has more trips than fit on one page
- When the rider app requests subsequent pages using the pagination cursor or page number
- Then the next page of trips is returned in the correct order
- And no trips are duplicated or skipped across pages

**Scenario 4 — Individual trip detail returns full fare breakdown**
- Given an authenticated rider requests the detail endpoint for a specific trip ID
- When the endpoint processes the request
- Then the response includes: date and time, pickup address, destination address, total fare (EGP), fare breakdown (base fee + distance charge + time charge), trip duration (minutes), distance (km), driver full name, and vehicle make, model, color, and plate number

**Scenario 5 — Rating included if submitted**
- Given the rider submitted a star rating for the trip
- When the detail endpoint returns the response
- Then the star value (1–5) and any selected tags are included

**Scenario 6 — Rating absent if not submitted**
- Given the rider skipped the rating for the trip
- When the detail endpoint returns the response
- Then the rating field is null or absent

**Scenario 7 — Trip not belonging to this rider returns forbidden**
- Given the rider requests a trip ID that belongs to a different account
- Then the server returns a forbidden or not-found response

**Scenario 8 — Unauthenticated request is rejected**
- Given a request arrives without a valid rider session token
- Then the request is rejected

---

## [API] #5912 — Rider trip history returns her completed trips by period 🆕
**Feature:** Feature 12 — Trip History (#1605) | **Sprint:** — | **Mobile:** #1567

**Description:** As the rider app, I want the rider's completed trips for today, this week or this month, one summary per trip, so that the Trip History screen shows exactly what she expects to see.

### Rules
- Returns only her completed trips (ended by the driver, #1591). Cancelled, expired and in-progress trips are not returned.
- Scoped to one period (table below), judged on the time the trip ended. There is no unbounded “all” value.
- Newest first, in pages of 20. A page cursor fetches the next page with no trip repeated or skipped.
- Each trip returns the fields in the row table below — nothing else. The full record is #1714.
- A period with no trips returns an empty list; the app shows its “No trips yet” state.

### Period filter
| Value | Screen tab | Covers (Africa/Cairo) |
|---|---|---|
| `today` (default) | Today | 00:00 today until now |
| `this_week` | This Week | 00:00 on Saturday of the current week until now |
| `this_month` | This Month | 00:00 on the 1st of the current month until now |

### What each row returns
| Field | Shown on the screen as | Notes |
|---|---|---|
| Trip ID | Not shown — opens the trip detail | Used to call #1714 |
| Trip date | “Mon, June 8” | Date of the trip's end; date only |
| Pickup area | First line, labelled Pickup | Area name, e.g. “Sheikh Zayed City, Giza”, not the street address |
| Destination area | Second line, labelled Destination | Area name |
| Status | “Completed” badge | Always completed |
| Trip fare (EGP) | “650 LE — Trip Fare” | What she paid for the trip — the same figure as the Total in #1714 |
| Driver first name and photo URL | Avatar + first name, e.g. “Noura” | Photo may be null; the app then shows the initial |

### Acceptance Criteria
**Scenario 1 — Today is the default**
- Given trips that ended today at 09:10 and yesterday at 18:00
- When the app asks with no period
- Then only today's trip is returned

**Scenario 2 — This week starts on Saturday**
- Given today is Tuesday
- When the app asks for this_week
- Then a trip that ended Saturday at 08:00 is returned and one that ended Friday is not

**Scenario 3 — Pages**
- Given 45 completed trips this month
- When the app pages through this_month
- Then it gets 20, 20 and 5 trips, none twice

**Scenario 4 — Cancelled trip left out**
- Given she cancelled a trip this morning
- Then it is not in today's list

**Scenario 5 — Unauthenticated request is rejected**
- Given a request has no valid rider session token
- Then it is rejected

### Out of Scope
- Cancelled trips
- Searching or exporting history
- The trip detail (#1714)

### Dependencies
- Mobile: #1567 — Rider views trip history
- #1714 — Rider retrieves past trip detail
- #1591 — Driver ends the trip
- #1641 — Rider retrieves trip history (earlier version, Closed)

### Mockup (ADO comment)
- Trip history: https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/history
- Figma screens attached: Rider - Trip History.png, Rider - Trip History - No Trip Yet.png. The Back to Home button is screen-only.

---

## [API] #1714 — Rider retrieves past trip detail ✏️
**Feature:** Feature 12 — Trip History (#1605) | **Sprint:** — | **Mobile:** #1568

> Restored 2026-10-19 as the counterpart of #1568, with the fields the Trip Details screen shows.

**Description:** As the rider app, I want the full record of one of the rider's completed trips, so that the Trip Details screen can show its fare breakdown, route, driver and her rating.

### Rules
- Returns one of her own completed trips. Every amount is the settled figure stored when the trip ended (#1636) — never recomputed — so it matches what she saw on her trip summary (#1564).
- The fare lines are Base fare, Distance and Duration, plus **Outstanding fee from a previous trip** only when an earlier fee was recovered on this trip (#3999). The lines add up to the Total. Fares are VAT-inclusive: there is no Taxes line and no waiting fee.
- Her rating is the stars (1–5) and tags she gave (#1565), or null when she has not rated. After she rates from this screen (#1639) the next read returns it.
- Every driver is approved, so the Verified badge is always shown — it is not a field.

### What the response returns
| Field | Shown on the screen as | Notes |
|---|---|---|
| Trip reference | “Trip ID #46821” |  |
| Status | “Completed” badge | Always completed |
| Start date and time | Header “Mon, Jun 8 · 2:38 PM” | Africa/Cairo |
| Total fare (EGP) | “650.00 EGP” | Two decimals; equals the sum of the lines |
| Fare lines | Breakdown rows + Total | Label and amount per line, see Rules |
| Pickup and destination | Address card and the two map pins | Full address, area name for the pin label, and coordinates |
| Start and end time | “2:38 PM Start”, “5:03 PM End” |  |
| Driver | Driver card | Photo URL (or null), full name, vehicle make and model, colour, plate number, average rating, completed rides count |
| Her rating | “Your Rating” stars and tags, or “Rate this trip” | Null when unrated |
| Distance | “128.5 Km” | km, one decimal |
| Duration | “2h 18m” | Minutes; the app formats it |
| Payment method | “Cash” |  |

### Acceptance Criteria
**Scenario 1 — Lines add up**
- Given a trip with base fare 25.00, distance 96.00 and duration 21.00
- Then the Total is 142.00 EGP with three lines

**Scenario 2 — Recovered fee on this trip**
- Given a 20.00 EGP fee from an earlier trip was recovered on this one
- Then a fourth line “Outstanding fee from a previous trip — 20.00” is returned and the Total is 162.00

**Scenario 3 — Rated later**
- Given she skipped rating this trip
- Then her rating is null
- And after she submits 4 stars with “ودود” (#1639) the next read returns them

**Scenario 4 — Driver without a photo**
- Given the driver has no photo
- Then the photo URL is null

**Scenario 5 — Not hers or not completed**
- Given a trip ID of another rider, or of a trip she cancelled
- Then the response is not found

**Scenario 6 — Unauthenticated request is rejected**
- Given a request has no valid rider session token
- Then it is rejected

### Out of Scope
- A drawn route line — the map shows the two pins only
- A downloadable receipt
- Disputing a fare
- A written comment with the rating — ratings are stars and tags only

### Dependencies
- Mobile: #1568 — Rider views past trip detail and rates unrated trips
- #1636 — Trip settlement (stores the fare lines)
- #1639 — Rider submits driver rating
- #3999 — Rider sees the recovered fee on her fare summary

### Mockup (ADO comment)
- Trip detail: https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/trip-detail
- Figma screens attached: Rider - Trip Details.png. It shows Waiting Fee, Cancellation Fee and Taxes lines and a written rating comment; none of these exist in the platform — the lines in this story are the ones the fare engine produces. Flagged to design.

---


## [API] #1655 — Driver retrieves trip history
**Feature:** Feature 12 — Trip History | **Sprint:** 2

**Description:** As a developer, I want the driver trip history endpoints to return a paginated list of the driver's completed trips and the full detail of any individual trip so that the driver app can display earnings activity and allow the driver to review the route details and rider rating for any past trip.

**Scenario 1 — Driver has completed trips — paginated list returned most recent first**
- Given an authenticated driver has at least one completed trip
- When the driver app calls the history list endpoint
- Then the response returns a paginated list of trips sorted most recent first
- And each entry includes: trip date, destination area, and cash fare collected (EGP) and commission

**Scenario 2 — Driver has no trips — empty list returned**
- Given an authenticated driver has not completed any trips
- When the driver app calls the history list endpoint
- Then the response returns an empty list
- And the driver app shows an empty state message

**Scenario 3 — Pagination works correctly**
- Given the driver has more trips than fit on one page
- When the driver app requests subsequent pages
- Then the next page of trips is returned in the correct order
- And no trips are duplicated or skipped across pages



**Scenario 4 — Rider rating included if submitted**
- Given the rider submitted a star rating for the trip
- When the driver requests the trip detail
- Then the star value (1–5) is included in the response

**Scenario 5 — Rider did not rate — rating field indicates no rating given**
- Given the rider skipped or did not submit a rating for the trip
- When the driver requests the trip detail
- Then the rating field is null or absent
- And the driver app displays "لم يتم التقييم" (No rating given)

**Scenario 6 — Trip not belonging to this driver returns forbidden**
- Given the driver requests a trip ID that belongs to a different driver's account
- Then the server returns a forbidden or not-found response

**Scenario 7 — Unauthenticated request is rejected**
- Given a request arrives without a valid driver session token
- Then the request is rejected

---

## [API] #1718 — Driver retrieves past trip detail 🆕
**Feature:** Feature 12 — Trip History | **Sprint:** 2

**Description:** As the driver app, I want to retrieve the full details of a single past completed trip so that the trip detail screen can display the route, duration, fare collected, and the rating the rider gave.

### Background

Called when a driver taps a row in her trip history list (#1593). The endpoint returns the full detail record for a single completed trip driven by the authenticated driver. The response includes all fields needed to populate the driver's trip detail screen: trip date and time, pickup address, destination address, cash fare collected (EGP), trip duration (minutes), distance (km), and the rider's rating if one was submitted. If the rider skipped the rating, the response indicates this with a null rating or the localised "لم يتم التقييم" value.

### Acceptance Criteria

**Scenario 1 — Driver retrieves detail of a rated completed trip**
- Given the authenticated driver requests the detail for a past trip that the rider rated
- When the endpoint processes the request
- Then the response includes: trip date and time, pickup address, destination address, cash fare collected (EGP), trip duration (minutes), distance (km), and the star rating the rider submitted

**Scenario 2 — Driver retrieves detail of an unrated trip**
- Given the authenticated driver requests the detail for a past trip the rider did not rate or skipped
- When the endpoint processes the request
- Then all trip detail fields are returned as in Scenario 1
- And the rating field is null or shows "لم يتم التقييم" (No rating given)

**Scenario 3 — Trip ID not found or belongs to a different driver**
- Given the driver requests a trip ID that does not exist or belongs to a different driver
- When the endpoint processes the request
- Then a not-found or forbidden error is returned
- And no trip data is disclosed

**Scenario 4 — Unauthenticated request is rejected**
- Given no valid driver session token is provided
- Then the request is rejected with an authentication error

### Out of Scope
- Responding to or disputing a rider rating
- Contacting the rider
- SOS history

### Dependencies
- #1619 — Session validation (must be live)
- #1636 — Final fare calculation (fare data source)
- #1639 — Rider submits driver rating (rating data source)

---

## [API] #4022 — Driver trip history returns all trip outcomes with today, week and month filters 🆕
**Feature:** Feature 12 — Trip History | **Sprint:** 2

**Description:** As the driver app, I want the trip history list endpoint to return both completed and cancelled trips, scoped to a period of today, this week or this month, so that a driver can review her activity for a chosen period, including the trips that ended in cancellation.

### Background

#1655 defined the driver trip history list as **completed trips only**. That is not the whole of a driver's activity: trips that she or the rider cancelled belong to the same record, and a driver who cannot see them reads her own history as incomplete — and raises support tickets about "missing" trips. This story widens the same list endpoint to return both completed and cancelled trips, and scopes it to a period of today, this week or this month.

The Trip History screen shows three period tabs — **Today**, **This Week**, **This Month** — with **Today** selected when the screen opens. There is no "All" tab, so the endpoint no longer offers an unbounded history: `today` is the default when the parameter is omitted. Each row is a summary card only; the full record lives on the trip detail screen (#1718) behind the row's chevron.

#### What a list row carries

| Field | Shown on the card as | Notes |
|---|---|---|
| Trip date | Card header, e.g. "Mon, June 8" | Date only on the card. The time of day is a trip detail field (#1718), not a list field. |
| Pickup area | First line, labelled "Pickup" | Area name, e.g. "Sheikh Zayed City, Giza" — not a full street address. |
| Destination area | Second line, labelled "Destination" | Area name, same shape as pickup. |
| Outcome | Status badge — "Completed" or "Cancelled" | **Two values only.** The badge is the entire difference between a completed and a cancelled card — see Outcomes returned below. |
| Trip fare (EGP) | Amount + "Trip Fare" | Present on a **completed** row only. A cancelled row returns no fare value at all and the card renders a dash. **Commission is not a list field** — see Out of Scope. |
| Rider name | Avatar initial + first name | The rider the driver carried, so she can recognise the trip. Display name and avatar image reference; the avatar initial is derived by the app. |
| Trip identifier | Not rendered — backs the chevron | Lets the app open the trip detail record (#1718). |

#### Outcomes returned

The list returns **completed and cancelled** trips. A cancelled card differs from a completed one in exactly two ways: **the status badge reads "Cancelled"**, and **the fare shows a dash instead of an amount**. Nothing else changes. The list does *not* say who cancelled, does *not* carry a cancellation reason, and shows no extra label, icon or line of any kind on a cancelled card.

| Badge on the card | Which trips it covers | Trip fare on the row |
|---|---|---|
| Completed | Driver tapped "End Trip" (#1591, status `trip_ended`) | The cash fare collected from the rider. |
| Cancelled | Rider cancelled (#1715) **or** driver cancelled (#1720) — status `cancelled`, either value of `cancelled_by`. Both render identically. | **None.** No amount is returned and the card renders a dash — not 0.00, and not a cancellation fee, even where one was credited (#1764). |

Trips that never reached this driver — still searching, or expired with no match — never appear in any driver's history. Who cancelled and why are trip detail fields (#1718); a driver who needs that opens the trip.

#### Period filter

| Filter value | Screen tab | Period covered (Africa/Cairo) | Notes |
|---|---|---|---|
| `today` (default) | Today | 00:00:00 today until now | Applied when the parameter is omitted. This is the tab selected when the screen opens. |
| `this_week` | This Week | 00:00:00 on the Saturday of the current week until now | The Egyptian week starts on Saturday. |
| `this_month` | This Month | 00:00:00 on the 1st of the current month until now | — |

There is no unbounded "all history" value. The `all` value described in the earlier revision of this story is **removed**: every request is scoped to one of the three periods above. This narrows the #1655 behaviour, so any caller that relied on an unfiltered response must now choose a period.

The filter is evaluated against the moment the trip reached its final outcome — the end time for a completed trip, the cancellation time for a cancelled one — not the time the trip was requested. All period boundaries are computed in **Africa/Cairo** local time, not UTC and not the device timezone.

### Acceptance Criteria

**Scenario 1 — Today is the default period**
- Given an authenticated driver has trips that ended today and trips that ended on earlier days
- When the driver app calls the history list endpoint with no filter parameter
- Then only the trips that reached their final outcome from 00:00:00 today (Africa/Cairo) onwards are returned
- And the response is identical to an explicit `today` request

**Scenario 2 — Completed and cancelled trips both appear**
- Given the selected period contains completed trips and cancelled trips
- When the driver app calls the endpoint with that filter
- Then both are returned in one list, sorted most recent first
- And each entry carries its outcome as either completed or cancelled

**Scenario 3 — A row carries the fields the card renders**
- Given the list contains any trip
- When the response is returned
- Then each entry includes the trip date, the pickup area, the destination area, the outcome, the trip fare in EGP, the rider's display name and avatar reference, and a trip identifier
- And a cancelled entry carries no additional field beyond this set, and no fare value

**Scenario 4 — A completed row carries the fare collected**
- Given the list contains a completed trip
- When the response is returned
- Then that entry is marked completed and its fare is the cash fare collected from the rider in EGP

**Scenario 5 — A cancelled row differs only by its status**
- Given the list contains a cancelled trip
- When the response is returned
- Then that entry is marked cancelled
- And it carries no cancellation reason
- And it does not identify who cancelled the trip
- And it carries no fare value, so the card renders a dash rather than an amount
- And this holds whether or not a cancellation fee was credited to the driver (#1764)

**Scenario 6 — Rider-cancelled and driver-cancelled rows are indistinguishable on the list**
- Given the list contains a trip the rider cancelled and a trip the driver cancelled
- When the response is returned
- Then both entries carry the same cancelled outcome value
- And neither entry carries a fare value
- And nothing in either entry reveals which party cancelled
- And the party who cancelled remains available on the trip detail record (#1718)

**Scenario 7 — Commission is not returned on the list**
- Given the list contains completed and cancelled trips
- When the response is returned
- Then no entry carries a commission figure
- And commission remains available on the trip detail record (#1718), where it is deducted from completed trips only and is zero on cancelled trips

**Scenario 8 — Filter this week**
- Given the driver has trips from the current week and from the previous week
- When the driver app calls the endpoint with the filter set to `this_week`
- Then only the trips that reached their final outcome from 00:00:00 on the Saturday of the current week (Africa/Cairo) onwards are returned
- And no trip from the previous week appears in the response

**Scenario 9 — Filter this month**
- Given the driver has trips from the current calendar month and from the previous month
- When the driver app calls the endpoint with the filter set to `this_month`
- Then only the trips that reached their final outcome from 00:00:00 on the 1st of the current month (Africa/Cairo) onwards are returned
- And no trip from the previous month appears in the response

**Scenario 10 — Period boundary is evaluated in Cairo local time**
- Given a trip ended at 23:50 Africa/Cairo yesterday and another ended at 00:10 Africa/Cairo today
- When the driver app calls the endpoint with the filter set to `today`
- Then only the 00:10 trip is returned
- And the result is identical regardless of the device timezone the request originates from

**Scenario 11 — The filter is applied before pagination**
- Given the selected period contains more trips than fit on one page
- When the driver app requests subsequent pages with the same filter
- Then paging walks only the trips inside the selected period
- And no trip is duplicated or skipped across pages
- And any total count in the response reflects the filtered set, not the driver's whole history

**Scenario 12 — No trips in the selected period**
- Given the driver has history but no trip reached its final outcome inside the selected period
- When the endpoint is called with that filter
- Then an empty list is returned with a success response, not an error
- And the driver app shows a period-specific empty state

**Scenario 13 — Unrecognised filter value is rejected**
- Given the request carries a filter value that is not one of `today`, `this_week` or `this_month`
- When the endpoint processes the request
- Then a validation error is returned
- And no trip data is returned
- And this includes the value `all`, which is no longer accepted

**Scenario 14 — Only this driver's trips are returned**
- Given other drivers have trips inside the same period
- When the authenticated driver calls the endpoint with any filter
- Then only trips driven by the authenticated driver are returned

**Scenario 15 — Unauthenticated request is rejected**
- Given a request arrives without a valid driver session token
- Then the request is rejected with an authentication error

### Out of Scope
- An "All" period tab or a custom "from / to" date range picker — only the three fixed periods
- Who cancelled the trip, and the cancellation reason, on the list row — both owned by trip detail (#1718)
- Commission on the list row, and any cancellation fee amount on a cancelled list row — both owned by trip detail (#1718)
- The time of day on the list row — the card shows the date only
- Separate badges for rider-cancelled and driver-cancelled — one "Cancelled" badge covers both
- Filtering by outcome type (completed only, cancelled only)
- Period earnings totals or summary figures on the list — owned by Earnings (#1776)
- Exporting, sharing or printing the history
- The content of a single trip detail record — owned by #1718
- Disputing a cancellation or a cancellation fee

### Dependencies
- #1655 — Driver retrieves trip history (this story widens and re-scopes the same list endpoint)
- #1718 — Driver retrieves past trip detail (the row tap target, and the home of commission, trip time, who cancelled and the cancellation reason)
- #1715 — Rider cancels a trip (source of cancelled rows)
- #1720 — Rider and driver cancellation (source of cancelled rows)
- #1764 — Cancellation fees are charged after grace period (deliberately *not* surfaced on the list row)
- #1619 — Auth middleware validates session tokens (must be live)

---

## [API] #6688 — Trips get a short ID, fare lines as a list, start and end times and duration in minutes 🆕
**Feature:** #1605 | **Sprint:** — | **Requested by:** mobile team, 2026-11-08

**Description:** As the rider app, I want every trip to carry a short, readable ID and the trip responses to return the fare as a list of lines, the start and end date-time and the duration in minutes, so that the trip history and trip details screens show them without the app working anything out.

### Rules
- Short trip ID: `SD-` + 6 characters from A–Z and 2–9, leaving out O, I, L, 0 and 1 (e.g. `SD-7K3Q9M`). Issued when the trip is requested (#1629), unique, never reused. Trips made before this change get one too.
- The short ID replaces the long reference (#SDR-20260602-0041) wherever a trip ID is shown to a rider or a driver: active trip, trip summary, trip history, trip details and fee history.
- Date-times are ISO 8601 with the Cairo offset, e.g. `2026-11-08T14:38:00+02:00`.

| Field | Shown on the screen as | Returned by |
|---|---|---|
| `trip_id` | “Trip ID #46821” → “SD-7K3Q9M” | Every trip response |
| `fare_lines` | Breakdown rows above the Total | Trip details (#1714), trip summary (#3058) |
| `total` | “Total 650.00 EGP” | Equals the sum of `fare_lines` |
| `started_at` | “2:38 PM Start”; the date on the history card | Trip details, trip history (#5912) |
| `ended_at` | “5:03 PM End” | Trip details, trip history |
| `duration_minutes` | “Duration 2h 18m” | Trip details, trip summary. Whole minutes from start to end, at least 1; the app formats it |

- Each fare line is `{code, label_en, label_ar, amount}` in display order. Lines today: `base_fare`, `distance_fare`, `duration_fare`, and `recovered_fee` only when an outstanding fee was recovered on that trip (#4000). A line of 0.00 is left out.
- Figma's Waiting Fee, Cancellation Fee and Taxes rows are sample data — the fare engine does not produce them.

### Acceptance Criteria
**Scenario 1 — Trip details**
- Given a trip started 14:38, ended 17:03, with base 5.00, distance 32.00, duration 18.00 and a recovered fee of 20.00
- Then the response returns `SD-7K3Q9M`, four fare lines, a total of 75.00, both date-times and `duration_minutes` 145

**Scenario 2 — No recovered fee**
- Given nothing was recovered on the trip
- Then `fare_lines` has three lines and no `recovered_fee`

**Scenario 3 — Trip from before the change**
- When a rider opens a trip made before short IDs existed
- Then it returns a short ID, and the same one every time

**Scenario 4 — Unauthenticated request is rejected**
- Given a request without a valid session token
- Then it is rejected and no trip data is returned

### Out of Scope
- Changing what the fare engine charges (#1628)
- Searching for a trip by its ID

### Dependencies
- #1629 — Rider creates trip request
- #1714 — Rider retrieves past trip detail
- #5912 — Rider trip history
- #3058 — Completed-trip fare is served
- Mobile: #1567 — Rider views trip history; #1568 — Rider views past trip detail

### Mockup (ADO comment)
- Trip history: https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/history
- Trip details: https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/trip-detail
- Figma screens with red boxes (in `docs/design/api-requests-2026-11-08/`): S2-trip-details.png, S2-trip-history.png

---

### Feature 13 — Admin Rider Management API

---

### Feature 18 — Driver Earnings API

---

## [API] #1735 — Driver views earnings dashboard 🆕
**Feature:** Feature 18 — Driver Earnings API | **Sprint:** 2

**Description:** As the driver app, I want to retrieve the authenticated driver's earnings summary so that the earnings dashboard can display accurate income figures.

### Background

This endpoint returns aggregated earnings data for the authenticated driver, broken into three time windows: today (from midnight local time), this week (from Monday midnight), and this month (from the 1st of the month). Each window returns total_earnings_egp and trip_count. The response also includes a paginated list of recent completed trips with date, pickup_area, destination_area, and fare_egp. Only completed trips are counted. Cancelled trips are excluded.

### Acceptance Criteria

**Scenario 1 — Earnings returned for driver with completed trips**
- Given an authenticated driver with at least one completed trip sends a GET request
- When the endpoint is called
- Then the response includes today, this_week, and this_month summaries
- And each summary includes total_earnings_egp and trip_count
- And a paginated list of recent trips is included

**Scenario 2 — Zero earnings returned for driver with no trips**
- Given an authenticated driver with no completed trips sends a GET request
- Then the response returns 0 for all earnings and trip counts
- And the recent trips list is empty

**Scenario 3 — Cancelled trips are excluded from earnings**
- Given a driver has trips in cancelled state
- When the earnings endpoint is called
- Then cancelled trips do not appear in earnings totals or the recent trips list

**Scenario 4 — Unauthenticated request is rejected**
- Given a request arrives without a valid auth token
- Then the platform rejects it via #1619

### Out of Scope
- Custom date range filtering
- Earnings export
- Tip amounts

### Dependencies
- #1619 — Authentication service (must be live)

---

## [API] #7036 — Driver earnings — period filter with online time, acceptance rate and rating 🆕
**Feature:** Feature 18 — Driver Earnings API | **Sprint:** TBD | **Tag:** API

**Description:** As the driver app, I want the earnings endpoint to filter by today, this week or this month and return her online time, acceptance rate and average rating for that period so that the earnings dashboard shows figures that match the selected tab.

### Rules
- `GET /Trips/v1.0/GetDriverEarnings` already exists (#1735). It now takes `period`: `today`, `thisWeek` or `thisMonth`. Missing → `today`.
- Periods run in Cairo time up to now: today from 00:00, this week from Monday 00:00, this month from the 1st at 00:00.
- Everything in the response — earnings total, trip count, trip list and the three new fields — covers the selected period only.
- The lifetime rating on the driver profile is not changed; `averageRating` is the period's figure.

### New response fields
| Field | Type | Meaning | No data in the period | Shown on the screen as |
|---|---|---|---|---|
| `onlineTimeMinutes` | Integer | Minutes she was online inside the period, rounded down. A session that began before the period counts from the period start; a session still open counts up to now. | 0 | Online time |
| `acceptanceRate` | Whole number, 0–100 | Requests she accepted ÷ requests offered to her in the period × 100, rounded to the nearest whole number. A request that timed out unanswered counts as not accepted. | null (no requests offered) | Acceptance rate |
| `averageRating` | Number 1.0–5.0, one decimal | Average of the rider ratings on her trips completed in the period. | null (no rated trips) | Avg. rating |

### Acceptance Criteria

**Scenario 1 — This week**
- Given today is Wednesday 18 Nov 2026 and this week she was online 200 minutes on Monday and 130 minutes today
- And she was offered 20 requests: accepted 18, declined 1, let 1 time out
- And her 3 completed trips this week were rated 5, 5 and 4
- When the app requests `period=thisWeek`
- Then the response has `onlineTimeMinutes` = 330, `acceptanceRate` = 90, `averageRating` = 4.7

**Scenario 2 — A session across midnight**
- Given she went online yesterday at 23:30 and offline today at 00:45
- Then `period=today` counts 45 minutes of it

**Scenario 3 — Nothing offered, nothing rated**
- Given she was online 60 minutes today and was offered no requests
- Then `period=today` returns `onlineTimeMinutes` = 60, `acceptanceRate` = null, `averageRating` = null

**Scenario 4 — Unknown period**
- When the app requests `period=lastYear`
- Then the response is 400 "Invalid period" and returns no figures

**Scenario 5 — Unauthenticated request is rejected**
- Given a request arrives without a valid driver token
- Then the platform rejects it via #1619

### Out of Scope
- Custom date ranges
- Changing the lifetime rating on the driver profile

### Dependencies
- #1735 — [API] Driver views earnings dashboard (the existing endpoint)
- #1736 — [Mobile] Driver views earnings dashboard (the screen these fields fill)
- #1649 — [API] Driver accepts trip (offered and accepted requests)

### Mockup (ADO comment)
- Driver earnings: https://shedrive-web.abdelrahman-arcorp.workers.dev/driver/earnings.html
- Figma screens (attached): Driver - Earnings.png, Driver - Earnings + This Week.png (`docs/design/figma-driver/`)

---

## [API] #1781 — Driver retrieves her balance and statement ♻️
**Feature:** Feature 18 — Driver Earnings API | **Sprint:** Phase 1

**Description:** As the driver app, I want to retrieve the driver's current balance and the transactions behind it so that she can see exactly what she owes the platform, what the platform owes her, and how every movement arose.

### Background

This is the driver-facing read over the balance ledger (#4378). It returns one signed balance in EGP plus a paginated statement of the entries that produced it — it never calculates anything itself — the balance it returns is always the sum of the stored ledger entries, never a figure recomputed from trip records.

**The sign carries the meaning.** A negative balance is money the driver owes the platform (the normal Phase 1 cash case: she keeps the fare, the commission is a debt). A positive balance is money the platform owes her, reduced only by a payout Finance records against it (#4001). The response exposes both readings explicitly — **outstanding** (what she owes, zero when the balance is positive) and **available** (what SheDrive owes her, zero when the balance is negative) — so the app never has to interpret a sign. Each statement row returns the entry type, the signed amount, the timestamp (UTC+2), a human-readable description, and the id of the source record so the app can deep-link to the trip, settlement, or payout behind it.

**The commission percentage is still never exposed.** A trip-commission row returns the EGP amount owed on that trip and the trip reference — not the rate, and not the gross fare (#1766). The response also carries the last settlement (amount and date) and the configured outstanding balance limit (#3994) so the app can warn the driver before she is blocked from going online (#3996).

### Acceptance Criteria

**Scenario 1 — Returns the current balance**
- Given an approved driver whose ledger entries sum to −45.50 EGP
- When she requests her balance with a valid driver session token
- Then the response is 200 and returns balance = −45.50, outstanding = 45.50, available = 0.00, currency = EGP
- And it returns an as-of timestamp expressed in UTC+2

**Scenario 2 — Cash trip appears as an amount owed, without the rate or the gross fare**
- Given the driver completes a cash trip with a 20 EGP commission (custody = driver, #3997)
- When she retrieves her balance and statement
- Then the outstanding amount has increased by exactly 20.00
- And a statement row of type trip-commission with amount −20.00 EGP and the source id of that trip is returned
- And that row carries no commission-rate field and no gross-fare field — only the EGP amount owed and the trip reference (#1766)

**Scenario 3 — Driver cancellation fee appears as a debit**
- Given a driver cancellation fee of 10 EGP was charged against her (#1764)
- When she retrieves her statement
- Then a statement row of type driver-cancellation-fee with amount −10.00 EGP and the cancelled trip as its source id is returned
- And the outstanding amount returned with it is 10.00 higher than before the fee was charged

**Scenario 4 — Rider cancellation fee credit appears in the statement**
- Given a rider's 20 EGP cancellation fee was credited to the driver in full (#1764)
- When she retrieves her balance and statement
- Then a statement row of type rider-cancellation-fee-credit with amount +20.00 EGP and the cancelled trip as its source id is returned
- And the balance is 20.00 higher than it was before the credit was posted

**Scenario 5 — A recovered rider fee appears as a debit distinct from her own commission**
- Given the driver collected a rider's 20 EGP outstanding fee in cash on a trip (#4000)
- When she retrieves her statement
- Then a statement row of type rider-fee-recovery with amount −20.00 EGP referencing that trip is returned
- And that trip's own trip-commission row is returned as a separate row with its own amount and type
- And the rider-fee-recovery row's description reads as cash collected on behalf of SheDrive and is a different string from the trip-commission row's description

**Scenario 6 — Settlement reduces what she owes**
- Given the driver's outstanding amount is 120.00 EGP
- When Finance records a 100 EGP cash settlement against her (#4379) and she then retrieves her balance
- Then the outstanding amount returned is 20.00
- And the last-settlement amount returned is 100.00 with the date it was recorded
- And a statement row of type settlement with amount +100.00 EGP and the settlement record as its source id is returned

**Scenario 7 — Payout appears once Finance records it**
- Given the driver's available amount is 350.00 EGP
- When Finance records a 200 EGP payout to her (#4001) and she then retrieves her balance
- Then the available amount returned is 150.00
- And a statement row of type payout with amount −200.00 EGP, the payout reference and the payout date is returned

**Scenario 8 — Statement is paginated, newest first**
- Given the driver has more ledger entries than one page holds
- When she requests the first page of her statement
- Then the rows are returned in descending timestamp order and the response carries the page size and a continuation marker
- When she requests the next page using that continuation marker
- Then the next set of rows is returned, sharing no entry id with the first page and skipping no entry id between the two pages

**Scenario 9 — Statement can be filtered by date range**
- Given the driver has entries both inside and outside a chosen from/to date range
- When she requests her statement with that from/to range
- Then every returned row has a timestamp within the range and no row outside it is returned
- And the balance, outstanding and available amounts returned alongside are identical to those returned by the same request with no date range
- And the app's Today, This week and This month statement filter (#1788) is served by this range
- And when the range holds more entries than one page, the pages are continued within the range exactly as in Scenario 8

**Scenario 10 — New driver with no activity**
- Given an approved driver who has completed no trips and has no ledger entries
- When she requests her balance and statement
- Then balance = 0.00, outstanding = 0.00 and available = 0.00 are returned
- And the statement rows are an empty list with no continuation marker

**Scenario 11 — Balance limit is returned for the app's warning**
- Given an outstanding balance limit of 300 EGP is configured (#3994)
- When the driver requests her balance
- Then the response returns that limit as 300.00 EGP alongside her outstanding amount (#3988)
- When Finance changes the configured limit to 500 EGP and she requests her balance again
- Then the response returns the limit as 500.00 EGP

**Scenario 12 — Balance is read from the ledger, never recalculated**
- Given the driver's stored ledger entries sum to −120.00 EGP while her underlying trip records would imply a different figure
- When she requests her balance
- Then the balance returned is −120.00, matching the ledger sum exactly

**Scenario 13 — A mixed-custody driver sees one balance and both entry types**
- Given the driver has a −20.00 EGP trip-commission entry from a driver-custody trip and a +80.00 EGP trip-earnings entry from a platform-custody trip (#3997)
- When she retrieves her balance and statement
- Then the balance returned is +60.00
- And both rows are returned in the same statement list, each with its own type, with no separate view or endpoint for either type

**Scenario 14 — Unauthenticated request is rejected**
- Given a request carrying no valid driver session token
- When it is sent to the balance or statement endpoint
- Then the response is 401 and its body contains no balance, outstanding, available or statement data

### Out of Scope
- Posting entries to the ledger (#4378)
- Recording a payout (#4001) — a driver never requests or triggers one
- Recording a settlement (#4379)
- In-app settlement payment by the driver
- Receipt or statement PDF export in the driver app
- Bank or wallet integration

### Dependencies
- #4378 — Admin opens a driver's balance ledger (must be live — owns the driver ledger, the only source of these figures)
- #4379 — Admin records a driver settlement (supplies the settlement rows and the last-settlement figures)
- #3994 — Admin configures balance and fee policy (supplies the balance limit returned here)
- #3997 — Trip completion posts to the ledger according to fare custody (supplies both trip-commission and trip-earnings rows)
- #1636 — Trip settlement (supplies commission and net earnings)
- #1619 — Authentication service (must be live)

---

> **Removed 2026-09-17:** #3991 (Party balance ledger records every balance movement) is Removed in ADO. It failed INVEST — none of its sixteen scenarios could be tested without another story, and nine were duplicates of acceptance criteria already written in #3997, #1764, #4000, #1813 and #4001. The driver ledger, its entry-type table, and the mechanics (balance-is-the-sum, immutability, idempotency, concurrency, two-decimal precision) now live in #1813 (`docs/backlog/admin-stories.md`); the rider ledger and its two entry types live in #4005 (`docs/backlog/admin-stories.md`). The ledger design itself — §2 of the financial core spec — is unchanged; only the story packaging changed.

---

> **Removed 2026-09-17:** #4003 (driver payout destination is captured and required before a payout is recorded) is Removed in ADO. The platform does not hold a payout destination — getting the money to a driver is a manual, off-platform process, and nothing is captured from her or verified. Recording a payout (#4001) is not gated on it.

> **Removed 2026-09-17:** #3993 (Finance records a payout sent to a driver) is Removed in ADO — folded into #4001. It described the same act from the API side, and the house rule is that an admin screen's backend lives inside its own [Admin] story — [API] stories exist for mobile screens. #4001 (`docs/backlog/admin-stories.md`) now owns the screen and the ledger posting, including the idempotency-on-reference rule and the over-available-balance refusal.

---

### Feature 19 — Payments — Rider API

---

## [API] #4004 — Rider retrieves her outstanding balance 🆕
**Feature:** Feature 19 — Payments — Rider API | **Sprint:** Phase 1

**Description:** As the rider app, I want to retrieve the rider's outstanding balance so that she can be told what she owes and that it will be recovered automatically on her next ride.

### Background

A read-only endpoint that returns **one number**: what the rider currently owes. It reads the balance from her rider ledger (#4005) and calculates nothing of its own. The amount is returned in EGP to two decimals as a positive figure, where 0.00 means she owes nothing — which is the answer for almost every rider.

**She is never asked to pay it here.** There is no way to collect from a rider between rides, so her balance is recovered in full as a surcharge on her next completed trip (#4000). The response therefore carries no payment link, no due date and no instruction to pay — only the amount and the fact that it will be added to her next ride.

### Acceptance Criteria

**Scenario 1 — Returns the outstanding balance**
- Given an authenticated rider whose rider ledger leaves her owing 20.00 EGP
- When she calls the balance endpoint
- Then the response returns HTTP 200 with an outstanding balance of 20.00 EGP and an as-of timestamp set to the time the response was produced
- And the response carries no payment link, payment instruction or due date

**Scenario 2 — Returns zero when she owes nothing**
- Given a rider whose ledger leaves her owing nothing
- When she calls the balance endpoint
- Then the response returns HTTP 200 with an outstanding balance of 0.00 EGP

**Scenario 3 — Several fees are returned as a single total**
- Given the rider's ledger holds two unrecovered fees of 20.00 EGP and 30.00 EGP from two separate cancellations
- When she calls the balance endpoint
- Then the response returns a single outstanding balance of 50.00 EGP
- And the response does not break the amount down by fee or by originating trip

**Scenario 4 — The balance returns to zero once it is recovered**
- Given the rider owes 20.00 EGP and that amount is recovered on her next completed trip (#4000)
- When she calls the balance endpoint after that trip completes
- Then the response returns an outstanding balance of 0.00 EGP

**Scenario 5 — The figure always matches the rider ledger**
- Given a rider whose ledger an admin is viewing on the Rider Balances screen (#4005)
- When she calls the balance endpoint at the same moment
- Then the amount returned is the same figure the admin sees for her, and is never recomputed from trip records

**Scenario 6 — Unauthenticated request is rejected**
- Given a request to the balance endpoint carrying no valid rider session token
- When the request is sent
- Then it is rejected with HTTP 401 and the response body contains no balance data

### Out of Scope
- A per-fee breakdown — which fee, which trip, which date — and a statement of past fees and recoveries: deferred with the rider-app screens that would have shown them. The ledger behind them already exists (#4005), so they return as their own story when they are wanted
- Posting entries to the ledger (#4005)
- Deciding whether a fee applies or its amount (#1764)
- Recovering a fee (#4000)
- Waiving, writing off or otherwise correcting a fee — there is no such action anywhere in the system; the only way it clears is that she pays it (#4000)
- Blocking booking on account of an outstanding balance — there is no such gate anywhere in the system
- Paying a balance through this endpoint — it is read-only

### Dependencies
- #4005 — Admin reviews rider outstanding fees (must be live — owns the rider ledger, the only source of this figure)
- #1764 — Cancellation fees are charged after the grace period (supplies the fee itself)
- #4000 — Rider outstanding fee is recovered on her next trip (clears the balance this endpoint reports)
- #1619 — Authentication service (must be live)

---

## [API] #5913 — Rider retrieves her outstanding fees and fee history 🆕
**Feature:** #1775 Payments — Rider API | **Sprint:** — | **Mobile:** #5914

**Description:** As the rider app, I want the rider's outstanding fee total and every fee she has been charged, so that the Payment Method screen shows what she owes and what happened to each fee.

### Rules
- Everything is read from her rider ledger (#4005); nothing is recomputed from trips.
- Outstanding total: the sum of her unsettled fees in EGP, two decimals; 0.00 when she owes nothing. It is the same figure #4004 returns.
- Fee history: every fee she has been charged, newest first, in pages of 20, with the fields below.
- Read-only: no payment link, due date or instruction to pay.

### What each fee returns
| Field | Shown on the screen as | Notes |
|---|---|---|
| Fee type | “Cancellation fee” | `cancellation_fee` is the only type today (#1764) |
| Amount (EGP) | “EGP 20” |  |
| Trip | “Sheikh Zayed City → Cairo Airport” | Trip ID plus the pickup and destination area names of the trip that caused the fee |
| Charged at | “Sep 10, 2026 • 6:38 pm” | Africa/Cairo |
| Status | Status badge | See Fee status |
| Recovered on | Not shown | The trip ID it was recovered on; settled fees only |

### Fee status
| Status | Shown as | Meaning |
|---|---|---|
| `unsettled` | “Unsettled” / “غير مسددة” | She owes it; her whole outstanding balance is added to her next completed ride |
| `settled` | “Settled” / “مسددة” | Recovered on a later trip; the response names that trip |
| `waived` | “Waived” / “تم الإعفاء” | SheDrive waived it. If she had already paid it, it becomes a credit (#5632) |

### Acceptance Criteria
**Scenario 1 — She owes one fee**
- Given a 20.00 cancellation fee charged on Sep 10 and a 20.00 fee recovered in August
- Then the total is 20.00 and the history has two rows: unsettled and settled

**Scenario 2 — Recovered on her next ride**
- Given she owes 20.00
- When her next ride completes
- Then the fee becomes settled with that trip's ID and the total is 0.00

**Scenario 3 — Never charged**
- Given she has never had a fee
- Then the total is 0.00 and the history is empty

**Scenario 4 — Waived**
- Given SheDrive waives her unsettled 20.00 fee
- Then it shows as waived and the total drops by 20.00

**Scenario 5 — Unauthenticated request is rejected**
- Given a request has no valid rider session token
- Then it is rejected

### Out of Scope
- Paying a fee from the app
- Disputing a fee
- Her credit amount (#5632)
- Waiting fees — the platform has none

### Dependencies
- Mobile: #5914 — Rider sees her outstanding fees and fee history
- #4005 — rider ledger
- #1764 — Cancellation fees are charged after the grace period
- #4004 — Rider retrieves her outstanding balance (same total)
- #5632 — Rider retrieves her credit

### Mockup (ADO comment)
- Payments — fees owed: https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/payments
- Payments — nothing owed: https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/payments?zero
- Figma screens attached: Rider - Payment Method.png, Rider - Payment Method - No Fees Due.png, Rider - Payment Method - Error Loading.png. The Waiting Fee row in the Fee History is sample data — only cancellation fees exist.

---


## [API] #6689 — Payment method options, outstanding fee on Home, and the driver profile's join year and plate number 🆕
**Feature:** #1775 | **Sprint:** — | **Requested by:** mobile team, 2026-11-08

**Description:** As the rider and driver apps, I want the payment method options, the rider's outstanding fee for the Home screen, and the driver's join year and plate number, so that the Payment Method, Home and driver Profile screens show them from the API.

### Rules
- Payment method options (rider) return every method with whether it can be used now:

| `method` | `available` | `default` | Shown on the screen as |
|---|---|---|---|
| `cash` | true | true | “Cash · Default — Pay directly to the driver” |
| `card` | false | false | Not shown while unavailable |

- Card turns `available: true` when card payment goes live (#1732), with no app change. Cash stays the default until she can choose (#1732).
- Home: the data the Home screen loads returns `outstanding_fee` in EGP, two decimals — the same figure as #4004. 0.00 means no banner.
- Driver profile (#1800) returns:

| Field | Shown on the screen as | Notes |
|---|---|---|
| `member_since_year` | “2025 SINCE” in the top section | Year her driver account was registered, 4 digits |
| `plate_number` | “Plate number ق د و ٤٥٦” | Exactly as captured at onboarding: Arabic letters and digits |

### Acceptance Criteria
**Scenario 1 — Options today**
- When the rider asks for payment methods
- Then cash is available and default, and card is listed as unavailable

**Scenario 2 — Card goes live**
- Given card payment is switched on
- Then card returns `available: true` and cash is still the default

**Scenario 3 — Outstanding fee on Home**
- Given she owes a 20.00 cancellation fee
- Then Home returns `outstanding_fee` 20.00; once it is recovered on her next trip it returns 0.00

**Scenario 4 — Driver profile**
- Given a driver registered on 14 March 2025 with plate ق د و ٤٥٦
- Then her profile returns `member_since_year` 2025 and `plate_number` “ق د و ٤٥٦”

**Scenario 5 — Unauthenticated request is rejected**
- Given a request without a valid session token
- Then it is rejected and no data is returned

### Out of Scope
- Choosing or saving a card (#1732)
- Changing the plate number from the app

### Dependencies
- #4004 — Rider retrieves her outstanding balance
- #1800 — Driver retrieves her profile
- #1732 — Rider selects a payment method
- Mobile: #3992 — Rider views her payment method; #3995 — Rider sees an outstanding fee before she requests a ride; #1801 — Driver views her profile

### Mockup (ADO comment)
- Payment method: https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/payments
- Home: https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/home
- Driver profile: https://shedrive-web.abdelrahman-arcorp.workers.dev/driver/my-profile
- Figma screens with red boxes (in `docs/design/api-requests-2026-11-08/`): S3-payment-method-options.png, S3-home-outstanding-fee.png, S3-driver-profile-since-plate.png

---

### Online card payment API (2026-12-13)

> Round 1 — the regular cases: the amount is held on her card when she requests (fare estimate + outstanding fee, plus the hold buffer — default 20%, set by the Financial lead) and the final fare is charged at trip end. Created in ADO 2026-12-13 with tag `Online payment`. Edge cases (fare above the hold, failed charge, switching method during the trip) come in a second round.

---

## [API] #8021 — Rider adds, lists and removes her payment cards 🆕
**Feature:** #1775 Payments — Rider API | **Sprint:** — | **Mobile:** #8016 | **Tag:** Online payment

**Description:** As the rider app, I want to save a rider's card through the payment provider, list her cards and remove one, so that she can pay for her rides by card.

### Rules
- SheDrive keeps only the provider's **token** plus brand, last 4 and expiry; every later hold and charge uses the token. A card is saved only when the provider confirms it. Max 3.

| Field | Notes |
|---|---|
| `id`, `brand`, `last4`, `expiry_month`, `expiry_year` | `brand`: `visa`, `mastercard`, `meeza` |
| `expired` | true after the expiry month |
| `in_use` | true while a trip held on it is not finished |

Refusals: `card_declined`, `card_limit_reached`, `card_payment_off`, `card_in_use`, `card_not_found`.

### Acceptance Criteria
**Scenario 1 — Card saved**
- When the provider confirms Visa •••• 4242
- Then its token is stored and her list returns it, also if she closed the app before the answer

**Scenario 2 — Used again**
- Then later holds and charges use the token; the app never sends card details

**Scenario 3 — Refused or over the limit**
- Then `card_declined` or `card_limit_reached` is returned and nothing is saved

**Scenario 4 — Same card twice**
- Then she still has it once

**Scenario 5 — Remove**
- Then it is removed at the provider too; `card_in_use` while a trip holds on it

**Scenario 6 — Switched off or account deleted**
- Given card payment is off, adding returns `card_payment_off` and saved cards are kept
- And when her account is deleted (#5036) all her cards are removed at the provider

**Scenario 7 — No valid rider session**
- Then the request is rejected

### Out of Scope
- Editing a card, mobile wallets, choosing the provider

### Dependencies
- Mobile #8016 · #8026 · #6689 payment options · #5036 account deletion

---

## [API] #8022 — Trip request carries the payment method and holds the amount on her card 🆕
**Feature:** #1775 Payments — Rider API | **Sprint:** — | **Mobile:** #8017 | **Tag:** Online payment

**Description:** As the rider app, I want a trip request to carry the rider's payment method and, for a card, to hold the amount before any driver is searched, so that a driver is only ever sent to a trip whose payment is secured.

### Rules
- **Hold** = (estimate + outstanding fee) × (1 + buffer), rounded up to a whole EGP; returned as `hold_amount` with the estimate (#1628).
- Card order: #1629 checks → hold → request created → matching (#1630). No hold, no request. A card trip's fare is held by SheDrive (#3997).

| Field | Notes |
|---|---|
| `payment_method` | `cash` (default) or `card` |
| `card_id` | Required with `card` |

The trip stores the method, card brand and last 4, held amount and time, and buffer used. Refusals: `card_declined`, `card_not_usable`, `card_payment_off`.

### Acceptance Criteria
**Scenario 1 — Hold accepted**
- Given the estimate is 100.00 EGP, `hold_amount` 120
- Then 120 is held with the token, the request is created and matching starts

**Scenario 2 — Fee and rounding**
- Given she owes 20.00, `hold_amount` is 144; a 96.50 estimate gives 116

**Scenario 3 — Declined**
- Then `card_declined`, no request, no driver offered

**Scenario 4 — Buffer changes after the estimate**
- Then the `hold_amount` she was shown is held

**Scenario 5 — Sent twice**
- Given the same idempotency key, one hold and one request exist

**Scenario 6 — Reading her trip**
- Then it returns the method with brand and last 4; payment options (#6689) mark her last method `default`

**Scenario 7 — Cash, or no valid session**
- Cash holds nothing; a request without a valid rider session is rejected

### Out of Scope
- Bank verification (#8337), switching to cash (#8335), fare above the hold (#8334)

### Dependencies
- Mobile #8017 · #1628 · #1629 · #1630 · #4004 · #6689 · #3997 · #8021 · #8026

---

## [API] #8023 — Card trip is charged the final fare at trip end and the rest of the hold is released 🆕
**Feature:** #1775 Payments — Rider API | **Sprint:** — | **Mobile:** #8018 | **Tag:** Online payment

**Description:** As the SheDrive platform, I want a card trip's final fare to be charged from the held amount when the trip ends and the rest of the hold released, so that the rider pays exactly the final fare and the driver is credited her earnings.

### Rules
- At settlement (#1636): charge fare + recovered fee (#4000) from the hold, release the rest, once per trip. The driver is credited her net earnings (#3997).
- Returns `payment_method`, `card_brand`, `card_last4`, `charged_amount`, `released_amount` (0.00 hides the release line), `charged_at`.

### Acceptance Criteria
**Scenario 1 — Fare below the hold**
- Given 120 held, fare 96.50
- Then 96.50 is charged, 23.50 released, the driver credited on 96.50

**Scenario 2 — Fee recovered**
- Given 144 held, fare 100.00, fee 20.00
- Then 120.00 is charged, 24.00 released; the driver has no fee-recovery debit

**Scenario 3 — Settled twice**
- Then the card is charged once and the ledger has one entry

**Scenario 4 — Read by the app**
- Then the completed-trip fare (#3058), history and detail (#5912, #1714) return the fields above

**Scenario 5 — Cash, or no valid session**
- Cash is charged nothing; a request without a valid session is rejected

### Out of Scope
- Above the hold, failed or late charges (#8334), refunds, receipts

### Dependencies
- Mobile #8018 · #1636 · #3058 · #4000 · #3997 · #5912 · #1714 · #8022

---

## [API] #8024 — Card hold is released, or the cancellation fee is charged, when a card trip does not complete 🆕
**Feature:** #1775 Payments — Rider API | **Sprint:** — | **Mobile:** #8019 | **Tag:** Online payment

**Description:** As the SheDrive platform, I want the amount held on a rider's card released when her trip does not happen, or the cancellation fee charged from it, so that no money stays held for a trip that ended without a ride.

### Rules
- No ride → full release, unless a cancellation fee applies (#1764): fee charged from the hold, rest released. Once per trip.

### Acceptance Criteria
**Scenario 1 — No driver, expired, or driver cancels**
- Then the whole hold is released (#1630, #1631, #1720)

**Scenario 2 — Free cancellation**
- Then the whole hold is released (#1715)

**Scenario 3 — Cancellation with a fee**
- Given 120 held and a 20.00 fee
- Then 20.00 is charged, 100 released, and fee history (#5913) shows it `settled`

**Scenario 4 — Cancel sheet data**
- Then `fee_payment` is `card` on a card trip, `next_ride` on cash (#6687)

**Scenario 5 — Sent twice, or no valid session**
- The fee is charged once; a request without a valid session is rejected

### Out of Scope
- Failed fee or release (#8334), cash-trip fees

### Dependencies
- Mobile #8019 · #1715 · #1720 · #1764 · #6687 · #5913 · #8022

---

## [API] #8025 — Driver app receives the trip's payment method and that a card trip is already paid 🆕
**Feature:** #1609 Active Trip — Driver API | **Sprint:** — | **Mobile:** #8020 | **Tag:** Online payment

**Description:** As the driver app, I want every trip to say whether it is paid in cash or by card, and a completed card trip to say there is nothing to collect, so that the driver never asks a rider to pay twice.

### Rules
- The driver app never gets card details. Net earnings are worked out the same for cash and card.

| Field | Cash trip | Card trip |
|---|---|---|
| `payment_method` | `cash` | `card` |
| `amount_to_collect` | Fare + rider fee | 0.00 |
| `paid_in_app` | 0.00 | Fare + rider fee |

### Acceptance Criteria
**Scenario 1 — Card trip**
- Then the offer, active trip, history and detail (#1630, #1649, #1653, #4022, #1718) return `payment_method: card`

**Scenario 2 — Completed**
- Given fare 100.00, commission 20%, rider fee 20.00
- Then `amount_to_collect` 0.00, `paid_in_app` 120.00, `net_earnings` 80.00 (#3058)

**Scenario 3 — Statement**
- Then the card trip shows as earnings owed to her with its payout status (#1781, #5631)

**Scenario 4 — Cash, or no valid session**
- Cash figures are as today; a request without a valid driver session is rejected

### Out of Scope
- Rider switching to cash (#8336)

### Dependencies
- Mobile #8020 · #8022 · #8023 · #3058 · #3997 · #1781

---

## [API] #8334 — Card charge above the hold, a failed charge and a late answer are settled without charging twice 🆕
**Feature:** #1775 Payments — Rider API | **Sprint:** — | **Mobile:** #8330 | **Tag:** Online payment

**Description:** As the SheDrive platform, I want a card trip whose charge does not fit the hold, fails or gets no answer to end with the rider owing exactly what was not charged, so that she is never charged twice and the driver is always paid.

### Rules
- Uncharged amounts go to her balance as `unpaid_card_charge`, recovered on her next trip (#4000). The driver is always credited; SheDrive carries the loss.
- The provider's status is checked before any retry. Adds `charge_status` (`charged`, `extra_charged`, `unpaid`, `pending`), `extra_charged_amount`, `unpaid_amount`.

### Acceptance Criteria
**Scenario 1 — Fare above the hold**
- Given 60 held, fare 65.00
- Then 60 is charged from the hold and 5.00 to the same card straight after: `extra_charged`

**Scenario 2 — Extra refused**
- Then `unpaid`, 5.00 added to her balance; the driver is credited on 65.00

**Scenario 3 — Charge from the hold fails**
- Then it is retried once; if it fails again the hold is released and the fare goes to her balance

**Scenario 4 — Hold expired at the bank**
- Then the fare is charged as a new charge with the token, else as Scenario 3

**Scenario 5 — No answer**
- Then `pending`; nothing is retried until the provider's status is known, then the result is pushed to her

**Scenario 6 — Cancellation fee refused**
- Then the hold is released and the fee goes to her balance as on a cash trip

**Scenario 7 — Release fails**
- Then it is retried until confirmed

**Scenario 8 — Repeated**
- Then each amount is charged once and her balance has one entry

### Out of Scope
- Refunds, chargebacks, charging outside a trip

### Dependencies
- Mobile #8330 · #8023 · #8024 · #4000 · #4004 · #5913 · #3997

---

## [API] #8335 — Rider switches a card trip to cash and the hold is released 🆕
**Feature:** #1775 Payments — Rider API | **Sprint:** — | **Mobile:** #8331 | **Tag:** Online payment

**Description:** As the rider app, I want to switch a rider's card trip to cash, so that she can pay the driver in cash and nothing stays held on her card.

### Rules
- Card → cash once, from acceptance until trip end. The hold is released in full and it becomes a cash trip (#3997, #4000).
- Refusals: `trip_already_ended`, `already_cash`, `not_accepted`.

### Acceptance Criteria
**Scenario 1 — Switch**
- Given 120 held
- Then 120 is released, the method is `cash`, the driver is told (#8336) and nothing is charged at the end

**Scenario 2 — She owed a fee**
- Then it moves to the driver's amount to collect

**Scenario 3 — Too late**
- Then `trip_already_ended` and the trip is charged by card

**Scenario 4 — Cancel after switching**
- Then any fee goes to her balance as on a cash trip

**Scenario 5 — Sent twice, or no valid session**
- The hold is released once; a request without a valid rider session is rejected

### Out of Scope
- Cash → card, card → card

### Dependencies
- Mobile #8331 · #8022 · #8336 · #3997 · #4000

---

## [API] #8336 — Driver app is told when a trip switches from card to cash 🆕
**Feature:** #1609 Active Trip — Driver API | **Sprint:** — | **Mobile:** #8333 | **Tag:** Online payment

**Description:** As the driver app, I want to be told the moment a rider switches her trip to cash, so that the driver collects the fare at the end.

### Rules
- After the switch every driver response returns `payment_method: cash` and the cash figures of #8025.

### Acceptance Criteria
**Scenario 1 — Live update**
- Then the open driver app gets a `payment_method_changed` event; in the background, a push “The rider will pay cash for this trip.”

**Scenario 2 — Completed**
- Given fare 100.00 and a 20.00 rider fee
- Then `amount_to_collect` 120.00, `paid_in_app` 0.00

**Scenario 3 — No valid session**
- Then the request is rejected

### Out of Scope
- The driver changing the method

### Dependencies
- Mobile #8333 · #8025 · #8335

---

## [API] #8337 — Hold that needs bank verification, or when the payment provider is unavailable 🆕
**Feature:** #1775 Payments — Rider API | **Sprint:** — | **Mobile:** #8332 | **Tag:** Online payment

**Description:** As the rider app, I want to know when the rider's bank needs her to confirm the hold, or when card payment can't be reached, so that the app can guide her and no driver is sent to an unpaid trip.

### Rules
- No request until the hold is accepted; the bank's answer comes from the provider, never the app.
- Responses: `verification_required` (with what the app needs to open the bank's page), `payment_unavailable` (no answer in 30 seconds).

### Acceptance Criteria
**Scenario 1 — Verified**
- Then `verification_required`; once the provider reports the hold accepted, the request is created and matching starts

**Scenario 2 — Not verified**
- Then `card_declined` and nothing is held

**Scenario 3 — No answer**
- Then `payment_unavailable`, no request; a hold placed late is released

**Scenario 4 — Retry**
- Then a new idempotency key tries again; the same key never places a second hold

**Scenario 5 — No valid session**
- Then the request is rejected

### Out of Scope
- Choosing the provider

### Dependencies
- Mobile #8332 · #8022

---


### Feature 20 — Trip Cancellation API

---

## [API] #1715 — Rider cancels a trip 🆕
**Feature:** Feature 20 — Trip Cancellation API | **Sprint:** 2

**Description:** As the rider app, I want to send a trip cancellation request so that the platform can cancel the trip, notify the driver, and record any applicable cancellation fee.

### Background

This endpoint is called when an authenticated rider confirms a trip cancellation on the mobile app. The platform validates the trip belongs to the requesting rider, checks the current trip state to determine whether a cancellation fee applies (fee applies only in arrived_pickup state), updates the trip status to cancelled, and returns the final trip record including the fee amount (zero or non-zero). The assigned driver sees the cancellation on her next trip-state poll. Cancellation is not permitted once the trip is in trip_started or trip_ended state.

### Acceptance Criteria

**Scenario 1 — Successful cancellation in searching state (no fee)**
- Given an authenticated rider sends a cancellation request for a trip in searching state
- When the endpoint is called
- Then the trip status is updated to cancelled
- And the response includes cancellation_fee: 0

**Scenario 2 — Successful cancellation in en_route_pickup state (no fee)**
- Given an authenticated rider sends a cancellation request for a trip in en_route_pickup state
- And the cancellation opening window didn't pass
- When the endpoint is called
- Then the trip status is updated to cancelled
- And the response includes cancellation_fee: 0

**Scenario 3 — Successful cancellation in arrived_pickup state (fee applies)**
- Given an authenticated rider sends a cancellation request for a trip in arrived_pickup state
- When the endpoint is called
- Then the trip status is updated to cancelled
- And a cancellation fee is recorded against the rider's account
- And the response includes the cancellation_fee amount in EGP

**Scenario 4 — Cancellation rejected in trip_started state**
- Given the trip is in trip_started state
- When the endpoint is called
- Then the platform returns an error: trip cannot be cancelled after it has started

**Scenario 5 — Cancellation rejected for wrong rider**
- Given an authenticated rider attempts to cancel a trip that does not belong to her
- When the endpoint is called
- Then the platform returns an authorisation error

**Scenario 6 — Unauthenticated request is rejected**
- Given a request arrives without a valid auth token
- When it targets the cancellation endpoint
- Then the platform rejects the request via #1619

### Out of Scope
- Cancellation fee payment processing or collection
- Refund processing
- Admin-initiated cancellation

### Dependencies
- #1619 — Authentication service (must be live)
- #1652 — Driver advances trip state machine (must be live)

---

## [API] #1720 — Driver cancels an accepted trip 🆕
**Feature:** Feature 20 — Trip Cancellation API | **Sprint:** 2

**Description:** As the driver app, I want to send a trip cancellation request with a reason so that the platform can cancel the trip, record why it was cancelled, apply or waive the driver cancellation fee according to policy, notify the rider, flag the cancellation on the driver's record when appropriate, and return the driver to available status.

### Background

This endpoint is called when an authenticated driver confirms a trip cancellation. The request must include a cancellation reason from a fixed list (rider_no_show, rider_unreachable, vehicle_issue, safety_concern, wrong_pickup_location, other). The platform validates the trip belongs to the requesting driver and that the current state permits cancellation (only en_route_pickup or arrived_pickup). It updates the trip to cancelled with cancelled_by=driver and the supplied reason, then determines the driver cancellation fee via #1764: no fee within the driver cancellation grace period; the driver cancellation fee after the grace period, waived only when the reason is rider_no_show and the driver had marked arrived and waited at least the configured rider no-show wait time. The platform flags the cancellation on the driver's performance record when a fee is charged, sets the driver's status to online/available, and returns the updated trip record. The rider sees the cancellation on her next trip-state poll.

**Scenario 1 — Cancellation within the driver grace period — no fee, no flag**
- Given an authenticated driver cancels a trip in en_route_pickup within the driver cancellation grace period
- When the endpoint is called with a valid reason
- Then the trip status is updated to cancelled with cancelled_by=driver and the reason recorded
- And no driver cancellation fee is charged and no performance flag is added
- And the driver's status is set to online/available

**Scenario 2 — Cancellation after the grace period — fee charged and flagged**
- Given an authenticated driver cancels after the driver cancellation grace period for a reason other than a qualifying rider no-show
- When the endpoint is called
- Then the trip is cancelled, the driver cancellation fee is applied, and the cancellation is flagged on the driver's performance record
- And the driver's status is set to online/available

**Scenario 3 — Rider no-show after the wait time — fee waived**
- Given the driver is in arrived_pickup and has waited at least the rider no-show wait time
- When the endpoint is called with reason rider_no_show
- Then the trip is cancelled with no_show=true and no driver cancellation fee is charged
- And no performance flag is added against the driver
- And the driver's status is set to online/available

**Scenario 4 — No-show claimed before the wait time — fee charged**
- Given the driver sends reason rider_no_show but has not marked arrived or has waited less than the rider no-show wait time
- When the endpoint is called
- Then the no-show waiver does not apply and the driver cancellation fee is charged

**Scenario 5 — Cancellation requires a valid reason**
- Given a cancellation request with no reason or a reason outside the allowed list
- When the endpoint is called
- Then a validation error is returned and the trip is not cancelled

**Scenario 6 — Cancellation rejected in trip_started state**
- Given the trip is in trip_started state
- When the endpoint is called
- Then the platform returns an error: trip cannot be cancelled after it has started

**Scenario 7 — Cancellation rejected for wrong driver**
- Given an authenticated driver attempts to cancel a trip that does not belong to her
- When the endpoint is called
- Then the platform returns an authorisation error

**Scenario 8 — Unauthenticated request is rejected**
- Given a request arrives without a valid auth token
- When it targets this endpoint
- Then the platform rejects the request

### Out of Scope
- Rider compensation for driver cancellation
- Driver appeal/dispute of the cancellation fee (Phase 2)
- Payout/deduction mechanics from the driver's wallet or earnings balance

### Dependencies
- #1652 — Driver advances trip state machine (must be live)
- #1764 — Cancellation fees are charged after grace period (driver fee logic)
- #1759 — Super admin configures global pricing policies (driver grace period, fee, no-show wait time)

---

## [API] #1764 — Cancellation fees are charged after the grace period (rider and driver) ♻️
**Feature:** Feature 20 — Trip Cancellation API | **Sprint:** Phase 1

**Description:** As the trip service, I want to apply the correct cancellation fee when either a rider or a driver cancels after the applicable grace period and post the result to both parties' balance ledgers so that a rider who cancels late is held to what she owes, the driver who was left waiting is compensated, a driver who cancels late is held accountable, and genuine rider no-shows are never penalised.

### Background

#1715 and #1720 decide *that* a trip is cancelled and record who cancelled and why. This story is the money: it decides **whether** a fee applies, **how much**, and **posts the movement to both parties' balance ledgers** (#4378, #4005).

**Rider cancellation fee.** The amount is the fixed EGP value on the zone's rate card (#1757); the grace period is the global setting (#1759) and the clock starts when the driver accepts. Cancelling inside it costs nothing. Cancelling after it **opens a `cancellation_fee` debit on the rider's own ledger** for the full amount, and credits the **whole fee** to the driver as a `rider_cancellation_fee_credit` — compensation for her wasted time and fuel, with the platform taking none of it. Opening the fee does not collect it: there is no way to collect from a rider between rides, so the debit sits on her ledger until it is recovered as a surcharge on her next completed trip (#4000).

**Driver cancellation fee.** A fixed EGP amount (#1759) is charged to a driver who cancels an accepted trip after the driver cancellation grace period, measured from her acceptance, and is debited as a `driver_cancellation_fee`. It is waived only when the reason is rider no-show *and* she had marked arrived and waited at least the configured rider no-show wait time.

**Commission is never taken from a cancellation fee** — neither is reduced by it, consistent with #1636. **Values are snapshotted at driver acceptance:** the fee, grace periods and wait time used are those active when the driver accepted, not those in force at cancellation. **Posting is idempotent:** a cancellation posts at most one ledger entry per party per ledger, and a retried or replayed cancellation never charges twice.

### Acceptance Criteria

**Scenario 1 — Rider cancels within the grace period**
- Given a driver has accepted and the rider grace period has not expired
- When the rider cancels
- Then no cancellation fee is charged
- And the trip record is marked cancelled by rider with no fee
- And no ledger entry is posted for either party

**Scenario 2 — Rider cancels after the grace period — fee opened on her ledger**
- Given a driver has accepted and the rider grace period has expired
- When the rider cancels
- Then the zone's cancellation fee is charged to the rider
- And a `cancellation_fee` entry for the full amount is debited from the rider's balance (#4005)
- And the trip record stores the fee amount

**Scenario 3 — The whole rider cancellation fee reaches the driver's balance**
- Given a rider cancels late and the fee is 20.00 EGP
- Then a `rider_cancellation_fee_credit` entry of +20.00 EGP — the whole fee — is posted to the assigned driver (#1813)
- And her balance moves in her favour by 20.00 EGP
- And no commission is deducted from that amount, and no portion of the fee is retained by the platform

**Scenario 4 — The rider's fee is opened, not collected, at cancellation**
- Given a rider cancels late and her fee is charged (Scenario 2)
- Then her balance goes negative by the fee amount immediately
- And no cash or payment is taken from her at this point — collection happens on her next completed trip (#4000)

**Scenario 5 — Driver cancels within the driver grace period — no fee**
- Given a driver cancels within the driver cancellation grace period after accepting
- Then no driver cancellation fee is charged
- And the trip record is marked cancelled by driver with the reason and no fee
- And no ledger entry is posted

**Scenario 6 — Driver cancels after the grace period — fee charged and debited**
- Given a driver cancels after the driver cancellation grace period for a reason other than a qualifying rider no-show
- Then the driver cancellation fee is charged
- And a `driver_cancellation_fee` entry for that amount is debited from her balance (#1813)
- And the trip record stores the reason and the fee amount

**Scenario 7 — Driver cancels a rider no-show after the wait time — fee waived**
- Given the driver has marked arrived and waited at least the rider no-show wait time
- When she cancels with reason rider no-show
- Then no driver cancellation fee is charged, the trip is flagged as a no-show, and no ledger entry is posted

**Scenario 8 — No-show claimed before the wait time — fee charged**
- Given the driver cancels with reason rider no-show but has not marked arrived or has waited less than the wait time
- Then the waiver does not apply, the fee is charged, and it is debited from her balance

**Scenario 9 — A driver fee can push her balance further into arrears**
- Given a driver already owes the platform 480 EGP and a 20 EGP cancellation fee is charged
- Then her outstanding balance becomes 500 EGP
- And the go-online balance gate applies from her next attempt (#3996)

**Scenario 10 — A second rider fee adds to her existing balance**
- Given a rider already owes 40 EGP and a 20 EGP cancellation fee is charged
- Then her outstanding balance becomes 60 EGP
- And her next completed trip recovers the whole 60 EGP in one payment (#4000)
- And she is not prevented from booking

**Scenario 11 — Policy changes during an active trip**
- Given any grace period, fee, or wait-time value is changed by an admin after the driver accepted
- Then the trip uses the values active at the time of driver acceptance

**Scenario 12 — Cancellation before driver acceptance**
- Given a cancellation occurs while the trip is still in the matching phase with no driver accepted
- Then no fee is charged to either party regardless of elapsed time, and no ledger entry is posted

**Scenario 13 — Gender-mismatch cancellation is always fee-free**
- Given a trip is cancelled through the gender-mismatch report (#1687)
- Then no fee is charged to either party and no ledger entry is posted

**Scenario 14 — A cancellation never charges twice**
- Given the same cancellation is processed or retried more than once
- Then at most one fee is charged per party and at most one ledger entry is posted per party

### Out of Scope
- Recovering the rider's fee as a surcharge on a later trip — this story opens the debt on her ledger; #4000 is the collection
- Rider compensation when a driver cancels (Phase 2)
- Rider or driver dispute of a cancellation fee (Phase 2)
- Deciding cancellation eligibility and trip state transitions (#1715, #1720)
- The ledger itself and its posting guarantees (#1813, #4005)
- Blocking booking or going online while over a balance limit — a rider is never blocked at all; a driver is blocked only by the outstanding-balance gate (#3996)

### Dependencies
- #1813 — Admin reconciles driver balances and records settlements (must be live — receives driver-side fee movements)
- #4005 — Admin reviews rider outstanding fees (must be live — receives rider-side fee movements)
- #1757 — Admin configures zone rate card (rider cancellation fee amount)
- #1759 — Admin configures global platform policies (grace periods, driver fee, no-show wait time)
- #1715 — Rider cancels a trip (supplies the rider cancellation event)
- #1720 — Driver cancels an accepted trip (supplies the reason and no-show status)

---

## [API] #4000 — Rider outstanding fee is recovered on her next trip 🆕
**Feature:** Feature 20 — Trip Cancellation API | **Sprint:** Phase 1

**Description:** As the trip-completion service, I want to add a rider's entire outstanding balance as a surcharge on her next completed trip and post the recovery to both the rider's and the driver's ledgers so that a balance she has no way to pay between rides is still collected in full, in cash, without the platform absorbing the loss.

### Background

#1764 opens a rider's outstanding fee — it debits her ledger (#4005) but collects nothing, because there is no way to collect from a rider between rides. This story is the collection: it recovers her balance as a **surcharge on her very next completed trip**, added to the fare and collected by the driver in cash alongside it.

**Her entire balance, every time.** Whatever she owes — whether from one late cancellation or several — is recovered in full on her very next completed trip, in a single surcharge. There is no drip, no oldest-fee-first ordering and no threshold; she always leaves that ride owing nothing.

**The surcharge is shown up front, not folded in.** It appears on the fare estimate before she confirms the ride and again on the trip's fare summary as its own line, distinct from the fare itself — never silently added to the total she is quoted.

**Commission is never taken from a recovered fee.** The whole fee already belongs to the driver (#1764) and none of it is the platform's, so there is nothing for commission to be taken from. The trip's fare, commission and net earnings (#1636, #3997) are computed on the fare alone — the surcharge rides alongside, untouched by commission.

**What actually gets posted depends on custody (#3997), not on how the fee arose.** Under `custody = driver` (Phase 1 cash), the surcharge is cash the driver now holds on the platform's behalf, so a `rider_fee_recovery` debit is posted against her — she owes it back exactly as she owes trip commission. Under `custody = platform`, the platform collects the surcharge itself as part of the digital payment, so nothing beyond the normal `trip_earnings` credit is posted to the driver — she was never holding the cash. On both paths the rider's ledger receives the same `fee_collected` credit and the driver ends up entitled to the same amount; only the mechanics of how the driver's ledger reaches that amount differ.

**Worked example** — outstanding fee 20.00, next trip fare 100.00, commission 20.00:

| Custody | Rider ledger | Driver ledger this trip | Driver position |
|---|---|---|---|
| `driver` (cash) | `fee_collected` +20.00 → balance 0.00 | `trip_commission` −20.00, `rider_fee_recovery` −20.00 | Holds 120.00 cash, owes 20.00 (exactly the commission) → entitled to 100.00 (80.00 net earnings plus the 20.00 fee credit) ✓ |
| `platform` (online) | `fee_collected` +20.00 → balance 0.00 | `trip_earnings` +80.00 | Holds 0.00, platform owes 100.00 → entitled to 100.00 ✓ |

The driver is entitled to the same 100.00 EGP (80.00 net earnings plus the 20.00 fee credit, paid to her in full) under both paths. The same arithmetic holds however many fees make up the 20.00 — one late cancellation or three, the surcharge is always the rider's whole balance in a single entry.

### Acceptance Criteria

**Scenario 1 — Outstanding fee is recovered on the next completed trip (cash custody)**
- Given a rider owes an outstanding fee of 20.00 EGP (#1764) and completes her next trip with custody = driver, fare 100.00 EGP, commission 20.00 EGP
- When the trip settles
- Then a `fee_collected` entry of +20.00 EGP is posted to the rider's ledger and her balance returns to 0.00
- And a `rider_fee_recovery` entry of −20.00 EGP is posted to the driver's ledger, in addition to the trip's own `trip_commission` entry (#3997)
- And the driver's total cash held for the trip is 120.00 EGP (100.00 fare + 20.00 surcharge)

**Scenario 2 — Outstanding fee is recovered without a driver-side recovery debit (platform custody)**
- Given the same outstanding 20.00 EGP fee, but the next trip completes with custody = platform, fare 100.00 EGP, net earnings 80.00 EGP
- When the trip settles
- Then a `fee_collected` entry of +20.00 EGP is posted to the rider's ledger and her balance returns to 0.00
- And no `rider_fee_recovery` entry is posted to the driver — only the trip's normal `trip_earnings` entry of +80.00 EGP (#3997), because the driver never held the surcharge in cash

**Scenario 3 — The driver is entitled to the same amount under both custody values**
- Given the worked example above (fee 20.00, next trip fare 100.00, commission 20.00)
- Then under custody = driver the driver's net position across the two events is −20.00 (she owes exactly the 20.00 commission against the 120.00 she holds), and under custody = platform it is +100.00 (the platform owes her 100.00)
- And 100.00 EGP is what she is entitled to on both paths

**Scenario 4 — Commission is not charged again on the surcharge**
- Given a trip's fare is 100.00 EGP and a 20.00 EGP fee is recovered alongside it
- Then commission is calculated on the 100.00 EGP fare only — never on 120.00 — and no separate commission entry is posted against the surcharge

**Scenario 5 — Several outstanding fees are recovered together, in full**
- Given a rider has two outstanding fees, 20.00 EGP and 15.00 EGP, for a total balance of 35.00 EGP
- When she completes her next trip
- Then a single `fee_collected` entry of +35.00 EGP is posted and her balance becomes 0.00 EGP
- And she leaves that trip owing nothing — no fee is left outstanding for a later trip

**Scenario 6 — Exactly one recovery entry is posted per trip**
- Given a rider has multiple outstanding fees
- When a single trip completes
- Then exactly one `fee_collected` entry is posted for that trip, covering her whole balance, never one entry per fee

**Scenario 7 — The surcharge is included in the fare estimate before she confirms**
- Given a rider with an outstanding fee requests a fare estimate (#1627)
- Then the estimate includes the surcharge as a distinct line, separate from the fare, so she sees the full amount before she books

**Scenario 8 — The surcharge appears as its own line on the completed-trip summary**
- Given a trip recovered an outstanding fee
- Then the rider's completed-trip summary (#3058) shows the surcharge as a line item distinct from the fare, and the total is fare plus surcharge

**Scenario 9 — No outstanding fee — trip completes with no surcharge**
- Given a rider has no outstanding fee
- When her trip completes
- Then no `fee_collected` or `rider_fee_recovery` entry is posted, and the fare summary carries no surcharge line

**Scenario 10 — Recovery is idempotent**
- Given a trip's settlement is retried or replayed
- Then at most one `fee_collected` entry and at most one `rider_fee_recovery` entry (when custody = driver) are posted for that trip

**Scenario 11 — Recovery runs only on a completed trip**
- Given a trip that is cancelled rather than completed
- Then no fee recovery is attempted on it, and the rider's outstanding balance remains open for the trip after

### Out of Scope
- Opening the outstanding fee in the first place — deciding it applies and its amount (#1764)
- The ledger itself and its entry types (#1813, #4005)
- Handling a rider who racks up several cancellations before her next ride beyond simply summing what she owes — any special ordering or escalation is deferred to later
- Choosing which ledger entry a trip's own fare posts — trip_commission vs trip_earnings (#3997)
- The rider-facing screens that display the outstanding fee and the surcharge (mobile rider stories)
- Recovering a fee by any means other than a cash surcharge on a ride
- Rider or driver dispute of a recovered fee (Phase 2)
- Partial recovery — a fee is recovered in full or not at all

### Dependencies
- #1764 — Cancellation fees are charged after the grace period (must be live — supplies the outstanding fee this story recovers)
- #1813 — Super admin reconciles driver balances and records settlements (must be live — the driver ledger this story posts into)
- #4005 — Super admin reviews rider outstanding fees (must be live — the rider ledger this story posts into)
- #3997 — Trip completion posts to the ledger according to fare custody (must be live — supplies the trip's custody value and its own entry)
- #1627 — Rider fare estimate (extended with the surcharge line)
- #3058 — Completed-trip fare is served to rider and driver (extended with the surcharge line)

---

> **Removed 2026-09-17:** #4002 (rider fees above the recovery threshold are recovered in a single payment) is Removed in ADO. There is no recovery threshold — a rider clears her entire outstanding balance on her next completed trip, always. That is #4000's behaviour above, so this story had nothing left to add.

---

## [API] #6687 — Rider cancel sheet gets the fee, driver ETA, arrival time and grace period, and cancelling takes a reason 🆕
**Feature:** #1778 | **Sprint:** — | **Requested by:** mobile team, 2026-11-08

**Description:** As the rider app, I want the active-trip response to give me the cancellation fee, the driver's minutes to pickup, the time she arrived and until when cancelling is free, and I want the cancel request to take the rider's reason, so that the cancel sheet shows exactly what cancelling costs right now and SheDrive learns why riders cancel.

### Rules
- The active-trip response (#1633) returns the fields below from driver acceptance until the trip starts.
- Every date-time in this story is ISO 8601 with the Cairo offset, e.g. `2026-11-08T14:38:05+02:00`.
- Whether a fee applies and how much it is follows #1764 unchanged; this story only returns the result.

| Field | Shown on the screen as | Notes |
|---|---|---|
| `cancellation_fee` | “A cancellation fee of **EGP 25** applies if you cancel now.” | EGP, two decimals; the zone amount fixed at acceptance |
| `cancellation_fee_applies` | Which cancel sheet opens: “fee applies” or “no charge” | true / false at the moment of the response |
| `driver_eta_minutes` | “Driver arrives in **4** min” | Whole minutes, rounded up, at least 1; null once she has arrived |
| `arrived_at` | “Karma has arrived” and the waiting timer | Date-time she tapped “I've Arrived”; null before that |
| `grace_period_minutes` | Not shown | Rider grace period fixed at acceptance (#1759) |
| `free_cancellation_until` | “…cancelled with no charge” until this time | Date-time: acceptance + grace period |

- The cancel request (#1715) requires one reason from the list below, for every rider cancellation. The reason is stored on the cancelled trip.
- The cancel response returns the fee actually charged (0.00 when free).

| Reason code | Shown on the screen as |
|---|---|
| `driver_taking_too_long` | Driver is taking too long |
| `incorrect_pickup_location` | Incorrect pickup location |
| `no_longer_needed` | No longer need this ride |
| `booked_by_mistake` | Booked by mistake |
| `other` | Other — optional note, up to 200 characters |

### Acceptance Criteria
**Scenario 1 — Inside the grace period**
- Given the driver accepted at 14:30:00, the grace period is 3 minutes and the zone fee is 25.00
- When the rider app polls at 14:31
- Then `cancellation_fee_applies` is false, `free_cancellation_until` is 2026-11-08T14:33:00+02:00, `cancellation_fee` is 25.00 and `driver_eta_minutes` is 4

**Scenario 2 — After the grace period**
- When the same trip is polled at 14:34
- Then `cancellation_fee_applies` is true

**Scenario 3 — Driver arrived**
- Given the driver taps “I've Arrived” at 14:38:05
- Then `arrived_at` is 2026-11-08T14:38:05+02:00 and `driver_eta_minutes` is null
- And the rider reopening the app gets the same `arrived_at`

**Scenario 4 — Cancel with a reason**
- When the rider cancels at 14:34 with `booked_by_mistake`
- Then the trip is cancelled with that reason and the response returns a fee of 25.00

**Scenario 5 — Other with a note**
- When she cancels with `other` and the note “Found another ride”
- Then the reason and the note are stored on the trip

**Scenario 6 — Invalid reason**
- When the reason is missing, not in the list, or the note is over 200 characters
- Then a validation error is returned and the trip is not cancelled

**Scenario 7 — Unauthenticated request is rejected**
- Given a request without a valid rider session token
- Then it is rejected and no trip data is returned

### Out of Scope
- Changing when a fee applies or its amount (#1764)
- Driver cancellation reasons (#1720)
- Showing rider reasons in the admin portal

### Dependencies
- #1633 — Rider tracks her active trip
- #1715 — Rider cancels a trip
- #1764 — Cancellation fees are charged after the grace period
- Mobile: #1719 — Rider cancels a trip; #1559 — Rider sees driver-arrived state

### Mockup (ADO comment)
- Active trip (cancel sheet): https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/active-trip
- Figma screens with red boxes (in `docs/design/api-requests-2026-11-08/`): S1-cancel-fee-applies.png, S1-cancel-free-in-grace.png, S1-driver-arrived-waiting.png, S1-cancel-reason.png

---

## [API] #1687 — Rider account is placed under review after a gender mismatch report ✏️
**Feature:** Feature 21 — Emergency & Safety API | **Sprint:** 4

**Description:** As a developer, I want the gender mismatch report endpoint to cancel the active trip and flag the rider's account for admin review so that SheDrive's women-only service guarantee is enforced and the incident is investigated before the rider can book another trip.

### Background

This endpoint is called by the driver app when she confirms "Cancel — Rider Not Female" at pickup verification (#1588). It does three things in one transaction: ends the trip with no fare, creates a **gender-mismatch report record**, and moves the reported rider's account to `pending_review`. It never suspends anyone — a human admin decides that later (#1811).

**First-trip verification is mandatory.** On every rider's first trip the driver must always verify at pickup that the rider is female before the trip can start (#1588). The step cannot be skipped, dismissed or switched off, and there is **no per-passenger exception**. A report can only be raised from that step, so every report relates to a rider's first trip; returning riders are not re-checked.

**Terminology.** The driver taps "Cancel — Rider Not Female" and the trip is **ended as Cancelled** with cancellation reason `gender_mismatch_report`. It is a cancellation of its own kind: it is never attributed to the rider or to the driver, so no cancellation fee is charged and neither party’s cancellation count moves. Likewise this endpoint **places the rider under review**; it never suspends her.


#### The report record

The record this endpoint creates is what the admin queue lists and the admin case detail reads (#1810 / #1811). It holds:

| Field | Notes |
|---|---|
| Report id | Stable, human-quotable identifier |
| Trip id | The trip that was ended |
| Reported rider | Id, name, phone — captured at report time |
| Reporting driver | Id, name — taken from the authenticated session, never from the request body |
| Report time | UTC+2 |
| Statement | The driver's optional free text, ≤ 500 characters; may be empty |
| Report status | `open` on creation; `resolved` once an admin acts (#1811) |
| Resolution | Empty until resolved, then `suspended` or `dismissed` (#1811) |
| Rider account status at report time | Snapshot, so the queue can show it even after the account moves on |

#### The pending_review account state

This is a **fourth** rider account state, distinct from the `active` / `suspended` / `pending_suspension` set that #1739 owns. It is entered only by this endpoint and left only by an admin decision (#1811): upheld → `suspended`, dismissed → `active`. It blocks new trip requests but is not a suspension — sessions stay valid and the rider is not told she has been suspended, because nothing has been adjudicated yet.

### Acceptance Criteria

**Scenario 1 — Gender mismatch report submitted — trip ended, report created, rider flagged**
- Given a trip on a rider's first trip is in state `arrived_pickup` and the assigned driver has tapped "Cancel — Rider Not Female" and confirmed the dialog
- When the driver app calls this endpoint
- Then the response is a success and the trip state is `cancelled` with cancellation reason `gender_mismatch_report`
- And the trip appears in the admin trip list under the Cancelled filter with that reason shown (#1670 / #1671)
- And a report record exists for that trip id with report status `open`, an empty resolution, and the rider's account status at report time recorded as `active`
- And the reported rider's account status reads `pending_review`
- And the driver app returns to the home screen with her status still showing online/available

**Scenario 2 — No fare and no cancellation charge**
- Given a trip has been ended through this endpoint
- When the tester opens that trip in the admin trip detail and opens the rider's and the driver's trip history
- Then the trip fare is empty — no fare amount is calculated or stored
- And no cancellation fee line exists on the trip for either party
- And the rider's cancellation count and the driver's cancellation count are the same values they held before the call
- And the rider's app shows the trip as ended with no fare charged instead of a trip summary with a total

**Scenario 3 — Reporting driver keeps receiving dispatch**
- Given the driver has just submitted a report through this endpoint and has not touched her availability toggle
- When a new trip request is dispatched in her area
- Then she receives the trip offer on her device

**Scenario 4 — Flagged rider cannot request a new trip**
- Given the rider's account is in `pending_review`
- When she attempts to submit a new trip request via #1629
- Then the server returns a forbidden error stating that the account is under review, and no trip request is created
- And the response body carries the report reference and the date the report was raised, so the app can display them (screen owned by #3768)

**Scenario 5 — Existing sessions stay valid**
- Given the rider's account has moved to `pending_review` while she is signed in
- When she reopens the app and opens her trip history
- Then her existing session token is still accepted — she is not signed out and no re-login is required
- And her past trips render as normal

**Scenario 6 — Report rejected for a returning rider's trip**
- Given a trip whose `is_first_trip` flag is false
- When this endpoint is called for that trip
- Then the server returns a validation error stating that a mismatch report applies only to a first trip
- And no report record is created, the trip stays in its current state, and the rider's account status is unchanged

**Scenario 7 — Report rejected outside pickup verification**
- Given a trip in a state other than `arrived_pickup` — for example `en_route_to_pickup` or `in_progress`
- When the assigned driver calls this endpoint for that trip
- Then the server returns a validation error stating that a mismatch report can only be submitted at pickup verification
- And no report record is created and the trip stays in its current state

**Scenario 8 — Report rejected from a driver not assigned to the trip**
- Given a valid driver session belonging to a driver who is not the one assigned to the trip
- When she calls this endpoint for that trip
- Then the server returns a forbidden error
- And no report record is created and the rider's account status is unchanged

**Scenario 9 — Reporting driver is taken from the session, not the request**
- Given the assigned driver holds a valid session
- When she calls this endpoint with a request body that names a different driver id as the reporter
- Then the created report record shows the id and name of the driver authenticated on the session, not the id sent in the body

**Scenario 10 — One report per trip**
- Given a report already exists for a trip
- When the endpoint is called a second time for that same trip
- Then the server rejects the call with a conflict error
- And exactly one report record still exists for that trip id

**Scenario 11 — Report carries the driver's statement**
- Given the driver typed a statement of 500 characters in the confirmation dialog (#1588 Scenario 3)
- When she submits the report
- Then the report record stores those 500 characters verbatim
- And the report detail served to the admin returns the same text in full (#1810 / #1811)

**Scenario 12 — Statement is optional**
- Given the driver leaves the statement box blank
- When she submits the report
- Then the report is accepted and created with status `open`
- And the report detail served to the admin returns the statement field present and empty rather than omitted, so the case shows a recorded absence rather than a blank panel

**Scenario 13 — Over-length statement is rejected**
- Given a statement of 501 characters
- When the endpoint is called with that statement
- Then the server returns a validation error naming the 500-character limit
- And no report record is created and the trip stays in state `arrived_pickup`

**Scenario 14 — Unauthenticated request is rejected**
- Given no driver session token, or an expired one
- When the endpoint is called
- Then the server returns an unauthorised error
- And no report record is created and no trip or account state changes

### Out of Scope
- Resolving the report — suspend or dismiss (#1811)
- Listing or filtering reports for the admin queue (#1810)
- Suspending the rider automatically — the platform never suspends anyone on this path
- Notifying the rider that a report was raised, beyond the refusal she meets at her next booking
- Any per-passenger exception to the women-only rule
- Penalising drivers for reports later dismissed

### Dependencies
- #1588 — Driver verifies rider is female on first trip — mandatory on every first trip (calls this endpoint)
- #1635 — Trip detail includes first-trip flag (gates when the button is shown)
- #1629 — Rider creates trip request (the call refused in Scenario 4)
- #3768 — Rider is told her account is under review (consumes the forbidden response)
- #1810 / #1811 — Admin gender-mismatch report queue and resolution (read and resolve these records)
- #1739 — Account suspension status is updated by admin (the mechanism #1811 reuses to uphold a report)
- #1816 — Admin activity audit log

> **Removed 2026-09-09:** #4012 (admin retrieves the gender-mismatch report queue and a single report) and #4013 (admin resolves a gender-mismatch report) are Removed in ADO. The admin-side backend for the queue and the resolution is tracked as [BE] tasks under the Admin stories #1810 and #1811, so the admin contract lives in those stories. #1687 remains the only [API] story in this chain.

---

## [API] #6917 — Rider manages her emergency contacts 🆕
**Feature:** Feature 21 — Emergency & Safety API (#1779) | **Sprint:** —

**Description:** As the rider app, I want to list, add, edit and remove the rider's emergency contacts so that the people she trusts are saved once and are exactly the ones alerted when she raises SOS.

### Rules
- The app can list, add, edit and remove the rider's emergency contacts.
- Each contact has the fields below. Relationship is stored as its list key; "other" keeps her own words with it.
- Up to 5 contacts. A sixth is refused with "لقد حفظتِ الحد الأقصى وهو ٥ جهات اتصال. احذفي واحدة لإضافة أخرى." / "You have saved the maximum of 5 contacts. Remove one to add another."
- The list comes back in the order she added them, with the count.
- The Emergency Contacts row on her profile (#1724) shows the count from this list.
- She reads and changes only her own contacts.
- Whoever is on the list when she confirms SOS is who gets the alert (#1780).

### Field Validation

| Field | Required | Type / Format | Accepted values | Min | Max | Error — empty | Error — invalid |
|---|---|---|---|---|---|---|---|
| Name | Yes | Text | Any name; spaces at the ends are trimmed | 1 char | — | Please enter a name / يرجى إدخال الاسم | — |
| Phone number | Yes | Egyptian mobile | 11 digits starting 01 | 11 digits | 11 digits | Please enter a valid phone number / يرجى إدخال رقم هاتف صحيح | Please enter a valid phone number / يرجى إدخال رقم هاتف صحيح |
| Relationship | No | List | mother, father, sister, brother, husband, daughter, son, friend, relative, colleague, other | — | — | — | — |
| How are they related? | Yes when Relationship is other | Text | Her own words, kept with the contact | 1 char | — | Please say how this person is related to you / من فضلكِ اكتبي صلتَكِ بهذا الشخص | — |

### Acceptance Criteria

**Scenario 1 — Add, edit and remove**
- Given Nour has no emergency contacts
- When the app adds Mona, 01012345678, sister
- Then the list returns Mona with that number and relationship, and a count of 1
- And after the app changes Mona's number to 01198765432, the list returns the new number
- And after the app removes Mona, the list is empty with a count of 0

**Scenario 2 — At the limit**
- Given Nour has 5 contacts
- When the app adds a sixth
- Then it is refused with the maximum message and the list still has the same 5
- And after one is removed, adding a contact succeeds

**Scenario 3 — Relationship "other"**
- When the app saves a contact with relationship other and no explanation
- Then it is refused with "Please say how this person is related to you"
- And with "neighbour" as the explanation it is saved, and the list returns other with "neighbour"

**Scenario 4 — Invalid phone number**
- When the app saves a contact with 0101234
- Then it is refused with the invalid-phone error and nothing is saved

**Scenario 5 — Another rider's contact**
- When the app edits or removes a contact that belongs to another rider
- Then it is refused and that contact is unchanged

### Out of Scope
- Sending the SOS alert — #1780
- Checking the contact's number by code, or telling the contact they were added

### Dependencies
- #1787 [Mobile] Rider sets up emergency contacts (the screen this serves)
- #1780 [API] alerts these contacts on SOS
- #1724 [Mobile] Rider views and manages her profile (shows the count)
- #5036 [API] Rider account deletion (her contacts are deleted with the account)

### Mockup (ADO comment)
- Rider emergency contacts: https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/sos.html

---

## [API] #1780 — Rider's emergency contacts are notified with a live location link on SOS 🆕
**Feature:** Feature 21 — Emergency & Safety API (#1779) | **Sprint:** —

**Description:** As the rider app, I want every emergency contact of the rider to get an SMS with a live link to her location when she raises SOS on a trip, and to read whether each one was delivered, so that the people she trusts can find her and she knows who was reached.

### Rules
- When an SOS case is created for her (#3970), every contact on her list at that moment gets one SMS. It says she raised an emergency alert on a SheDrive trip and carries the live link.
- All her contacts get the same link: one link per SOS case.
- The link shows her current location and the trip's car and plate, and nothing else about her account.
- The link stops working when she stops sharing or cancels the alert as a false alarm (#3970), or 60 minutes after the trip ends. A stopped or unknown link shows nothing.
- Each contact has a delivery status the app reads for the emergency screen (#3968): Sending, then Delivered or "تعذّر التسليم" / "Could not deliver", as the SMS supplier reports it. The case keeps the final statuses (#3970).
- One failed SMS does not stop the others.
- The alert is sent once per case. Confirming again for the same case sends nothing new.
- With no contacts, nothing is sent and the response says she has none, so the app can prompt her to add some (#1787).
- The driver is never told.

### Acceptance Criteria

**Scenario 1 — Two contacts are alerted**
- Given Nour has Mona and Hala on her list and is on a trip
- When she confirms SOS
- Then Mona and Hala each get one SMS with the same link, and both show Sending
- And once the supplier confirms, both show Delivered

**Scenario 2 — One contact can't be reached**
- Given the supplier rejects the SMS to Hala
- Then Mona still gets hers and shows Delivered, and Hala shows "Could not deliver"

**Scenario 3 — No contacts**
- Given Nour has no contacts
- When she confirms SOS
- Then no SMS is sent, the status list is empty and the response says she has no contacts

**Scenario 4 — Stop sharing**
- Given Mona has the link and Nour stops sharing
- When Mona opens the link
- Then it shows no location and no trip detail

**Scenario 5 — After the trip**
- Given the trip ended at 14:00 and she did not stop sharing
- Then the link still shows her location at 14:59 and shows nothing at 15:01

### Out of Scope
- A control room or operations team
- An "all clear" SMS after a false alarm
- Re-sending to a contact by hand
- Managing the contacts — #6917

### Dependencies
- #3970 [API] SOS incident is recorded with a full trip snapshot (creates the case that triggers this, and keeps the delivery results)
- #6917 [API] Rider manages her emergency contacts (the list that is alerted)
- #3968 [Mobile] Rider raises SOS and reaches the emergency screen
- #1787 [Mobile] Rider sets up emergency contacts
- An SMS supplier that delivers to Egyptian numbers and reports delivery — none is contracted yet

### Mockup (ADO comment)
- Rider emergency screen (contact delivery status): https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/emergency.html

---

## [API] #6918 — Driver manages her emergency contacts 🆕
**Feature:** Feature 21 — Emergency & Safety API (#1779) | **Sprint:** —

**Description:** As the driver app, I want to list, add, edit and remove the driver's emergency contacts so that the people she trusts are saved once and are exactly the ones alerted when she raises SOS.

### Rules
- The app can list, add, edit and remove the driver's emergency contacts.
- Each contact has the fields below. Relationship is stored as its list key; "other" keeps her own words with it.
- Up to 5 contacts. A sixth is refused with "لقد حفظتِ الحد الأقصى وهو ٥ جهات اتصال. احذفي واحدة لإضافة أخرى." / "You have saved the maximum of 5 contacts. Remove one to add another."
- The list comes back in the order she added them, with the count.
- She reads and changes only her own contacts.
- Whoever is on the list when she confirms SOS is who gets the alert (#1952).

### Field Validation

| Field | Required | Type / Format | Accepted values | Min | Max | Error — empty | Error — invalid |
|---|---|---|---|---|---|---|---|
| Name | Yes | Text | Any name; spaces at the ends are trimmed | 1 char | — | Please enter a name / يرجى إدخال الاسم | — |
| Phone number | Yes | Egyptian mobile | 11 digits starting 01 | 11 digits | 11 digits | Please enter a valid phone number / يرجى إدخال رقم هاتف صحيح | Please enter a valid phone number / يرجى إدخال رقم هاتف صحيح |
| Relationship | No | List | mother, father, sister, brother, husband, daughter, son, friend, relative, colleague, other | — | — | — | — |
| How are they related? | Yes when Relationship is other | Text | Her own words, kept with the contact | 1 char | — | Please say how this person is related to you / من فضلكِ اكتبي صلتَكِ بهذا الشخص | — |

### Acceptance Criteria

**Scenario 1 — Add, edit and remove**
- Given Sara has no emergency contacts
- When the app adds Mona, 01012345678, sister
- Then the list returns Mona with that number and relationship, and a count of 1
- And after the app changes Mona's number to 01198765432, the list returns the new number
- And after the app removes Mona, the list is empty with a count of 0

**Scenario 2 — At the limit**
- Given Sara has 5 contacts
- When the app adds a sixth
- Then it is refused with the maximum message and the list still has the same 5
- And after one is removed, adding a contact succeeds

**Scenario 3 — Relationship "other"**
- When the app saves a contact with relationship other and no explanation
- Then it is refused with "Please say how this person is related to you"
- And with "neighbour" as the explanation it is saved, and the list returns other with "neighbour"

**Scenario 4 — Invalid phone number**
- When the app saves a contact with 0101234
- Then it is refused with the invalid-phone error and nothing is saved

**Scenario 5 — Another driver's contact**
- When the app edits or removes a contact that belongs to another driver
- Then it is refused and that contact is unchanged

### Out of Scope
- Sending the SOS alert — #1952
- Checking the contact's number by code, or telling the contact they were added

### Dependencies
- #1951 [Mobile] Driver sets up emergency contacts (the screen this serves)
- #1952 [API] alerts these contacts on SOS
- #5037 [API] Driver account deletion (her contacts are deleted with the account)

### Mockup (ADO comment)
- Driver emergency contacts: https://shedrive-web.abdelrahman-arcorp.workers.dev/driver/sos.html

---

## [API] #1952 — Driver's emergency contacts are notified with a live location link on SOS 🆕
**Feature:** Feature 21 — Emergency & Safety API (#1779) | **Sprint:** —

**Description:** As the driver app, I want every emergency contact of the driver to get an SMS with a live link to her location when she raises SOS on a trip, and to read whether each one was delivered, so that the people she trusts can find her and she knows who was reached.

### Rules
- When an SOS case is created for her (#3970), every contact on her list at that moment gets one SMS. It says she raised an emergency alert on a SheDrive trip and carries the live link.
- All her contacts get the same link: one link per SOS case.
- The link shows her current location and the trip's car and plate, and nothing else about her account.
- The link stops working when she stops sharing or cancels the alert as a false alarm (#3970), or 60 minutes after the trip ends. A stopped or unknown link shows nothing.
- Each contact has a delivery status the app reads for the emergency screen (#3969): Sending, then Delivered or "تعذّر التسليم" / "Could not deliver", as the SMS supplier reports it. The case keeps the final statuses (#3970).
- One failed SMS does not stop the others.
- The alert is sent once per case. Confirming again for the same case sends nothing new.
- With no contacts, nothing is sent and the response says she has none, so the app can prompt her to add some (#1951).
- The rider is never told.

### Acceptance Criteria

**Scenario 1 — Two contacts are alerted**
- Given Sara has Mona and Hala on her list and is on a trip
- When she confirms SOS
- Then Mona and Hala each get one SMS with the same link, and both show Sending
- And once the supplier confirms, both show Delivered

**Scenario 2 — One contact can't be reached**
- Given the supplier rejects the SMS to Hala
- Then Mona still gets hers and shows Delivered, and Hala shows "Could not deliver"

**Scenario 3 — No contacts**
- Given Sara has no contacts
- When she confirms SOS
- Then no SMS is sent, the status list is empty and the response says she has no contacts

**Scenario 4 — Stop sharing**
- Given Mona has the link and Sara stops sharing
- When Mona opens the link
- Then it shows no location and no trip detail

**Scenario 5 — After the trip**
- Given the trip ended at 14:00 and she did not stop sharing
- Then the link still shows her location at 14:59 and shows nothing at 15:01

### Out of Scope
- A control room or operations team
- An "all clear" SMS after a false alarm
- Re-sending to a contact by hand
- Managing the contacts — #6918

### Dependencies
- #3970 [API] SOS incident is recorded with a full trip snapshot (creates the case that triggers this, and keeps the delivery results)
- #6918 [API] Driver manages her emergency contacts (the list that is alerted)
- #3969 [Mobile] Driver raises SOS and reaches the emergency screen
- #1951 [Mobile] Driver sets up emergency contacts
- An SMS supplier that delivers to Egyptian numbers and reports delivery — none is contracted yet

### Mockup (ADO comment)
- Driver emergency screen (contact delivery status): https://shedrive-web.abdelrahman-arcorp.workers.dev/driver/emergency.html

---

## [API] #3970 — SOS incident is recorded with a full trip snapshot 🆕
**Feature:** Feature 21 — Emergency & Safety API | **Sprint:** 2

**Description:** As the SheDrive platform, I want to create a permanent SOS case with a full snapshot of the trip the instant an SOS is confirmed, so that operations can review, investigate and report on every incident afterwards.

### Background

An SOS case is a first-class, permanent record — one confirmed tap creates exactly one case. The case captures everything known about the incident at the moment it happened, because the trip continues and the car keeps moving afterwards; the case must still show where she was and what was happening when she pressed the button. Creating a case never interrupts the trip and never suspends anyone automatically — those remain separate, later decisions for an admin.

The snapshot fields (who raised it, the trip context, the place and the time of the trigger) are written once at creation and are immutable. The only case details that may change after creation are each contact's delivery result, the stand-down recorded by the person who raised it, and the case's status, outcome, resolution note, who closed it and when — and those last five are only ever set by an admin action (#3946).

**Either occupant, for the whole trip.** Both the rider and the driver can raise an SOS, and either of them can raise it at any moment from the instant the driver accepts the ride until the trip closes — on the way to pickup, waiting at pickup, and while the trip is under way. Neither party's access to it is ever narrower than the other's, and nothing about the trip narrows the window in between. Outside that window there is no trip to raise a case against: a confirmation sent before any driver has accepted the ride, or once the trip has already reached its final state, is refused.

### Acceptance Criteria

**Scenario 1 — A case is created on confirmation**
- Given a rider is on an active trip and no SOS case exists for that trip
- When she confirms an SOS
- Then the API returns success with exactly one new SOS case id, and a second read of the trip's cases returns that one case and no duplicate
- And the trip is still returned in its active state, unchanged by the SOS
- And the rider's account and the driver's account are both still returned with the status they had before the confirmation — neither is suspended

**Scenario 2 — The snapshot records who raised it**
- Given a trip with a known rider and a known driver
- When the driver confirms an SOS on that trip
- Then the stored case records the raising party as the driver and identifies that person, and returns the rider's name and phone number and the driver's name and phone number as held on the trip at that moment
- And when the rider confirms an SOS on a trip instead, the stored case records the raising party as the rider

**Scenario 3 — The snapshot records the trip context**
- Given a trip whose state is "waiting at pickup" and whose vehicle has a known make, model, colour and plate
- When an SOS is confirmed on that trip
- Then the stored case returns that trip's id, a trip state of "waiting at pickup", and the same make, model, colour and plate as the trip's vehicle
- And a case raised while the trip state is "on the way to pickup" returns "on the way to pickup", and one raised while it is "trip under way" returns "trip under way"

**Scenario 4 — The snapshot records where it happened**
- Given a trip with a known pickup address and destination address, positioned at a known point on the route
- When an SOS is confirmed at that point
- Then the stored case returns that point's coordinates, the street address matching those coordinates, the trip's pickup address, the trip's destination address, and how far along the route the trip had progressed at that point

**Scenario 5 — The snapshot records when it happened**
- Given a rider on an active trip
- When she confirms an SOS at a known wall-clock time
- Then the stored case returns a trigger date and time equal to that time expressed in local Egyptian time

**Scenario 6 — The case records which contacts were alerted**
- Given a rider with two saved emergency contacts
- When she confirms an SOS and the alerts are dispatched
- Then the stored case lists both contacts and returns a delivery result for each one, initially "sent"

**Scenario 7 — Delivery results are updated as the supplier reports them**
- Given a case whose two contacts are both recorded as "sent"
- When the SMS supplier reports delivery for the first contact and failure for the second
- Then a re-read of the case returns "delivered" for the first contact and "failed" for the second, against those same two contacts

**Scenario 8 — The snapshot cannot change afterwards**
- Given a case created at a recorded location, trip state and trigger time
- When the trip afterwards moves to a different location, changes state and runs on
- Then a re-read of the case returns the same raising party, rider and driver details, trip state, vehicle details, coordinates, street address, pickup and destination addresses, route progress and trigger time as the first read
- And a request that attempts to write any of those fields is refused and the stored values are unchanged

**Scenario 9 — The person who raised it can stand the alert down as a false alarm**
- Given an open case raised by a rider
- When that same rider cancels the alert as a false alarm from her emergency screen
- Then the API returns success, and the case's live location link returns "revoked" on the next request to it (#3971)
- And the case returns a stand-down flag of "false alarm" with the date and time it was recorded
- And the case's status is still "open"

**Scenario 10 — An invalid stand-down is refused**
- Given an open case raised by a rider
- When the driver on that trip, or any user other than the rider who raised it, attempts to stand it down
- Then the request is refused with a permission error and a re-read of the case shows no stand-down recorded
- And a stand-down attempt on a case an admin has already closed is refused and the case's status, outcome and closure details are unchanged

**Scenario 11 — The trip settles and is rated as normal**
- Given a trip that has an SOS case against it
- When the trip runs on to its end
- Then the trip reaches the completed state with its fare settled, and a rating submitted for it is accepted — the same responses a trip with no SOS case returns

**Scenario 12 — An admin can retrieve the case**
- Given a case exists
- When a signed-in admin requests it by id
- Then the API returns the full case: the raising party, rider and driver details, trip id and trip state, vehicle details, coordinates and street address, pickup and destination addresses, route progress, trigger time, the alerted contacts with their delivery results, any stand-down, and the case status

**Scenario 13 — Requests without a valid session are refused**
- Given an existing case and a request to create a new case or read that one
- When the request arrives with no session token or an expired one
- Then the API returns an authentication error, no case fields are present in the response body, and no new case is created

**Scenario 14 — SOS is open to both parties for the whole trip**
- Given a ride a driver has accepted
- When the rider confirms an SOS while the trip state is "on the way to pickup", and again on a trip in "waiting at pickup", and again on one in "trip under way"
- Then a case is created in every one of those three states
- And when the driver confirms an SOS on trips in those same three states, a case is created for her in every one of them too
- And a confirmation sent against a ride no driver has accepted yet is refused with no case created
- And a confirmation sent against a trip that has already reached completed or cancelled is refused with no case created

### Out of Scope
- Any admin action on the case — suspending someone, or closing it as resolved or a false alarm (see #3946)
- Live, continuously updating location tracking for the admin — the case holds a snapshot at the trigger, not a live feed
- Real-time alerting in the portal (sound, popup)
- Sending contacts an "all clear" message after a stand-down
- Automatic account suspension on any pattern

### Dependencies
- Consumed by #3968 (rider emergency screen) and #3969 (driver emergency screen)
- Feeds #3945 (SOS queue) and #3946 (SOS case detail)
- #1780 and #1952 supply the contact-alert results recorded in Scenarios 6 and 7

---

> **Removed 2026-10-01:** #3971 (Live location link is issued, scoped, and expires) is Removed in ADO. The live link rules now live in #1780 (rider) and #1952 (driver), which send it.


# Payouts, settlement import and maker-checker (2026-10-14)

> Spec: `docs/superpowers/specs/2026-10-14-driver-payouts-settlement-design.md`. Created in ADO 2026-10-14 with tag "Payouts & settlement".

---

## [API] #5629 — Driver payout method is captured at onboarding 🆕
**Feature:** #1776 Earnings — Driver API | **Sprint:** — | **Tag:** Payout

**Description:** As a driver applicant, I want my payout method saved with my application so that SheDrive knows where to send my earnings from day one.

### Rules
- The onboarding application (#1642) is refused without exactly one payout method. Its fields depend on the type, as in the request table; a field that does not belong to the chosen type is refused with `payout_fields_mismatch`.
- Only the format is checked; the name isn't matched to the national ID.
- The number is stored encrypted and returned in full.
- The admin application review returns the method in the same shape as the response table.

### Request — the payout method in the application
| Field | Required | Type | Accepted values | Min | Max | Error code (missing or invalid) |
|---|---|---|---|---|---|---|
| `payout_method` | Yes | Object | One method | — | — | `payout_method_required` |
| `payout_method.type` | Yes | String | `wallet`, `bank`, `card` | — | — | `invalid_payout_type` |
| `payout_method.provider` | Yes (wallet, bank) | String | Wallet: `vodafone_cash`, `orange_cash`, `e_money`, `we_pay`; Bank: `cib`, `nbe`, `banque_misr`, `qnb`, `aaib`, `banque_du_caire`, `hsbc` | — | — | `invalid_provider` |
| `payout_method.holder_name` | Yes (bank, card) | String | Arabic or Latin letters and spaces; trimmed | 3 | 100 | `invalid_holder_name` |
| `payout_method.number` | Yes | String | Wallet: `01` + 9 digits; Bank: 10–20 digits, or `EG` + 27 digits (IBAN); Card: 16 digits; Spaces and dashes are removed before the check | Wallet 11, bank 10, card 16 | Wallet 11, bank 29, card 16 | `invalid_number` |

### Response — the payout method on read
| Field | Type | Value |
|---|---|---|
| `type` | String | `wallet`, `bank` or `card` |
| `provider` | String or null | Wallet provider or bank id; null for a card |
| `holder_name` | String or null | As saved; null for a wallet |
| `number` | String | The full number, as saved |

### Acceptance Criteria
**Scenario 1 — Several mistakes at once**
- Given a bank method with `holder_name` "A" and `number` "12345"
- When the application is submitted
- Then it is refused once, listing both `invalid_holder_name` and `invalid_number`

**Scenario 2 — Unauthenticated request is rejected**
- Given a request without a valid applicant session
- Then it is rejected and nothing is saved

### Out of Scope
- Bank or wallet verification

### Dependencies
- #1642 — Driver submits onboarding application
- #5625 [Mobile] Driver adds a payout method during onboarding

### Mockup (ADO comment)
- Onboarding — payout method step: https://shedrive-web.abdelrahman-arcorp.workers.dev/driver/onboarding.html?step=7
- Driver application (admin): https://shedrive-web.abdelrahman-arcorp.workers.dev/admin-v2/driver-application.html?id=1061

---

## [API] #5630 — Driver views and changes her payout method 🆕
**Feature:** #1776 Earnings — Driver API | **Sprint:** — | **Tag:** Payout

**Description:** As a driver, I want to read and replace my payout method so that my next payout goes where I choose.

### Rules
- Returns her method with the full number and her last failed payout, if any.
- A change applies immediately with no approval and is used by the next payout batch; batches already generated keep the details they were generated with.
- Same field rules as onboarding.
- Each change is recorded with who made it (the driver or an admin).

### Acceptance Criteria
**Scenario 1 — Change applies to the next batch**
- Given a batch was generated yesterday with her old wallet
- When she changes to a bank account today
- Then yesterday's batch keeps the wallet and the next batch uses the bank account

### Out of Scope
- More than one method per driver

### Dependencies
- #5626 [Mobile] Driver views and changes her payout method

### Mockup (ADO comment)
- Payout method: https://shedrive-web.abdelrahman-arcorp.workers.dev/driver/payout-method.html

---

## [API] #5631 — Driver retrieves the payout status of her earnings 🆕
**Feature:** #1776 Earnings — Driver API | **Sprint:** — | **Tag:** Payout

**Description:** As a driver, I want my statement to tell me each earning's payout status so that I can see what is on hold, due and paid.

### Rules
- Each payable entry (trip earnings, rider fee credit) returns its status — on hold, due, being transferred, paid — and its due date (entry date + 7 calendar days).
- Totals: on hold, due, being transferred.
- A paid entry returns the payout's bank reference; a failed payout returns its reason.
- A payout returns its amount, the transfer fee when she paid it, and the amount sent to her.
- Returns the current minimum payout, so the app can say when due earnings below it will be paid.
- A payout sent or failed triggers the driver notification.

### Acceptance Criteria
**Scenario 1 — Statuses**
- Given an earning from 3 days ago and one paid in last week's batch
- Then the first returns on hold with its due date and the second paid with its reference

**Scenario 2 — Transfer fee**
- Given a 250.50 EGP payout with a 3.76 EGP fee (1.5%) she paid
- Then it returns amount 250.50, transfer fee 3.76 and sent 246.74

### Out of Scope
- Changing the 7-day hold per driver

### Dependencies
- #1781 — Driver retrieves her balance and statement
- #5627 [Mobile] Driver sees the payout status of her earnings

### Mockup (ADO comment)
- Balance — payout status: https://shedrive-web.abdelrahman-arcorp.workers.dev/driver/balance.html

---

## [API] #5632 — Rider retrieves her credit 🆕
**Feature:** #1775 Payments — Rider API | **Sprint:** — | **Tag:** Fee waiver

**Description:** As a rider, I want my account to report any credit I have so that the app can show it to me.

### Rules
- Her balance read (#4004) returns a credit when her balance is positive, with the waived fee it came from.
- The credit is not applied to any fare in this phase.

### Acceptance Criteria
**Scenario 1 — Credit returned**
- Given a 20.00 EGP waived fee she had paid
- Then her balance read returns credit 20.00 EGP and the fee it came from

### Out of Scope
- Spending or withdrawing the credit

### Dependencies
- #4004 — Rider retrieves her outstanding balance
- #5628 [Mobile] Rider sees a credit from a waived fee

### Mockup (ADO comment)
- Payments — credit: https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/payments.html?state=credit

---


# No masking of phone numbers or national IDs (2026-10-14)

> Phone numbers and national IDs are shown in full everywhere; payout account and card numbers stay masked. Built stories are left as they are — these new stories carry the change.

---

## [API] #5654 — Driver profile returns her full national ID 🆕
**Feature:** #1600 Authentication API — Shared | **Sprint:** —

**Description:** As a driver, I want my profile to return my full national ID so that the app can show it to me.

### Rules
- The driver profile read (#1800) returns her full national ID, not the last 4 digits.
- It is returned only to the driver herself.

### Acceptance Criteria
**Scenario 1 — Full value returned**
- When a signed-in driver reads her profile
- Then the national ID comes back with all 14 digits

### Dependencies
- #1800 — Driver retrieves her profile

### Mockup (ADO comment)
- My profile: https://shedrive-web.abdelrahman-arcorp.workers.dev/driver/my-profile.html

---

## [API] #5657 — Rider account deletion returns the full phone number for the code step 🆕
**Feature:** #1600 Authentication API — Shared | **Sprint:** —

**Description:** As a rider, I want the deletion code step to tell the app my full phone number so that it can show me where the code went.

### Rules
- When the deletion code is sent (#5036), the response carries her full phone number, not a masked one.

### Acceptance Criteria
**Scenario 1 — Full number returned**
- When a rider asks for a deletion code
- Then the response names her full number

### Dependencies
- #5036 — Rider account deletion
- #5655 [Mobile] Rider sees her full phone number when confirming account deletion

### Mockup (ADO comment)
- Delete account: https://shedrive-web.abdelrahman-arcorp.workers.dev/rider/delete-account.html

---

## [API] #5658 — Driver account deletion returns the full phone number for the code step 🆕
**Feature:** #1600 Authentication API — Shared | **Sprint:** —

**Description:** As a driver, I want the deletion code step to tell the app my full phone number so that it can show me where the code went.

### Rules
- When the deletion code is sent (#5037), the response carries her full phone number, not a masked one.

### Acceptance Criteria
**Scenario 1 — Full number returned**
- When a driver asks for a deletion code
- Then the response names her full number

### Dependencies
- #5037 — Driver account deletion
- #5656 [Mobile] Driver sees her full phone number when confirming account deletion

### Mockup (ADO comment)
- Delete account: https://shedrive-web.abdelrahman-arcorp.workers.dev/driver/delete-account.html

---

# FAQ and terms web pages (2026-12-02)

## [API] #7668 — FAQ and terms pages are published at fixed links 🆕
**Feature:** #1600 Auth API (Shared) | **Sprint:** — | **Tag:** API

**Description:** As the rider and driver apps, I want the FAQ and terms pages published at fixed public links so that riders and drivers can open them in an in-app web view.

> One [API] story serves both [Mobile] #7666 and #7667: it is hosting, not an endpoint per app.

### Rules
- The design team delivers a static folder (`webview/`: four HTML pages, one stylesheet, one script, the logo). It is hosted **as delivered**: no backend code, no database, no admin screen.
- Served over HTTPS, public — no sign-in, no cookies.
- Each page keeps one fixed link. A new version replaces the files at the same links.
- The four links are given to the mobile team as configuration, not built into the apps:

| Page | Path in the delivered folder |
|---|---|
| Rider — FAQ | `webview/rider/faq.html` |
| Rider — Terms and conditions | `webview/rider/terms.html` |
| Driver — FAQ | `webview/driver/faq.html` |
| Driver — Terms and conditions | `webview/driver/terms.html` |

### Acceptance Criteria
**Scenario 1 — Opens without signing in**
- Given the pages are published
- When the rider app opens the rider FAQ link with `?lang=ar`
- Then the page loads in Arabic without asking for a sign-in

**Scenario 2 — Updated text, same link**
- Given the designer delivers a new rider terms page with a new "Last updated" date
- When it is published
- Then the same link shows the new date the same day

### Out of Scope
- Editing the pages from the admin portal
- Sign-in or any personal data on the pages

### Dependencies
- #7666 and #7667 [Mobile] — the apps that open the links

### Mockup (ADO comment)
- Rider FAQ: https://shedrive-web.abdelrahman-arcorp.workers.dev/webview/rider/faq?lang=en
- Rider terms: https://shedrive-web.abdelrahman-arcorp.workers.dev/webview/rider/terms?lang=en
- Driver FAQ: https://shedrive-web.abdelrahman-arcorp.workers.dev/webview/driver/faq?lang=en
- Driver terms: https://shedrive-web.abdelrahman-arcorp.workers.dev/webview/driver/terms?lang=en

---
