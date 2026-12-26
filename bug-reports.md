'''Title: [Create Booking] Request with negative price body (for example "-1") is accepted
Environment: Restful-booker public API, Postman 12.40.3, date 2026-12-26
Severity / Priority: [High] / [High] - the logic if this request could mean the business pays the customer
Precondition: None
Steps to reproduce:
1. In Postman, open the request "Create booking - price negative" (POST /booking)
2. Check that the request body contains totalprice with negative value such as "totalprice": -1.
3. Send the request
Expected result: The request declined with 400 status and a message that totalprice must be a positive number
Actual result: The request is accepted with 200 status
Reproducibility: 2 out of 2 (100% occurrence)
Evidence: request "Create booking - price negative" in the collection; status 200 in the response  
Impact: The order accepted with negative price and the order registered as successful by the system (200 status)
Notes: 
1. There is no written specification, so the expected outcome is tested based on REST convention. 
2. Also reproducible with 'Update booking' (PATCH) and 'Update booking - full (PUT)"'''
---
'''Title: [Create booking] Text value in totalprice ("abc") is accepted and saved as null
Environment: Restful-booker public API, Postman 12.40.3, date 2026-12-26
Severity / Priority: [High] / [High] - the data is not valid for the specific parameter and it makes the order invalid by default.
Precondition: None
Steps to reproduce:
1. In Postman, open the request "Create booking - price text" (POST /booking)
2. Check that the request body contains totalprice with text price value such as "totalprice": "abc".
3. Send the request
Expected result: The request is not accepted with 400 status and a message that totalprice must be a number.
Actual result: The request is accepted with 200 status and the response shows "totalprice": null.
Reproducibility: 2 out of 2 (100% occurrence)
Evidence: request "Create booking - price text" in the collection; status 200 in the response  
Impact: the booking is created, the price is silently lost, and the client is told the request succeeded.
Notes: 
1. There is no written specification, so the expected outcome is tested based on REST convention. 
2. Also reproducible with 'Update booking' (PATCH) and 'Update booking - full (PUT)"'''
---
'''Title: [Create Booking] Request with checkout date before checkin date data is accepted
Environment: Restful-booker public API, Postman 12.40.3, date 2026-12-26
Severity / Priority: [Medium] / [Medium] - the issue is related to impossible date parameter in the request but this does not affect the core parameter that affect finance or the core sales feature.
Precondition: None
Steps to reproduce:
1. In Postman, open the request "Create booking - checkout before checkin" (POST /booking)
2. Check that the request body contains checkout date ("checkout": "2026-12-01") that is earlier than the checkin date ("checkin": "2026-12-10")
3. Send the request
Expected result: The request is not accepted with 400 status and a message that checkout must be after checkin
Actual result: The request is accepted with 200 status
Reproducibility: 2 out of 2 (100% occurrence)
Evidence: request "Create booking - checkout before checkin" in the collection; status 200 in the response  
Impact: The order accepted with checkout date earlier than the checkin date and the order registered as successful by the system (200 status)
Notes: 
1. There is no written specification, so the expected outcome is tested based on REST convention. 
2. Also reproducible with 'Update booking' (PATCH) and 'Update booking - full (PUT)"'''
