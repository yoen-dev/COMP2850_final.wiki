# User Stories

This page summarises the final user stories for NourishWell. The full user story set was developed from the personas and updated during the project as the system design and implementation became clearer.

The final version includes prioritised stories, estimates, persona links and acceptance criteria. Acceptance criteria were also checked against the final codebase and marked as PASS or FAIL where appropriate.

## Version History

| Version | Stage | Main Change |
|---|---|---|
| v1 | Week 4 | Initial 13 stories created from the four personas |
| v2 | Week 6 | Added stories for exercise logging, onboarding, personal settings, meal planner and professional tools |
| v3 | Week 8 | Added stories for daily insights, allergen filtering, tag filtering, client search, notes and timeline |
| v4 | Week 10 | Added final stories covering CSV export, community features, Find a Pro, notifications, dark mode and accessibility |

## Testing Strategy

The acceptance criteria were written around realistic persona scenarios. This meant that each test case was not only a technical check, but also connected to something a user would actually need to do.

Rose-centred tests focused on speed and clarity. For example, diary logging needed to be quick, icon-based nutrition status needed to show meaningful feedback, and insight cards needed to appear without forcing the user to visit multiple pages.

Marco-centred tests focused on recipe discovery and decision-making. Ingredient search needed to return useful results, recipe cards needed to show cost and preparation time, and favourites needed to work with minimal steps.

Dr. Okafor-centred tests focused on professional workflow. The dashboard needed to show client status quickly, messaging needed to reject empty submissions, and professional tools needed to keep client information in one place.

Sarah-centred tests focused on safety and accessibility. Allergen filtering, dark mode and keyboard navigation were important because her use case involved family needs and rushed everyday situations.

---

## Main Story Groups

| Section | Persona Focus | Main Features |
|---|---|---|
| Subscriber diet monitoring | Rose / Sarah | Food diary, nutrition trends, feedback, icon status, dietary suggestions |
| Home cooking and recipes | Marco / Sarah | Recipe library, ingredient search, ratings, favourites, comparison, allergen filters |
| Professional tools | Dr. Okafor | Client dashboard, messages, inactivity alerts, client analytics, notes, plans |
| Community and social features | Marco / Dr. Okafor | Posts, replies, professional community tools, Find a Pro |
| Accessibility and settings | All users | Dark mode, keyboard support, onboarding, personal settings, notifications |

---

## Key User Stories

### Story 1 — Food Diary Logging

**As a** subscriber,  
**I can** log details of my food intake across six daily meal slots,  
**So that** I can keep a detailed record of what I eat throughout the day and review my eating habits over time.

**Priority:** Must  
**Estimate:** Large  
**Persona:** Rose  

**Acceptance Criteria:**

- PASS: Given I am logged in, when I submit a food entry with a meal slot, then the entry is saved and appears in the correct slot for that date.
- PASS: Given I have logged meals across multiple days, when I open the diary, then I can browse past entries by date.
- PASS: Given I attempt to save an entry without selecting a food item, when I submit the form, then a validation message is shown and the entry is not saved.

---

### Story 4 — Icon-Based Daily Nutrition Status

**As a** subscriber,  
**I can** view my daily nutrition status through icons and colour indicators,  
**So that** I can understand at a glance whether my diet is on track without interpreting numerical data.

**Priority:** Must  
**Estimate:** Medium  
**Persona:** Rose / Sarah  

**Acceptance Criteria:**

- PASS: Given I have logged meals today, when I open the dashboard, then I see icon-based indicators for key nutrients.
- PASS: Given a nutrient is shown as red, when I select the icon, then I see a plain-language explanation and suggestion.
- FAIL: Given I have not logged any meals today, when I view the dashboard, then every nutrition status should show a neutral state. This was not consistently implemented for every indicator.

---

### Story 7 — Ingredient-Based Recipe Search

**As a** subscriber,  
**I can** search for recipes based on ingredients I already have,  
**So that** I can find meals I can cook without buying unnecessary extra items.

**Priority:** Must  
**Estimate:** Medium  
**Persona:** Marco  

**Acceptance Criteria:**

- PASS: Given I enter ingredients into the search field, when I submit the search, then matching recipes are returned.
- PASS: Given results are displayed, when I view a recipe card, then I can see how many entered ingredients the recipe uses.
- PASS: Given I submit a search with no ingredients, when the search runs, then the system displays a validation message.

---

### Story 10 — Professional Client Dashboard

**As a** health professional,  
**I can** view all assigned clients and their recent progress in one dashboard,  
**So that** I can identify who needs attention without opening every profile individually.

**Priority:** Must  
**Estimate:** Large  
**Persona:** Dr. James Okafor  

**Acceptance Criteria:**

- PASS: Given I am logged in as a professional, when I open the client dashboard, then I see a list of assigned clients.
- PASS: Given clients have diary or progress data, when I view the dashboard, then I see compliance indicators and status information.
- PASS: Given I select a client, when the profile opens, then I can review more detailed client information.

---

### Story 12 — Professional Messaging

**As a** health professional,  
**I can** send messages to clients through the platform,  
**So that** advice and encouragement are recorded inside the system.

**Priority:** Must  
**Estimate:** Medium  
**Persona:** Dr. James Okafor  

**Acceptance Criteria:**

- PASS: Given I open a client profile, when I write and send a message, then the message appears in the conversation.
- PASS: Given a client receives a message, when they open their message area, then they can view it.
- PASS: Given I attempt to submit an empty message, when I send it, then the system rejects the empty input.

---

### Story 23 — Allergen Filtering

**As a** parent subscriber,  
**I can** filter out recipes containing allergens,  
**So that** I can choose safer meals for my family.

**Priority:** Should  
**Estimate:** Medium  
**Persona:** Sarah  

**Acceptance Criteria:**

- PASS: Given I select an allergen filter, when recipe results are shown, then recipes containing that allergen are excluded.
- PASS: Given I clear the allergen filter, when the recipe list refreshes, then the wider recipe list is available again.
- PASS: Given a recipe has allergen information, when I view it, then the relevant warning or filter behaviour is applied.

---

### Story 39 — Find a Pro and Bind Requests

**As a** subscriber,  
**I can** browse available professionals and send a bind request,  
**So that** I can receive personalised support from a nutrition expert.

**Priority:** Should  
**Estimate:** Large  
**Persona:** Rose / Dr. James Okafor  

**Acceptance Criteria:**

- PASS: Given I have no nutritionist, when I open My Nutritionist or expert matching, then I can browse available professionals.
- PASS: Given I choose a professional, when I send a request, then the request appears for that professional.
- PASS: Given the professional accepts, when I return to My Nutritionist, then I can see the connected relationship.

---

### Story 44 — WCAG 2.1 AA Accessibility Support

**As a** user with accessibility needs,  
**I can** navigate the application using semantic labels, keyboard interactions and readable contrast,  
**So that** I can use NourishWell without relying only on a mouse or visual cues.

**Priority:** Must  
**Estimate:** Large  
**Persona:** Sarah / All users  

**Acceptance Criteria:**

- PASS: Given I navigate using the keyboard, when I move through the page, then interactive elements can be reached in a logical order.
- PASS: Given I use the application in dark mode or normal mode, when I read page content, then contrast remains readable.
- PASS: Given I use labelled controls, when I interact with forms or buttons, then their purpose is clear.

---

## How Stories Changed the System

The user stories helped the team make decisions about what to build first. Must-have stories focused on the core system: authentication, diary logging, recipes, nutrition feedback and professional dashboards. Should-have and could-have stories allowed the system to expand into areas such as community features, CSV export, dark mode and accessibility improvements.

The PASS and FAIL status also helped show which parts were fully implemented and which areas still had limitations. This made the documentation more honest and easier to connect to testing.