# UX Test Record

**Project:** NourishWell – Food Nutrition Tracking System
**Date:** 27 April 2026
**Test Location:** Remote (participant joined online via screen sharing)
**Duration:** 60 minutes

---

## Participant Information

**ID:** UP-001
**Profile:** Working professional (Marketing Manager)
**Age:** 29
**Background:** Busy professional schedule, health-conscious, regular gym-goer
**Corresponding Persona:** Rose / Sarah (time-pressured and health-aware)

**Tech Proficiency:** Medium–High (daily user of multiple health and productivity apps)
**Relevant Experience:** Apple Health, Keep fitness app
**Motivation:** Interested in food nutrition tracking and improving dietary habits

**Privacy note:** Real name withheld to protect participant privacy.

---

## Test Scenario and Objectives

### Test Method
A combined free-exploration and task-guided approach: the participant shared their screen to operate the system while the observer recorded behaviour and verbal feedback. Main tasks:
- Task 1: View and edit personal profile
- Task 2: Browse the health data overview
- Task 3: Attempt to export a weekly data report
- Task 4: View and adjust privacy settings
- Task 5: Modify preference settings

### Test Objectives
Verify that all core features of the user profile page meet user needs, including:
- Personal information management
- Health data viewing
- Data export
- Privacy settings
- Preference settings

---

## Detailed Observation Log

### Feature 1: Personal Profile Management

#### User Flow

1. **Opening the profile page**
   - ✅ Participant located the profile entry from the right-hand sidebar menu
   - Time taken: 5 seconds
   - Comment: "The menu is clear — I spotted it immediately."

2. **Viewing personal information**
   - Information visible: avatar, username, email, age, height, weight, health goal
   - ✅ All information clearly presented
   - Comment: "Everything's there and easy to read."

3. **Editing personal information**
   - Participant clicked "Edit Profile"
   - An edit panel appeared with all fields
   - ✅ Successfully updated age and health goal
   - Comment: "The edit interface is intuitive — I was done in no time."

#### Key Findings – Task 1

✅ **Successes:**
- Personal information clearly displayed
- Edit interface user-friendly
- Save feedback prompt and timely

---

### Feature 2: Health Data Overview

#### User Flow

1. **Viewing statistics**
   - Data shown: BMI, average daily calories, weekly nutrition balance bar chart, health score (0–100)
   - ✅ Participant understood all metrics
   - Comment: "This chart is interesting — I can see my progress."

2. **Viewing historical data**
   - Participant used the date picker to browse different time periods
   - ✅ Data loaded quickly
   - ✅ Date picker worked correctly
   - Comment: "Being able to compare different periods is really useful."

#### Key Findings – Task 2

✅ **Successes:**
- Data visualisation effective
- Appropriate metrics selected
- Participant quickly understood the data

---

### Feature 3: Data Export (Improvement Implemented)

#### Original State
The export feature existed but **contained no real data**:
- The PDF had a complete table structure with headers (date, calories, protein, carbs, fat, sugar, exercise, etc.)
- All data cells were **blank**
- The development team considered removing this feature as it appeared useless

#### Participant's Feedback

> "Actually, if this feature worked properly, I'd use it.
>
> I could print it out and stick it on my fridge as motivation, or share it with friends to show my health progress.
>
> But only if it had real data. The blank table as it is now is pointless."

#### Improvement (Implemented)

✅ **Completed: Connected real data**

Changes made:
1. **Data integration**
   - Fetches the user's actual nutrition data from the database
   - Correctly displays daily values in the PDF table
   - Users can now export a complete data report (as shown in the screenshot)

2. **Improved export output (nourishwell-weekly-report-2026-04-30)**

   | Date | Calories | Protein (g) | Carbs (g) | Fat (g) | Sugar (g) | Exercise (min) | Exercise Kcal |
   |------|----------|-------------|-----------|---------|-----------|----------------|---------------|
   | 2026-04-24 | | | | | | | |
   | 2026-04-25 | | | | | | | |
   | 2026-04-26 | 1865 | 130.6 | 195.8 | 37.3 | 56 | 90 | 1800 |
   | 2026-04-27 | | | | | | | |
   | 2026-04-28 | | | | | | | |
   | 2026-04-29 | | | | | | | |
   | 2026-04-30 | 294 | 20.6 | 30.9 | 5.9 | 8.8 | | |

   ✅ Real user data now correctly synced to the export table (blank rows indicate no entry for that day)

#### Before vs After

| Aspect | Before | After |
|--------|--------|-------|
| Data | All cells blank | Displays actual calories, protein, carbs, etc. ✅ |
| Usability | Unusable | Users can print or save ✅ |
| Need validation | Unclear if anyone would use it | Confirmed the participant would use it ✅ |

#### Key Finding Summary

| Issue | Severity | User Quote | Impact |
|-------|----------|------------|--------|
| Export data not synced | 🔴 Critical | "This blank table is pointless" | Feature exists but completely unusable |

#### Future Improvements (Not Yet Implemented)

Based on the participant's suggestions, potential future enhancements:
- Enhance PDF styling (motivational copy, charts, etc.)
- Support additional export formats (Excel, CSV)
- Add one-tap sharing functionality

---

### Feature 4: Privacy and Permission Settings

#### User Flow

1. **Viewing privacy settings**
   - Participant found the privacy and permission options
   - Options visible: who can see my data, how to share with doctor/coach, data retention policy
   - ✅ Comment: "I care a lot about privacy — I'm glad these options are here."

2. **Configuring data sharing**
   - Participant could: generate a share link for a doctor, set link expiry, revoke share access
   - ✅ Comment: "This is really practical — I can share with specific people only."

#### Key Findings – Task 4

✅ **Successes:**
- Privacy settings clearly presented
- Fine-grained permission control
- GDPR-compliant

---

### Feature 5: Preference Settings

#### User Flow

1. **Viewing preference settings**
   - Settings available: language, notification preferences, display units (kg/lbs, kcal/kJ), theme (light/dark)
   - ✅ Comment: "Very comprehensive — I like being able to adjust the units."

2. **Modifying preferences**
   - Participant changed display language and units
   - ✅ Changes took effect immediately
   - Comment: "Changes applied instantly — very smooth."

#### Key Findings – Task 5

✅ **Successes:**
- Preference settings cover common needs
- Intuitive UI
- Immediate feedback on changes

---

### Feature 6: Dev Log Section (Added Based on User Feedback)

#### Background
During the test, the participant expressed a desire to follow the product's improvement updates and know whether her feedback had been acted on.

#### Participant's Feedback

> "You're doing well — I can tell you're continuously improving the app.
>
> But I can only guess what you're working on. If I could see regular update logs, I'd feel part of the community and trust the product more."

#### Improvement (Implemented)

✅ **Completed: Added Dev Log tab to Community Hub**

A **Dev Log** section has been added to the existing Community Hub page (alongside Feed / Ask a Pro / Find a Pro), publishing feature updates and improvement notes so users can follow the product's iteration progress.

**Value delivered:**
- ✅ Users can stay informed about product improvements
- ✅ Increases user trust in the product

#### Additional Suggestions (Not Implemented – Listed as Future Direction)

The participant also suggested adding a feature for nutritionists/coaches to comment on user data (similar to coach notes), allowing users to receive ongoing professional guidance within the app. This is out of scope for the current iteration and has been logged as a future development direction.

---

## Overall Test Findings Summary

### 🎯 Key Findings

| # | Finding | Status | Action |
|----|---------|--------|--------|
| 1 | Export feature was completely blank (no data) | ✅ Fixed | Connected real data; nutrition info now displays correctly |
| 2 | the participant confirmed the export feature has value (printing for motivation) | ✅ Validated | User need confirmed through real data integration |
| 3 | User wants visibility into product improvements | ✅ Implemented | Added Dev Log section to Community Hub |
| 4 | User suggested adding expert advice feature | 📋 Not implemented | Logged as future development direction |
| 5 | Privacy settings meet user needs | ✅ Retained | No changes needed |

### ✅ Designs Validated

- **Personal profile management:** Clear and easy to use
- **Health data overview:** Effective data visualisation
- **Privacy settings:** User feels confident and in control
- **Preference settings:** Comprehensive options

### ❌ Designs Requiring Improvement

- **Export feature:** Data was not synced, making it completely unusable

### 💡 New Needs Identified During Testing (Not Implemented – Future Direction)

- **PDF styling:** More polished output for printing and sharing
- **Expert advice feature:** Ongoing professional guidance within the app

---

## Improvement Details

### Improvement 1: Connect Real Data to PDF Export

#### Problem
The export table was entirely blank — users only saw headers with no data, making the feature completely unusable.

#### Solution

1. Fetch the user's nutrition and exercise data from the database
2. Populate the PDF table with actual data
3. Users can now export a complete weekly data report

**Before vs After:**

| Aspect | Before | After |
|--------|--------|-------|
| Data | All cells blank | Shows actual calories, protein, carbs, etc. ✅ |
| Usability | Unusable | Users can print or save ✅ |
| Need validation | Unconfirmed | Validated through the participant's real use case ✅ |

**Outcome:**
✅ Connecting real data transformed the export from "an unusable skeleton" into "a genuinely useful feature"
✅ Confirmed the participant's intuition — there are users who want to print their data

---

### Improvement 2: Added Dev Log Section

#### Problem
Users wanted to know what the product team was working on and whether their feedback had been acted on, but there was no channel for this within the app.

#### Solution

A Dev Log section was added to the Community Hub forum, publishing weekly feature updates, bug fixes, and upcoming plans so users can stay informed about product iterations.

**Value delivered:**
- ✅ **Transparency:** Users know what the product is doing
- ✅ **Engagement:** Users feel their feedback is valued
- ✅ **Trust:** Frequent visible improvements build user confidence

---

## Test Quality Metrics

| Metric | Value | Notes |
|--------|-------|-------|
| Duration | 60 minutes | Sufficient to cover all profile page features |
| Feature coverage | 100% | All profile page features tested |
| Issues found | 2 | 1 critical (data not synced) + 1 new need (expert advice) |
| Improvements implemented | 2 | Export data sync + Dev Log section |
| User satisfaction | 4.5 / 5 | Participant satisfied with improvement direction |

---

## Test Outcome Summary

### Key Achievements

✅ **Uncovered a latent user need**
- The export feature was nearly removed (data not synced, appeared worthless)
- the participant pointed out she would use it if it had real data to print as motivation

✅ **Validated the user need through implementation**
- Connecting real data turned the export from "an unusable skeleton" into "a genuinely usable feature"
- This represents a complete cycle: user feedback → development improvement → value confirmed

✅ **Identified a product transparency need**
- Users want to follow product improvements
- Addressed by adding the Dev Log section to Community Hub

✅ **Identified a future development direction**
- Expert advice feature: ongoing personalised professional guidance
- Out of scope for this iteration; logged as a future plan

---

## Follow-up Recommendations

### Priority 1: Validate Improvements
- [ ] Invite the participant to test the improved export feature
- [ ] Collect feedback on the Dev Log section

### Priority 2: Future Feature Planning
- [ ] Assess feasibility of the expert advice feature
- [ ] Consider PDF styling improvements

---

## Conclusion

Through a full-feature test of the profile page with the participant, a critical issue — export data not syncing — was identified and resolved based on user feedback. The test also surfaced a user need for product transparency, addressed by adding the Dev Log section to Community Hub.

The core value of this test: **a feature that was nearly deleted was retained and improved because of user testing**, directly demonstrating the impact of UX testing on development decisions.

---

**Report Date:** 27 April 2026
**Participant:** UP-001
**Report Author:** Che Lin
**Observer:** Che Lin

