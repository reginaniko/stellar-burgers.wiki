## UI Test Cases (Selenium WebDriver)

This page contains all Selenium UI test cases, organized by suite.
Each case includes: Test Case ID, Purpose, and expected outcome.

Status: ❌ Not implemented
Status: 🟧 Partial
Status: ✅ Implemented

1. Smoke Suite

> S1 — Home Page Loads

> * Main sections visible: buns, mains, sauces
> * Header navigation visible

> Status: ❌

> S2 — Navigation Works (Header)

> * Feed opens
> * Profile (logged out) redirects to login
> * Logo returns home

> Status: ❌

> S3 — Ingredient Modal Opens/Closes

> * Modal opens with correct content
> * Closes by X & overlay

> Status: ❌

2. Authentication Suite

A1 — Sign Up (Happy Path)

* Register new user
* Redirect to profile/home
* Profile email matches

Status: ✅

A2 — Login via Home Button

* “Log in to account” → login → profile

Status: ✅

A3 — Login via Header Profile Button

* “Profile” (logged out) → login → profile

Status: ✅

A4 — Login via Sign-Up Page Link

* Click “Log in” → login → profile

Status: ✅ 

A5 — Logout

* Logout from profile page
* Protected routes blocked

Status: ✅ 

A6 — Negative Login (Wrong Password)

* Error shown
* URL unchanged

Status: ❌

3. Burger Constructor Suite
B1 — Add Ingredients (bun + mains + sauces)

Items appear in correct slots

Constructor updates

Status: ❌ (Cypress has it, Selenium doesn’t yet)

B2 — Remove Ingredient

Ingredient removed

Constructor updates

Status: ❌

B3 — Reorder Ingredients

Drag & drop / move

Sequence updates

Status: ❌

B4 — Place Order Without Bun

Validation prevents order

Status: ❌

4. Order Placement Suite
O1 — Guest User Redirect

Add ingredients

Click “Place order”

Redirect to login

Status: ❌

O2 — Authenticated User Order Flow

Login

Build burger

Place order

Order number visible

Status: ❌

O3 — Order Appears in Profile History

Place order

Go to Profile → Orders

Order visible

Status: ❌

5. Orders Feed Suite
F1 — Feed Loads

Feed displays orders + counters

Status: ❌

F2 — Feed Order Details Modal

Modal shows ingredients, price, status

Status: ❌

F3 — Profile Order Details Modal

Same info from profile order list

Status: ❌

6. Profile Suite
P1 — View Profile Data

Email + name prefilled

Status: ❌

P2 — Edit Profile

Change data → save

Refresh → persists

Status: ❌

P3 — Profile Field Validation

Invalid email/password → errors shown

Status: ❌

7. Routing & Authorization Suite
R1 — Protected Route Redirects

/profile while logged out → login

Status: ❌

R2 — Logged-In User Cannot Access Login Page

/login redirects to profile

Status: ❌

R3 — Session Persistence

Refresh page → user stays logged in

Status: ❌