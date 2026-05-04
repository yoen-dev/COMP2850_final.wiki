# Backend Testing Summary

This page explains the backend testing work I contributed to and expanded for the NourishWell / GoodFood backend.

I mainly worked on expanding the backend tests, improving coverage, and organising the testing evidence. This was important because the project needed clear evidence that the main API features work, protected routes are secure, and the test suite can run automatically in GitHub Actions.

---

## 1. What I contributed

My main backend testing contribution included:

- expanding backend unit and integration tests
- adding GitHub Actions workflow evidence
- adding controller tests for important API routes
- adding tests for security and forbidden access
- adding error-path tests for invalid requests
- adding client and client diary branch coverage tests
- adding nutrition controller tests
- adding `NutritionService` unit tests
- updating backend testing documentation
- checking coverage with JaCoCo

This helped make the backend easier to check and safer to change.

---

## 2. Testing approach

I used two main types of tests:

- integration tests
- unit tests

The integration tests use Spring Boot and MockMvc. These tests send requests to the backend routes and check the returned status codes and JSON responses. This is useful because it tests the backend in a similar way to how the frontend would call the API.

The unit tests check smaller parts of logic directly. I used unit tests for things like JWT behaviour, password validation, request validation, and nutrition calculations.

I used both because integration tests are better for checking full API behaviour, while unit tests are better for checking detailed logic.

---

## 3. Main test command

The backend tests can be run with:

```bash
cd backend/goodfood
./gradlew clean test jacocoTestReport
```

This runs the backend test suite and generates the JaCoCo coverage report.

The local reports are created here:

```text
build/reports/tests/test/index.html
build/reports/jacoco/test/html/index.html
build/reports/jacoco/test/jacocoTestReport.xml
```

---

## 4. Final coverage result

JaCoCo was used to measure backend test coverage.

Final backend coverage:

| Metric | Result | Meaning |
|---|---:|---|
| Line coverage | 80.68% | Most backend source lines are executed by tests. |
| Branch coverage | 47.56% | Many conditions, role checks, and error paths are tested. |
| Method coverage | 70.86% | Many backend methods are used by tests. |
| Class coverage | 80.80% | Most backend classes are included in the test suite. |

The branch coverage is lower than the line coverage because some rare paths and edge cases are not fully covered. However, I improved it by adding extra error-path tests, access-control tests, and service-level unit tests.

---

## 5. NutritionService testing

One of the most useful improvements was testing `NutritionService` directly.

This service contains a lot of business logic, including:

- nutrition summary calculation
- feedback messages
- nutrition trends
- daily nutrition status
- guide lookup
- invalid day-count handling
- unmatched food handling

Final `NutritionService` coverage:

| Metric | Result |
|---|---:|
| Line coverage | 95.40% |
| Branch coverage | 69.35% |
| Method coverage | 100.00% |
| Class coverage | 100.00% |

This is important because `NutritionService` is one of the main service-layer classes in the backend. Testing it directly gives stronger evidence than only testing the controller endpoints.

---

## 6. Coverage improvement stages

The coverage improved gradually as more tests were added.

| Stage | Line Coverage | Branch Coverage | Comment |
|---|---:|---:|---|
| After earlier controller tests | 52.88% | 20.77% | Initial measurable backend test evidence. |
| After messages and notifications tests | 59.75% | 26.79% | Added role-based messaging and notification coverage. |
| After nutrition controller tests | 64.82% | 29.49% | Expanded nutrition API endpoint coverage. |
| After client and error-path branch tests | 74.88% | 39.10% | Improved invalid input, forbidden access, and client diary branch coverage. |
| After NutritionService unit tests | 80.68% | 47.56% | Added stronger service-layer logic coverage. |

This shows that the testing was built up across multiple steps, not just added once at the end.

---

## 7. Areas covered by the tests

The overall backend test suite covers these areas:

- authentication and login/register behaviour
- JWT generation and validation
- password validation
- protected endpoint access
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
- forbidden-access cases
- invalid request and error-path cases

These are the main backend areas that support the application.

---

## 8. Why the tests are useful

These tests are useful because they check both normal behaviour and error behaviour.

For normal behaviour, they check that the main API routes work, such as diary, recipes, messages, notifications, plans, appointments, and nutrition.

For security behaviour, they check that users cannot access routes or data they should not be able to access. This matters because the system stores health and nutrition data.

For error behaviour, they check that invalid inputs return proper client errors instead of causing unexpected backend problems.

The tests also make the project easier to maintain. If someone changes the backend later and breaks an endpoint or service calculation, the automated tests can help catch it earlier.

---

## 9. Security and access-control testing

Security testing was an important part of the backend testing work.

The tests check cases such as:

- unauthenticated users being rejected from protected routes
- subscribers being blocked from professional-only routes
- professionals only accessing assigned clients
- users being blocked from other users' messages
- users being blocked from other users' notifications
- invalid client diary access being rejected
- invalid date ranges returning errors
- invalid nutrition parameters returning `400 Bad Request`

This is useful because role-based access is one of the most important parts of the backend.

---

## 10. Main test file index
This table lists the main backend test files in the project. Some were existing tests, and some were added or expanded as part of my backend testing contribution.

| Test file / area | Purpose |
|---|---|
| `auth/controller/AuthControllerTest.kt` | Tests registration and login API behaviour. |
| `auth/jwt/JwtServiceTest.kt` | Tests JWT token generation and validation. |
| `auth/validation/PasswordValidatorTest.kt` | Tests password validation rules. |
| `security/SecurityTest.kt` | Tests protected endpoint behaviour. |
| `validation/RequestValidationUnitTest.kt` | Tests request validation behaviour. |
| `clients/ApiClientsControllerBranchTest.kt` | Tests client binding, unbinding, role boundaries, and branch cases. |
| `clients/ApiClientDiaryControllerBranchTest.kt` | Tests client diary access control and date-range validation. |
| `errorpaths/ErrorPathControllerTest.kt` | Tests 400, 403, 404, and ownership error paths. |
| `nutrition/NutritionControllerTest.kt` | Tests nutrition endpoint controller behaviour. |
| `nutrition/NutritionServiceUnitTest.kt` | Tests nutrition service business logic and branch coverage. |
| `messages/ApiMessagesControllerTest.kt` | Tests messaging access control and input validation. |
| `notifications/ApiNotificationsControllerTest.kt` | Tests notification list, read, read-all, delete, and unread filtering. |
| `comments/ApiCommentsControllerTest.kt` | Tests comment creation, listing, and HTML/script rejection. |
| `favourites/ApiFavouritesControllerTest.kt` | Tests favourite recipe API behaviour. |
| `ratings/ApiRatingsControllerTest.kt` | Tests rating creation and validation. |
| `appointments/ApiAppointmentsControllerTest.kt` | Tests appointment API behaviour. |
| `plans/ApiPlansControllerTest.kt` | Tests plan API behaviour and access control. |
| `recipes/ApiRecipeControllerTest.kt` | Tests recipe creation and search behaviour. |
| `diary/ApiDiaryControllerTest.kt` | Tests diary API behaviour. |
| `exercise/ApiExerciseControllerTest.kt` | Tests exercise API behaviour. |

---

## 11. GitHub Actions evidence

GitHub Actions was used to run the backend tests automatically.

This is useful because it shows the tests pass in the GitHub environment, not only locally.

The Actions history shows several successful test-related workflow runs, including:

- `Add backend unit and integration tests with CI`
- `Add clients diary and security backend tests`
- `Add additional backend controller tests`
- `Add coverage reporting and validation unit tests`
- `Add backend testing documentation`
- `Expand backend testing documentation`
- `Add backend error path controller tests`
- `Add client branch coverage tests`
- `Add client diary branch coverage tests`
- `Update backend testing coverage summary`
- `Add nutrition service unit tests and update coverage`

These green workflow runs are evidence that the backend testing work was added gradually and kept passing.

---

## 12. Screenshot evidence

### Figure 1. Earlier backend unit and integration tests with CI

<img width="1839" height="1307" alt="2b31262e-6b58-4d06-bf6b-04f0b86d7e4f" src="https://github.com/user-attachments/assets/499be165-84a2-48c2-b29c-132b1a656dfb" />
_

### Figure 2. Client diary and security backend tests

<img width="1839" height="1307" alt="1b86d4c8-8fec-469c-8c87-3bde0a2dd10b" src="https://github.com/user-attachments/assets/0f32bda2-389b-42c6-b7c2-c58b27c95e1e" />



### Figure 3. Additional backend controller tests

<img width="1270" height="1307" alt="d2386e07-3eec-4988-9b5b-d017ba83fc60" src="https://github.com/user-attachments/assets/3811a5bc-8efe-4a10-b2c8-d87106eec34c" />


### Figure 4. Coverage reporting and validation unit tests

<img width="1270" height="1307" alt="9d2893d6-52fd-4092-85f6-42b872fe1db7" src="https://github.com/user-attachments/assets/477bc5d2-869d-4f64-9845-462435e5fd7f" />


### Figure 5. Expanded backend testing documentation

<img width="1270" height="1307" alt="9dcd6fb9-d21e-47f2-8615-59bb225cb839" src="https://github.com/user-attachments/assets/1050a211-eb12-4fb1-9a54-8db6c727a3a0" />

### Figure 6. Nutrition service unit tests and updated coverage

<img width="1270" height="1300" alt="b851756a-cadb-4ece-ad05-6b9c5305b04c" src="https://github.com/user-attachments/assets/dc7f2ec9-ef18-4079-8401-1d35be1a6520" />


These screenshots show that the workflows passed successfully in GitHub Actions.

---

## 13. Limitations

The backend testing has improved, but it is not perfect.

Current limitations:

- branch coverage is still lower than line coverage
- some rare edge cases are not fully tested
- some repository and database mapping edge cases are not tested in detail
- WebSocket behaviour is not tested as much as the main REST API
- frontend end-to-end testing is separate from this backend test suite

These could be improved in future work, but the current tests still cover the main backend behaviour, access-control rules, error paths, and important service logic.

---

## 14. Conclusion

Overall, this testing work gives clear evidence that the backend has been tested properly.

The main improvements are:

- more backend integration tests
- more service-layer unit tests
- better access-control testing
- better error-path testing
- measurable JaCoCo coverage
- passing GitHub Actions workflow evidence
- clearer testing documentation

I think this improves the project because it makes the backend safer, easier to check, and more reliable when future changes are made.

---

## 15. Contribution Note

My main testing contribution was expanding the backend test suite and improving the testing evidence. This included adding messages and notifications controller tests, nutrition controller tests, error-path tests, client and client diary access-control tests, client branch coverage tests, NutritionService unit tests, and updating the backend testing documentation and coverage summary.

## 16. Useful links
- Backend testing file: `backend/goodfood/TESTING.md`
- Backend tests folder: `backend/goodfood/src/test/kotlin`
- GitHub Actions evidence: repository `Actions` tab
- JaCoCo report command: `./gradlew clean test jacocoTestReport`