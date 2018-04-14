# Testing concept
## Code structure
The product is separated in two parts, a Backend and a Frontend. Test them individually
## Code review
During development the frontend and backend teams do code reviews to ensure the quality of the code and make testing easier.
## Integration test
The backend code has to be tested properly. The main purpose of the backend is to deal with the data and send the data via API to the frontend.
* Upload excel file and store it in database - black box testing
* Provide data for frontend - test API by unit test
## Installation test
Before we transfer the product to the customer we test the installation. This test is not critical but may save us some trouble after the project is finished. Make checklist.
## GUI test
* Check the incoming data from the backend
* Testing objects of frontend and their interactions
## Usability test
This product is focused on the frontend part. The usability test will be constructed to ensure that the webapp can be used without a manual. The target group are politicians, employees of insurance companies and every person who's insterested in hospital data. Basically the user stories will build the usability test (only frontend).
## Functional test
Is part of the customer meetings. The customer is not set on fix idea but lets us implement his ideas by best practice. Based on requirements
## Not needed and why
* Unit test - not complex program or methods
* Database test - just store and read (mongoose orm mongodb)
* Stress test - not expected more than 100 persons per day
* Acceptance test - not required / covered by functional test