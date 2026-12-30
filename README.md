# Restful-booker API tests (Postman)

## What this is
This is a Postman collection that shows how I test a REST API: login, CRUD, PUT vs PATCH, and boundary values. The practice uses the Restful-booker public API on https://restful-booker.herokuapp.com.

## What I tested
- Login: valid and invalid credentials, token saved for later requests
- Create booking (POST): valid data, missing data, wrong data types
- Get booking (GET): by id, with a filter, with an id that does not exist
- Update booking (PUT and PATCH): basic auth and token, full and partial update
- Authorization on update: no login, wrong password, wrong token (all answered 403)
- Delete booking (DELETE): delete, then get the deleted booking
- Boundary values: price 0, negative, very large and text; checkout before checkin
- Security check : read without login, delete without token, and en extra property on create.
- Postman environment: base_url kept in an environment, not in the collection


## Findings (see Notes)
 Full report for the three bugs : [bug-reports.md](bug-reports.md)
- [Observation] Login with a wrong password returns 200 with a "reason" message and no token. Expected: 401. Check request "Create token - wrong password" for detail.
- [Observation] Create booking without lastname returns 500. Expected: 400. Check request "Create booking - missing lastname" for detail.
- [Observation] Wrong method on /booking/{id} returns 404. Expected: 405. This finding can be checked by opening request "Get booking by id" and changing the method from GET to POST.
- [Observation] PATCH on a booking that does not exist returns 405. Expected: 404. This finding can be checked by opening request "Update booking" and edit the {id} parameter with an id that cannot exist, such as 999999, and run the request.
- [Observation] Delete booking returns 201. Expected: 200 or 204. Check request "Delete booking" for detail.
- [Observation] Health check /ping returns 201 and body says "Created". Expected: 200. Check request "Health check" for detail.
- [Observation] Update without login, or with a wrong password returns 403 with refused text. Expected: 401 is more usual for a missing login. Check request "Update booking - no auth" and "Update booking - wrong password" for detail.
- [Observation] Update with a wrong token (Cookie header) returns 403 with refused text. Expected: 401 is more usual for an invalid token. Check request "Update booking - wrong token" for detail.
- Boundary tests on Create booking
  - [Question] Price 0 was accepted (200, stored as 0). Question for the implementation on the restful-booker public API: is a free booking allowed?
  - [Bug] Price -1 was accepted (200, stored as -1). Bug : a negative price should be refused with 400.
  - [Question] Price 999999999999 was accepted (200). Question for the implementation on the restful-booker public API: is there a maximum price?
  - [Bug] Price as text ("abc") was accepted (200), and totalprice came back as null. Bug found : a wrong type should be refused with 400, and the data was silently lost.
  - [Bug] Checkout before checkin (checkin 2026-12-10, checkout 2026-12-01) was accepted (200). Bug found : nothing checks that checkout comes after checkin.
  - The same three problems (negative price, text price, checkout before checkin) also occur on "Update booking" (PATCH) and "Update booking - full (PUT)"
- Security test
  - [Question] GET /booking and GET /booking/{id} work without login (200) and show firstname, so anyone can list the IDs and read the bookings. Question: is public read intended? The API has no user accounts, so a true BOLA test is not possible.
  - [Observation] DELETE without a token is refused with 403 and the booking stays. Same observation as the update tests (401 is more usual for a missing login), and the protection itself works.
  - [Observation] an extra property (“role”: “admin”) on Create booking is accepted (200) but is not shown in the response, so the API seems to ignore unknown fields.  

## Notes
- The tests assert the actual behaviour of the API, so the Collection Runner stays green even where a finding says the API is wrong. The expected behaviour for each finding is written in Findings.
- The API has no written specification. "Expected" means the usual REST convention or common sense, not a documented requirement.
- The username and password in the requests are the public practice credentials from the API's documentation.
- The shared data resets every few minutes, so a booking can disappear between requests. The collection chains its requests and is meant to be run in one go.
- A one-off ENOTFOUND network error appeared once and went away by itself. It was a temporary connection problem, not an API bug.

## How to run
1. Import the collection (Restful-booker.postman_collection.json) and environment (Restful-booker public.postman_environment.json) to the Postman application.
2. Select the environment and make sure it shows "Restful-booker public".
3. Open the collection runner.
4. Ensure that the Environment is "Restful-booker public" and all 26 requests selected.
4. Click "Start run".

## Tools
- Postman
- Restful-booker public practice API: https://restful-booker.herokuapp.com
