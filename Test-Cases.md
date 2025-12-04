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

