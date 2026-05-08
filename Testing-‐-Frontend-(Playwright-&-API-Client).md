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