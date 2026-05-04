# UX Test Record

**Project:** NourishWell – Food Nutrition Tracking System
**Date:** 28 April 2026
**Test Location:** Remote (participant joined online via screen sharing)
**Duration:** 50 minutes

---

## Participant Information

**ID:** UP-002
**Profile:** Undergraduate student (Applied Medical Science)
**Age:** 20
**Background:** Busy academic schedule, regularly cooks to save money, some prior knowledge of nutrition
**Corresponding Persona:** Marco (budget-conscious, time-limited, wants to cook at home)

**Tech Proficiency:** High (frequent user of a wide range of apps)
**Motivation:** Helping a friend evaluate the app's recipe search functionality

**Privacy note:** Real name and institution withheld to protect participant privacy.

---

## Test Scenario and Objectives

### Test Timing
**Sprint:** Week 6 (mid-development) – Exercise module addition phase

### Test Objectives
Verify whether the newly added exercise logging module and the improved recipe features meet student needs.

### Test Method
A combined free-exploration and task-guided approach: the participant shared their screen to operate the system while the observer recorded behaviour and verbal feedback. Main tasks:
- Task 1: Log a run using the exercise module
- Task 2: Find a recipe on the recipe page that takes under 30 minutes and costs under £8
- Task 3: View the full nutritional information of a recipe and save it to favourites

### Current App Features
- ✅ Basic food logging
- ✅ Nutrition tracking
- ✅ 🆕 Exercise logging module (newly added)
- Recipe search (basic version)

### User Scenario
The student wanted to:
- Log their exercise and food intake
- Understand how exercise affects nutritional balance
- Cook at home at weekends to save money

---

## Detailed Observation Log

### Feature 1: Exercise Logging Module (New Feature)

#### User Flow

1. **Discovering the exercise logging feature**
   - Student spotted the new "Exercise" section on the Dashboard
   - Displayed: today's exercise duration, calories burned
   - ✅ Comment: "With the exercise module, I can see the overall balance between exercise and diet."

2. **Adding an exercise entry**
   - Student clicked "Add Exercise"
   - Selected exercise type (running, cycling, yoga, etc.)
   - Entered duration (minutes)
   - ✅ System automatically calculated calories burned
   - ✅ Comment: "Really convenient — the system works out the calories automatically."

3. **Viewing the exercise–diet balance**
   - ⚠️ **Issue found:** Exercise and diet data displayed separately — no intuitive overview of overall energy balance
   - Comment: "I want to see a summary like 'I ate 2,000 kcal today, burned 500 kcal through exercise, net intake is 1,500 kcal.'"

#### 🔴 **Issue: No integrated exercise–diet analysis**

Student's need:

> "The exercise module is great, but I'd like to see an overall energy balance view.
>
> Something like: calories consumed vs calories burned — that would help me understand my energy balance much better."

#### Improvement (Implemented)

✅ **Completed: Added energy balance analysis**

Changes made:
- Added an "Energy Balance" card to the Dashboard
- Displays: today's calorie intake, calories burned through exercise, net intake
- Bar chart comparison
- Helps users understand the relationship between diet and exercise

**Student feedback:**
> "Now I can see the overall balance between exercise and diet — really helpful!"

---

### Feature 2: Recipe Search and Filtering

#### User Flow

1. **Opening the recipe page**
   - ✅ Student quickly found the recipe entry point
   - Time taken: 3 seconds

2. **Browsing the recipe list**
   - Each card shows: dish name, thumbnail, ⏱️ cooking time, 💰 cost, ⭐ rating
   - ✅ Comment: "The information is comprehensive — I can quickly decide if it suits me."

3. **Looking for filter options**
   - Student found the filter button at the top of the page
   - Available filters: cooking time, cost range, dietary type
   - ⚠️ **Issue found:** Only one filter condition could be applied at a time
   - Comment: "I want to filter by 'under 30 minutes' AND 'under £8' simultaneously — having to adjust them one at a time is a pain."

4. **Applying filters**
   - Student selected time ≤ 30 min and cost ≤ £8
   - ❌ System only supported single-condition filtering
   - Comment: "Change one condition, check the results, change another. Far too inefficient."

5. **Browsing results**
   - Student found a few suitable recipes
   - ✅ Satisfied with content quality

#### 🔴 **Issue: Multi-condition filtering not supported**

Student's real need:

> "As a student, I almost always need to filter by both time and budget.
>
> Having to adjust one condition at a time to see new results is really inconvenient.
>
> Ideally I'd set multiple conditions at once and see the matching recipes directly."

#### Improvement (Implemented)

✅ **Completed: Multi-condition simultaneous filtering**

Changes made:
- Advanced filter mode added, allowing multiple conditions to be selected simultaneously
- Live update of result count
- "Clear all filters" quick-reset button added

**Student feedback:**
> "Much better! Now I can quickly find recipes that are under 30 minutes and under £8 — saves a lot of time."

---

### Feature 3: Recipe Detail Page

#### User Flow

1. **Selecting a recipe**
   - Student tapped a tomato pasta recipe
   - Navigated to the detail page

2. **Viewing the detail**
   - Full ingredient list, step-by-step instructions, nutrition info, user reviews displayed
   - ✅ Comment: "The information is comprehensive."

3. **Reading reviews**
   - ✅ Comment: "Other students' reviews are really helpful."

4. **Checking nutritional information**
   - ⚠️ **Issue found:** Only calories shown — protein, carbs, fat, etc. missing
   - Comment: "As a medical student, I want the full nutritional breakdown to understand the food composition."

#### 🟡 **Issue: Incomplete nutritional information**

Student wanted the full nutritional data (protein, carbs, fat, sodium, etc.).

#### Improvement (Implemented)

✅ **Completed: Added full nutritional information**

Details now show: calories, protein, carbs, fat, fibre, sodium, and more.

**Student feedback:**
> "Now I can see the full nutritional breakdown — useful for both my studies and my food choices."

---

### Feature 4: Recipe Favourites

#### User Flow

1. **Finding the favourites feature**
   - ✅ Heart button clear and intuitive

2. **Saving a recipe**
   - ✅ Clear feedback (button turns red)

3. **Viewing the favourites list**
   - ✅ Student very satisfied with this feature
   - Comment: "As a student, I need somewhere to keep recipes I've successfully made."

#### ✅ **Feature Assessment: Meets user needs**

---

## Overall Findings Summary

| # | Finding | Status | Action |
|----|---------|--------|--------|
| 1 | Exercise and diet data lack an integrated overview | ✅ Fixed | Added energy balance analysis card |
| 2 | Single-condition filtering doesn't meet student needs | ✅ Fixed | Implemented simultaneous multi-condition filtering |
| 3 | Nutritional information incomplete | ✅ Fixed | Full nutritional data added to recipe detail page |
| 4 | Favourites feature works well | ✅ Retained | No changes needed |

---

## Improvements Based on Testing

### Improvement 1: Multi-condition Recipe Filtering

**Problem:** Students frequently needed to filter by multiple conditions simultaneously; single-condition filtering significantly degraded the experience.

**Solution:**
- Users can now set multiple conditions at once (time, cost, difficulty, etc.)
- Results update in real time
- Significantly reduced the time students spend finding suitable recipes

---

### Improvement 2: Energy Balance Analysis

**Problem:** Exercise and diet data were displayed separately, giving users no intuitive view of their overall energy balance.

**Solution:** An energy balance card was added to the Dashboard, showing today's calorie intake, calories burned through exercise, and net intake comparison, helping users understand the overall relationship between diet and exercise.

---

### Improvement 3: Full Nutritional Information

**Problem:** The recipe detail page only showed calories, missing protein, carbs, fat, fibre, sodium, and other key data — insufficient for a medical student's needs.

**Solution:** A full nutritional information panel has been added to the recipe detail page, covering protein, carbs, fat, fibre, sodium, and more, enabling users to make more informed dietary choices.

---

## Test Quality Metrics

| Metric | Value |
|--------|-------|
| Issues found | 3 |
| Improvement implementation rate | 100% |
| User satisfaction | 4.3 / 5 |

---

**Test Date:** 28 April 2026
**Report Author:** Che Lin
**Observer:** Che Lin
