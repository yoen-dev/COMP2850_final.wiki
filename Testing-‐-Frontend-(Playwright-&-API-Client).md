# Testing Strategy
 
This page explains the testing strategy used for the NourishWell project. The purpose of testing was to check that the system worked correctly from the user's point of view, rather than only checking whether the pages looked complete.
 
---
 
## 1. Testing Focus
 
The main testing focus was on front-end functional behaviour and the connection between the front-end and the API client layer. The most important user-facing areas were the landing page, authentication flow, and the shared API client, because these are the foundation that all other pages depend on.
 
The testing work focused on files such as:
 
- `index.html` — landing page and authentication forms
- `api.js` — shared API client layer used by all pages
- `patch_index.js` — password validation and registration logic
---
 
## 2. Front-End Functional Tests
 
The front-end tests were designed to simulate normal user actions using Playwright. Instead of only checking whether the page loaded, the tests checked how the page responded when a user clicked buttons, filled in forms, selected roles or submitted invalid information.
 
The tests covered:
 
- Whether the landing page displayed the correct title, introduction and call-to-action buttons
- Whether clicking `Log in` opened the login form
- Whether clicking `Get started` opened the registration form
- Whether empty login and registration forms showed validation errors
- Whether invalid email input was rejected
- Whether the password visibility button changed the password field type
- Whether selecting the professional role displayed the professional licence field
- Whether a professional account could not be submitted without a licence number
- Whether password requirements updated when the user typed a password
- Whether successful login or registration displayed the correct success message
These tests helped check that the page behaved correctly during real user interaction.
 
---
 
## 3. Authentication and API Client Testing
 
The shared `api.js` file was tested separately because it connects all front-end pages to the back-end API. This file contains the `window.NW` object which exposes all API methods to every page.
 
### 3.1 Test file
 
The API client tests are in:
 
```
backend/goodfood/tests/e2e/api.spec.js
```
 
These tests use Playwright to load `index.html` in a real browser, then call `window.NW` methods inside `page.evaluate()` to verify behaviour. API requests are intercepted using `page.route()` and `window.fetch` mocking so that the tests do not depend on real back-end data.
 
### 3.2 Auth module tests
 
The following tests cover the `NW.auth` module:
 
| Test | What it checks |
|---|---|
| `NW object should exist on window` | Confirms that `api.js` has loaded and `window.NW` is available |
| `auth save should store user data in sessionStorage` | After calling `NW.auth.save()`, checks that token, userId, role and name are stored correctly |
| `auth clear should remove user data` | After calling `NW.auth.clear()`, checks that all session keys are removed |
| `isLoggedIn should return true when token exists` | Confirms `NW.auth.isLoggedIn()` returns `true` when a token is present |
| `isLoggedIn should return false when no token` | Confirms `NW.auth.isLoggedIn()` returns `false` when sessionStorage is empty |
| `isPro should return true for professional role` | Confirms `NW.auth.isPro()` returns `true` when role is `professional` |
| `isPro should return false for subscriber role` | Confirms `NW.auth.isPro()` returns `false` when role is `subscriber` |
 
### 3.3 Login and register tests
 
| Test | What it checks |
|---|---|
| `login should call API and save returned data` | Mocks a successful login response and verifies token, userId, role and name are stored in sessionStorage |
| `register should call API and save returned data` | Mocks a successful register response and verifies data is stored correctly |
| `login should throw error when API returns 401` | Confirms that a 401 response throws an error with `message: 'AUTH_ERROR'` and `status: 401` |
| `register should throw error when email already exists (409)` | Confirms that a 409 response throws an error with `status: 409` |
 
These tests were important because later pages depend on the correct data being stored in sessionStorage after login and registration.
 
### 3.4 Diary API tests
 
| Test | What it checks |
|---|---|
| `diary get should send authorization token` | Confirms that `NW.diary.get()` sends a `Bearer` token in the `Authorization` header |
| `diary add should POST meal with authorization token` | Confirms that `NW.diary.add()` sends a POST request with the correct payload and token |
| `diary remove should send DELETE request with authorization token` | Confirms that `NW.diary.remove()` sends a DELETE request with the correct token |
| `diary get should throw error when server returns 500` | Confirms that a 500 response throws an error with `status: 500` |
 
The diary tests used a combination of `page.route()` interception and `window.fetch` mocking. `window.fetch` mocking was used for the DELETE test because the Playwright route pattern did not match the relative URL used by the `req()` function in `api.js`.
 
### 3.5 Data parsing tests
 
| Test | What it checks |
|---|---|
| `parseDiaryToMealLog should convert API meal data` | Confirms that meals are grouped into the correct meal type keys (breakfast, lunch, dinner) |
| `parseDiaryToMealLog should return empty meal groups for empty input` | Confirms that an empty array input returns empty arrays for all meal groups |
| `parseRecipes should convert API recipes into front-end format` | Confirms that recipe data is converted correctly, including the `£` cost prefix and star rating |
| `parseRecipes should show all empty stars when averageRating is 0` | Confirms that a zero rating uses the fallback display value defined in `api.js` |
| `parseRecipes should show all filled stars when averageRating is 5` | Confirms that a perfect rating displays five filled stars |
 
---
 
## 4. Password Validation Testing
 
Password validation was an important part of the registration flow. The `patch_index.js` file added a password requirement checklist and replaced the original registration logic with API-based submission.
 
The tests checked whether the password needed to include:
 
- At least 8 characters
- One uppercase letter
- One lowercase letter
- One number
- One special character
This helped make sure that weak passwords were rejected before the registration request was sent to the back-end. It also improved the user experience because users could see which password requirements were still missing.
 
---
 
## 5. Test Command
 
The front-end Playwright tests can be run with:
 
```bash
cd backend/goodfood
npm install
npx playwright install chromium
npx playwright install-deps chromium
npx playwright test tests/e2e/api.spec.js
```
 
The back-end must be running on port 8080 before the tests are started, because the tests load `index.html` from the Spring Boot server.
 
Final result: **20 passed** across all API client tests.
 
---
 
## 6. Why These Tests Were Useful
 
These tests were useful because they checked small but important details. For example, if an error message does not appear, or if the professional licence field does not show after selecting the professional role, users may not understand what they need to do next.
 
Testing the API client layer separately was also important. The page could look correct visually, but the system would still fail if the API request was missing an `Authorization` header, or if user data was not stored correctly after login.
 
The edge case tests, such as empty input, 401/409/500 error responses, and zero ratings, helped confirm that the front-end handled unexpected situations gracefully rather than crashing silently.
 
---
 
## 7. Limitations
 
One limitation is that most of the testing focused on the landing page, authentication flow and API client layer. More tests could be added for other pages, such as the diary, recipes, favourites, meal planner, professional dashboard and client management features.
 
Another limitation is that `window.fetch` mocking was needed for some tests because Playwright's `page.route()` did not intercept relative URLs correctly when the back-end was running. This is a known Playwright behaviour with relative paths, and future tests could use `baseURL` configuration to avoid this.
 
Some tests also rely on the back-end being available on port 8080. A future improvement would be to use Playwright's `webServer` configuration to start the server automatically before running the tests.
 
---
 
## 8. Future Improvements
 
Future improvements to the testing strategy could include:
 
- Adding more tests for diary and recipe page behaviour
- Adding more tests for professional dashboard and client management features
- Testing full end-to-end user journeys from login to using the main system
- Adding accessibility testing for forms, navigation and colour contrast
- Linking each test case to a specific user story or acceptance criterion
- Using Playwright `webServer` to start the server automatically
- Running tests more regularly during development using GitHub Actions
Overall, the testing process helped improve the reliability of the system and confirmed that the shared API client layer was working correctly before it was used by all other pages.
 