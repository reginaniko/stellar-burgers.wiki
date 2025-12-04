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

**C4 — Close Ingredient Modal via Close Button**

**Steps:**
* Open ingredient modal
* Click close button (X)

**Expected:** Modal closes  
**Status:** ✅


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


**C7 — Reorder Ingredients in Constructor**

**Steps:**
* Add multiple ingredients
* Click move button / drag item
* Verify order updated

**Expected:** Constructor items reorder successfully  
**Status:** ❌


**C8 — Remove Ingredient from Constructor**

**Steps:**
* Add ingredient(s)
* Click remove/trash icon
* Verify ingredient disappears

**Expected:** Ingredient removed from constructor  
**Status:** ❌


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


**C11 — Guest User Redirected to Login When Placing Order**

**Steps:**
* Clear auth cookies/localStorage
* Add ingredients to constructor
* Click “Place Order”
* Assert redirect to login page

**Expected:** Guest users cannot place an order  
**Status:** ❌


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

**C16 — Logged-In User Cannot Access Login Page**

**Steps:**
* Stub login/session
* Visit `/login`
* Assert redirect to profile/home

**Expected:** Authenticated users bypass login form  
**Status:** ❌

**C17 — Session Persistence**

**Steps:**
* Stub login/session
* Refresh page
* Verify user stays logged in

**Expected:** Session persists across reload  
**Status:** ❌


## API Test Cases (REST Assured)

This page contains all API test cases for the Stellar Burgers backend, organized by suite.  
Each test has a status field you can update:

- ❌ **Not implemented**
- 🟧 **Partial**
- ✅ **Implemented**

***

### **1. User Registration Suite**

**UAPI1 — Register User (Happy Path)**  

**Steps:**
* Send `POST /api/auth/register` with valid name, email, password (`userRequest`)
* Assert HTTP `200`
* Assert `success == true`
* Assert returned `user.email` and `user.name` match request
* Assert `accessToken` and `refreshToken` are not null

**Implemented in:** `CreateUserTests.testCreateUniqueUserIsSuccessful`  
**Status:** ✅


**UAPI2 — Register Duplicate User Returns Error**  

**Steps:**
* Create user via `POST /api/auth/register`
* Attempt to register same user again with identical payload
* Assert HTTP `403`
* Assert `success == false`
* Assert message: `"User already exists"`

**Implemented in:** `CreateUserTests.testCreateDuplicateUserReturnsError`  
**Status:** ✅


**UAPI3 — Register User Without Name**  

**Steps:**
* Send `POST /api/auth/register` with email + password, no name
* Assert HTTP `403`
* Assert `success == false`
* Assert message: `"Email, password and name are required fields"`

**Implemented in:** `CreateUserTests.testCreateUserWithoutNameReturnsError`  
**Status:** ✅


**UAPI4 — Register User Without Email**  

**Steps:**
* Send `POST /api/auth/register` with name + password, no email
* Assert HTTP `403`
* Assert `success == false`
* Assert message: `"Email, password and name are required fields"`

**Implemented in:** `CreateUserTests.testCreateUserWithoutEmailReturnsError`  
**Status:** ✅


**UAPI5 — Register User Without Password**  

**Steps:**
* Send `POST /api/auth/register` with name + email, no password
* Assert HTTP `403`
* Assert `success == false`
* Assert message: `"Email, password and name are required fields"`

**Implemented in:** `CreateUserTests.testCreateUserWithoutPasswordReturnsError`  
**Status:** ✅

***


### **2. Authentication (Login) Suite**

**AAPI1 — Login Existing User (Happy Path)**  

**Steps:**
* Create user via register API
* Send `POST /api/auth/login` with valid credentials (`loginUserRequest`)
* Assert HTTP `200`
* Assert `success == true`
* Assert returned `user.email` and `user.name` match created user
* Assert `accessToken` and `refreshToken` are not null

**Implemented in:** `LogInUserTests.testLoginValidUserIsSuccessful`  
**Status:** ✅


**AAPI2 — Login with Empty Email and Password**  

**Steps:**
* Send `POST /api/auth/login` with both fields empty
* Assert HTTP `401`
* Assert message: `"email or password are incorrect"`

**Implemented in:** `LogInUserTests.testEmptyLoginReturnsError`  
**Status:** ✅


**AAPI3 — Login with Empty Password**  

**Steps:**
* Send `POST /api/auth/login` with valid email and empty password
* Assert HTTP `401`
* Assert message: `"email or password are incorrect"`

**Implemented in:** `LogInUserTests.testNoPasswordLoginReturnsError`  
**Status:** ✅


**AAPI4 — Login with Empty Email**  

**Steps:**
* Send `POST /api/auth/login` with empty email and valid password
* Assert HTTP `401`
* Assert message: `"email or password are incorrect"`

**Implemented in:** `LogInUserTests.testNoEmailLoginReturnsError`  
**Status:** ✅


**AAPI5 — Login with Wrong Non-Empty Password**  

**Steps:**
* Create user
* Send `POST /api/auth/login` with correct email and wrong (non-empty) password
* Assert HTTP `401`
* Assert proper error message

**Implemented in:** *Not implemented yet*  
**Status:** ❌

***


### **3. User Profile / Update Suite**

**UPDAPI1 — Update User Info with Authorization**  

**Steps:**
* Create user and obtain `accessToken`
* Send `PATCH /api/auth/user` with new email and password (`updateUserRequestBody`) and bearer token
* Assert HTTP `200`
* Assert response `user.email` and `user.name` match updated values
* Attempt login with updated credentials → expect HTTP `200` and `success == true`

**Implemented in:** `UpdateUserInfoTests.testUpdateUserInfoWithAuthIsSuccessful`  
**Status:** ✅


**UPDAPI2 — Update User Info Without Authorization**  

**Steps:**
* Send `PATCH /api/auth/user` without token
* Assert HTTP `401`
* Assert `success == false`
* Assert message: `"You should be authorised"`

**Implemented in:** `UpdateUserInfoTests.testUpdateUserInfoWithoutAuthReturnsError`  
**Status:** ✅


**UPDAPI3 — Get Current User Profile with Authorization**  

**Steps:**
* Create user and obtain `accessToken`
* Send `GET /api/auth/user` with token
* Assert HTTP `200`
* Assert returned user matches created user

**Implemented in:** *Not implemented yet*  
**Status:** ❌


**UPDAPI4 — Get Current User Profile Without Authorization**  

**Steps:**
* Send `GET /api/auth/user` without token
* Assert HTTP `401` (or expected code)
* Assert error message indicates auth is required

**Implemented in:** *Not implemented yet*  
**Status:** ❌

***


### **4. Orders API Suite**

**OAPI1 — Create Order Without Auth and Without Ingredients**  

**Steps:**
* Send `POST /api/orders` with empty body (no auth)
* Assert HTTP `400`
* Assert message: `"Ingredient ids must be provided"`

**Implemented in:** `CreateOrderTests.testCreateEmptyOrderWithNoAuth`  
**Status:** ✅


**OAPI2 — Create Order Without Auth but With Ingredients (Guest Order)**  

**Steps:**
* Get valid ingredients JSON via `/api/ingredients` or helper
* Send `POST /api/orders` with ingredients, no token
* Assert HTTP `200`
* Assert `success == true`

**Implemented in:** `CreateOrderTests.testCreateOrderWithNoAuth`  
**Status:** ✅


**OAPI3 — Create Order With Auth and Without Ingredients**  

**Steps:**
* Create user and obtain token
* Send `POST /api/orders` with empty ingredients body and token
* Assert HTTP `400`
* Assert message: `"Ingredient ids must be provided"`

**Implemented in:** `CreateOrderTests.testCreateEmptyOrderWithAuth`  
**Status:** ✅


**OAPI4 — Create Order With Auth and With Ingredients**  

**Steps:**
* Create user and obtain token
* Build ingredients JSON (e.g. via `getIngredients()`)
* Send `POST /api/orders` with ingredients and token
* Assert HTTP `200`
* Assert `success == true`

**Implemented in:** `CreateOrderTests.testCreateOrderWithAuth`  
**Status:** ✅


**OAPI5 — Order Response Contains Order Number**  

**Steps:**
* Create order (with or without auth, based on spec)
* Assert HTTP `200`
* Assert response contains non-null `order.number` (or equivalent field)

**Implemented in:** *Not implemented yet (only `success` is checked)*  
**Status:** ❌

***

### **5. User Orders Suite**

**ORDAPI1 — Get Orders for Authorized User**  

**Steps:**
* Create user and obtain token
* Create at least one order for this user
* Send `GET /api/orders` (or user-specific endpoint) with token
* Assert HTTP `200`
* Assert `success == true`

**Implemented in:** `GetUserOrdersTests.testGetOrdersOfAuthUserIsSuccessful`  
**Status:** ✅


**ORDAPI2 — Get Orders for Unauthorized User**  

**Steps:**
* Send `GET /api/orders` without token
* Assert HTTP `401`
* Assert message: `"You should be authorised"`

**Implemented in:** `GetUserOrdersTests.testGetOrdersOfNoAuthUserReturnsError`  
**Status:** ✅

***


### **6. Ingredients API Suite**

**IAPI1 — Get Ingredients List (Happy Path)**  

**Steps:**
* Send `GET /api/ingredients`
* Assert HTTP `200`
* Assert `success == true`
* Assert `data` array is not empty

**Implemented in:** *Not implemented as dedicated test (used indirectly via `getIngredients()`)*  
**Status:** 🟧


**IAPI2 — Ingredients Response Schema Validation**  

**Steps:**
* Send `GET /api/ingredients`
* Validate each element has required fields (`_id`, `name`, `type`, `price`)

**Implemented in:** *Not implemented*  
**Status:** ❌

***


### **7. Test Data & Cleanup Suite**

**TDAPI1 — Create and Delete User in Tests**  

**Steps:**
* Create user in test using unique email
* Use user in tests
* Delete user in `@After` using stored `accessToken`

**Implemented in:** `BaseTest.cleanUp()`  
**Status:** ✅


**TDAPI2 — Unique Test Data Per Run**  

**Steps:**
* Generate unique user data per run using `runId` and Faker
* Ensure no collisions with previous runs

**Implemented in:** `BaseTest` (`runId` + `Faker` userRequest)  
**Status:** ✅


**NEAPI1 — Invalid Token Format Handling**  

**Steps:**
* Call an authenticated endpoint (`/api/auth/user` or `/api/orders`) with malformed/garbage token
* Assert HTTP `401`/`403`
* Assert error message indicates invalid token

**Implemented in:** *Not implemented yet*  
**Status:** ❌



