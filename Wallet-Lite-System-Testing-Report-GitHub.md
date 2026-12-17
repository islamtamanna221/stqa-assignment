# Wallet-Lite API System Testing Report

## 1. Test Plan

The original test plan content is reproduced below without changing its wording.

Test Case 1: Health Check

 Test ID: b1a70d
 Short Title: Health Check
re-condition:Postman environment is configured with valid Base URL and API key.
Steps: Send a GET request to `/_internal/health`.
Expected Status Code: 200 OK
Actual Status Code: 200 OK
Verdict: Pass

 Test Case 2: Admin Login

Test ID: 86d98f
Short Title: Admin Login with Valid Credentials
Pre-condition: Valid Admin credentials are available.
Steps: Send a POST request to `/auth/login` with valid Admin email and password.
Expected Status Code: 200 OK
Actual Status Code: 200 OK
Verdict: Pass

Test Case 3: Get Me

Test ID: 2db1cf
Short Title: Get Logged-in User Information
Pre-condition: Admin is successfully logged in and JWT token is available.
Steps: Send a GET request to `/me` with a valid Bearer token.
Expected Status Code: 200 OK
Actual Status Code: 200 OK
Verdict: Pass

Test Case 4: Get Me - Missing Token

Test ID: 65e50c
Short Title: Access User Information Without Token
Pre-condition: Valid Base URL and API key are configured.
Steps: Send a GET request to `/me` without an Authorization header.
Expected Status Code: 401 Unauthorized
Actual Status Code: 401 Unauthorized
Verdict: Pass

Test Case 5: Login - Wrong Password

Test ID: 90bb98
Short Title: Login with Wrong Password
Pre-condition: Admin email is available.
Steps: Send a POST request to `/auth/login` with the correct email and an incorrect password.
Expected Status Code: 401 Unauthorized
Actual Status Code: 401 Unauthorized
Verdict: Pass

Test Case 6: Login - Missing Password

Test ID: 0ca48f
Short Title: Login Without Password
Pre-condition: Admin email is available.
Steps: Send a POST request to `/auth/login` without the password field.
Expected Status Code: 400 Bad Request
Actual Status Code: 400 Bad Request
Verdict: Pass

Test Case 7: Login - Missing Email

Test ID:5d74d8
Short Title: Login Without Email
Pre-condition: Admin password is available.
Steps: Send a POST request to `/auth/login` without the email field.
Expected Status Code: 400 Bad Request
Actual Status Code: 400 Bad Request
Verdict: Pass
Test Case 8: Register New Customer

Test ID: 7b009e
Short Title: Register Customer with Valid Information
Pre-condition: Valid Base URL and API key are configured in Postman.
Steps: Send a POST request to `/auth/register` with valid name, unique email, valid phone number, password, PIN and customer role.
Expected Status Code:201 Created
Actual Status Code: 201 Created
Expected Result: A new customer account is created successfully.
Actual Result: Customer Mina Rahman was created with active status and unverified KYC status.
Verdict: Pass
Test Case 9: Register Customer with Missing Password

Test ID: 0e03cd
Short Title: Registration with Missing Password
Pre-condition: Valid Base URL and API key are configured in Postman.
Steps: Send a POST request to `/auth/register` without providing the password field.
Expected Status Code: 400 Bad Request
Actual Status Code: 400 Bad Request
Expected Result: The API should reject the registration request and return a missing required fields error.
Actual Result: The API returned the expected error message: `name, email, phone, password, pin and role are required`.
Verdict: Pass
 Test Case 12: Registration with Invalid Role

Test ID: 9f2ba7
Short Title: Register User with Invalid Role
Pre-conditions: Valid Base URL and STQA API key are configured in Postman.
Steps:
  1. Open the `Register User (Invalid Role)` request.
  2. Select `POST /auth/register`.
  3. Provide valid name, unique email, phone number, password and PIN.
  4. Set the role to `admin`.
  5. Send the request.
Expected Status Code: 400 Bad Request
Actual Status Code: 400 Bad Request
Expected Result: The API should reject the registration because `admin` is not an allowed registration role.
Actual Result: The API returned the error message: `role must be one of customer, agent, merchant`.
Verdict: Pass
Test Case 13: Registration with Invalid PIN

Test ID: 93aaec
Short Title: Register Customer with Invalid PIN
Pre-conditions: Valid Base URL and STQA API key are configured in Postman.
Steps:
  1. Open the `Register Customer (Invalid PIN)` request.
  2. Select `POST /auth/register`.
  3. Provide valid name, unique email, phone number and password.
  4. Enter a 4-digit PIN: `1234`.
  5. Set the role to `customer`.
  6. Send the request.
Expected Status Code: 400 Bad Request
Actual Status Code: 400 Bad Request
Expected Result: The API should reject the registration because the PIN must contain exactly 5 digits.
Actual Result: The API returned `PIN must be exactly 5 digits`.
Verdict:Pass
Test Case 14: Registration with Duplicate Email

Test ID:06204a
Short Title: Register Customer with Existing Email
Pre-conditions: A customer account with email `mina20261210@example.com` already exists.
Steps:
  1. Open the `Register Customer (Duplicate Email)` request.
  2. Select `POST /auth/register`.
  3. Enter the previously registered email.
  4. Provide a new valid phone number and other valid registration details.
  5. Send the request.
Expected Status Code: 409 Conflict
Actual Status Code: 409 Conflict
Expected Result: The API should reject registration because the email is already registered.
Actual Result:The API returned `Email already in use`.
Verdict:Pass

Test Case 15: Registration with Duplicate Phone Number

Test ID: `c080bd`
Short Title: Register Customer with Existing Phone Number
Pre-conditions: A customer account with phone number `01987654621` already exists.
Steps:
  1. Open the `14 - Register Customer (Duplicate Phone)` request.
  2. Select `POST /auth/register`.
  3. Enter a new unique email address.
  4. Enter the previously registered phone number.
  5. Provide valid name, password, PIN and role.
  6. Send the request.
Expected Status Code: 409 Conflict
Actual Status Code: 409 Conflict
Expected Result: The API should reject registration because the phone number is already registered.
Actual Result: The API returned `Phone already in use`.
Verdict: Pass
 Test Case 16: Successful Agent Registration

Test ID: `c8a5ef`
Short Title: Register Agent with Valid Data
Pre-conditions: Valid Base URL and STQA API key are configured in Postman.
Steps:
  1. Open the `15 - Register Agent (Valid Data)` request.
  2. Select `POST /auth/register`.
  3. Provide a valid name, unique email, valid phone number, password and 5-digit PIN.
  4. Set the role to `agent`.
  5. Send the request.
Expected Status Code: 201 Created
Actual Status Code: 201 Created
Expected Result: The API should successfully register a new agent account.
Actual Result: The API created the agent account and returned role `agent`, status `active` and KYC status `unverified`.
Verdict: Pass


 Test Case 17: Successful Merchant Registration

Test ID: `0a7fc9`
Short Title: Register Merchant with Valid Data
Pre-conditions: Valid Base URL and STQA API key are configured in Postman.
Steps:
  1. Open the `16 - Register Merchant (Valid Data)` request.
  2. Select `POST /auth/register`.
  3. Provide a valid name, unique email, valid phone number, password and 5-digit PIN.
  4. Set the role to `merchant`.
  5. Send the request.
Expected Status Code: 201 Created
Actual Status Code: 201 Created
Expected Result:The API should successfully register a new merchant account.
Actual Result:The API created the merchant account and returned role `merchant`, status `active` and KYC status `unverified`.
Verdict: Pass
 Test Case 18: Successful Customer PIN Change

Test ID:61801e
Short Title: Change Customer PIN with Valid Credentials
Pre-conditions: Customer account exists, customer is logged in, and a valid JWT token is configured.
Steps:
  1. Open the ` Change Customer PIN` request.
  2. Select `POST /me/pin`.
  3. Set Authorization type to Bearer Token.
  4. Provide the customer's JWT token.
  5. Enter the correct current PIN: `12345`.
  6. Enter a new 5-digit PIN: `54321`.
  7. Send the request.
Expected Status Code: 200 OK
Actual Status Code: 200 OK
Expected Result: The API should successfully change the customer's PIN and return `{"status":"pin changed"}`.
Actual Result: The API returned `{"status":"pin changed"}`.
Verdict: Pass

  Test Case 19: Change PIN with Incorrect Current PIN

Test ID: `e1d3f8`
Short Title: Change PIN Using Incorrect Current PIN
Pre-conditions: Customer is logged in with a valid JWT token. The current PIN is `54321`.
- Steps:
  1. Open the `19 - Change PIN (Incorrect Current PIN)` request.
  2. Select `POST /me/pin`.
  3. Set Authorization type to Bearer Token.
  4. Provide the customer's JWT token.
  5. Enter an incorrect current PIN: `11111`.
  6. Enter a new PIN: `67890`.
  7. Send the request.
Expected Status Code:401 Unauthorized
Actual Status Code: 401 Unauthorized
Expected Result: The API should reject the PIN change request because the current PIN is incorrect.
Actual Result: The API returned `Incorrect PIN`.
Verdict: Pass
 Test Case 20: Change PIN Using Same Current and New PIN

Test ID: `d93bd9`
Short Title: Change PIN with Same Current and New PIN
Pre-conditions: Customer is logged in with a valid JWT token. The current PIN is `54321`.
Steps:
  1. Open the `20 - Change PIN (Same Current and New PIN)` request.
  2. Select `POST /me/pin`.
  3. Set Authorization type to Bearer Token.
  4. Provide the customer's JWT token.
  5. Enter the current PIN: `54321`.
  6. Enter the same value as the new PIN: `54321`.
  7. Send the request.
Expected Status Code: 400 Bad Request
Actual Status Code: 400 Bad Request
Expected Result: The API should reject the request because the new PIN must be different from the current PIN.
Actual Result: The API returned `New PIN must be different from the current PIN`.
Verdict: Pass
### Test Case 21: Change PIN (Invalid New PIN Length)
Test Case ID:	f98b89
Expected Status:	400
Actual Status:	400
Expected Result	PIN must be exactly 5 digits
Actual Result	PIN must be exactly 5 digits
Verdict	:PASS

Test Case 22: Change PIN (Missing New PIN)
Test Case ID	ff8b65
Test Title	Change PIN (Missing New PIN)
Expected Status Code	400
Actual Status Code	400
Expected Result	currentPin and newPin are required
Actual Result	currentPin and newPin are required
Verdict	PASS

Test Case 23: Change PIN (Missing Current PIN)
Test Case ID	ae52ea
Test Title	Change PIN (Missing Current PIN)
Expected Status Code	400
Actual Status Code	400
Expected Result	currentPin and newPin are required
Actual Result	currentPin and newPin are required
Verdict	PASS

 
Test Case 24: Get Customer Wallet
Test Case ID:72a2d810
Short Title: Retrieve Customer Wallet Details
Pre-conditions:
 Customer is registered.
Customer is logged in with a valid authentication token.
Steps:
1. Send a GET request to `/wallet`.
2. Include the customer Bearer token in the Authorization header.
3. Include the `X-STQA-Key` header.
4. Send the request.
Expected Status Code: 200 OK
Actual Status Code: 200 OK
Expected Result:
API should successfully return the customer's wallet balance, tier, KYC status, transaction limits, and usage information.
Actual Result:
API successfully returned the customer's wallet information.
- Balance: 0 poisha
- Tier: BASIC
- KYC Status: unverified
- Per Transaction Limit: 500000 poisha
- Daily Limit: 1000000 poisha
- Monthly Limit: 3000000 poisha
- Maximum Balance: 2500000 poisha
- Daily Used: 0 poisha
- Monthly Used: 0 poisha
Verdict: PASS


Test Case 25: Get Customer Wallet (Missing Token)
Test Case ID: 9f3774
Short Title: Retrieve Customer Wallet Without Authentication
Pre-conditions:
- Customer account is registered.
- No Bearer Token is provided.
Steps:
1. Send a GET request to `/wallet`.
2. Set Authorization to No Auth.
3. Include the `X-STQA-Key` header.
4. Send the request.
Expected Status Code: 401 Unauthorized
Actual Status Code: 401 Unauthorized
Expected Result:
API should reject the request and return the error message `Missing token`.
Actual Result:
API returned `Missing token` because no authentication token was provided.
Verdict:PASS


 Test Case 26: Get Wallet (Admin Account)
 Test Case ID:f2c789
Short Title: Access Wallet Using Admin Account
Pre-conditions:
- Admin account is available in the test environment.
- Admin is logged in with a valid authentication token.
Steps:
1. Send a GET request to `/wallet`.
2. Set Authorization to Bearer Token.
3. Provide the Admin authentication token (`{{authToken}}`).
4. Include the `X-STQA-Key` header.
5. Send the request.
Expected Status Code: 403 Forbidden
Actual Status Code: 403 Forbidden
Expected Result:
API should reject the Admin account's wallet request and return `Admin accounts do not have a wallet`.
Actual Result:
API returned `Admin accounts do not have a wallet` with HTTP status 403.
Verdict:PASS


Test Case 27: Get Customer Wallet Statement
Short Title: Retrieve Customer Wallet Statement

Pre-conditions:
- Customer is registered.
- Customer is logged in with a valid authentication token.
Steps:
1. Send a GET request to `/wallet/statement`.
2. Include the customer Bearer token in the Authorization header.
3. Include the `X-STQA-Key` header.
4. Send the request.

Expected Status Code: 200 OK
Actual Status Code: 200 OK
Expected Result:
API should successfully return the customer's wallet ledger entries in an array.
Actual Resul
API returned an empty array (`[]`) with HTTP status 200 OK because no wallet transactions had been recorded.
Verdict: PASS


### Test Case 28: Get Customer Wallet Statement (Missing Token)
Test Case ID: 0c17c6
Short Title: Retrieve Customer Wallet Statement Without Authentication
Pre-conditions:
- Customer account is registered.
- No Bearer Token is provided.
Steps:
1. Send a GET request to `/wallet/statement`.
2. Set Authorization to No Auth.
3. Include the `X-STQA-Key` header.
4. Send the request.
Expected Status Code: 401 Unauthorized
Actual Status Code: 401 Unauthorized
Expected Result:
API should reject the request and return the error message `Missing token`.
Actual Result:
API returned `Missing token` because no authentication token was provided.
Verdict: PASS


Test Case 29: Get Wallet Statement (Admin Account)
- Expected Status: 403 Forbidden
- Actual Status: 403 Forbidden
- Error: Admin accounts do not have a wallet
- Request ID: 7631e081-7aa9-44e4-8e3d-b0e7555c4e38
- Test Case ID: 5c4e38
- Verdict: PASS


### Test Case 30: Get Customer Transactions
Endpoint: GET /transactions
Pre-condition: Customer must be logged in with a valid JWT token.
Steps:
1. Set the Customer JWT token in the Authorization header.
2. Send a GET request to `/transactions`.
3. Check the response status and response body.
Expected Status Code:200 OK
Actual Status Code: 200 OK
Expected Result: The API should return an array containing the transactions in which the customer is involved.
Actual Result: The API returned an empty array `[]` because no transactions were available for this customer.
Verdict:PASS


 Request: 31 - Get Customer Transactions (Missing Token)
- Expected Status: 401 Unauthorized
- Actual Status: 401 Unauthorized
- Error: Missing token
- Test Case ID: 3bd55
- Verdict: PASS


### Test Case 32: Get Customer Transactions (Invalid Sort Parameter)
Test Case ID: b51c33
Endpoint: GET /transactions?sort_by=invalid
Pre-condition: Customer must be logged in with a valid JWT token.
Steps:
1. Set the Customer JWT token in the Authorization header.
2. Set the query parameter `sort_by` to `invalid`.
3. Send a GET request to `/transactions`.
4. Check the response status and error message.
Expected Status Code: 400 Bad Request
Actual Status Code: 400 Bad Request
Expected Result: The API should reject the invalid sort parameter and return an appropriate error message.
Actual Result:The API returned `"sort_by must be asc or desc"`.
Verdict: PASS



### Test Case 34: Get Customer Transactions (Valid Sort Parameter)
Endpoint: GET /transactions?sort_by=asc
Pre-condition:** Customer must be logged in with a valid JWT token.
Steps:
1. Set the Customer JWT token in the Authorization header.
2. Set the query parameter `sort_by` to `asc`.
3. Send a GET request to `/transactions`.
4. Check the response status and response body.
Expected Status Code:200 OK
Actual Status Code: 200 OK
Expected Result: The API should return the customer's transaction list sorted in ascending order.
Actual Result: The API returned an empty array `[]`. No transactions were available for this customer.
Verdict: PASS


Request: 35 - Get Customer Transactions (Valid Filter Field)
- Parameter: filter_field=type, filter_value=send
- Expected Status: 200 OK
- Actual Status: 200 OK
- Response: []
- Test Results: 3/3 Passed
- Verdict: PASS


- Request: 36 - Get Transactions (Admin Account)
- Expected Status: 200 OK
- Actual Status: 200 OK
- Response: []
- Test Results: 3/3 Passed
- Verdict: PASS




### Test Case 37: Load Agent Float
Test Case ID: e19a38
Endpoint: POST /admin/agents/:id/float
Pre-condition:Admin must be logged in, and the target agent must be registered.
Steps:
1. Set the Admin JWT token in the Authorization header.
2. Provide the registered Agent ID in the endpoint URL.
3. Set the amount to 500000 poisha.
4. Send a POST request to load the agent's float.
5. Check the response status and transaction details.
Expected Status Code: 201 Created
Actual Status Code:201 Created
Expected Result:The API should create a float_load transaction and credit the agent's wallet.
Actual Result:The API created a completed float_load transaction for 500000 poisha.
Transaction ID: a3b68fb9-5ddd-47d8-ad57-bcc76c3108ab
Request ID:df5753a1-b681-4845-888f-b9937ee19a38
Verdict: PASS 


### Test Case 38: Login Agent
Test Case ID: a1064a
Endpoint: POST /auth/login
Pre-condition:Agent must be registered with valid login credentials.
Steps:
1. Provide the registered agent email and password.
2. Send a POST request to `/auth/login`.
3. Check the response status and token.
Expected Status Code:200 OK
Expected Result:The API should authenticate the agent and return a JWT token.
Actual Result: The API successfully authenticated the agent and returned a JWT token.
Request ID: 9f878609-065a-46dc-823b-0d4a3aa1064a
verdict: PASS 


### Test Case 39: Agent Cash-in
Test Case ID:bf6a55
Endpoint:POST /transactions/cash-in
Pre-condition:Agent must be logged in with a valid JWT token and have sufficient float balance. Customer must be registered.
Steps:
1. Set the Agent JWT token in the Authorization header.
2. Provide the registered customer's phone number.
3. Enter the amount as 100000 poisha.
4. Enter the agent's valid PIN.
5. Provide an Idempotency-Key header.
6. Send a POST request to `/transactions/cash-in`.
Expected Status Code:201 Created
Actual Status Code:201 Created
Expected Result:The API should create a completed cash-in transaction, debit the agent's wallet, credit the customer's wallet, and calculate the agent commission.
Actual Result: The API created a completed cash-in transaction for 100000 poisha. The agent received a commission of 500 poisha.
transaction ID:1ce520c1-906f-4c61-ac82-203fc0a1bf2a
Request ID:84341b44-e7cf-4c0b-b7bc-af6fe5bf6a55
Verdict:PASS



### Test Case 40: Get Transaction by ID
Test Case ID:b8d89e
Endpoint: GET /transactions/:id
Pre-condition: Customer must be logged in, and the transaction must exist and involve that customer.
Steps:
1. Set the Customer JWT token in the Authorization header.
2. Provide the valid Transaction ID in the URL.
3. Send a GET request to `/transactions/:id`.
4. Check the transaction details, ledger entries, and timeline.
Expected Status Code: 200 OK
Actual Status Code:200 OK
Expected Result: The API should return the full transaction object with ledger entries visible to the requester and a chronological timeline.
Actual Result: The API returned the completed cash-in transaction with one customer ledger entry and one timeline event.
Transaction ID:1ce520c1-906f-4c61-ac82-203fc0a1bf2a
Request ID:84d8342-bd6f-49ce-bd3f-df19f4b8d89e
Verdict:PASS 



Request	Get Transaction by ID (Missing Token)
Expected Status	401
Actual Status	401
Error	Missing token
Test Case ID b413f8
Verdict	PASS
Request ID: cd0b6d11-9a38-460a-838c-15d2e7b413f8



Folder	- Wallet
Request	 - Get Transaction by ID (Not Found)
Expected Status	404
Actual Status	404
Error	Transaction not found
Request ID	33759ee9-36dd-4c34-9f5c-f309a77db4f3
Test Case ID 7db4f3
Verdict	PASS

Folder	02 - Authentication
Request	43 - Login Merchant
Expected Status	200
Actual Status	200
Request ID	52841ea4-61d3-4f9c-b94a-2e3f47b4cb93
Test Case ID b4cb93
Token Variable	merchantToken


Folder	03 - Wallet
Request	47 - Get Transaction Timeline (Admin Account)
Expected Status	200
Actual Status	200 OK
Response	Timeline array
Event	completed
Test Results	Passed
Verdict	PASS


Test Case 48: Get Transaction Timeline (Not Found)
Test Case ID:1c5627
Pre-condition:Customer is logged in with a valid token.
Steps:
1. Send a GET request to `/transactions/00000000-0000-0000-0000-000000000000/timeline`.
2. Include the customer Bearer token and X-STQA-Key header.
Expected Status Code:404
Actual Status Code:404
Expected Result: Transaction not found error.
Actual Result:Transaction not found.
Verdict:PASS


Folder	03 - Wallet
Request	49 - Get Wallet Statement (Filter by Transaction ID)
Expected Status	200
Actual Status	200 OK
Transaction Type	cash_in
Direction	credit
Amount	100000 poisha
Test Results	3/3 Passed
Verdict	PASS


Request	Get Wallet Statement (Valid Sort Parameter)
Expected Status	200
Actual Response	Ledger Entry Array
Sorting	Ascending (asc)
Verdict	200 OK 


Folder	03 - Wallet
Request	52 - Get Wallet Statement (Invalid Sort Parameter)
Expected Status	400
Actual Status	400 Bad Request
Error	sort_by must be asc or desc
Request ID	9ba495d9-95c3-4d57-88f5-70ae0d9a13e5
Test Case ID 	9a13e5
Test Results	2/2 Passed
Verdict	PASS


Folder	03 - Wallet
Request	53 - Get Wallet Statement (Missing Filter Value)
Expected Status	400
Actual Status	400 Bad Request
Error	filter_field and filter_value must be provided together
Request ID	f994ce60-e2a0-444b-8bfe-0b19178f9e41
Test Case ID 8f9e41
Test Results	2/2 Passed
Verdict	PASS


Folder	03 - Wallet
Request	54 - Get Wallet Statement (Descending Sort)
Expected Status	200
Actual Status	Response Array
Sort Parameter	desc
Verdict	Status 200 ok 


older	03 - Wallet
Request	55 - Get Wallet Statement (Invalid Filter Value)
Expected Status	200
Expected Response	Empty Array []
Verdict	PASS


Folder	03 - Wallet
Request	56 - Get Wallet Statement (Admin Account)
Expected Status	403
Actual Status	403 Forbidden
Error	Admin accounts do not have a wallet
Request ID	ba2f67c6-c0db-4e31-a70b-d2e7f81fce4c
Test Case ID 	1fce4c
Test Results	2/2 Passed
Verdict	PASS


Field	Result
Folder	03 - Wallet
Request	57 - Get Customer Wallet (After Cash-in)
Expected Status	200
Actual Status	200 OK
Customer Balance	100000 poisha
Tier	BASIC
KYC Status	unverified
Daily Usage	0
Monthly Usage	0
Request ID	a156e2cb-68b2-4ce7-ae28-5a16eb12f4a2
Test Case ID 12f4a2
Verdict pass

Field	Result
Folder	03 - Wallet
Request	58 - Get Customer Wallet (Invalid Token)
Expected Status	401
Actual Status	401
Test Results	Passed
Verdict	PASS
id df2f23


Folder	03 - Wallet
Request	59 - Get Agent Wallet
Expected Status	200
Actual Status	200 OK
Agent Balance	400500 poisha 
Tier	BASIC
KYC Status	unverified
Max Balance	null
Request ID	2031c965-15d1-4d33-9546-f7fbebc81918
Test Case ID c81918
Verdict	PASS


Request	60 - Get Merchant Wallet
Expected Status	200
Actual Status	200 OK
Merchant Balance	0 poisha 
Tier	BASIC
KYC Status	unverified
Max Balance	null
Request ID	62ffe5b3-41f3-4f22-9c96-351e712b7136
Test Case ID 2b7136
Test Results	Passed
Verdict	PASS

Field	Result
Folder	03 - Wallet
Request	61 - Get Wallet Statement (Agent Account)
Expected Status	200
Actual Status	200 
Ledger Entries	3
Test Results	3/3 Passed



Request	62 - Get Wallet Statement (Merchant Account)
Expected Status	200
Actual Status	200 OK
Response	[]
Test Results	3/3 Passed
Verdict	PASS


Folder	03 - Wallet
Request	63 - Get Wallet Statement (Invalid Token)
Expected Status	401
Actual Status	401
Actual Error	Missing token
Request ID	716758
Test Results	2/2 Passed
Verdict	Inconclusive


Request	64 - Get Customer Transactions (After Cash-in)
Expected Status	200
Actual Status	200 OK
Transaction Type	cash_in
Transaction Status	completed
Amount	100000 poisha 
Fee	0
Agent Commission	500 poisha 
Test Results	Passed
Verdict	PASS



Request	65 - Get Agent Transactions
Expected Status	200
Actual Status	200 OK
Total Transactions	2
Cash-in	100000 poisha
Float Load	500000 poisha
Agent Commission	500 poisha
Test Results	Passed
Verdict	PASS


Request	66 - Get Merchant Transactions
Expected Status	200
Actual Status	200 OK
Response	Empty Array []
Test Results	3/3 Passed
Verdict	PASS



Request	67 - Get Transactions (Invalid Sort Parameter)
Expected Status	400
Actual Status	400 Bad Request
Error	sort_by must be asc or desc
Request ID	d9ea3dd4-562d-4fda-8c9f-99688f798f20
Test Case ID 988f20
Test Results	2/2 Passed
Verdict	PASS



Request	68 - Get Transactions (Missing Filter Value)
Expected Status	400
Actual Status	400 Bad Request
Error	filter_field and filter_value must be provided together
Request ID	ef4cda9f-ae41-4bf3-98bc-af6151f45fcc
Test Case ID  f45fcc
Test Results	2/2 Passed
Verdict	PASS



Field	Result
Folder	03 - Wallet
Request	69 - Get Transactions (Valid Filter Field)
Expected Status	200
Actual Response	Transaction Array
Transaction Type	cash_in
Transaction Amount	100000 poisha 
Transaction Status	completed
Verdict	PASS



Request	70 - Get Transactions (Valid Descending Sort)
Expected Status	200
Actual Status	200
Response	Transaction Array
Sort Parameter	desc
Test Results pass



Request	71 - Get Transactions (Valid Ascending Sort)
Expected Status	200
Actual Status	200 OK
Sort Parameter	asc
Transaction Type	cash_in
Transaction Status	completed
Test Results	Passed
Verdict	PASS



Request	73 - Get Transactions (Valid Filter by Amount)
Expected Status	200
Actual Status	200 OK
Filter Field	amount
Filter Value	100000 poisha
Transaction Type	cash_in
Test Results	3/3 Passed
Verdict	PASS



Request	74 - Get Transaction by ID (Customer Account)
Expected Status	200
Actual Status	200 OK
Transaction Type	cash_in
Transaction Status	completed
Amount	100000 poisha 
Ledger Entries	1
Timeline Events	1
Request ID	15b9a6b2-7337-4e45-ae8a-fd63c247e634
Test Case ID 47e634
Verdict	PASS

Request	75 - Get Transaction by ID (Agent Account)
Expected Status	200
Actual Status	200 OK
Transaction Type	cash_in
Amount	100000 poisha
Agent Debit	100000 poisha
Agent Commission	500 poisha
Ledger Entries	2
Timeline Events	1
Request ID	d497c953-5221-468c-95da-eaa29d398572
Test Case ID  398572
Verdict	PASS



Request	77 - Get Transaction by ID (Admin Account)
Expected Status	200
Actual Status	200 OK
Transaction Type	cash_in
Transaction Status	completed
Amount	100000 poisha (৳1,000)
Ledger Entries	4
Timeline Events	1
Request ID	eee0ab96-d4e9-4ebf-8718-d1bc1588909f
Test Case ID  8909f
Test Results	Passed
Verdict	PASS


Request	78 - Get Transaction Timeline (Agent Account)
Expected Status	200
Actual Status	200 OK
Timeline Events	1
Event	completed
Actor Role	agent
Test Results	3/3 
Verdict	PASS


Field	Result
Folder	03 - Wallet
Request	80 - Get Transaction Timeline (Admin Account)
Expected Status	200
Actual Status	200 OK
Timeline Events	1
Event	completed
Actor Role	agent
Test Results	3/3 Passed
Verdict	PASS


Request	81 - Get Transaction Timeline (Missing Token)
Expected Status	401
Actual Status	401 Unauthorized
Error	Missing token
Request ID	fcaaf4c1-a478-46a2-b30f-9175b880d131
Test Case ID 	80d131
Test Results	Passed
Verdict	PASS


Request	82 - Get Transaction Timeline (Invalid Token)
Expected Status	401
Actual Status	401
Actual Error	Missing token
Request ID	da6a8c
Test Results	2/2 Passed
Verdict	Inconclusive


Request	83 - Get Transaction Timeline (Not Found)
Expected Status	404
Actual Status	404 Not Found
Error	Transaction not found
Request ID	484f7101-01f2-4951-8884-ea0b04c20e72
Test Case ID 	c20e72
Test Results	2/2 Passed
Verdict	PASS


Request	84 - Get Transactions (Filter by Status)
Expected Status	200
Actual Status	200 OK
Filter Field	status
Filter Value	completed
Verdict	PASS


Request	85 - Get Transaction by ID (Missing Token)
Expected Status	401
Actual Status	401 Unauthorized
Error	Missing token
Request ID	6cf06509-d8ec-4a5e-a068-01aae7c18c21
Test Case ID  c18c21
Test Results	2/2 Passed
Verdict	PASS


Request	86 - Get Transaction by ID (Invalid Token)
Expected Status	401
Actual Status	401
Actual Error	Missing token
Request ID	8b922ca9-e487-44c9-9fcb-c89661acbef5
Test Results	2/2 Passed
Verdict	Inconclusive


Request	87 - Get Transactions (Admin Account, Filter by Status)
Expected Status	200
Actual Status	200 OK
Filter Field	status
Filter Value	completed
Total Transactions	2
Test Results	Passed
Verdict	PASS

Request	89 - Get Transactions (Missing Token)
Expected Status	401
Actual Status	401 Unauthorized
Error	Missing token
Request ID	cbff37cf-43d8-4bec-9117-dfe3c18adf8e
Test Case ID  18adf8
Test Results	2/2 Passed
Verdict	PASS


Request	90 - Get Transactions (Invalid Token)
Expected Status	401
Actual Status	401 Unauthorized
Actual Error	Missing token
Request ID	261127
Test Results	2/2 Passed
Verdict	Inconclusive


Request	91 - Get Transactions (Agent Account, Filter by Status)
Expected Status	200
Actual Response	2 transactions
Transaction 1	cash_in – 100000 poisha
Transaction 2	float_load – 500000 poisha
Filter	status=completed
Verdict	Test Results 3/3

Field	Result
Folder	03 - Wallet
Request	92 - Get Transactions (Agent Account, Invalid Sort Parameter)
Expected Status	400
Actual Status	400 Bad Request
Error	sort_by must be asc or desc
Request ID	96575e12-ce93-4347-8efe-b9b87418aeff
Test Case ID 	18aeff
Test Results	2/2 Passed
Verdict	PASS


Request	94 - Get Transactions (Agent Account, Valid Sort Parameter)
Expected Status	200
Actual Status	200 OK
Sort Parameter	asc
First Transaction	float_load
Second Transaction	cash_in
Test Results	Passed
Verdict	PASS


Request	95 - Get Transactions (Agent Account, Missing Filter Value)
Expected Status	400
Actual Status	400 Bad Request
Error	filter_field and filter_value must be provided together
Request ID	5bbb0508-f202-4a21-9ab5-665809d141c6
Test Case ID 	d141c6
Test Results	2/2 Passed
Verdict	PASS


Field	Result
Folder	03 - Wallet
Request	96 - Get Transactions (Agent Account, Valid Filter Field)
Expected Status	200
Actual Status	200 OK
Filter Field	type
Filter Value	cash_in
Returned Transactions	1
Transaction Type	cash_in
Verdict	PASS


Request	97 - Get Transactions (Merchant Account)
Expected Status	200
Actual Status	200 OK
Test Results	3/3 Passed
Verdict	PASS


Request	98 - Get Transactions (Merchant Account, Filter by Status)
Expected Status	200
Actual Status	200 OK
Filter	status=completed
Response	Empty Array []
Test Results	3/3 Passed
Verdict	PASS


Request	99 - Get Transactions (Merchant Account, Invalid Sort Parameter)
Expected Status	400
Actual Status	400 Bad Request
Error	sort_by must be asc or desc
Request ID	6b87ff2d-dff5-4dac-831a-2283522aea4f
Test Case ID 	 2aea4f
Verdict	PASS


Request	101 - Get Transactions (Merchant Account, Missing Token)
Expected Status	401
Actual Status	401 Unauthorized
Error	Missing token
Request ID	ee41b914-f6bc-4ca5-a53d-acb1413ad3c5
Test Case ID  3ad3c5
Test Results	2/2 Passed
Verdict	PASS


Request	102 - Get Transactions (Merchant Account, Valid Sort Parameter)
Expected Status	200
Actual Status	200 OK
Sort Parameter	asc
Response	Empty Array []
Test Results	3/3 Passed
Verdict	PASS


Request	104 - Get Transactions (Merchant Account, Valid Filter Field)
Expected Status	200
Actual Status	200 OK
Filter	type=cash_in
Response	[]
Test Results	3/3 Passed
Verdict	PASS


Request	106 - Get Transaction by ID (Valid Customer Access)
Expected Status	200
Actual Status	200 OK
Request ID	593227e6-24ff-4ca7-a148-ce10f8c20f2f
Test Case ID 	c20f2f
Verdict	PASS


Request	107 - Get Transaction by ID (Valid Agent Access)
Expected Status	200
Actual Status	200 OK
Request ID	98b39916-9e55-4275-bb23-61174b7c8a5b
Test Case ID 	7c8a5b
Test Results	3/3 Passed
Verdict	PASS


Request	108 - Get Transaction by ID (Admin Account)
Expected Status	200
Actual Status	200 OK
Request ID	a1214493-ac0b-4b11-b3a5-36a3f7519591
Test Case ID 	519591
Test Results	3/3 Passed
Ledger Entries	4
Verdict	PASS


Request	 - Get Transaction Timeline (Valid Customer Access)
Expected Status	200
Actual Status	200 OK
Timeline Event	completed
Actor Role	agent
Test Results	3/3 Passed
Verdict	PASS

Request	 - Get Transaction Timeline (Valid Agent Access)
Expected Status	200
Actual Status	200 OK
Timeline Event	completed
Actor Role	agent
Test Results	3/3 Passed
Verdict	PASS


Request	- Get Transaction Timeline (Admin Account)
Expected Status	200
Actual Status	200 OK
Timeline Event	completed
Actor Role	agent
Test Results	Passed
Verdict	PASS


Request	 - Get Transaction Timeline (Missing Token)
Expected Status	401
Actual Status	401 Unauthorized
Error	Missing token
Request ID	cccf8e2b-d806-4c54-8e9f-ccc8071f854f
Test Case ID 	71f854
Test Results	2/2 Passed
Verdict	PASS


Request	 Get Transaction Timeline (Invalid Token)
Expected Status	401
Actual Status	401 Unauthorized
Expected Error	Invalid token
Actual Error	Invalid token
Request ID	5e5f5696-edaf-4a4b-936d-c2b4f0a8147e
Test Case ID 	a8147e
Test Results	2/2 Passed
Verdict	PASS

Request	 - Customer Merchant Payment (Valid Data)
Expected Status	201
Actual Status	201 Created
Request ID	04885673-5678-4eb9-80c9-53036d7cde4e
Test Case ID 	7cde4e
Verdict	PASS


Request	117 - Refund Merchant Payment (Partial Refund)
HTTP Status	201 Created
Transaction Type	refund
Transaction Status	completed
Refund Amount	৳250
Fee Returned	250 poisha (৳2.50)
Parent Transaction ID	d3737b87-70f2-41af-843f-68f1f6b22bf5
Request ID	68e6182a-be29-452c-8ba5-f960c7c41ed9
Test Case ID 	c41ed9
Verdict	PASS


Request	118 - Verify Original Transaction After Refund
Expected Status	200
Actual Status	200 OK
Original Transaction	d3737b87-70f2-41af-843f-68f1f6b22bf5
Original Amount	50000 poisha
Refunded Amount	25000 poisha
Remaining Refundable Amount	25000 poisha
Request ID	0657c9c7-ee9a-45c5-91e9-cf47b0b2b8bd
Test Case ID 	b2b8bd


Request	119 - Refund Merchant Payment (Remaining Amount)
Transaction ID	b30e5b29-515a-4797-a691-61ca59c19408
Type	refund
Status	completed
Refund Amount	25000 poisha (৳250)
Fee Returned	250 poisha (৳2.50)
Parent Transaction ID	d3737b87-70f2-41af-843f-68f1f6b22bf5
Request ID	bc25f212-0edb-4f06-bd9b-353f98b835a5
Test Case ID	b835a5


Request	120 - Verify Original Transaction After Full Refund
HTTP Status	200 OK
Original Amount	50000 poisha (৳500)
First Refund	25000 poisha
Second Refund	25000 poisha
Total Refunded	50000 poisha (৳500)
Timeline Refund Events	2
Request ID	254b3c1c-81a6-479d-a9c2-648c72419021
Test Case ID 	419021


Request  Refund Merchant Payment (Exceeding Refund Limit)
Expected Status	400 Bad Request
Actual Status	400 Bad Request
Error Message	Refund amount exceeds the refundable balance
Verdict	PASS
Test Case ID	823061


Customer Cash-out (Valid Data)
HTTP Status	201 Created
Transaction Type	cash_out
Transaction Status	completed
Amount	10,000 poisha = ৳100
Customer Fee	1,000 poisha = ৳10
Agent Commission	700 poisha = ৳7
Customer  Debit	11,000 poisha = ৳110
Agent  Credit	10,700 poisha = ৳107
Verdict	PASS
Test Case ID: 909681


Cash-out (Missing Token)
Expected Status	401
Actual Status	401
Error Message	Missing token
Script Tests	2/2 Passed
Verdict	PASS
id a53502



Request	124 - Cash-out (Wrong Role - Agent)
Expected Status	403
Actual Status	403
Error	Only customer accounts can cash out
Script Tests	2/2 Passed
Verdict	PASS
Test Case ID	382663


Request	125 - Cash-out (Missing Agent Phone)
Expected Status	400
Actual Status	400
Error	agentPhone, amount and pin are required
Script Tests	2/2 Passed
Verdict	PASS


Cash-out (Missing Amount)-
Expected Status	400
Actual Status	400
Error	agentPhone, amount and pin are required
Verdict	PASS
Test Case ID	6091d7


Cash-out (Missing PIN)
Expected Status	400
Actual Status	400
Error	agentPhone, amount and pin are required
Test Case ID	d3462
Verdict	PASS
Request ID: 8d3462



Cash-out (Non-integer Amount)
Amount	10000.5
Expected Status	400
Actual Status	400
Error	amount must be a positive integer (poisha)
Test Case ID	3f4241
Verdict	PASS


Expected Status	404
Actual Status	404
Error	Agent not found
Verdict	PASS
Test Case ID	755a96


Cash-out (Target is Not an Agent)
Expected Status	400
Actual Status	400
Error	Cash-out target must be an agent account
Test Case ID	f8a78c


Cash-out (Invalid PIN)
Expected Status	401
Actual Status	401
Error	Incorrect PIN
Test Case ID 77dddb
Verdict	PASS


Cash-out (Below Minimum Amount)
Amount	999 poisha
Expected Status	400
Actual Status	400
Error	amount must be at least 1000
Test Case ID	b48c10
Script Tests	2/2 Passed
Verdict	PASS


Cash-out (Insufficient Balance)
Expected Status	400
Actual Status	400
Error	Insufficient balance
Test Case ID	e983fb
Verdict	PASS


Verify Customer Wallet Balance
HTTP Status	200
Customer Balance	88,500 poisha = ৳885
Daily Used	10,000 poisha
Monthly Used	60,000 poisha
Tier	BASIC
KYC Status	unverified
Test Case ID	d8a5eb


Verify Cash-out Transaction Details
- Transaction ID:74cef9
- Type: cash_out
- Status: completed
- Amount: 10,000 poisha (100)
- Fee: 1,000 poisha (10)
- Agent Commission: 700 poisha (7)



Verify Agent Wallet After Duplicate Cash-out
- HTTP Status: 200 OK
- Agent Balance: 421,900 poisha 
- Test Case ID: 2629f5



Create Payment Request
Request ID	58b9f2
Requester	Mina Rahman
Payer	Bob Rahman
Amount	5,000 poisha (৳50)
Status	pending
Note	null
Transaction ID	null


Verify Payment Request Details
Requester	Mina
Payer	Bob
Amount	5,000 poisha (50)
Status	pending
Transaction ID	null
Test Case ID	be82f7


Get Payment Requests List
- Payment Request ID: a6c399
- Amount: 5,000 poisha (৳50)
- Status: 200 0k
- Requester: Mina
- Payer: Bob


Test Case ID: d410c7
Test Title: Get Payment Requests Without Token
Expected Status: 401
Actual Status: 401
Actual Result: Missing token
Verdict: PASS


Test Case ID: 90c906
Test Title: Get Payment Request Details Without Token
Expected Status: 401
Actual Status: 401
Actual Result: Missing token
Verdict: PASS


Non-Existing Payment Request
- Error: Payment request not found
- Test Case ID: fd7ea4

Test Case ID: 3d4e56
Test Title: Verify Payment Request Details
Expected Status: 200
Actual Status: 200
Actual Result: Payment request details returned successfully.
Verdict: PASS


Get Payment Requests with Invalid Sort
Test Case ID: efe1d8
Test Title: Get Payment Requests with Invalid Sort
Expected Status: 400
Actual Status: 400
Actual Result: sort_by must be asc or desc
Verdict: PASS


### Test Case: Get Payment Requests Filtered by Invalid Status

- Pre-condition: Customer is authenticated.
- Steps: Send GET request with filter_field=status and filter_value=invalid.
- Expected Status Code: Not specified in API documentation.
- Actual Status Code: 200
- Actual Result: Empty array returned.
- Verdict: Observation (requires specification review).


### Test Case: Get Payment Requests Filtered by Amount

- Test Case ID: a6c399
- Pre-condition: Customer is authenticated.
- Steps: Send GET request with filter_field=amount and filter_value=5000.
- Expected Status Code: 200
- Actual Status Code: 200
- Actual Result: Payment request with amount 5000 was returned. Its current status was expired.
- Verdict: PASS


### Test Case: Get Payment Requests Filtered by Requester ID

- Test Case ID: a6c399
- Pre-condition: Customer Mina is authenticated.
- Steps: Send GET request with filter_field=requesterId and Mina's requester ID.
- Expected Status Code: 200
- Actual Status Code: 200
- Actual Result: Payment request belonging to the specified requester was returned.
- Verdict: PASS

### Test Case: Get Payment Requests Filtered by Payer ID

- Test Case ID: a6c399
- Pre-condition: Customer Mina is authenticated.
- Steps: Send GET request with filter_field=payerId and Bob's payer ID.
- Expected Status Code: 200
- Actual Status Code: 200
- Actual Result: Payment request associated with the specified payer was returned.
- Verdict: PASS


### Test Case: Create New Payment Request

- Test Case ID: e5fb6c
- Pre-condition: Mina is authenticated as a customer; Bob is a registered customer.
- Steps: Send POST request to `/payment-requests` with payerPhone, amount, expiresInMinutes, and note.
- Expected Status Code: 201
- Actual Status Code: 201
- Actual Result: Payment request created successfully with pending status.
- Verdict: PASS


### Test Case: Verify New Payment Request Details

- Test Case ID: 21fba2
- Pre-condition: Mina is authenticated and the payment request exists.
- Steps: Send GET request to `/payment-requests/9533f186-0a6e-423e-bbac-922ec69ca07f`.
- Expected Status Code: 200
- Actual Status Code: 200
- Actual Result: Payment request details returned successfully with pending status and amount 5000.
- Verdict: PASS


Test Case	Missing Amount
Request ID	f4e9caad-d0f4-4b22-ac25-993dd5a3c42a
Test ID	5a3c42
Expected Status	400 Bad Request
Actual Response	payerPhone and amount are required


Field	Result
Test ID	588af2
Request ID	46d1c612-3070-475c-9519-cac66d588af2
Test Name	Create Payment Request Below Minimum Amount
Input	amount = 999 poisha
Expected Status	400 Bad Request
Actual Status	400 Bad Request
Response	amount must be at least 1000
Verdict	PASS


Invalid Expiry Time
Test ID	3aa50a
Input	expiresInMinutes = 4
Expected Status	400 Bad Request
Actual Status	400 Bad Request
Response	expiresInMinutes must be an integer between 5 and 1440
Verdict	PASS

Long Note Validation
Test ID	bac536
Input	Note length over 100 characters
Expected Status	400 Bad Request
Actual Status	400 Bad Request
Response	note must be at most 100 characters
Verdict	PASS


Payment Request with Excessive Expiry
Field	Result
Test ID	9050ea
Input	expiresInMinutes = 1441
Expected Status	400 Bad Request
Actual Status	400 Bad Request
Response	expiresInMinutes must be an integer between 5 and 1440
Verdict	PASS

Field	Result
Request Name	Send Money - Valid Transaction
Test ID	56fb11
Sender	Mina
Recipient	Bob
Amount	1000 poisha
Actual Fee	500 poisha
Expected Status	201 Created
Actual Status	201 Created

Field	Result
Test ID	01e354
Input	recipientPhone missing
Expected Status	400 Bad Request
Actual Status	400 Bad Request
Response	recipientPhone, amount and pin are required
Verdict	PASS



Test Name	Send Money Below Minimum Amount
Test ID	a81041
Input	amount = 999 poisha
Expected Status	400 Bad Request
Actual Status	400 Bad Request
Response	amount must be at least 1000
Verdict	PASS

Test Name	Send Money to Own Account
Test ID	73a116
Input	 phone number
Expected Status	400 Bad Request
Actual Status	400 Bad Request
Response	Cannot send money to yourself
Verdict	PASS


Test Name	Send Money to Agent Account
Test ID	de91aa
Request ID	f43a0cfa-bc7f-4f45-856d-7a6395de91aa
Recipient	Agent Imran
Expected Status	400 Bad Request
Actual Status	400 Bad Request
Response	Recipient must be a customer account
Verdict	PASS


Test Name	Send Money with Long Reference
Test ID	182b44
Input	Reference over 100 characters
Expected Status	400 Bad Request
Actual Status	400 Bad Request
Response	reference must be at most 100 characters
Verdict	PASS


### TC-SM-011: Send Money with Invalid Authentication Token
- Expected Status Code: 401
- Actual Status Code: 401
- Verdict: PASS



Verify Send Money Transaction Details
- Type: send
- Status: completed
- Amount: 1000 poisha (10)
- Fee: 500 poisha (5)
- Total Debit: 1500 poisha (15)
- Test ID: 2d6a38


Send Money Exceeding Transaction Limit
- Expected Status: 400 Bad Request
- Actual Status: 400 Bad Request
- Response: Per-transaction limit exceeded
- Test ID: 3d14ff

Submit KYC Application
- Actual Status: 201 Created
 KYC Status: 200 0k
- Test ID: 8c5a81

TC-KYC-002 Verify KYC Submission Status
- Expected Status: 200 OK
- Actual Status: 200 OK
- KYC Status: submitted
- Test ID: 3e4e2d


TC-KYC-003  Submit KYC Without Authentication
- Expected Status: 401 Unauthorized
- Actual Status: 401 Unauthorized
- Response: Missing token
- Test ID: b35755 

TC-KYC-004 – Submit KYC with Invalid NID
- Expected Status: 400 Bad Request
- Actual Status: 400 Bad Request
- Response: nidNumber must be 10, 13 or 17 digits
- Test ID: b85e98

C-KYC-005 – Submit KYC with Invalid Date of Birth
- Expected Status: 400 Bad Request
- Actual Status: 400 Bad Request
- Response: dateOfBirth must be a valid date in YYYY-MM-DD format
- Test ID: d7d680


TC-KYC-006 – Admin Get All KYC Submissions
- Expected Status: 200 OK
- Actual Status: 200 OK
- KYC Status: submitted
- KYC Submission ID: e0951f
- Verdict: PASS



TC-KYC-007 – Admin Approve KYC
- Expected Status: 200 OK
- Actual Status: 200 OK
- KYC Status: verified
- Reviewed At: 2026-12-14T14:52:25.432Z
- Test ID: e5b58b


TC-KYC-008 – Verify Customer KYC After Approval
- Expected Status: 200 OK
- Actual Status: 200 OK
- KYC Status: verified
- Account Tier: FULL
- Test ID: 0e0854


TC-DIS-002 – Create Dispute for Fully Refunded Payment
- Expected Status: 409 Conflict
- Actual Status: 409 Conflict
- Response: Transaction has already been fully refunded
- Test ID: c098d6


TC-KYC-011 – Admin Reject Bob KYC
- Expected Status: 200 OK
- Actual Status: 200 OK
- Customer: Bob Rahman
- KYC Status: rejected
- Rejection Reason: NID photo unreadable
- Test ID: 44972e


TC-KYC-012 – Verify Bob Rejected KYC
- Expected Status: 200 OK
- Actual Status: 200 OK
- Customer: Bob Rahman
- KYC Status: rejected
- Tier: BASIC
- Test ID: c46100


Merchant Payment Successful
Field	Actual Result
Status	201 Created
Transaction Type	merchant_payment
Transaction ID	4d844430-7158-43f1-88ab-2d6286bffc3e
Amount	5,000 poisha (৳50)
Merchant Fee	50 poisha
Refunded Amount	0
Test ID	4d2128


Transaction ID	4d844430-7158-43f1-88ab-2d6286bffc3e
Reason	not_received
Status	opened
Refunded Amount	0
Test ID: f36205



- Dispute ID: aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd
- Transaction ID: 4d844430-7158-43f1-88ab-2d6286bffc3e
- Reason: not_received
- Status: opened
- Refunded Amount: 0



Admin Review Dispute
Dispute ID	aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd
Previous Status	opened
Current Status	under_review
Refunded Amount	0
Request ID	127a3e



Dispute ID	aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd
Status	refunded
Refunded Amount	2000 poisha (৳20)
Resolution Note	Partial refund approved
Refund Transaction ID	3d1495f9-ce13-4fee-bd02-f8bba4493fda
Request ID	c7835af9-565a-48b3-8a13-03dee1514d07



Field	Actual Result
Dispute ID	aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd
Status	refunded
Refunded Amount	2000 poisha (৳20)
Resolution Note	Partial refund approved
Request ID	931fa823-33ab-461c-9d56-1c60816e8336
Test ID	168336


Field	Actual Result
Transaction ID	3d1495f9-ce13-4fee-bd02-f8bba4493fda
Type	refund
Status	completed
From	Merchant Sabbir
To	Customer Mina
Refund Amount	2000 poisha (৳20)
Fee	0
Parent Transaction ID	4d844430-7158-43f1-88ab-2d6286bffc3e
Request ID	ecf9c2


Test Case ID: 1fcdcf
Test Case Title: Verify Wallet Balance After Partial Refund
- Module: Wallet
- Method: GET
- Endpoint: /wallet
- Step
  1. Customer token 
  2. GET /wallet request
- Actual Result: API 200 OK
- Verdict: PASS


test ID	64b2b6
Endpoint	GET /disputes/:id
User	Bob
Dispute Owner	Mina
Expected Status	403
Actual Status	403
Verdict	PASS


Test ID	c802a1
Endpoint	POST /kyc
Role	Merchant
Expected Status	403
Actual Status	403
Verdict	PASS
Response:
Only customer accounts can submit KYC


Test ID	189db3
Endpoint	POST /kyc
Missing Field	dateOfBirth
Expected Status	400
Actual Status	400
Verdict	PASS
Response:
fullName, nidNumber and dateOfBirth are required


KYC Under-18 Validation
Test ID	4866ca
Endpoint	POST /kyc
Date of Birth	2015-05-20
Expected Status	400
Actual Status	400
Verdict	PASS
Response: You must be at least 18 years old



Duplicate NID Validation
Test ID	34b677
Endpoint	POST /kyc
Expected Status	409
Actual Status	409
Verdict	PASS



Test ID	54f9ec
Endpoint	POST /kyc
Expected Status	409
Actual Status	409
Verdict	PASS
Response: KYC is already verified


Test ID	34509f
Endpoint	POST /kyc
Expected Status	400
Actual Status	400
Verdict	PASS
Response:
You must be at least 18 years old


Change PIN With Invalid New PIN
Field	Result
Test ID	5723cd
Endpoint	POST /me/pin
Expected Status	400
Actual Status	400
Verdict	PASS
Response: PIN must be exactly 5 digits

Change PIN With Missing Fields
Test ID	1f5f20
Endpoint	POST /me/pin
Expected Status	400
Actual Status	400
Verdict	PASS


Change PIN Same as Current PIN
Test ID	00705a
Endpoint	POST /me/pin
Expected Status	400
Actual Status	400
Verdict	PASS
Response: New PIN must be different from the current PIN

---

## 2. Test Cases

All recorded test case content from the supplied test report is placed into a consistent table. Original Test IDs, Request IDs, endpoint names, response details, status codes, and verdict wording are retained.

| ID | Short Title | Endpoint | Pre-conditions | Steps / Original Recorded Details | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| b1a70d | Health Check |  |  | Test Case 1: Health Check<br><br> Test ID: b1a70d<br> Short Title: Health Check<br>re-condition:Postman environment is configured with valid Base URL and API key.<br>Steps: Send a GET request to `/_internal/health`.<br>Expected Status Code: 200 OK<br>Actual Status Code: 200 OK<br>Verdict: Pass | 200 OK | 200 OK | Pass |
| 86d98f | Admin Login with Valid Credentials |  | Valid Admin credentials are available. | Test Case 2: Admin Login<br><br>Test ID: 86d98f<br>Short Title: Admin Login with Valid Credentials<br>Pre-condition: Valid Admin credentials are available.<br>Steps: Send a POST request to `/auth/login` with valid Admin email and password.<br>Expected Status Code: 200 OK<br>Actual Status Code: 200 OK<br>Verdict: Pass | 200 OK | 200 OK | Pass |
| 2db1cf | Get Logged-in User Information |  | Admin is successfully logged in and JWT token is available. | Test Case 3: Get Me<br><br>Test ID: 2db1cf<br>Short Title: Get Logged-in User Information<br>Pre-condition: Admin is successfully logged in and JWT token is available.<br>Steps: Send a GET request to `/me` with a valid Bearer token.<br>Expected Status Code: 200 OK<br>Actual Status Code: 200 OK<br>Verdict: Pass | 200 OK | 200 OK | Pass |
| 65e50c | Access User Information Without Token |  | Valid Base URL and API key are configured. | Test Case 4: Get Me - Missing Token<br><br>Test ID: 65e50c<br>Short Title: Access User Information Without Token<br>Pre-condition: Valid Base URL and API key are configured.<br>Steps: Send a GET request to `/me` without an Authorization header.<br>Expected Status Code: 401 Unauthorized<br>Actual Status Code: 401 Unauthorized<br>Verdict: Pass | 401 Unauthorized | 401 Unauthorized | Pass |
| 90bb98 | Login with Wrong Password |  | Admin email is available. | Test Case 5: Login - Wrong Password<br><br>Test ID: 90bb98<br>Short Title: Login with Wrong Password<br>Pre-condition: Admin email is available.<br>Steps: Send a POST request to `/auth/login` with the correct email and an incorrect password.<br>Expected Status Code: 401 Unauthorized<br>Actual Status Code: 401 Unauthorized<br>Verdict: Pass | 401 Unauthorized | 401 Unauthorized | Pass |
| 0ca48f | Login Without Password |  | Admin email is available. | Test Case 6: Login - Missing Password<br><br>Test ID: 0ca48f<br>Short Title: Login Without Password<br>Pre-condition: Admin email is available.<br>Steps: Send a POST request to `/auth/login` without the password field.<br>Expected Status Code: 400 Bad Request<br>Actual Status Code: 400 Bad Request<br>Verdict: Pass | 400 Bad Request | 400 Bad Request | Pass |
| 5d74d8 | Login Without Email |  | Admin password is available. | Test Case 7: Login - Missing Email<br><br>Test ID:5d74d8<br>Short Title: Login Without Email<br>Pre-condition: Admin password is available.<br>Steps: Send a POST request to `/auth/login` without the email field.<br>Expected Status Code: 400 Bad Request<br>Actual Status Code: 400 Bad Request<br>Verdict: Pass | 400 Bad Request | 400 Bad Request | Pass |
| 7b009e | Register Customer with Valid Information |  | Valid Base URL and API key are configured in Postman. | Test Case 8: Register New Customer<br><br>Test ID: 7b009e<br>Short Title: Register Customer with Valid Information<br>Pre-condition: Valid Base URL and API key are configured in Postman.<br>Steps: Send a POST request to `/auth/register` with valid name, unique email, valid phone number, password, PIN and customer role.<br>Expected Status Code:201 Created<br>Actual Status Code: 201 Created<br>Expected Result: A new customer account is created successfully.<br>Actual Result: Customer Mina Rahman was created with active status and unverified KYC status.<br>Verdict: Pass | 201 Created | 201 Created | Pass |
| 0e03cd | Registration with Missing Password |  | Valid Base URL and API key are configured in Postman. | Test Case 9: Register Customer with Missing Password<br><br>Test ID: 0e03cd<br>Short Title: Registration with Missing Password<br>Pre-condition: Valid Base URL and API key are configured in Postman.<br>Steps: Send a POST request to `/auth/register` without providing the password field.<br>Expected Status Code: 400 Bad Request<br>Actual Status Code: 400 Bad Request<br>Expected Result: The API should reject the registration request and return a missing required fields error.<br>Actual Result: The API returned the expected error message: `name, email, phone, password, pin and role are required`.<br>Verdict: Pass | 400 Bad Request | 400 Bad Request | Pass |
| 9f2ba7 | Register User with Invalid Role | POST /auth/register | Valid Base URL and STQA API key are configured in Postman. | Test Case 12: Registration with Invalid Role<br><br>Test ID: 9f2ba7<br>Short Title: Register User with Invalid Role<br>Pre-conditions: Valid Base URL and STQA API key are configured in Postman.<br>Steps:<br>  1. Open the `Register User (Invalid Role)` request.<br>  2. Select `POST /auth/register`.<br>  3. Provide valid name, unique email, phone number, password and PIN.<br>  4. Set the role to `admin`.<br>  5. Send the request.<br>Expected Status Code: 400 Bad Request<br>Actual Status Code: 400 Bad Request<br>Expected Result: The API should reject the registration because `admin` is not an allowed registration role.<br>Actual Result: The API returned the error message: `role must be one of customer, agent, merchant`.<br>Verdict: Pass | 400 Bad Request | 400 Bad Request | Pass |
| 93aaec | Register Customer with Invalid PIN | POST /auth/register | Valid Base URL and STQA API key are configured in Postman. | Test Case 13: Registration with Invalid PIN<br><br>Test ID: 93aaec<br>Short Title: Register Customer with Invalid PIN<br>Pre-conditions: Valid Base URL and STQA API key are configured in Postman.<br>Steps:<br>  1. Open the `Register Customer (Invalid PIN)` request.<br>  2. Select `POST /auth/register`.<br>  3. Provide valid name, unique email, phone number and password.<br>  4. Enter a 4-digit PIN: `1234`.<br>  5. Set the role to `customer`.<br>  6. Send the request.<br>Expected Status Code: 400 Bad Request<br>Actual Status Code: 400 Bad Request<br>Expected Result: The API should reject the registration because the PIN must contain exactly 5 digits.<br>Actual Result: The API returned `PIN must be exactly 5 digits`.<br>Verdict:Pass | 400 Bad Request | 400 Bad Request | Pass |
| 06204a | Register Customer with Existing Email | POST /auth/register | A customer account with email `mina20261210@example.com` already exists. | Test Case 14: Registration with Duplicate Email<br><br>Test ID:06204a<br>Short Title: Register Customer with Existing Email<br>Pre-conditions: A customer account with email `mina20261210@example.com` already exists.<br>Steps:<br>  1. Open the `Register Customer (Duplicate Email)` request.<br>  2. Select `POST /auth/register`.<br>  3. Enter the previously registered email.<br>  4. Provide a new valid phone number and other valid registration details.<br>  5. Send the request.<br>Expected Status Code: 409 Conflict<br>Actual Status Code: 409 Conflict<br>Expected Result: The API should reject registration because the email is already registered.<br>Actual Result:The API returned `Email already in use`.<br>Verdict:Pass | 409 Conflict | 409 Conflict | Pass |
| c080bd | Register Customer with Existing Phone Number | POST /auth/register | A customer account with phone number `01987654621` already exists. | Test Case 15: Registration with Duplicate Phone Number<br><br>Test ID: `c080bd`<br>Short Title: Register Customer with Existing Phone Number<br>Pre-conditions: A customer account with phone number `01987654621` already exists.<br>Steps:<br>  1. Open the `14 - Register Customer (Duplicate Phone)` request.<br>  2. Select `POST /auth/register`.<br>  3. Enter a new unique email address.<br>  4. Enter the previously registered phone number.<br>  5. Provide valid name, password, PIN and role.<br>  6. Send the request.<br>Expected Status Code: 409 Conflict<br>Actual Status Code: 409 Conflict<br>Expected Result: The API should reject registration because the phone number is already registered.<br>Actual Result: The API returned `Phone already in use`.<br>Verdict: Pass | 409 Conflict | 409 Conflict | Pass |
| c8a5ef | Register Agent with Valid Data | POST /auth/register | Valid Base URL and STQA API key are configured in Postman. | Test Case 16: Successful Agent Registration<br><br>Test ID: `c8a5ef`<br>Short Title: Register Agent with Valid Data<br>Pre-conditions: Valid Base URL and STQA API key are configured in Postman.<br>Steps:<br>  1. Open the `15 - Register Agent (Valid Data)` request.<br>  2. Select `POST /auth/register`.<br>  3. Provide a valid name, unique email, valid phone number, password and 5-digit PIN.<br>  4. Set the role to `agent`.<br>  5. Send the request.<br>Expected Status Code: 201 Created<br>Actual Status Code: 201 Created<br>Expected Result: The API should successfully register a new agent account.<br>Actual Result: The API created the agent account and returned role `agent`, status `active` and KYC status `unverified`.<br>Verdict: Pass | 201 Created | 201 Created | Pass |
| 0a7fc9 | Register Merchant with Valid Data | POST /auth/register | Valid Base URL and STQA API key are configured in Postman. | Test Case 17: Successful Merchant Registration<br><br>Test ID: `0a7fc9`<br>Short Title: Register Merchant with Valid Data<br>Pre-conditions: Valid Base URL and STQA API key are configured in Postman.<br>Steps:<br>  1. Open the `16 - Register Merchant (Valid Data)` request.<br>  2. Select `POST /auth/register`.<br>  3. Provide a valid name, unique email, valid phone number, password and 5-digit PIN.<br>  4. Set the role to `merchant`.<br>  5. Send the request.<br>Expected Status Code: 201 Created<br>Actual Status Code: 201 Created<br>Expected Result:The API should successfully register a new merchant account.<br>Actual Result:The API created the merchant account and returned role `merchant`, status `active` and KYC status `unverified`.<br>Verdict: Pass | 201 Created | 201 Created | Pass |
| 61801e | Change Customer PIN with Valid Credentials | POST /me/pin | Customer account exists, customer is logged in, and a valid JWT token is configured. | Test Case 18: Successful Customer PIN Change<br><br>Test ID:61801e<br>Short Title: Change Customer PIN with Valid Credentials<br>Pre-conditions: Customer account exists, customer is logged in, and a valid JWT token is configured.<br>Steps:<br>  1. Open the ` Change Customer PIN` request.<br>  2. Select `POST /me/pin`.<br>  3. Set Authorization type to Bearer Token.<br>  4. Provide the customer's JWT token.<br>  5. Enter the correct current PIN: `12345`.<br>  6. Enter a new 5-digit PIN: `54321`.<br>  7. Send the request.<br>Expected Status Code: 200 OK<br>Actual Status Code: 200 OK<br>Expected Result: The API should successfully change the customer's PIN and return `{"status":"pin changed"}`.<br>Actual Result: The API returned `{"status":"pin changed"}`.<br>Verdict: Pass | 200 OK | 200 OK | Pass |
| e1d3f8 | Change PIN Using Incorrect Current PIN | POST /me/pin | Customer is logged in with a valid JWT token. The current PIN is `54321`. | Test Case 19: Change PIN with Incorrect Current PIN<br><br>Test ID: `e1d3f8`<br>Short Title: Change PIN Using Incorrect Current PIN<br>Pre-conditions: Customer is logged in with a valid JWT token. The current PIN is `54321`.<br>- Steps:<br>  1. Open the `19 - Change PIN (Incorrect Current PIN)` request.<br>  2. Select `POST /me/pin`.<br>  3. Set Authorization type to Bearer Token.<br>  4. Provide the customer's JWT token.<br>  5. Enter an incorrect current PIN: `11111`.<br>  6. Enter a new PIN: `67890`.<br>  7. Send the request.<br>Expected Status Code:401 Unauthorized<br>Actual Status Code: 401 Unauthorized<br>Expected Result: The API should reject the PIN change request because the current PIN is incorrect.<br>Actual Result: The API returned `Incorrect PIN`.<br>Verdict: Pass | 401 Unauthorized | 401 Unauthorized | Pass |
| d93bd9 | Change PIN with Same Current and New PIN | POST /me/pin | Customer is logged in with a valid JWT token. The current PIN is `54321`. | Test Case 20: Change PIN Using Same Current and New PIN<br><br>Test ID: `d93bd9`<br>Short Title: Change PIN with Same Current and New PIN<br>Pre-conditions: Customer is logged in with a valid JWT token. The current PIN is `54321`.<br>Steps:<br>  1. Open the `20 - Change PIN (Same Current and New PIN)` request.<br>  2. Select `POST /me/pin`.<br>  3. Set Authorization type to Bearer Token.<br>  4. Provide the customer's JWT token.<br>  5. Enter the current PIN: `54321`.<br>  6. Enter the same value as the new PIN: `54321`.<br>  7. Send the request.<br>Expected Status Code: 400 Bad Request<br>Actual Status Code: 400 Bad Request<br>Expected Result: The API should reject the request because the new PIN must be different from the current PIN.<br>Actual Result: The API returned `New PIN must be different from the current PIN`.<br>Verdict: Pass | 400 Bad Request | 400 Bad Request | Pass |
| f98b89 | ### Test Case 21: Change PIN (Invalid New PIN Length) |  |  | ### Test Case 21: Change PIN (Invalid New PIN Length)<br>Test Case ID:	f98b89<br>Expected Status:	400<br>Actual Status:	400<br>Expected Result	PIN must be exactly 5 digits<br>Actual Result	PIN must be exactly 5 digits<br>Verdict	:PASS | 400 | 400 | PASS |
|  | Test Case 22: Change PIN (Missing New PIN) |  |  | Test Case 22: Change PIN (Missing New PIN)<br>Test Case ID	ff8b65<br>Test Title	Change PIN (Missing New PIN)<br>Expected Status Code	400<br>Actual Status Code	400<br>Expected Result	currentPin and newPin are required<br>Actual Result	currentPin and newPin are required<br>Verdict	PASS |  |  | PASS |
|  | Test Case 23: Change PIN (Missing Current PIN) |  |  | Test Case 23: Change PIN (Missing Current PIN)<br>Test Case ID	ae52ea<br>Test Title	Change PIN (Missing Current PIN)<br>Expected Status Code	400<br>Actual Status Code	400<br>Expected Result	currentPin and newPin are required<br>Actual Result	currentPin and newPin are required<br>Verdict	PASS |  |  | PASS |
| 72a2d810 | Retrieve Customer Wallet Details |  | Customer is registered. | Test Case 24: Get Customer Wallet<br>Test Case ID:72a2d810<br>Short Title: Retrieve Customer Wallet Details<br>Pre-conditions:<br> Customer is registered.<br>Customer is logged in with a valid authentication token.<br>Steps:<br>1. Send a GET request to `/wallet`.<br>2. Include the customer Bearer token in the Authorization header.<br>3. Include the `X-STQA-Key` header.<br>4. Send the request.<br>Expected Status Code: 200 OK<br>Actual Status Code: 200 OK<br>Expected Result:<br>API should successfully return the customer's wallet balance, tier, KYC status, transaction limits, and usage information.<br>Actual Result:<br>API successfully returned the customer's wallet information.<br>- Balance: 0 poisha<br>- Tier: BASIC<br>- KYC Status: unverified<br>- Per Transaction Limit: 500000 poisha<br>- Daily Limit: 1000000 poisha<br>- Monthly Limit: 3000000 poisha<br>- Maximum Balance: 2500000 poisha<br>- Daily Used: 0 poisha<br>- Monthly Used: 0 poisha<br>Verdict: PASS | 200 OK | 200 OK | PASS |
| 9f3774 | Retrieve Customer Wallet Without Authentication |  | - Customer account is registered. | Test Case 25: Get Customer Wallet (Missing Token)<br>Test Case ID: 9f3774<br>Short Title: Retrieve Customer Wallet Without Authentication<br>Pre-conditions:<br>- Customer account is registered.<br>- No Bearer Token is provided.<br>Steps:<br>1. Send a GET request to `/wallet`.<br>2. Set Authorization to No Auth.<br>3. Include the `X-STQA-Key` header.<br>4. Send the request.<br>Expected Status Code: 401 Unauthorized<br>Actual Status Code: 401 Unauthorized<br>Expected Result:<br>API should reject the request and return the error message `Missing token`.<br>Actual Result:<br>API returned `Missing token` because no authentication token was provided.<br>Verdict:PASS | 401 Unauthorized | 401 Unauthorized | PASS |
| f2c789 | Access Wallet Using Admin Account |  | - Admin account is available in the test environment. | Test Case 26: Get Wallet (Admin Account)<br> Test Case ID:f2c789<br>Short Title: Access Wallet Using Admin Account<br>Pre-conditions:<br>- Admin account is available in the test environment.<br>- Admin is logged in with a valid authentication token.<br>Steps:<br>1. Send a GET request to `/wallet`.<br>2. Set Authorization to Bearer Token.<br>3. Provide the Admin authentication token (`{{authToken}}`).<br>4. Include the `X-STQA-Key` header.<br>5. Send the request.<br>Expected Status Code: 403 Forbidden<br>Actual Status Code: 403 Forbidden<br>Expected Result:<br>API should reject the Admin account's wallet request and return `Admin accounts do not have a wallet`.<br>Actual Result:<br>API returned `Admin accounts do not have a wallet` with HTTP status 403.<br>Verdict:PASS | 403 Forbidden | 403 Forbidden | PASS |
|  | Retrieve Customer Wallet Statement |  | - Customer is registered. | Test Case 27: Get Customer Wallet Statement<br>Short Title: Retrieve Customer Wallet Statement<br><br>Pre-conditions:<br>- Customer is registered.<br>- Customer is logged in with a valid authentication token.<br>Steps:<br>1. Send a GET request to `/wallet/statement`.<br>2. Include the customer Bearer token in the Authorization header.<br>3. Include the `X-STQA-Key` header.<br>4. Send the request.<br><br>Expected Status Code: 200 OK<br>Actual Status Code: 200 OK<br>Expected Result:<br>API should successfully return the customer's wallet ledger entries in an array.<br>Actual Resul<br>API returned an empty array (`[]`) with HTTP status 200 OK because no wallet transactions had been recorded.<br>Verdict: PASS | 200 OK | 200 OK | PASS |
| 0c17c6 | Retrieve Customer Wallet Statement Without Authentication |  | - Customer account is registered. | ### Test Case 28: Get Customer Wallet Statement (Missing Token)<br>Test Case ID: 0c17c6<br>Short Title: Retrieve Customer Wallet Statement Without Authentication<br>Pre-conditions:<br>- Customer account is registered.<br>- No Bearer Token is provided.<br>Steps:<br>1. Send a GET request to `/wallet/statement`.<br>2. Set Authorization to No Auth.<br>3. Include the `X-STQA-Key` header.<br>4. Send the request.<br>Expected Status Code: 401 Unauthorized<br>Actual Status Code: 401 Unauthorized<br>Expected Result:<br>API should reject the request and return the error message `Missing token`.<br>Actual Result:<br>API returned `Missing token` because no authentication token was provided.<br>Verdict: PASS | 401 Unauthorized | 401 Unauthorized | PASS |
|  | Test Case 29: Get Wallet Statement (Admin Account) |  |  | Test Case 29: Get Wallet Statement (Admin Account)<br>- Expected Status: 403 Forbidden<br>- Actual Status: 403 Forbidden<br>- Error: Admin accounts do not have a wallet<br>- Request ID: 7631e081-7aa9-44e4-8e3d-b0e7555c4e38<br>- Test Case ID: 5c4e38<br>- Verdict: PASS |  |  |  |
|  | ### Test Case 30: Get Customer Transactions | GET /transactions | Customer must be logged in with a valid JWT token. | ### Test Case 30: Get Customer Transactions<br>Endpoint: GET /transactions<br>Pre-condition: Customer must be logged in with a valid JWT token.<br>Steps:<br>1. Set the Customer JWT token in the Authorization header.<br>2. Send a GET request to `/transactions`.<br>3. Check the response status and response body.<br>Expected Status Code:200 OK<br>Actual Status Code: 200 OK<br>Expected Result: The API should return an array containing the transactions in which the customer is involved.<br>Actual Result: The API returned an empty array `[]` because no transactions were available for this customer.<br>Verdict:PASS<br><br><br> Request: 31 - Get Customer Transactions (Missing Token)<br>- Expected Status: 401 Unauthorized<br>- Actual Status: 401 Unauthorized<br>- Error: Missing token<br>- Test Case ID: 3bd55<br>- Verdict: PASS | 200 OK | 200 OK | PASS |
| b51c33 | ### Test Case 32: Get Customer Transactions (Invalid Sort Parameter) | GET /transactions?sort_by=invalid | Customer must be logged in with a valid JWT token. | ### Test Case 32: Get Customer Transactions (Invalid Sort Parameter)<br>Test Case ID: b51c33<br>Endpoint: GET /transactions?sort_by=invalid<br>Pre-condition: Customer must be logged in with a valid JWT token.<br>Steps:<br>1. Set the Customer JWT token in the Authorization header.<br>2. Set the query parameter `sort_by` to `invalid`.<br>3. Send a GET request to `/transactions`.<br>4. Check the response status and error message.<br>Expected Status Code: 400 Bad Request<br>Actual Status Code: 400 Bad Request<br>Expected Result: The API should reject the invalid sort parameter and return an appropriate error message.<br>Actual Result:The API returned `"sort_by must be asc or desc"`.<br>Verdict: PASS | 400 Bad Request | 400 Bad Request | PASS |
|  | ### Test Case 34: Get Customer Transactions (Valid Sort Parameter) | GET /transactions?sort_by=asc | ** Customer must be logged in with a valid JWT token. | ### Test Case 34: Get Customer Transactions (Valid Sort Parameter)<br>Endpoint: GET /transactions?sort_by=asc<br>Pre-condition:** Customer must be logged in with a valid JWT token.<br>Steps:<br>1. Set the Customer JWT token in the Authorization header.<br>2. Set the query parameter `sort_by` to `asc`.<br>3. Send a GET request to `/transactions`.<br>4. Check the response status and response body.<br>Expected Status Code:200 OK<br>Actual Status Code: 200 OK<br>Expected Result: The API should return the customer's transaction list sorted in ascending order.<br>Actual Result: The API returned an empty array `[]`. No transactions were available for this customer.<br>Verdict: PASS<br><br><br>Request: 35 - Get Customer Transactions (Valid Filter Field)<br>- Parameter: filter_field=type, filter_value=send<br>- Expected Status: 200 OK<br>- Actual Status: 200 OK<br>- Response: []<br>- Test Results: 3/3 Passed<br>- Verdict: PASS<br><br><br>- Request: 36 - Get Transactions (Admin Account)<br>- Expected Status: 200 OK<br>- Actual Status: 200 OK<br>- Response: []<br>- Test Results: 3/3 Passed<br>- Verdict: PASS | 200 OK | 200 OK | PASS |
| e19a38 | ### Test Case 37: Load Agent Float | POST /admin/agents/:id/float | Admin must be logged in, and the target agent must be registered. | ### Test Case 37: Load Agent Float<br>Test Case ID: e19a38<br>Endpoint: POST /admin/agents/:id/float<br>Pre-condition:Admin must be logged in, and the target agent must be registered.<br>Steps:<br>1. Set the Admin JWT token in the Authorization header.<br>2. Provide the registered Agent ID in the endpoint URL.<br>3. Set the amount to 500000 poisha.<br>4. Send a POST request to load the agent's float.<br>5. Check the response status and transaction details.<br>Expected Status Code: 201 Created<br>Actual Status Code:201 Created<br>Expected Result:The API should create a float_load transaction and credit the agent's wallet.<br>Actual Result:The API created a completed float_load transaction for 500000 poisha.<br>Transaction ID: a3b68fb9-5ddd-47d8-ad57-bcc76c3108ab<br>Request ID:df5753a1-b681-4845-888f-b9937ee19a38<br>Verdict: PASS | 201 Created | 201 Created | PASS |
| a1064a | ### Test Case 38: Login Agent | POST /auth/login | Agent must be registered with valid login credentials. | ### Test Case 38: Login Agent<br>Test Case ID: a1064a<br>Endpoint: POST /auth/login<br>Pre-condition:Agent must be registered with valid login credentials.<br>Steps:<br>1. Provide the registered agent email and password.<br>2. Send a POST request to `/auth/login`.<br>3. Check the response status and token.<br>Expected Status Code:200 OK<br>Expected Result:The API should authenticate the agent and return a JWT token.<br>Actual Result: The API successfully authenticated the agent and returned a JWT token.<br>Request ID: 9f878609-065a-46dc-823b-0d4a3aa1064a<br>verdict: PASS | 200 OK |  | PASS |
| bf6a55 | ### Test Case 39: Agent Cash-in | POST /transactions/cash-in | Agent must be logged in with a valid JWT token and have sufficient float balance. Customer must be registered. | ### Test Case 39: Agent Cash-in<br>Test Case ID:bf6a55<br>Endpoint:POST /transactions/cash-in<br>Pre-condition:Agent must be logged in with a valid JWT token and have sufficient float balance. Customer must be registered.<br>Steps:<br>1. Set the Agent JWT token in the Authorization header.<br>2. Provide the registered customer's phone number.<br>3. Enter the amount as 100000 poisha.<br>4. Enter the agent's valid PIN.<br>5. Provide an Idempotency-Key header.<br>6. Send a POST request to `/transactions/cash-in`.<br>Expected Status Code:201 Created<br>Actual Status Code:201 Created<br>Expected Result:The API should create a completed cash-in transaction, debit the agent's wallet, credit the customer's wallet, and calculate the agent commission.<br>Actual Result: The API created a completed cash-in transaction for 100000 poisha. The agent received a commission of 500 poisha.<br>transaction ID:1ce520c1-906f-4c61-ac82-203fc0a1bf2a<br>Request ID:84341b44-e7cf-4c0b-b7bc-af6fe5bf6a55<br>Verdict:PASS | 201 Created | 201 Created | PASS |
| b8d89e | ### Test Case 40: Get Transaction by ID | GET /transactions/:id | Customer must be logged in, and the transaction must exist and involve that customer. | ### Test Case 40: Get Transaction by ID<br>Test Case ID:b8d89e<br>Endpoint: GET /transactions/:id<br>Pre-condition: Customer must be logged in, and the transaction must exist and involve that customer.<br>Steps:<br>1. Set the Customer JWT token in the Authorization header.<br>2. Provide the valid Transaction ID in the URL.<br>3. Send a GET request to `/transactions/:id`.<br>4. Check the transaction details, ledger entries, and timeline.<br>Expected Status Code: 200 OK<br>Actual Status Code:200 OK<br>Expected Result: The API should return the full transaction object with ledger entries visible to the requester and a chronological timeline.<br>Actual Result: The API returned the completed cash-in transaction with one customer ledger entry and one timeline event.<br>Transaction ID:1ce520c1-906f-4c61-ac82-203fc0a1bf2a<br>Request ID:84d8342-bd6f-49ce-bd3f-df19f4b8d89e<br>Verdict:PASS <br><br><br><br>Request	Get Transaction by ID (Missing Token)<br>Expected Status	401<br>Actual Status	401<br>Error	Missing token<br>Test Case ID b413f8<br>Verdict	PASS<br>Request ID: cd0b6d11-9a38-460a-838c-15d2e7b413f8<br><br><br><br>Folder	- Wallet<br>Request	 - Get Transaction by ID (Not Found)<br>Expected Status	404<br>Actual Status	404<br>Error	Transaction not found<br>Request ID	33759ee9-36dd-4c34-9f5c-f309a77db4f3<br>Test Case ID 7db4f3<br>Verdict	PASS<br><br>Folder	02 - Authentication<br>Request	43 - Login Merchant<br>Expected Status	200<br>Actual Status	200<br>Request ID	52841ea4-61d3-4f9c-b94a-2e3f47b4cb93<br>Test Case ID b4cb93<br>Token Variable	merchantToken<br><br><br>Folder	03 - Wallet<br>Request	47 - Get Transaction Timeline (Admin Account)<br>Expected Status	200<br>Actual Status	200 OK<br>Response	Timeline array<br>Event	completed<br>Test Results	Passed<br>Verdict	PASS | 200 OK | 200 OK | PASS |
| 1c5627 | Test Case 48: Get Transaction Timeline (Not Found) |  | Customer is logged in with a valid token. | Test Case 48: Get Transaction Timeline (Not Found)<br>Test Case ID:1c5627<br>Pre-condition:Customer is logged in with a valid token.<br>Steps:<br>1. Send a GET request to `/transactions/00000000-0000-0000-0000-000000000000/timeline`.<br>2. Include the customer Bearer token and X-STQA-Key header.<br>Expected Status Code:404<br>Actual Status Code:404<br>Expected Result: Transaction not found error.<br>Actual Result:Transaction not found.<br>Verdict:PASS<br><br><br>Folder	03 - Wallet<br>Request	49 - Get Wallet Statement (Filter by Transaction ID)<br>Expected Status	200<br>Actual Status	200 OK<br>Transaction Type	cash_in<br>Direction	credit<br>Amount	100000 poisha<br>Test Results	3/3 Passed<br>Verdict	PASS<br><br><br>Request	Get Wallet Statement (Valid Sort Parameter)<br>Expected Status	200<br>Actual Response	Ledger Entry Array<br>Sorting	Ascending (asc)<br>Verdict	200 OK <br><br><br>Folder	03 - Wallet<br>Request	52 - Get Wallet Statement (Invalid Sort Parameter)<br>Expected Status	400<br>Actual Status	400 Bad Request<br>Error	sort_by must be asc or desc<br>Request ID	9ba495d9-95c3-4d57-88f5-70ae0d9a13e5<br>Test Case ID 	9a13e5<br>Test Results	2/2 Passed<br>Verdict	PASS<br><br><br>Folder	03 - Wallet<br>Request	53 - Get Wallet Statement (Missing Filter Value)<br>Expected Status	400<br>Actual Status	400 Bad Request<br>Error	filter_field and filter_value must be provided together<br>Request ID	f994ce60-e2a0-444b-8bfe-0b19178f9e41<br>Test Case ID 8f9e41<br>Test Results	2/2 Passed<br>Verdict	PASS<br><br><br>Folder	03 - Wallet<br>Request	54 - Get Wallet Statement (Descending Sort)<br>Expected Status	200<br>Actual Status	Response Array<br>Sort Parameter	desc<br>Verdict	Status 200 ok <br><br><br>older	03 - Wallet<br>Request	55 - Get Wallet Statement (Invalid Filter Value)<br>Expected Status	200<br>Expected Response	Empty Array []<br>Verdict	PASS<br><br><br>Folder	03 - Wallet<br>Request	56 - Get Wallet Statement (Admin Account)<br>Expected Status	403<br>Actual Status	403 Forbidden<br>Error	Admin accounts do not have a wallet<br>Request ID	ba2f67c6-c0db-4e31-a70b-d2e7f81fce4c<br>Test Case ID 	1fce4c<br>Test Results	2/2 Passed<br>Verdict	PASS<br><br><br>Field	Result<br>Folder	03 - Wallet<br>Request	57 - Get Customer Wallet (After Cash-in)<br>Expected Status	200<br>Actual Status	200 OK<br>Customer Balance	100000 poisha<br>Tier	BASIC<br>KYC Status	unverified<br>Daily Usage	0<br>Monthly Usage	0<br>Request ID	a156e2cb-68b2-4ce7-ae28-5a16eb12f4a2<br>Test Case ID 12f4a2<br>Verdict pass<br><br>Field	Result<br>Folder	03 - Wallet<br>Request	58 - Get Customer Wallet (Invalid Token)<br>Expected Status	401<br>Actual Status	401<br>Test Results	Passed<br>Verdict	PASS<br>id df2f23<br><br><br>Folder	03 - Wallet<br>Request	59 - Get Agent Wallet<br>Expected Status	200<br>Actual Status	200 OK<br>Agent Balance	400500 poisha <br>Tier	BASIC<br>KYC Status	unverified<br>Max Balance	null<br>Request ID	2031c965-15d1-4d33-9546-f7fbebc81918<br>Test Case ID c81918<br>Verdict	PASS<br><br><br>Request	60 - Get Merchant Wallet<br>Expected Status	200<br>Actual Status	200 OK<br>Merchant Balance	0 poisha <br>Tier	BASIC<br>KYC Status	unverified<br>Max Balance	null<br>Request ID	62ffe5b3-41f3-4f22-9c96-351e712b7136<br>Test Case ID 2b7136<br>Test Results	Passed<br>Verdict	PASS<br><br>Field	Result<br>Folder	03 - Wallet<br>Request	61 - Get Wallet Statement (Agent Account)<br>Expected Status	200<br>Actual Status	200 <br>Ledger Entries	3<br>Test Results	3/3 Passed<br><br><br><br>Request	62 - Get Wallet Statement (Merchant Account)<br>Expected Status	200<br>Actual Status	200 OK<br>Response	[]<br>Test Results	3/3 Passed<br>Verdict	PASS<br><br><br>Folder	03 - Wallet<br>Request	63 - Get Wallet Statement (Invalid Token)<br>Expected Status	401<br>Actual Status	401<br>Actual Error	Missing token<br>Request ID	716758<br>Test Results	2/2 Passed<br>Verdict	Inconclusive<br><br><br>Request	64 - Get Customer Transactions (After Cash-in)<br>Expected Status	200<br>Actual Status	200 OK<br>Transaction Type	cash_in<br>Transaction Status	completed<br>Amount	100000 poisha <br>Fee	0<br>Agent Commission	500 poisha <br>Test Results	Passed<br>Verdict	PASS<br><br><br><br>Request	65 - Get Agent Transactions<br>Expected Status	200<br>Actual Status	200 OK<br>Total Transactions	2<br>Cash-in	100000 poisha<br>Float Load	500000 poisha<br>Agent Commission	500 poisha<br>Test Results	Passed<br>Verdict	PASS<br><br><br>Request	66 - Get Merchant Transactions<br>Expected Status	200<br>Actual Status	200 OK<br>Response	Empty Array []<br>Test Results	3/3 Passed<br>Verdict	PASS<br><br><br><br>Request	67 - Get Transactions (Invalid Sort Parameter)<br>Expected Status	400<br>Actual Status	400 Bad Request<br>Error	sort_by must be asc or desc<br>Request ID	d9ea3dd4-562d-4fda-8c9f-99688f798f20<br>Test Case ID 988f20<br>Test Results	2/2 Passed<br>Verdict	PASS<br><br><br><br>Request	68 - Get Transactions (Missing Filter Value)<br>Expected Status	400<br>Actual Status	400 Bad Request<br>Error	filter_field and filter_value must be provided together<br>Request ID	ef4cda9f-ae41-4bf3-98bc-af6151f45fcc<br>Test Case ID  f45fcc<br>Test Results	2/2 Passed<br>Verdict	PASS<br><br><br><br>Field	Result<br>Folder	03 - Wallet<br>Request	69 - Get Transactions (Valid Filter Field)<br>Expected Status	200<br>Actual Response	Transaction Array<br>Transaction Type	cash_in<br>Transaction Amount	100000 poisha <br>Transaction Status	completed<br>Verdict	PASS<br><br><br><br>Request	70 - Get Transactions (Valid Descending Sort)<br>Expected Status	200<br>Actual Status	200<br>Response	Transaction Array<br>Sort Parameter	desc<br>Test Results pass<br><br><br><br>Request	71 - Get Transactions (Valid Ascending Sort)<br>Expected Status	200<br>Actual Status	200 OK<br>Sort Parameter	asc<br>Transaction Type	cash_in<br>Transaction Status	completed<br>Test Results	Passed<br>Verdict	PASS<br><br><br><br>Request	73 - Get Transactions (Valid Filter by Amount)<br>Expected Status	200<br>Actual Status	200 OK<br>Filter Field	amount<br>Filter Value	100000 poisha<br>Transaction Type	cash_in<br>Test Results	3/3 Passed<br>Verdict	PASS<br><br><br><br>Request	74 - Get Transaction by ID (Customer Account)<br>Expected Status	200<br>Actual Status	200 OK<br>Transaction Type	cash_in<br>Transaction Status	completed<br>Amount	100000 poisha <br>Ledger Entries	1<br>Timeline Events	1<br>Request ID	15b9a6b2-7337-4e45-ae8a-fd63c247e634<br>Test Case ID 47e634<br>Verdict	PASS<br><br>Request	75 - Get Transaction by ID (Agent Account)<br>Expected Status	200<br>Actual Status	200 OK<br>Transaction Type	cash_in<br>Amount	100000 poisha<br>Agent Debit	100000 poisha<br>Agent Commission	500 poisha<br>Ledger Entries	2<br>Timeline Events	1<br>Request ID	d497c953-5221-468c-95da-eaa29d398572<br>Test Case ID  398572<br>Verdict	PASS<br><br><br><br>Request	77 - Get Transaction by ID (Admin Account)<br>Expected Status	200<br>Actual Status	200 OK<br>Transaction Type	cash_in<br>Transaction Status	completed<br>Amount	100000 poisha (৳1,000)<br>Ledger Entries	4<br>Timeline Events	1<br>Request ID	eee0ab96-d4e9-4ebf-8718-d1bc1588909f<br>Test Case ID  8909f<br>Test Results	Passed<br>Verdict	PASS<br><br><br>Request	78 - Get Transaction Timeline (Agent Account)<br>Expected Status	200<br>Actual Status	200 OK<br>Timeline Events	1<br>Event	completed<br>Actor Role	agent<br>Test Results	3/3 <br>Verdict	PASS<br><br><br>Field	Result<br>Folder	03 - Wallet<br>Request	80 - Get Transaction Timeline (Admin Account)<br>Expected Status	200<br>Actual Status	200 OK<br>Timeline Events	1<br>Event	completed<br>Actor Role	agent<br>Test Results	3/3 Passed<br>Verdict	PASS<br><br><br>Request	81 - Get Transaction Timeline (Missing Token)<br>Expected Status	401<br>Actual Status	401 Unauthorized<br>Error	Missing token<br>Request ID	fcaaf4c1-a478-46a2-b30f-9175b880d131<br>Test Case ID 	80d131<br>Test Results	Passed<br>Verdict	PASS<br><br><br>Request	82 - Get Transaction Timeline (Invalid Token)<br>Expected Status	401<br>Actual Status	401<br>Actual Error	Missing token<br>Request ID	da6a8c<br>Test Results	2/2 Passed<br>Verdict	Inconclusive<br><br><br>Request	83 - Get Transaction Timeline (Not Found)<br>Expected Status	404<br>Actual Status	404 Not Found<br>Error	Transaction not found<br>Request ID	484f7101-01f2-4951-8884-ea0b04c20e72<br>Test Case ID 	c20e72<br>Test Results	2/2 Passed<br>Verdict	PASS<br><br><br>Request	84 - Get Transactions (Filter by Status)<br>Expected Status	200<br>Actual Status	200 OK<br>Filter Field	status<br>Filter Value	completed<br>Verdict	PASS<br><br><br>Request	85 - Get Transaction by ID (Missing Token)<br>Expected Status	401<br>Actual Status	401 Unauthorized<br>Error	Missing token<br>Request ID	6cf06509-d8ec-4a5e-a068-01aae7c18c21<br>Test Case ID  c18c21<br>Test Results	2/2 Passed<br>Verdict	PASS<br><br><br>Request	86 - Get Transaction by ID (Invalid Token)<br>Expected Status	401<br>Actual Status	401<br>Actual Error	Missing token<br>Request ID	8b922ca9-e487-44c9-9fcb-c89661acbef5<br>Test Results	2/2 Passed<br>Verdict	Inconclusive<br><br><br>Request	87 - Get Transactions (Admin Account, Filter by Status)<br>Expected Status	200<br>Actual Status	200 OK<br>Filter Field	status<br>Filter Value	completed<br>Total Transactions	2<br>Test Results	Passed<br>Verdict	PASS<br><br>Request	89 - Get Transactions (Missing Token)<br>Expected Status	401<br>Actual Status	401 Unauthorized<br>Error	Missing token<br>Request ID	cbff37cf-43d8-4bec-9117-dfe3c18adf8e<br>Test Case ID  18adf8<br>Test Results	2/2 Passed<br>Verdict	PASS<br><br><br>Request	90 - Get Transactions (Invalid Token)<br>Expected Status	401<br>Actual Status	401 Unauthorized<br>Actual Error	Missing token<br>Request ID	261127<br>Test Results	2/2 Passed<br>Verdict	Inconclusive<br><br><br>Request	91 - Get Transactions (Agent Account, Filter by Status)<br>Expected Status	200<br>Actual Response	2 transactions<br>Transaction 1	cash_in – 100000 poisha<br>Transaction 2	float_load – 500000 poisha<br>Filter	status=completed<br>Verdict	Test Results 3/3<br><br>Field	Result<br>Folder	03 - Wallet<br>Request	92 - Get Transactions (Agent Account, Invalid Sort Parameter)<br>Expected Status	400<br>Actual Status	400 Bad Request<br>Error	sort_by must be asc or desc<br>Request ID	96575e12-ce93-4347-8efe-b9b87418aeff<br>Test Case ID 	18aeff<br>Test Results	2/2 Passed<br>Verdict	PASS<br><br><br>Request	94 - Get Transactions (Agent Account, Valid Sort Parameter)<br>Expected Status	200<br>Actual Status	200 OK<br>Sort Parameter	asc<br>First Transaction	float_load<br>Second Transaction	cash_in<br>Test Results	Passed<br>Verdict	PASS<br><br><br>Request	95 - Get Transactions (Agent Account, Missing Filter Value)<br>Expected Status	400<br>Actual Status	400 Bad Request<br>Error	filter_field and filter_value must be provided together<br>Request ID	5bbb0508-f202-4a21-9ab5-665809d141c6<br>Test Case ID 	d141c6<br>Test Results	2/2 Passed<br>Verdict	PASS<br><br><br>Field	Result<br>Folder	03 - Wallet<br>Request	96 - Get Transactions (Agent Account, Valid Filter Field)<br>Expected Status	200<br>Actual Status	200 OK<br>Filter Field	type<br>Filter Value	cash_in<br>Returned Transactions	1<br>Transaction Type	cash_in<br>Verdict	PASS<br><br><br>Request	97 - Get Transactions (Merchant Account)<br>Expected Status	200<br>Actual Status	200 OK<br>Test Results	3/3 Passed<br>Verdict	PASS<br><br><br>Request	98 - Get Transactions (Merchant Account, Filter by Status)<br>Expected Status	200<br>Actual Status	200 OK<br>Filter	status=completed<br>Response	Empty Array []<br>Test Results	3/3 Passed<br>Verdict	PASS<br><br><br>Request	99 - Get Transactions (Merchant Account, Invalid Sort Parameter)<br>Expected Status	400<br>Actual Status	400 Bad Request<br>Error	sort_by must be asc or desc<br>Request ID	6b87ff2d-dff5-4dac-831a-2283522aea4f<br>Test Case ID 	 2aea4f<br>Verdict	PASS<br><br><br>Request	101 - Get Transactions (Merchant Account, Missing Token)<br>Expected Status	401<br>Actual Status	401 Unauthorized<br>Error	Missing token<br>Request ID	ee41b914-f6bc-4ca5-a53d-acb1413ad3c5<br>Test Case ID  3ad3c5<br>Test Results	2/2 Passed<br>Verdict	PASS<br><br><br>Request	102 - Get Transactions (Merchant Account, Valid Sort Parameter)<br>Expected Status	200<br>Actual Status	200 OK<br>Sort Parameter	asc<br>Response	Empty Array []<br>Test Results	3/3 Passed<br>Verdict	PASS<br><br><br>Request	104 - Get Transactions (Merchant Account, Valid Filter Field)<br>Expected Status	200<br>Actual Status	200 OK<br>Filter	type=cash_in<br>Response	[]<br>Test Results	3/3 Passed<br>Verdict	PASS<br><br><br>Request	106 - Get Transaction by ID (Valid Customer Access)<br>Expected Status	200<br>Actual Status	200 OK<br>Request ID	593227e6-24ff-4ca7-a148-ce10f8c20f2f<br>Test Case ID 	c20f2f<br>Verdict	PASS<br><br><br>Request	107 - Get Transaction by ID (Valid Agent Access)<br>Expected Status	200<br>Actual Status	200 OK<br>Request ID	98b39916-9e55-4275-bb23-61174b7c8a5b<br>Test Case ID 	7c8a5b<br>Test Results	3/3 Passed<br>Verdict	PASS<br><br><br>Request	108 - Get Transaction by ID (Admin Account)<br>Expected Status	200<br>Actual Status	200 OK<br>Request ID	a1214493-ac0b-4b11-b3a5-36a3f7519591<br>Test Case ID 	519591<br>Test Results	3/3 Passed<br>Ledger Entries	4<br>Verdict	PASS<br><br><br>Request	 - Get Transaction Timeline (Valid Customer Access)<br>Expected Status	200<br>Actual Status	200 OK<br>Timeline Event	completed<br>Actor Role	agent<br>Test Results	3/3 Passed<br>Verdict	PASS<br><br>Request	 - Get Transaction Timeline (Valid Agent Access)<br>Expected Status	200<br>Actual Status	200 OK<br>Timeline Event	completed<br>Actor Role	agent<br>Test Results	3/3 Passed<br>Verdict	PASS<br><br><br>Request	- Get Transaction Timeline (Admin Account)<br>Expected Status	200<br>Actual Status	200 OK<br>Timeline Event	completed<br>Actor Role	agent<br>Test Results	Passed<br>Verdict	PASS<br><br><br>Request	 - Get Transaction Timeline (Missing Token)<br>Expected Status	401<br>Actual Status	401 Unauthorized<br>Error	Missing token<br>Request ID	cccf8e2b-d806-4c54-8e9f-ccc8071f854f<br>Test Case ID 	71f854<br>Test Results	2/2 Passed<br>Verdict	PASS<br><br><br>Request	 Get Transaction Timeline (Invalid Token)<br>Expected Status	401<br>Actual Status	401 Unauthorized<br>Expected Error	Invalid token<br>Actual Error	Invalid token<br>Request ID	5e5f5696-edaf-4a4b-936d-c2b4f0a8147e<br>Test Case ID 	a8147e<br>Test Results	2/2 Passed<br>Verdict	PASS<br><br>Request	 - Customer Merchant Payment (Valid Data)<br>Expected Status	201<br>Actual Status	201 Created<br>Request ID	04885673-5678-4eb9-80c9-53036d7cde4e<br>Test Case ID 	7cde4e<br>Verdict	PASS<br><br><br>Request	117 - Refund Merchant Payment (Partial Refund)<br>HTTP Status	201 Created<br>Transaction Type	refund<br>Transaction Status	completed<br>Refund Amount	৳250<br>Fee Returned	250 poisha (৳2.50)<br>Parent Transaction ID	d3737b87-70f2-41af-843f-68f1f6b22bf5<br>Request ID	68e6182a-be29-452c-8ba5-f960c7c41ed9<br>Test Case ID 	c41ed9<br>Verdict	PASS<br><br><br>Request	118 - Verify Original Transaction After Refund<br>Expected Status	200<br>Actual Status	200 OK<br>Original Transaction	d3737b87-70f2-41af-843f-68f1f6b22bf5<br>Original Amount	50000 poisha<br>Refunded Amount	25000 poisha<br>Remaining Refundable Amount	25000 poisha<br>Request ID	0657c9c7-ee9a-45c5-91e9-cf47b0b2b8bd<br>Test Case ID 	b2b8bd<br><br><br>Request	119 - Refund Merchant Payment (Remaining Amount)<br>Transaction ID	b30e5b29-515a-4797-a691-61ca59c19408<br>Type	refund<br>Status	completed<br>Refund Amount	25000 poisha (৳250)<br>Fee Returned	250 poisha (৳2.50)<br>Parent Transaction ID	d3737b87-70f2-41af-843f-68f1f6b22bf5<br>Request ID	bc25f212-0edb-4f06-bd9b-353f98b835a5<br>Test Case ID	b835a5<br><br><br>Request	120 - Verify Original Transaction After Full Refund<br>HTTP Status	200 OK<br>Original Amount	50000 poisha (৳500)<br>First Refund	25000 poisha<br>Second Refund	25000 poisha<br>Total Refunded	50000 poisha (৳500)<br>Timeline Refund Events	2<br>Request ID	254b3c1c-81a6-479d-a9c2-648c72419021<br>Test Case ID 	419021<br><br><br>Request  Refund Merchant Payment (Exceeding Refund Limit)<br>Expected Status	400 Bad Request<br>Actual Status	400 Bad Request<br>Error Message	Refund amount exceeds the refundable balance<br>Verdict	PASS<br>Test Case ID	823061<br><br><br>Customer Cash-out (Valid Data)<br>HTTP Status	201 Created<br>Transaction Type	cash_out<br>Transaction Status	completed<br>Amount	10,000 poisha = ৳100<br>Customer Fee	1,000 poisha = ৳10<br>Agent Commission	700 poisha = ৳7<br>Customer  Debit	11,000 poisha = ৳110<br>Agent  Credit	10,700 poisha = ৳107<br>Verdict	PASS<br>Test Case ID: 909681<br><br><br>Cash-out (Missing Token)<br>Expected Status	401<br>Actual Status	401<br>Error Message	Missing token<br>Script Tests	2/2 Passed<br>Verdict	PASS<br>id a53502<br><br><br><br>Request	124 - Cash-out (Wrong Role - Agent)<br>Expected Status	403<br>Actual Status	403<br>Error	Only customer accounts can cash out<br>Script Tests	2/2 Passed<br>Verdict	PASS<br>Test Case ID	382663<br><br><br>Request	125 - Cash-out (Missing Agent Phone)<br>Expected Status	400<br>Actual Status	400<br>Error	agentPhone, amount and pin are required<br>Script Tests	2/2 Passed<br>Verdict	PASS<br><br><br>Cash-out (Missing Amount)-<br>Expected Status	400<br>Actual Status	400<br>Error	agentPhone, amount and pin are required<br>Verdict	PASS<br>Test Case ID	6091d7<br><br><br>Cash-out (Missing PIN)<br>Expected Status	400<br>Actual Status	400<br>Error	agentPhone, amount and pin are required<br>Test Case ID	d3462<br>Verdict	PASS<br>Request ID: 8d3462<br><br><br><br>Cash-out (Non-integer Amount)<br>Amount	10000.5<br>Expected Status	400<br>Actual Status	400<br>Error	amount must be a positive integer (poisha)<br>Test Case ID	3f4241<br>Verdict	PASS<br><br><br>Expected Status	404<br>Actual Status	404<br>Error	Agent not found<br>Verdict	PASS<br>Test Case ID	755a96<br><br><br>Cash-out (Target is Not an Agent)<br>Expected Status	400<br>Actual Status	400<br>Error	Cash-out target must be an agent account<br>Test Case ID	f8a78c<br><br><br>Cash-out (Invalid PIN)<br>Expected Status	401<br>Actual Status	401<br>Error	Incorrect PIN<br>Test Case ID 77dddb<br>Verdict	PASS<br><br><br>Cash-out (Below Minimum Amount)<br>Amount	999 poisha<br>Expected Status	400<br>Actual Status	400<br>Error	amount must be at least 1000<br>Test Case ID	b48c10<br>Script Tests	2/2 Passed<br>Verdict	PASS<br><br><br>Cash-out (Insufficient Balance)<br>Expected Status	400<br>Actual Status	400<br>Error	Insufficient balance<br>Test Case ID	e983fb<br>Verdict	PASS<br><br><br>Verify Customer Wallet Balance<br>HTTP Status	200<br>Customer Balance	88,500 poisha = ৳885<br>Daily Used	10,000 poisha<br>Monthly Used	60,000 poisha<br>Tier	BASIC<br>KYC Status	unverified<br>Test Case ID	d8a5eb<br><br><br>Verify Cash-out Transaction Details<br>- Transaction ID:74cef9<br>- Type: cash_out<br>- Status: completed<br>- Amount: 10,000 poisha (100)<br>- Fee: 1,000 poisha (10)<br>- Agent Commission: 700 poisha (7)<br><br><br><br>Verify Agent Wallet After Duplicate Cash-out<br>- HTTP Status: 200 OK<br>- Agent Balance: 421,900 poisha <br>- Test Case ID: 2629f5<br><br><br><br>Create Payment Request<br>Request ID	58b9f2<br>Requester	Mina Rahman<br>Payer	Bob Rahman<br>Amount	5,000 poisha (৳50)<br>Status	pending<br>Note	null<br>Transaction ID	null<br><br><br>Verify Payment Request Details<br>Requester	Mina<br>Payer	Bob<br>Amount	5,000 poisha (50)<br>Status	pending<br>Transaction ID	null<br>Test Case ID	be82f7<br><br><br>Get Payment Requests List<br>- Payment Request ID: a6c399<br>- Amount: 5,000 poisha (৳50)<br>- Status: 200 0k<br>- Requester: Mina<br>- Payer: Bob<br><br><br>Test Case ID: d410c7<br>Test Title: Get Payment Requests Without Token<br>Expected Status: 401<br>Actual Status: 401<br>Actual Result: Missing token<br>Verdict: PASS<br><br><br>Test Case ID: 90c906<br>Test Title: Get Payment Request Details Without Token<br>Expected Status: 401<br>Actual Status: 401<br>Actual Result: Missing token<br>Verdict: PASS<br><br><br>Non-Existing Payment Request<br>- Error: Payment request not found<br>- Test Case ID: fd7ea4<br><br>Test Case ID: 3d4e56<br>Test Title: Verify Payment Request Details<br>Expected Status: 200<br>Actual Status: 200<br>Actual Result: Payment request details returned successfully.<br>Verdict: PASS<br><br><br>Get Payment Requests with Invalid Sort<br>Test Case ID: efe1d8<br>Test Title: Get Payment Requests with Invalid Sort<br>Expected Status: 400<br>Actual Status: 400<br>Actual Result: sort_by must be asc or desc<br>Verdict: PASS<br><br><br>### Test Case: Get Payment Requests Filtered by Invalid Status<br><br>- Pre-condition: Customer is authenticated.<br>- Steps: Send GET request with filter_field=status and filter_value=invalid.<br>- Expected Status Code: Not specified in API documentation.<br>- Actual Status Code: 200<br>- Actual Result: Empty array returned.<br>- Verdict: Observation (requires specification review).<br><br><br>### Test Case: Get Payment Requests Filtered by Amount<br><br>- Test Case ID: a6c399<br>- Pre-condition: Customer is authenticated.<br>- Steps: Send GET request with filter_field=amount and filter_value=5000.<br>- Expected Status Code: 200<br>- Actual Status Code: 200<br>- Actual Result: Payment request with amount 5000 was returned. Its current status was expired.<br>- Verdict: PASS<br><br><br>### Test Case: Get Payment Requests Filtered by Requester ID<br><br>- Test Case ID: a6c399<br>- Pre-condition: Customer Mina is authenticated.<br>- Steps: Send GET request with filter_field=requesterId and Mina's requester ID.<br>- Expected Status Code: 200<br>- Actual Status Code: 200<br>- Actual Result: Payment request belonging to the specified requester was returned.<br>- Verdict: PASS<br><br>### Test Case: Get Payment Requests Filtered by Payer ID<br><br>- Test Case ID: a6c399<br>- Pre-condition: Customer Mina is authenticated.<br>- Steps: Send GET request with filter_field=payerId and Bob's payer ID.<br>- Expected Status Code: 200<br>- Actual Status Code: 200<br>- Actual Result: Payment request associated with the specified payer was returned.<br>- Verdict: PASS<br><br><br>### Test Case: Create New Payment Request<br><br>- Test Case ID: e5fb6c<br>- Pre-condition: Mina is authenticated as a customer; Bob is a registered customer.<br>- Steps: Send POST request to `/payment-requests` with payerPhone, amount, expiresInMinutes, and note.<br>- Expected Status Code: 201<br>- Actual Status Code: 201<br>- Actual Result: Payment request created successfully with pending status.<br>- Verdict: PASS<br><br><br>### Test Case: Verify New Payment Request Details<br><br>- Test Case ID: 21fba2<br>- Pre-condition: Mina is authenticated and the payment request exists.<br>- Steps: Send GET request to `/payment-requests/9533f186-0a6e-423e-bbac-922ec69ca07f`.<br>- Expected Status Code: 200<br>- Actual Status Code: 200<br>- Actual Result: Payment request details returned successfully with pending status and amount 5000.<br>- Verdict: PASS<br><br><br>Test Case	Missing Amount<br>Request ID	f4e9caad-d0f4-4b22-ac25-993dd5a3c42a<br>Test ID	5a3c42<br>Expected Status	400 Bad Request<br>Actual Response	payerPhone and amount are required<br><br><br>Field	Result<br>Test ID	588af2<br>Request ID	46d1c612-3070-475c-9519-cac66d588af2<br>Test Name	Create Payment Request Below Minimum Amount<br>Input	amount = 999 poisha<br>Expected Status	400 Bad Request<br>Actual Status	400 Bad Request<br>Response	amount must be at least 1000<br>Verdict	PASS<br><br><br>Invalid Expiry Time<br>Test ID	3aa50a<br>Input	expiresInMinutes = 4<br>Expected Status	400 Bad Request<br>Actual Status	400 Bad Request<br>Response	expiresInMinutes must be an integer between 5 and 1440<br>Verdict	PASS<br><br>Long Note Validation<br>Test ID	bac536<br>Input	Note length over 100 characters<br>Expected Status	400 Bad Request<br>Actual Status	400 Bad Request<br>Response	note must be at most 100 characters<br>Verdict	PASS<br><br><br>Payment Request with Excessive Expiry<br>Field	Result<br>Test ID	9050ea<br>Input	expiresInMinutes = 1441<br>Expected Status	400 Bad Request<br>Actual Status	400 Bad Request<br>Response	expiresInMinutes must be an integer between 5 and 1440<br>Verdict	PASS<br><br>Field	Result<br>Request Name	Send Money - Valid Transaction<br>Test ID	56fb11<br>Sender	Mina<br>Recipient	Bob<br>Amount	1000 poisha<br>Actual Fee	500 poisha<br>Expected Status	201 Created<br>Actual Status	201 Created<br><br>Field	Result<br>Test ID	01e354<br>Input	recipientPhone missing<br>Expected Status	400 Bad Request<br>Actual Status	400 Bad Request<br>Response	recipientPhone, amount and pin are required<br>Verdict	PASS<br><br><br><br>Test Name	Send Money Below Minimum Amount<br>Test ID	a81041<br>Input	amount = 999 poisha<br>Expected Status	400 Bad Request<br>Actual Status	400 Bad Request<br>Response	amount must be at least 1000<br>Verdict	PASS<br><br>Test Name	Send Money to Own Account<br>Test ID	73a116<br>Input	 phone number<br>Expected Status	400 Bad Request<br>Actual Status	400 Bad Request<br>Response	Cannot send money to yourself<br>Verdict	PASS<br><br><br>Test Name	Send Money to Agent Account<br>Test ID	de91aa<br>Request ID	f43a0cfa-bc7f-4f45-856d-7a6395de91aa<br>Recipient	Agent Imran<br>Expected Status	400 Bad Request<br>Actual Status	400 Bad Request<br>Response	Recipient must be a customer account<br>Verdict	PASS<br><br><br>Test Name	Send Money with Long Reference<br>Test ID	182b44<br>Input	Reference over 100 characters<br>Expected Status	400 Bad Request<br>Actual Status	400 Bad Request<br>Response	reference must be at most 100 characters<br>Verdict	PASS<br><br><br>### TC-SM-011: Send Money with Invalid Authentication Token<br>- Expected Status Code: 401<br>- Actual Status Code: 401<br>- Verdict: PASS<br><br><br><br>Verify Send Money Transaction Details<br>- Type: send<br>- Status: completed<br>- Amount: 1000 poisha (10)<br>- Fee: 500 poisha (5)<br>- Total Debit: 1500 poisha (15)<br>- Test ID: 2d6a38<br><br><br>Send Money Exceeding Transaction Limit<br>- Expected Status: 400 Bad Request<br>- Actual Status: 400 Bad Request<br>- Response: Per-transaction limit exceeded<br>- Test ID: 3d14ff<br><br>Submit KYC Application<br>- Actual Status: 201 Created<br> KYC Status: 200 0k<br>- Test ID: 8c5a81<br><br>TC-KYC-002 Verify KYC Submission Status<br>- Expected Status: 200 OK<br>- Actual Status: 200 OK<br>- KYC Status: submitted<br>- Test ID: 3e4e2d<br><br><br>TC-KYC-003  Submit KYC Without Authentication<br>- Expected Status: 401 Unauthorized<br>- Actual Status: 401 Unauthorized<br>- Response: Missing token<br>- Test ID: b35755 <br><br>TC-KYC-004 – Submit KYC with Invalid NID<br>- Expected Status: 400 Bad Request<br>- Actual Status: 400 Bad Request<br>- Response: nidNumber must be 10, 13 or 17 digits<br>- Test ID: b85e98<br><br>C-KYC-005 – Submit KYC with Invalid Date of Birth<br>- Expected Status: 400 Bad Request<br>- Actual Status: 400 Bad Request<br>- Response: dateOfBirth must be a valid date in YYYY-MM-DD format<br>- Test ID: d7d680<br><br><br>TC-KYC-006 – Admin Get All KYC Submissions<br>- Expected Status: 200 OK<br>- Actual Status: 200 OK<br>- KYC Status: submitted<br>- KYC Submission ID: e0951f<br>- Verdict: PASS<br><br><br><br>TC-KYC-007 – Admin Approve KYC<br>- Expected Status: 200 OK<br>- Actual Status: 200 OK<br>- KYC Status: verified<br>- Reviewed At: 2026-12-14T14:52:25.432Z<br>- Test ID: e5b58b<br><br><br>TC-KYC-008 – Verify Customer KYC After Approval<br>- Expected Status: 200 OK<br>- Actual Status: 200 OK<br>- KYC Status: verified<br>- Account Tier: FULL<br>- Test ID: 0e0854<br><br><br>TC-DIS-002 – Create Dispute for Fully Refunded Payment<br>- Expected Status: 409 Conflict<br>- Actual Status: 409 Conflict<br>- Response: Transaction has already been fully refunded<br>- Test ID: c098d6<br><br><br>TC-KYC-011 – Admin Reject Bob KYC<br>- Expected Status: 200 OK<br>- Actual Status: 200 OK<br>- Customer: Bob Rahman<br>- KYC Status: rejected<br>- Rejection Reason: NID photo unreadable<br>- Test ID: 44972e<br><br><br>TC-KYC-012 – Verify Bob Rejected KYC<br>- Expected Status: 200 OK<br>- Actual Status: 200 OK<br>- Customer: Bob Rahman<br>- KYC Status: rejected<br>- Tier: BASIC<br>- Test ID: c46100<br><br><br>Merchant Payment Successful<br>Field	Actual Result<br>Status	201 Created<br>Transaction Type	merchant_payment<br>Transaction ID	4d844430-7158-43f1-88ab-2d6286bffc3e<br>Amount	5,000 poisha (৳50)<br>Merchant Fee	50 poisha<br>Refunded Amount	0<br>Test ID	4d2128<br><br><br>Transaction ID	4d844430-7158-43f1-88ab-2d6286bffc3e<br>Reason	not_received<br>Status	opened<br>Refunded Amount	0<br>Test ID: f36205<br><br><br><br>- Dispute ID: aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd<br>- Transaction ID: 4d844430-7158-43f1-88ab-2d6286bffc3e<br>- Reason: not_received<br>- Status: opened<br>- Refunded Amount: 0<br><br><br><br>Admin Review Dispute<br>Dispute ID	aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd<br>Previous Status	opened<br>Current Status	under_review<br>Refunded Amount	0<br>Request ID	127a3e<br><br><br><br>Dispute ID	aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd<br>Status	refunded<br>Refunded Amount	2000 poisha (৳20)<br>Resolution Note	Partial refund approved<br>Refund Transaction ID	3d1495f9-ce13-4fee-bd02-f8bba4493fda<br>Request ID	c7835af9-565a-48b3-8a13-03dee1514d07<br><br><br><br>Field	Actual Result<br>Dispute ID	aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd<br>Status	refunded<br>Refunded Amount	2000 poisha (৳20)<br>Resolution Note	Partial refund approved<br>Request ID	931fa823-33ab-461c-9d56-1c60816e8336<br>Test ID	168336<br><br><br>Field	Actual Result<br>Transaction ID	3d1495f9-ce13-4fee-bd02-f8bba4493fda<br>Type	refund<br>Status	completed<br>From	Merchant Sabbir<br>To	Customer Mina<br>Refund Amount	2000 poisha (৳20)<br>Fee	0<br>Parent Transaction ID	4d844430-7158-43f1-88ab-2d6286bffc3e<br>Request ID	ecf9c2<br><br><br>Test Case ID: 1fcdcf<br>Test Case Title: Verify Wallet Balance After Partial Refund<br>- Module: Wallet<br>- Method: GET<br>- Endpoint: /wallet<br>- Step<br>  1. Customer token <br>  2. GET /wallet request<br>- Actual Result: API 200 OK<br>- Verdict: PASS<br><br><br>test ID	64b2b6<br>Endpoint	GET /disputes/:id<br>User	Bob<br>Dispute Owner	Mina<br>Expected Status	403<br>Actual Status	403<br>Verdict	PASS<br><br><br>Test ID	c802a1<br>Endpoint	POST /kyc<br>Role	Merchant<br>Expected Status	403<br>Actual Status	403<br>Verdict	PASS<br>Response:<br>Only customer accounts can submit KYC<br><br><br>Test ID	189db3<br>Endpoint	POST /kyc<br>Missing Field	dateOfBirth<br>Expected Status	400<br>Actual Status	400<br>Verdict	PASS<br>Response:<br>fullName, nidNumber and dateOfBirth are required<br><br><br>KYC Under-18 Validation<br>Test ID	4866ca<br>Endpoint	POST /kyc<br>Date of Birth	2015-05-20<br>Expected Status	400<br>Actual Status	400<br>Verdict	PASS<br>Response: You must be at least 18 years old<br><br><br><br>Duplicate NID Validation<br>Test ID	34b677<br>Endpoint	POST /kyc<br>Expected Status	409<br>Actual Status	409<br>Verdict	PASS<br><br><br><br>Test ID	54f9ec<br>Endpoint	POST /kyc<br>Expected Status	409<br>Actual Status	409<br>Verdict	PASS<br>Response: KYC is already verified<br><br><br>Test ID	34509f<br>Endpoint	POST /kyc<br>Expected Status	400<br>Actual Status	400<br>Verdict	PASS<br>Response:<br>You must be at least 18 years old<br><br><br>Change PIN With Invalid New PIN<br>Field	Result<br>Test ID	5723cd<br>Endpoint	POST /me/pin<br>Expected Status	400<br>Actual Status	400<br>Verdict	PASS<br>Response: PIN must be exactly 5 digits<br><br>Change PIN With Missing Fields<br>Test ID	1f5f20<br>Endpoint	POST /me/pin<br>Expected Status	400<br>Actual Status	400<br>Verdict	PASS<br><br><br>Change PIN Same as Current PIN<br>Test ID	00705a<br>Endpoint	POST /me/pin<br>Expected Status	400<br>Actual Status	400<br>Verdict	PASS<br>Response: New PIN must be different from the current PIN | 404 | 404 | PASS |

---

## 3. Defect Reports

All content from the supplied defect report is represented in the table below. Original defect identifiers, test IDs, Request IDs, severity wording, steps, expected/actual results, and evidence are retained.

| Defect ID | Title / Recorded Item | Severity | Test Case No. | Original Details, Steps, Expected and Actual Results, Evidence |
|---|---|---|---|---|
|  | Test Case 10: Register Customer with Short Password |  |  | Test Case 10: Register Customer with Short Password |
|  | test ID: 7fc035 |  |  | test ID: 7fc035<br>Short Title: Registration with Password Below Minimum Length<br>Pre-condition: Valid Base URL and API key are configured in Postman.<br>Steps: Send a POST request to `/auth/register` with a 5-character password.<br>Expected Status Code: 400 Bad Request<br>Actual Status Code: 201 Created<br>Expected Result: The API should reject the registration request because the password contains fewer than 6 characters.<br>Actual Result: The API successfully created a customer account with a 5-character password.<br>Verdict: Fail |
|  | Test Case 11: Registration with Invalid Phone Number |  |  | Test Case 11: Registration with Invalid Phone Number |
|  | Test ID: 5ea447 |  |  | Test ID: 5ea447<br>Short Title: Register Customer with Invalid Phone Number<br>Pre-conditions: Valid Base URL and STQA API key are configured in Postman.<br>Steps:<br>  1. Open the `10 - Register Customer (Invalid Phone)` request.<br>  2. Select `POST /auth/register`.<br>  3. Provide valid name, unique email, password, and PIN.<br>  4. Enter an invalid phone number: `02123456789`.<br>  5. Set the role to `customer`.<br>  6. Send the request. |
|  | Expected Status Code: 400 Bad Request |  |  | Expected Status Code: 400 Bad Request<br>Actual Status Code: 201 Created<br>Expected Result: The API should reject the registration request because the phone number does not follow the documented Bangladeshi mobile number format.<br>Actual Result: The API accepted the invalid phone number and returned `201 Created`, indicating successful customer registration.<br>Verdict: Fail |
| bb796 | ### Defect ID: bb796 |  |  | ### Defect ID: bb796 |
|  | Unauthorized Merchant Can View Another User's Transaction |  | 44 | Title:Unauthorized Merchant Can View Another User's Transaction<br>Steps to Reproduce:<br>1. Login using a Merchant account.<br>2. Save the merchant token.<br>3. Send a GET request to `/transactions/1ce520c1-906f-4c61-ac82-203fc0a1bf2a`.<br>4. Check the response status and transaction details.<br>Expected Result:<br>The API should return `403 Forbidden` because the merchant is neither the sender nor the receiver of the transaction.<br>Actual Result:<br>The API returned `200 OK` and exposed the transaction details, including transaction type, amount, sender ID, receiver ID, and timeline.<br>Related Test Case: 44<br>Verdict:FAIL |
|  | Unauthorized Timeline Access |  | 45 | Unauthorized Timeline Access<br>Affected Endpoint:`GET /transactions/:id/timeline`<br>Expected Result:The API should return `403 Forbidden` when an unauthorized user requests another user's transaction timeline.<br>Actual Result: The API returned `200 OK` and exposed the transaction timeline, including event, actor ID, actor role, and timestamp.<br>Related Test Case: 45<br>Verdict:FAIL |
| 73b1fe | Internal Server Error When Customer Requests Transaction Timeline |  |  | Defect ID: 73b1fe<br>Title:Internal Server Error When Customer Requests Transaction Timeline<br>Affected Endpoint:`GET /transactions/:id/timeline`<br>Steps to Reproduce:<br>1. Login using the Customer account that received the transaction.<br>2. Send a GET request to `/transactions/1ce520c1-906f-4c61-ac82-203fc0a1bf2a/timeline`.<br>3. Check the response.<br>Expected Result:<br>The API should return `200 OK` with the transaction timeline.<br>Actual Result:<br>The API returned `500 Internal Server Error`.<br>Verdict:FAIL |
| 23bfdf | Internal Server Error for Invalid Wallet Statement Filter Field | Medium | 50 | Defect ID: 23bfdf<br>Title: Internal Server Error for Invalid Wallet Statement Filter Field<br>Severity: Medium<br>Affected Endpoint:`GET /wallet/statement`<br>Steps to Reproduce:<br>1. Login using a valid Customer account.<br>2. Send a GET request to `/wallet/statement`.<br>3. Set `filter_field=invalidField`.<br>4. Set `filter_value=test`.<br>5. Check the response.<br>Expected Result:<br>The API should return `400 Bad Request` for an invalid filter field.<br>Actual Result:<br>The API returned `500 Internal Server Error`.<br>Related Test Case:50<br>Verdict:FAIL |
|  | Request	72 - Get Transactions (Invalid Filter Field) |  |  | Request	72 - Get Transactions (Invalid Filter Field)<br>Expected Status	400<br>Actual Status	500<br>Expected	Invalid filter field error<br>Actual	Internal server error<br>Request ID	e09f42e0-2fd0-4e3b-b51b-d52ee5856540<br>Test Case ID 	856540<br>Test Results	1/2 Passed<br>Verdict	FAIL |
|  | Request	76 - Get Transaction by ID (Merchant Account) |  |  | Request	76 - Get Transaction by ID (Merchant Account)<br>Expected Status	403<br>Actual Status	200 OK<br>Expected	Permission denied<br>Actual	Transaction details returned<br>Ledger Entries	Empty array<br>Timeline	1 event<br>Request ID	156b60e8-534c-4b21-8acf-569589d6f292<br>Test Case ID  d6f292<br>Test Results	0/2 |
|  | Request	79 - Get Transaction Timeline (Merchant Account) |  |  | Request	79 - Get Transaction Timeline (Merchant Account)<br>Expected Status	403<br>Actual Status	200 OK<br>Actual Response	Timeline returned<br>Test Results	0/2<br>Verdict	FAIL |
|  | Request	88 - Get Transactions (Admin Account, Invalid Filter Field) |  |  | Request	88 - Get Transactions (Admin Account, Invalid Filter Field)<br>Expected Status	400<br>Actual Status	500<br>Actual Error	Internal server error<br>Request ID	1e3721ad-ca43-469d-96c6-436d52c73298<br>Test Case ID 	c73298<br>Test Results	1/2 Passed<br>Verdict	FAIL |
|  | Request	93 - Get Transactions (Agent Account, Invalid Filter Field) |  |  | Request	93 - Get Transactions (Agent Account, Invalid Filter Field)<br>Expected Status	400<br>Actual Status	500<br>Actual Error	Internal server error<br>Request ID	09093b32-a9f0-4586-ab75-fd9b4fcebaa2<br>Test Case ID 	cebaa2<br>Test Results	1/2 Passed<br>Verdict	FAIL |
|  | Request	100 - Get Transactions (Merchant Account, Invalid Filter Field) |  |  | Request	100 - Get Transactions (Merchant Account, Invalid Filter Field)<br>Expected Status	400<br>Actual Status	500<br>Actual Error	Internal server error<br>Request ID	b89d9e02-0d35-4698-9132-b2d08c752494<br>Test Case ID 	752494<br>Test Results	1/2 Passed<br>Verdict	FAIL |
|  | Request	105 - Get Transaction by ID (Unauthorized Merchant Access) |  |  | Request	105 - Get Transaction by ID (Unauthorized Merchant Access)<br>Expected Status	403<br>Actual Status	200 OK<br>Expected Result	Access denied<br>Actual Result	Transaction details returned<br>Request ID	9c738e87-6a8e-4de8-9323-151106268dc8<br>Test Case ID 	268dc8<br>Test Results	0/2 Passed<br>Verdict	FAIL |
|  | Request	109 - Get Transaction Timeline (Unauthorized Merchant Access) |  |  | Request	109 - Get Transaction Timeline (Unauthorized Merchant Access)<br>Expected Status	403<br>Actual Status	200 OK<br>Actual Result	Transaction Timeline returned<br>Test Results	0/2 Passed<br>Verdict	FAIL |
|  | - Test Case ID: 3b3ccf |  |  | - Test Case ID: 3b3ccf<br>- Defect Title: Cash-out API returns 500 for zero amount.<br>- Severity: Medium<br>- Expected: 400 Bad Request<br>- Actual: 500 Internal Server Error |
|  | Cash-out (Negative Amount) |  | 722a3da | Cash-out (Negative Amount)<br>Test Case ID: 722a3da |
|  | Duplicate Cash-out Transaction Created When Reusing the Same Idempotency-Key |  | dd87c5 | Title: Duplicate Cash-out Transaction Created When Reusing the Same Idempotency-Key<br>Test Case ID: dd87c5<br>Request ID: 6a788d45-b3c6-48f9-b4ca-28b774dd87c5<br>Steps to Reproduce:<br>1. Login as a customer.<br>2. Send a valid Cash-out request using Idempotency-Key cashout-customer-002.<br>3. Note the original transaction ID.<br>4. Send the same request again using the same Idempotency-Key.<br>5. Observe the response and ledger entries.<br>Expected Result: The API should return the original transaction response without creating another transaction or deducting additional money.<br>Actual Result: The API created a new Cash-out transaction with a different transaction ID and deducted the amount and fee again.<br>Verdict: FAIL |
|  | Duplicate Cash-out Transaction Created When Reusing the Same Idempotency-Key | High | dd87c5 | DEF-06: Duplicate Cash-out Transaction Created<br>Severity: High<br>Test Case No.: dd87c5<br>Title: Duplicate Cash-out Transaction Created When Reusing the Same Idempotency-Key<br>Steps to Reproduce:<br>1. Login as a customer.<br>2. Send a valid Cash-out request with Idempotency-Key `cashout-customer-002`.<br>3. Note the original transaction ID.<br>4. Send the same request again using the same Idempotency-Key.<br>5. Compare the response and wallet ledger entries.<br>*Expected:<br>The API should return the original transaction response. No additional transaction or wallet deduction should occur.<br>Actual:<br>The API created a new transaction with ID `94906c18-d0d1-4ee2-8287-a2f70d2c14d2` instead of returning the original transaction ID `bf2131c1-7493-4794-9c0b-d57f10174de5`.<br>An additional 10,000 poisha cash-out amount and 1,000 poisha fee were deducted from the customer wallet.<br>Verdict: FAIL |
|  | Test Case ID: a33423 |  | a33423 | Test Case ID: a33423<br>Test Title: Get Payment Requests with Invalid Filter Field<br>Expected Status: 400<br>Actual Status: 500<br>Actual Result: Internal server error<br>Verdict: FAIL |
|  | ### Test Case: Get Payment Requests Filtered by Status |  |  | ### Test Case: Get Payment Requests Filtered by Status<br>- Pre-condition: Customer is authenticated.<br>- Steps: Send GET request to `/payment-requests?filter_field=status&filter_value=pending`.<br>- Expected Status Code: 200<br>- Actual Status Code: 200 <br>- Actual Result: Payment request with pending status was returned.<br>- Verdict: PASS |
|  | create Payment Request with Invalid Amount |  |  | create Payment Request with Invalid Amount<br>Test ID	9d1f9e<br>Input	amount = 0<br>Expected	400 Bad Request<br>Actual	500 Internal Server Error<br>Verdict	FAIL |
|  | Create Payment Request with Negative Amount |  |  | Create Payment Request with Negative Amount<br>Test ID	3b2c5a<br>Input	amount = -1000<br>Expected	400 Bad Request<br>Actual	500 Internal Server Error<br>Verdict	FAIL |
|  | Test Name	Send Money with Zero Amount |  |  | Test Name	Send Money with Zero Amount<br>Test ID	282e68<br>Input	amount = 0<br>Expected	400 Bad Request<br>Actual	500 Internal Server Error<br>Verdict	FAIL |
|  | Test Name	Send Money with Negative Amount |  |  | Test Name	Send Money with Negative Amount<br>Test ID	875c6b<br>Input	amount = -1000<br>Expected	400 Bad Request<br>Actual	500 Internal Server Error<br>Verdict	FAIL |
| DEF-SM | Send Money Idempotency Failure |  |  | ### DEF-SM: Send Money Idempotency Failure<br>- Severity: High<br>- Test Case:caf97e<br>- Expected Result: Repeated requests with the same Idempotency-Key should return the original transaction without creating a duplicate.<br>- Actual Result: A new transaction was created with a different transaction ID, causing duplicate money movement. |
|  | Wallet Balance Does Not Match Latest Ledger Balance After Partial Refund |  |  | Defect Title: Wallet Balance Does Not Match Latest Ledger Balance After Partial Refund<br>Field	Details<br>Module	Wallet / Wallet Statement<br>Severity	High (proposed)<br>Related Test Cases	Request 26 and Request 27<br>Wallet API Balance	71450 poisha<br>Statement Ledger Balance	69450 poisha<br>Difference	2000 poisha<br>Evidence:<br>- Wallet requestId: a08ffe24-cd82-4d4a-89d3-3962e91fcdcf<br>- Refund transaction ID: 3d1495f9-ce13-4fee-bd02-f8bba4493fda<br>- Refund ledger entry ID: a2ea58a7-888a-4c17-a9ca-07275f1b9cb2 |
| DEF-WAL-01 | Defect ID: DEF-WAL-01 |  |  | Defect ID: DEF-WAL-01 |
|  | Wallet Balance Does Not Match Latest Ledger Balance After Partial Refund |  |  | Title: Wallet Balance Does Not Match Latest Ledger Balance After Partial Refund<br>- Severity: High (proposed)<br>- Module: Wallet / Wallet Statement<br>- Expected: Wallet balance and latest ledger balance are same<br>- Actual: Wallet balance 71450, but ledger balance 69450।<br>- Difference: 2000 poisha।<br>- Recheck Result: Issue reproduced.<br>Evidence:<br>- First wallet request: a08ffe24-cd82-4d4a-89d3-3962e91fcdcf<br>- Recheck wallet request: a90de4c0-b290-482a-81ba-74b46f9e9995<br>- Refund transaction: 3d1495f9-ce13-4fee-bd02-f8bba4493fda<br>- Ledger entry: a2ea58a7-888a-4c17-a9ca-07275f1b9cb2 |
|  | Field	Result |  |  | Field	Result<br>Expected Status	409<br>Actual Status	200<br>Previous Status	refunded<br>Current Status	rejected<br>Refunded Amount	2000<br>Request ID	5726848a-745e-4652-b190-d18a73833bc5<br>Test ID	38a33bc5 |
| DEF-01 | Dispute Can Be Rejected After It Has Already Been Refunded |  |  | ### DEF-01: Dispute Can Be Rejected After It Has Already Been Refunded |
|  | **Module:** Disputes |  |  | **Module:** Disputes  <br>**Endpoint:** `POST /admin/disputes/:id/resolve`  <br>**Severity:** High (Proposed)  <br>**Test Case ID:** `833bc5` |
|  | **Precondition:** |  |  | **Precondition:**<br>- A customer dispute was successfully created.<br>- Admin moved the dispute from `opened` to `under_review`.<br>- Admin successfully resolved the dispute with a partial refund. |
|  | **Steps to Reproduce:** |  |  | **Steps to Reproduce:**<br>1. Create a dispute for a completed merchant payment.<br>2. Admin reviews the dispute.<br>3. Admin resolves it using `decision: "refund"` with amount `2000`.<br>4. Verify that the dispute status becomes `refunded`.<br>5. Send another resolve request for the same dispute using `decision: "reject"`. |
|  | **Expected Result:** |  |  | **Expected Result:** |
|  | The API should reject the second resolution attempt with `409 Conflict`, because the dispute has already reached a final state (`refunded`). |  |  | The API should reject the second resolution attempt with `409 Conflict`, because the dispute has already reached a final state (`refunded`). |
|  | **Actual Result:** |  |  | **Actual Result:** |
|  | The API returned `200 OK` and changed the dispute status from `refunded` to `rejected`. |  |  | The API returned `200 OK` and changed the dispute status from `refunded` to `rejected`. |
|  | The refunded amount remained `2000` poisha. |  |  | The refunded amount remained `2000` poisha. |
|  | **Evidence:** |  |  | **Evidence:**<br>- Dispute ID: `aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd`<br>- Refund Transaction ID: `3d1495f9-ce13-4fee-bd02-f8bba4493fda`<br>- Reject Request ID: `5726848a-745e-4652-b190-d18a73833bc5`<br>- Test Case ID: `833bc5` |
|  | **Verdict:** FAIL |  |  | **Verdict:** FAIL |
|  | **Impact:** A dispute that has already been financially resolved can be assigned a conflicting final status. This may create inconsistency between dispute recor |  |  | **Impact:** A dispute that has already been financially resolved can be assigned a conflicting final status. This may create inconsistency between dispute records and refund records. |
| OBS-02 | Intermittent 500 Internal Server Error When Retrieving a Rejected Dispute |  |  | ### OBS-02: Intermittent 500 Internal Server Error When Retrieving a Rejected Dispute |
|  | **Module:** Disputes |  |  | **Module:** Disputes  <br>**Endpoint:** `GET /disputes/:id`  <br>**Severity:** Not Assigned — Requires Further Investigation  <br>**Test Case ID:** `bdce2e` |
|  | **Precondition:** |  |  | **Precondition:**<br>- A dispute was created and successfully refunded.<br>- The same dispute was subsequently changed to `rejected` by another admin resolution request. |
|  | **Steps to Reproduce:** |  |  | **Steps to Reproduce:**<br>1. Open the dispute details using the customer's token.<br>2. Observe the API response.<br>3. Retry the same GET request with the same URL and authorization. |
|  | **Expected Result:** |  |  | **Expected Result:** |
|  | The API should return `200 OK` with the current dispute details and status. |  |  | The API should return `200 OK` with the current dispute details and status. |
|  | **Actual Result:** |  |  | **Actual Result:** |
|  | - First attempt returned `500 Internal Server Error`. |  |  | - First attempt returned `500 Internal Server Error`.<br>- Error message: `Internal server error`.<br>- Retry returned `200 OK`.<br>- The returned dispute status was `rejected`. |
|  | **Evidence:** |  |  | **Evidence:**<br>- Dispute ID: `aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd`<br>- First Request ID: `bc549996-0a5d-4aac-b371-741339bdce2e`<br>- Test Case ID: `bdce2e`<br>- Retry Result: `200 OK` |
|  | **Verdict:** Inconclusive — Intermittent error observed. |  |  | **Verdict:** Inconclusive — Intermittent error observed. |
|  | **Impact:** The API temporarily failed to retrieve an existing dispute. Further repeated testing and server-side log investigation are needed before classifying |  |  | **Impact:** The API temporarily failed to retrieve an existing dispute. Further repeated testing and server-side log investigation are needed before classifying this as a confirmed defect. |
|  | **Note:** Keep this observation separate from DEF-01. The retry succeeded, so a persistent GET failure has not been established. |  |  | **Note:** Keep this observation separate from DEF-01. The retry succeeded, so a persistent GET failure has not been established. |

---

## End of Report
