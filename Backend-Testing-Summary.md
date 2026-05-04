# Backend Testing Summary

This page explains the backend testing work I completed for the NourishWell / GoodFood backend. I added these tests to check that the main backend features work, protected routes are not open to the wrong users, and invalid requests return proper errors instead of crashing.

The module brief expects testing evidence, including automated tests, CI/CD, and security testing. I used this page to collect the main evidence in one place.

---

## 1. Testing Strategy

I used two main types of backend tests:

- integration tests
- unit tests

The integration tests use Spring Boot and MockMvc. These tests send requests to the backend routes and check the response status and JSON data. I used these because they test the API in a similar way to how the frontend would use it.

The unit tests check smaller pieces of logic without needing to test the whole API route. I used these for areas such as JWT logic, password validation, request validation, and nutrition calculations.

My main testing goals were:

- check that the main backend features work
- check that protected routes reject unauthenticated users
- check that users cannot access another user's data
- check invalid inputs and error responses
- test important business logic in the service layer
- measure coverage using JaCoCo
- make sure tests run through GitHub Actions

---

## 2. Test Command

The full backend test suite can be run with:

```bash
cd backend/goodfood
./gradlew clean test jacocoTestReport
```

This command runs all backend tests and creates the JaCoCo coverage report.

---

## 3. Coverage Summary

JaCoCo was added to give measurable evidence of test coverage.

Final backend coverage:

- Line coverage: 80.68%
- Branch coverage: 47.56%
- Method coverage: 70.86%
- Class coverage: 80.80%

I also added more detailed unit tests for `NutritionService`, because this service contains a lot of calculation and conditional logic.

`NutritionService` coverage:

- Line coverage: 95.40%
- Branch coverage: 69.35%
- Method coverage: 100.00%
- Class coverage: 100.00%

The overall branch coverage is lower than the line coverage because not every rare conditional path is tested. I still improved it by adding extra error-path tests, client access-control tests, and service-level unit tests.

---

## 4. Main Tested Areas

The backend tests cover these areas:

- authentication and login/register behaviour
- JWT token generation and validation
- password validation
- protected route access
- request validation
- client binding and unbinding
- client diary access
- diary entries
- exercise entries
- recipes and recipe search
- favourites
- comments
- ratings
- plans
- appointments
- messages
- notifications
- nutrition endpoints
- nutrition service calculations
- forbidden-access and error-path cases

---

## 5. Integration Tests

The integration tests check the backend through real API routes using MockMvc.

Examples of tested flows include:

- registering and logging in users
- calling protected routes with and without JWT tokens
- creating and reading diary entries
- managing favourites, comments, and ratings
- creating plans and appointments
- sending messages between assigned clients and professionals
- listing, reading, and deleting notifications
- getting nutrition summary, feedback, trends, and daily status
- blocking users from accessing data they should not access

These tests are useful because they test the backend from the API level, not just from isolated functions. This gives better confidence that the frontend can call the backend correctly.

---

## 6. Unit Tests

I added unit tests for logic that is easier to test separately.

The unit tests cover:

- JWT service behaviour
- password validation rules
- request validation rules
- nutrition summary calculations
- nutrition feedback messages
- nutrition trend generation
- daily nutrition status logic
- missing nutrition data
- invalid `days` values in nutrition feedback and trends

The `NutritionServiceUnitTest` file is important because nutrition logic has many branches. Testing it directly made the service easier to check and improved the service-layer coverage.

---

## 7. Security and Error-Path Testing

I added tests for security and error cases because the backend stores health and nutrition data.

These tests check that:

- unauthenticated users are rejected from protected routes
- subscribers cannot use professional-only routes
- professionals can only access their assigned clients
- users cannot access other users' messages or notifications
- invalid request data returns client error responses
- invalid date ranges return error responses
- invalid nutrition parameters return `400 Bad Request`

This is important because users should only be able to access their own data or data they are allowed to see.

---

## 8. CI/CD Evidence

GitHub Actions runs the backend tests automatically when code is pushed.

The latest workflow runs on the `main` branch passed successfully. This shows that the test suite works in the GitHub environment, not only on my local machine.

Evidence to include in the portfolio:

- GitHub Actions passing screenshot
- latest workflow run details
- JaCoCo coverage report
- backend test report
- this Wiki page
- `backend/goodfood/TESTING.md`

---

## 9. Why These Tests Help

These tests help because they check the main user flows and backend features.

They also check error cases, such as invalid input and forbidden access. This makes the backend safer because users should not be able to read or change data that does not belong to them.

The tests also make future changes safer. If someone changes the backend later and breaks an API route or service calculation, the automated tests can show the problem quickly.

The coverage report is also useful because it gives clear numbers instead of only saying that tests were written.

---

## 10. Known Limitations

The testing has improved, but it is not perfect.

Current limitations:

- branch coverage is still lower than line coverage
- some rare edge cases are not fully tested
- some repository and database edge cases are not tested in detail
- WebSocket behaviour is not tested as much as the main REST API
- frontend end-to-end tests are separate from the backend tests

These could be improved in future work, but the current tests cover the main backend behaviour, access-control rules, and important service logic.

---

## 11. Contribution Note

This backend testing work was mainly completed by Chin Pang Chan. It included adding controller tests, error-path tests, client and client diary access-control tests, nutrition endpoint tests, and `NutritionService` unit tests.