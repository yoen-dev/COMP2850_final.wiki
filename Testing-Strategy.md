# Testing Strategy

**NourishWell — Good Food & Healthy Eating — COMP2850**

---

## Overview

The testing strategy for NourishWell was designed around the four personas and their key job stories. Instead of testing features in isolation, the approach focused on ensuring that real user journeys worked correctly and met the needs identified during requirements gathering.

The testing was divided into three main areas: backend integration and unit tests, frontend functional tests, and user experience testing. Each area was designed to validate different aspects of the system while remaining connected to the user stories and acceptance criteria.

---

## Testing Approach

### Persona-Centred Testing

The acceptance criteria for user stories were written around realistic persona scenarios. This meant that each test case was not only a technical check, but also connected to something a user would actually need to do.

**Rose-centred tests** focused on speed and clarity:
- Diary logging needed to be quick
- Icon-based nutrition status needed to show meaningful feedback
- Insight cards needed to appear without forcing the user to visit multiple pages

**Marco-centred tests** focused on recipe discovery and decision-making:
- Ingredient search needed to return useful results
- Recipe cards needed to show cost and preparation time
- Favourites needed to work with minimal steps

**Dr. Okafor-centred tests** focused on professional workflow:
- The dashboard needed to show client status quickly
- Messaging needed to reject empty submissions
- Professional tools needed to keep client information in one place

**Sarah-centred tests** focused on safety and accessibility:
- Allergen filtering needed to work correctly
- Dark mode needed readable contrast
- Keyboard navigation needed to reach all interactive elements

---

## Backend Testing

Backend testing focused on ensuring that API endpoints returned correct data, handled validation properly, and supported the workflows required by both subscriber and professional users.

### Key Areas Tested

- Authentication and authorization (login, registration, JWT tokens)
- Food diary endpoints (create, read, update entries)
- Recipe endpoints (search, filtering, favourites)
- Professional endpoints (client management, messaging, plans)
- Data validation and error handling
- Access control and forbidden-access cases

### Coverage Results

Final backend test coverage (measured with JaCoCo):

| Metric | Result |
|--------|--------|
| Line coverage | 80.68% |
| Branch coverage | 47.56% |
| Method coverage | 70.86% |
| Class coverage | 80.80% |

### Testing Tools

- Spring Boot MockMvc for integration tests
- JUnit 5 for unit tests
- JaCoCo for coverage reporting
- GitHub Actions for automated CI

Full backend testing documentation: [Testing - Backend (Integration & Unit)](Testing---Backend-(Integration-&-Unit))

---

## Frontend Testing

Frontend tests were designed to simulate normal user actions using Playwright. Instead of only checking whether the page loaded, the tests checked how the page responded when users clicked buttons, filled in forms, or submitted invalid information.

### Key Areas Tested

- Landing page display and navigation
- Login and registration forms
- Password validation and requirements
- Role selection (subscriber vs professional)
- Authentication API client (`window.NW`)
- Session storage management
- Error handling and validation messages

### Authentication and API Client Testing

The shared `api.js` file was tested separately because it connects all frontend pages to the backend API. This file contains the `window.NW` object which exposes all API methods to every page.

Key `NW.auth` module tests:
- User data storage in sessionStorage
- Login state detection
- Role detection (subscriber vs professional)
- Token management
- Session cleanup

### Testing Tools

- Playwright for end-to-end testing
- Chromium browser automation
- API request interception and mocking

Full frontend testing documentation: [Testing - Frontend (Playwright & Accessibility)](Testing---Frontend-(Playwright-&-Accessibility))

---

## User Experience Testing

Four UX testing sessions were conducted with different user profiles to validate that the system worked for real users:

- [UX Test Record - UP-001](UX-Test-Record--UP-001)
- [UX Test Record - UP-002](UX-Test-Record--UP-002)
- [UX Test Record - UP-003](UX-Test-Record--UP-003)
- [UX Test Record - UP-004](UX-Test-Record--UP-004)

### UX Testing Process

Each UX test session followed this structure:

1. **Participant profile** — background and experience level
2. **Task list** — specific scenarios based on personas
3. **Observations** — what worked and what didn't
4. **Feedback** — participant suggestions
5. **Action items** — changes made based on feedback

### Example UX Test Tasks

**For subscriber users (Rose/Marco/Sarah):**
- Register a new account
- Log in and explore the dashboard
- Add a meal to the food diary
- Search for recipes using ingredients
- Save a recipe to favourites
- View nutrition feedback

**For professional users (Dr. Okafor):**
- Log in as a professional
- View the client dashboard
- Send a message to a client
- Update a client's meal plan
- Check client compliance indicators

### Impact of UX Testing

UX testing feedback led to several improvements:

- Clearer error messages for form validation
- Better visual hierarchy on the dashboard
- More obvious navigation between sections
- Improved contrast for dark mode
- Simplified recipe search filters

---

## Accessibility Testing

Accessibility was tested to ensure WCAG 2.1 AA compliance. Key areas checked:

- **Keyboard navigation** — all interactive elements reachable with Tab
- **Color contrast** — text readable in both light and dark modes
- **Form labels** — all inputs have associated labels
- **ARIA attributes** — appropriate roles and labels for screen readers
- **Focus indicators** — visible focus states for keyboard users

### Tools Used

- Manual keyboard navigation testing
- Color contrast analyzer
- axe DevTools accessibility checker

---

## Connection to User Stories

Each test was linked back to specific user stories and acceptance criteria:

| Story | Persona | Test Coverage |
|-------|---------|---------------|
| Food diary logging | Rose | Backend diary API tests, Frontend form validation |
| Icon-based nutrition status | Rose, Sarah | Frontend dashboard tests, Backend nutrition calculation tests |
| Ingredient-based recipe search | Marco | Backend recipe search tests, Frontend search form tests |
| Professional client dashboard | Dr. Okafor | Backend client access tests, Frontend dashboard display tests |
| Allergen filtering | Sarah | Backend recipe filtering tests, Frontend filter UI tests |
| Accessibility support | Sarah, All | Frontend keyboard navigation tests, Contrast tests |

---

## Test Execution

### Backend Tests

```bash
cd backend/goodfood
./gradlew clean test jacocoTestReport
```

Results: 80.68% line coverage, all tests passing

### Frontend Tests

```bash
cd backend/goodfood
npm install
npx playwright install chromium
npx playwright test tests/e2e/api.spec.js
```

Results: 20 tests passed

### Continuous Integration

All tests run automatically via GitHub Actions on every push to the main branch and on pull requests. This ensures that new code does not break existing functionality.

---

## Limitations

While the testing strategy covered the main user journeys, some areas could be improved:

- More comprehensive end-to-end testing across all pages
- Automated visual regression testing
- Performance testing under load
- Cross-browser compatibility testing
- More extensive edge case coverage

Despite these limitations, the current testing strategy provided confidence that the core functionality worked correctly for the main user scenarios identified during requirements gathering.

---

## Lessons Learned

**What worked well:**
- Persona-based test scenarios made tests more meaningful
- Separating API client testing from page testing improved coverage
- UX testing with real users revealed issues automated tests missed
- GitHub Actions integration caught bugs early

**What could be improved:**
- Earlier integration of automated testing into the development workflow
- More frequent UX testing sessions throughout development
- Better documentation linking test cases to specific acceptance criteria
- Automated accessibility testing integrated into CI

---

## Summary

The testing strategy for NourishWell balanced automated technical testing with user-focused validation. By connecting tests to personas and user stories, the team ensured that testing checked not just whether code worked, but whether it worked in a way that met real user needs.

The combination of backend integration tests, frontend functional tests, and UX testing sessions provided confidence that the system was ready for demonstration and met the requirements identified during the project planning phase.
