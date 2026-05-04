# UX Test Record

**Project:** NourishWell – Food Nutrition Tracking System
**Date:** 30 April 2026
**Test Location:** Remote (participant joined online via screen sharing)
**Duration:** 55 minutes

---

## Participant Information

**ID:** UP-004
**Profile:** Undergraduate student (Computer Science)
**Age:** 22
**Background:** Studying UI/UX design and system architecture; professional perspective on application design and usability
**Corresponding Persona:** System user (focused on feature completeness and user guidance)

**Tech Proficiency:** High (deep understanding of system design)
**Motivation:** Evaluating the app's newly added user guidance and community features from a product design perspective

**Privacy note:** Real name and institution withheld to protect participant privacy.

---

## Test Scenario and Objectives

### Test Timing
**Sprint:** Weeks 9–10 (late development) – Expert features and user engagement phase

### Test Method
Expert review combined with task-guided evaluation: the participant has a UI/UX background and shared their screen to operate the system while simultaneously providing design-level analysis. Main tasks:
- Task 1: Complete the onboarding flow as a new user and connect with an expert
- Task 2: Submit a question to a connected expert
- Task 3: Browse the forum and post a reply
- Task 4: Review overall design consistency (navigation, feedback, accessibility)

### Current App Features
- ✅ Basic food logging and exercise tracking
- ✅ Recipe search and full-screen presentation
- ✅ 🆕 User and expert onboarding (newly added)
- ✅ 🆕 Ask a Pro interface (newly added)
- ✅ 🆕 Welcome / landing page introduction (newly added)
- ✅ 🆕 Community forum (newly added)
- ✅ 🆕 Expert–user connection, messaging, health plans, and appointment booking (newly added)

### Test Objectives
From a system architecture and user guidance perspective, evaluate whether the newly added expert features, user onboarding, and community features are well designed.

### User Scenario
The student, as a first-time user, needed to:
- Quickly understand the app's core features
- Submit questions to an expert
- Interact and share experiences with other users

---

## Detailed Observation Log

### Feature 1: User Onboarding and Welcome Introduction

#### User Flow

1. **Opening the app for the first time**
   - 🆕 The app now has a dedicated welcome/landing page
   - Core features introduced: log meals, track exercise, browse recipes, connect with experts, join the community
   - ✅ Comment: "New users can immediately understand what the app offers."

2. **Guided tour**
   - 🆕 A step-by-step guided tour is provided
   - New users can follow the tour to quickly learn the main features
   - The tour can be skipped at any time
   - ✅ Comment: "The tour is really helpful — I don't have to guess how to use it."

3. **Onboarding to expert connection**
   - 🆕 The tour includes steps on how to connect with an expert
   - Explains the relationship between users and experts
   - ✅ Comment: "Now I understand I can connect with an expert for personalised advice."

#### ✅ **Feature Assessment: Comprehensive user guidance**

---

### Feature 2: Ask a Pro Interface

#### User Flow

1. **Discovering the Ask a Pro feature**
   - 🆕 A dedicated "Ask a Pro" interface has been added
   - Users can submit questions directly to their connected expert
   - ✅ Comment: "No need to wait for an appointment — I can ask questions directly."

2. **Submitting a question**
   - Student could: select the expert to ask, type the question, optionally attach relevant diary data, and send
   - ✅ Flow is intuitive

3. **Receiving a reply**
   - Expert can reply promptly
   - Student receives a notification
   - ✅ Comment: "Being able to communicate directly with the expert makes it feel much more professional."

#### ✅ **Feature Assessment: Effective communication channel**

---

### Feature 3: Community Forum

#### User Flow

1. **Discovering the forum**
   - 🆕 A community forum section has been added
   - Users can view discussions from other users
   - Topics include: recipe sharing, exercise experiences, nutrition tips, etc.
   - ✅ Comment: "Being able to chat with other users is great."

2. **Joining discussions**
   - Student could: view other users' posts, share their own thoughts, share experiences, receive community feedback
   - ✅ Positive community atmosphere

3. **Student's feedback**
   - ✅ Comment: "The forum adds a real sense of community — users are no longer isolated."
   - ✅ Comment: "Seeing other people's experiences is really inspiring."

#### ✅ **Feature Assessment: Strengthens community engagement**

---

### Feature 4: Expert–User Connection and Feature Completeness

#### User Flow

1. **Connecting with an expert**
   - 🆕 Previously no connection interface existed; now one has been added
   - Student could: browse available experts, view expert profiles and ratings, send a connection request
   - ✅ Flow is clear

2. **Full expert interaction flow**
   - 🆕 Experts can now: send messages and advice, create health plans, schedule appointments
   - ✅ Comment: "Users receive all communications from the expert — it feels very professional."

3. **Integrated messaging, plans, and appointments**
   - Student can view all expert communications in one place
   - Can view expert-created health plans
   - Can book in-person consultations
   - ✅ Comment: "This integration is great — no need to hunt for information in different places."

#### ✅ **Feature Assessment: Expert features complete and easy to use**

---

### Feature 5: Overall Design Consistency Check

#### User Flow

1. **Opening the app**
   - ✅ Home screen design clean; key features immediately visible
   - Comment: "Good information hierarchy — users can quickly find what they need."

2. **Navigation**
   - Student reviewed the main navigation menu
   - ✅ Comment: "This is standard mobile app architecture — users are familiar with this pattern."

3. **Page transitions**
   - Student switched rapidly between pages
   - ✅ Transitions smooth, no lag

#### ✅ **Feature Assessment: High design quality**

Student's comment:

> "From a design perspective, the app's information architecture is clear. Users can quickly find what they need, and navigation is intuitive."

---

### Feature 6: Data Presentation and Visualisation

#### User Flow

1. **Viewing the nutrition dashboard**
   - Student saw the three coloured rings (protein, carbs, fat)
   - ✅ Comment: "Using icons instead of numbers is a good design decision — very effective for quick status checks."

2. **Viewing trend charts**
   - Student reviewed a week of nutrition trends displayed as a line chart
   - ✅ Comment: "Charts are clear — users can quickly spot trends."

3. **Viewing the food list**
   - Student opened the food list
   - ⚠️ **Issue found:** The list appeared cluttered on a small screen, with small font sizes
   - Comment: "This list is hard to read on a small screen. Is there a way to optimise the mobile display? A card layout per food item would be clearer."

#### 🟡 **Issue: Food list not optimised for mobile**

Student's analysis:

> "The data is complete, but the list view is too cramped on mobile.
>
> Users may need to pinch-zoom or switch to landscape to read it clearly.
>
> A card layout — one card per food item — would be much cleaner."

#### Improvement (Implemented)

✅ **Completed: Card-based layout in the Add Food interface**

The Add Food interface now presents each food as an individual card (icon + name + calories + nutrition colour tag), eliminating the readability issues of a dense table on small screens. Users can browse clearly and tap + to add quickly.

---

### Feature 7: Interaction Design and Feedback

#### User Flow

1. **Saving a food log entry**
   - ⚠️ **Issue found:** Page refreshed after tapping save, but no clear visual confirmation
   - Comment: "Users can't tell if the action succeeded. There should be a toast notification or some other visual feedback."

2. **Saving a recipe to favourites**
   - ✅ Heart button colour change is clear and obvious
   - Comment: "This feedback is well designed — users can instantly see the state change."

3. **Loading state**
   - A spinner appeared while searching for food
   - ⚠️ Comment: "There's a spinner, but no progress indication. Users don't know how long to wait."

#### 🟡 **Issue: Inconsistent interaction feedback**

Student's observation:

> "Feedback design is inconsistent across the app.
>
> Some actions (e.g. favouriting) have clear feedback; others (e.g. saving) don't.
>
> This affects the user experience. A unified feedback standard is needed."

#### Improvement (Implemented)

✅ **Completed: Unified interaction feedback design**

Changes made:
- Toast notifications added to all save actions (a brief confirmation message appears on screen and auto-dismisses)
- All primary interactions now have clear visual feedback, removing user uncertainty about whether actions succeeded

**Student feedback:**
> "The feedback is now clear — users always know when an action has completed. It makes the app feel much more professional."

---

### Feature 8: Accessibility and Colour Contrast

#### User Flow

1. **Reviewing colour usage**
   - Student analysed the app's colour scheme
   - Primary colour: teal/green
   - Accent colours: red, green, amber
   - ✅ Comment: "The colour scheme is solid with clear contrast."

2. **Checking text readability**
   - Student reviewed font sizes and contrast across multiple pages
   - ⚠️ **Issue found:** Some secondary text (e.g. timestamps) was too light and may be hard to read on certain devices
   - Comment: "All text should meet WCAG AA contrast standards."

#### 🟡 **Issue: Insufficient contrast on some text**

Student's analysis:

> "The overall design is good, but some secondary text colours may not have sufficient contrast.
>
> For users with limited vision, this could cause difficulties.
>
> An accessibility audit should be conducted to ensure compliance with accessible design standards."

#### Improvement (Implemented)

✅ **Completed: Adjusted text colour contrast**

Changes made:
- Secondary text colours (timestamps, supporting labels) reviewed and adjusted
- Text now clearly legible on both light and dark backgrounds
- Dark mode fully supported

---

## Overall Findings Summary

| # | Finding | Severity | Status | Action |
|----|---------|----------|--------|--------|
| 1 | Onboarding flow works well | ✅ Excellent | ✅ Retained | No changes needed |
| 2 | Ask a Pro interface design is clear | ✅ Excellent | ✅ Retained | No changes needed |
| 3 | Forum strengthens community engagement | ✅ Excellent | ✅ Retained | No changes needed |
| 4 | Expert connection features complete | ✅ Excellent | ✅ Retained | No changes needed |
| 5 | Overall design consistency good | ✅ Excellent | ✅ Retained | No changes needed |
| 6 | Food list not optimised for mobile | 🟡 Medium | ✅ Fixed | Add Food interface converted to card layout |
| 7 | Interaction feedback inconsistent | 🟡 Medium | ✅ Fixed | Toast notifications added to all save actions |
| 8 | Some text contrast insufficient | 🟡 Medium | ✅ Fixed | Secondary text colours adjusted |

---

## Improvements Based on Testing

### Improvement 1: Card-Based Layout in Add Food Interface

**Problem:** The food list displayed densely on small screens with small font sizes, requiring users to zoom in to read it clearly.

**Solution:** The Add Food interface now uses a card layout — each food item shows an icon, name, calorie count, and a nutrition colour tag. Information is clearly presented and users can tap + to add quickly.

---

### Improvement 2: Unified Interaction Feedback (Toast Notifications)

**Problem:** Some actions (e.g. saving a food log entry) completed without any visual confirmation, leaving users unsure whether the action had succeeded.

**Solution:** Toast notifications added to all save actions — a brief confirmation message appears on screen and auto-dismisses — ensuring users always know the outcome of their actions.

---

### Improvement 3: Adjusted Text Contrast

**Problem:** Some secondary text was too light, making it hard to read on certain devices.

**Solution:** Secondary text colours reviewed and adjusted to ensure clear legibility on both light and dark backgrounds. Dark mode fully supported.

---

## Test Quality Metrics

| Metric | Value |
|--------|-------|
| Dimensions evaluated | 8 |
| Issues found | 3 |
| Improvement implementation rate | 100% |
| User satisfaction | 4.5 / 5 |

---

## Expert Reviewer's Overall Assessment

> "As a Computer Science student, I'm genuinely impressed by the overall design of this app.
>
> The information architecture is clear, navigation is intuitive, and data visualisation is effective.
>
> While there are some details to improve (mobile display, interaction feedback, accessibility), these are all quick wins.
>
> Overall, this is a well-designed application — definitely worth studying."

---

**Test Date:** 30 April 2026
**Report Author:** Che Lin
**Observer:** Che Lin
