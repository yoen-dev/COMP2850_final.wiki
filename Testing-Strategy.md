# Testing Strategy

This page explains the testing strategy used for the NourishWell project. The purpose of testing was to check that the system worked correctly from the user’s point of view, rather than only checking whether the pages looked complete.

## Testing Focus

The main testing focus was on front-end functional behaviour and the connection between the front-end and the API client layer. The most important user-facing area was the landing page and authentication flow, because this is the first part of the system that users interact with.

The testing work focused on files such as:

- `index.html`
- `api.js`
- `patch_index.js`

These files were important because they controlled the landing page, login and registration forms, password validation, role selection, API requests and user session storage.

## Front-End Functional Tests

The front-end tests were designed to simulate normal user actions. Instead of only checking whether the page loaded, the tests checked how the page responded when a user clicked buttons, filled in forms, selected roles or submitted invalid information.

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

## Authentication and API Client Testing

The shared `api.js` file was also tested because it connects the front-end pages to the back-end API. This file includes functions such as:

- `NW.login()`
- `NW.register()`
- `NW.auth.save()`
- `NW.auth.clear()`
- `NW.auth.isLoggedIn()`
- `NW.auth.isPro()`
- `NW.parseDiaryToMealLog()`
- `NW.parseRecipes()`

The API-related tests checked whether login and registration requests were sent to the correct endpoints, whether returned user data was saved into `sessionStorage`, and whether the front-end could identify the user’s role correctly.

For example, after a successful login response, the test checked that the token, user ID, role and user name were stored correctly. This was important because later pages depend on this stored information to decide whether the user is logged in and whether they are a subscriber or a professional.

## Password Validation Testing

Password validation was an important part of the registration flow. The `patch_index.js` file added a password requirement checklist and replaced the original registration logic with API-based submission.

The tests checked whether the password needed to include:

- At least 8 characters
- One uppercase letter
- One lowercase letter
- One number
- One special character

This helped make sure that weak passwords were rejected before the registration request was sent to the back-end. It also improved the user experience because users could see which password requirements were still missing.

## Why These Tests Were Useful

These tests were useful because they checked small but important details. For example, if an error message does not appear, or if the professional licence field does not show after selecting the professional role, users may not understand what they need to do next.

Testing also helped confirm that the front-end and back-end were expected to work together. The page could look correct visually, but the system would still fail if the API request was wrong or if user data was not stored correctly.

## Limitations

One limitation is that most of the testing focused on the landing page, authentication flow and API client layer. More tests could be added for other pages, such as the diary, recipes, favourites, meal planner, professional dashboard and client management features.

Another limitation is that some testing was planned after the main pages had already been created. In a future project, it would be better to write a testing checklist earlier and connect each test more clearly to a user story or acceptance criterion.

## Future Improvements

Future improvements to the testing strategy could include:

- Adding more tests for diary and recipe features
- Adding more tests for professional dashboard features
- Testing full end-to-end user journeys from login to using the main system
- Adding accessibility testing for forms, navigation and colour contrast
- Linking each test case to a specific user story or acceptance criterion
- Running tests more regularly during development instead of mainly near the end

Overall, the testing process helped improve the reliability of the system and made me think more carefully about how users interact with the application.