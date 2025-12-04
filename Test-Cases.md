## UI Test Cases (Selenium WebDriver)

This page contains all Selenium UI test cases, organized by suite.
Each test has a status field you can update:

- ❌ **Not implemented**
- 🟧 **Partial**
- ✅ **Implemented**

***

### **1. Smoke Suite**

**S1 — Home Page Loads**

**Steps:**
* Visit main page
* Verify buns/mains/sauces sections are visible
* Verify header navigation exists

**Expected:** Page loads successfully with key UI elements present  
**Status:** ❌

**S2 — Navigation Works (Header)**

**Steps:**
* Click “Feed” → feed page
* Click “Profile” logged-out → login page
* Click logo → returns home

**Expected:** Navigation behaves correctly  
**Status:** ❌

**S3 — Ingredient Modal Opens/Closes**

**Steps:**
* Click ingredient card → modal opens
* Close with X and overlay

**Expected:** Modal opens and closes properly  
**Status:** ❌

***

### **2. Authentication Suite**

**A1 — Sign Up (Happy Path)**  
**Expected:** User registered, redirected to profile/home  
**Status:** ✅

**A2 — Login via Home Button**  
**Expected:** Successful login → profile page  
**Status:** ✅

**A3 — Login via Header Profile Button**  
**Expected:** Redirects to login, then logs in → profile  
**Status:** ✅

**A4 — Login via Sign-Up Page Link**  
**Expected:** Login flow works from registration link  
**Status:** ❌

**A5 — Logout**  
**Expected:** Redirect to login, protected routes blocked  
**Status:** ❌

**A6 — Negative Login (Wrong Password)**  
**Expected:** Error message shown, stays on login page  
**Status:** ❌

***

### **3. Burger Constructor Suite**

**B1 — Add Ingredients (bun + mains + sauces)**  
**Expected:** Items appear in constructor in correct positions  
**Status:** ❌


**B2 — Remove Ingredient**  
**Expected:** Ingredient removed, constructor updates  
**Status:** ❌


**B3 — Reorder Ingredients**  
**Expected:** Order changes after drag & drop / move  
**Status:** ❌


**B4 — Place Order Without Bun**  
**Expected:** Cannot proceed without bun  
**Status:** ❌

***

### **4. Order Placement Suite**

**O1 — Guest User Redirect**  
**Expected:** Guest → redirected to login when placing order  
**Status:** ❌


**O2 — Authenticated User Order Flow**  
**Expected:** Order modal appears with order number; constructor resets  
**Status:** ❌


**O3 — Order Appears in Profile History**  
**Expected:** Latest order displayed in user profile  
**Status:** ❌

***

### **5. Orders Feed Suite**

**F1 — Feed Loads**  
**Expected:** Orders list visible with totals  
**Status:** ❌


**F2 — Feed Order Details Modal**  
**Expected:** Modal displays correct order details  
**Status:** ❌


**F3 — Profile Order Details Modal**  
**Expected:** Modal matches feed modal details  
**Status:** ❌

***

### **6. Profile Suite**

**P1 — View Profile Data**  
**Expected:** Prefilled email/name displayed  
**Status:** ❌


**P2 — Edit Profile**  
**Expected:** Edits persist after save and refresh  
**Status:** ❌


**P3 — Profile Field Validation**  
**Expected:** Invalid inputs show validation errors  
**Status:** ❌

***

### **7. Routing & Authorization Suite**

**R1 — Protected Route Redirects**  
**Expected:** `/profile` when logged out → login  
**Status:** ❌


**R2 — Redirect Logged-In User From `/login`**  
**Expected:** `/login` redirects to profile/home  
**Status:** ❌


**R3 — Session Persistence**  
**Expected:** Refresh keeps user logged in  
**Status:** ❌


## E2E Test Cases (Cypress)

This page contains all Cypress E2E test cases, organized by suite.  
Each test has a status field you can update:

- ❌ **Not implemented**
- 🟧 **Partial**
- ✅ **Implemented**

***

### **1. Home Page & Basic UI Suite**

**C1 — Home Page Renders Main Sections**

**Steps:**
* Visit `/`
* Verify buns section exists (`[data-cy=buns]`)
* Verify mains section exists (`[data-cy=mains]`)
* Verify sauces section exists (`[data-cy=sauces]`)

**Expected:** All primary ingredient sections are visible  
**Status:** ❌

***

**C2 — No Modal Visible on Initial Load**

**Steps:**
* Visit `/`
* Assert `#modals` contains no children

**Expected:** No modals visible on initial load  
**Status:** ✅

***

### **2. Ingredient Modal Suite**

**C3 — Open Ingredient Modal by Clicking Ingredient Card**

**Steps:**
* Click ingredient card (e.g. “Signature Space Sauce”)
* Assert modal opens with correct title

**Expected:** Ingredient details modal opens  
**Status:** ✅

***

**C4 — Close Ingredient Modal via Close Button**

**Steps:**
* Open ingredient modal
* Click close button (X)

**Expected:** Modal closes  
**Status:** ✅

***

**C5 — Close Ingredient Modal via ESC Key**

**Steps:**
* Open ingredient modal
* Press ESC (`{esc}`)

**Expected:** Modal closes  
**Status:** ✅

***

### **3. Constructor Interaction Suite**

**C6 — Add Ingredients to Constructor**

**Steps:**
* Add bun using “Add“
* Add main
* Add sauce
* Verify bun top & bottom slots
* Verify main & sauce in middle section

**Expected:** Ingredients appear correctly in constructor  
**Status:** ✅

***

**C7 — Reorder Ingredients in Constructor**

**Steps:**
* Add multiple ingredients
* Click move button / drag item
* Verify order updated

**Expected:** Constructor items reorder successfully  
**Status:** ❌

***

**C8 — Remove Ingredient from Constructor**

**Steps:**
* Add ingredient(s)
* Click remove/trash icon
* Verify ingredient disappears

**Expected:** Ingredient removed from constructor  
**Status:** ❌

***

**C9 — Constructor Price Recalculation**

**Steps:**
* Add bun + main(s) + sauce(s)
* Record total price
* Remove or reorder ingredient
* Verify updated price

**Expected:** Price recalculates correctly  
**Status:** ❌

***

### **4. Order Placement Suite**

**C10 — Logged-In User Can Place an Order**

**Steps:**
* Stub login/session
* Add ingredients
* Click “Place Order”
* Verify order number appears
* Close modal
* Verify constructor resets

**Expected:** Order created and shown to user  
**Status:** ✅

***

**C11 — Guest User Redirected to Login When Placing Order**

**Steps:**
* Clear auth cookies/localStorage
* Add ingredients to constructor
* Click “Place Order”
* Assert redirect to login page

**Expected:** Guest users cannot place an order  
**Status:** ❌

***

**C12 — Order Error Handling**

**Steps:**
* Intercept `/api/orders` with error response
* Add ingredients
* Attempt to place order
* Verify error message appears

**Expected:** User sees error state when order fails  
**Status:** ❌

***

### **5. Authentication (UI Flow) Suite**

**C13 — Login Through UI**

**Steps:**
* Visit `/login`
* Enter email + password
* Submit form
* Verify redirect to profile/home

**Expected:** Login works normally  
**Status:** ❌ (you simulate auth via cookies, not UI)

***

**C14 — Registration Through UI**

**Steps:**
* Visit `/register`
* Fill out form
* Submit
* Verify success or redirect

**Expected:** Registration works through UI  
**Status:** ❌

***

### **6. Routing Suite**

**C15 — Redirect Logged-Out User from Protected Page**

**Steps:**
* Clear cookies/localStorage
* Visit `/profile`
* Assert redirect to login

**Expected:** Protected routes blocked for guests  
**Status:** ❌

***

**C16 — Logged-In User Cannot Access Login Page**

**Steps:**
* Stub login/session
* Visit `/login`
* Assert redirect to profile/home

**Expected:** Authenticated users bypass login form  
**Status:** ❌

***

**C17 — Session Persistence**

**Steps:**
* Stub login/session
* Refresh page
* Verify user stays logged in

**Expected:** Session persists across reload  
**Status:** ❌

***


