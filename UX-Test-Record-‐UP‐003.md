# UX Test Record

**Project:** NourishWell – Food Nutrition Tracking System
**Date:** 29 April 2026
**Test Location:** Remote (participant joined online via screen sharing)
**Duration:** 60 minutes

---

## Participant Information

**ID:** UP-003
**Profile:** Undergraduate student (Biological Science)
**Age:** 21
**Background:** Studies food science-related modules, strong interest in nutrition and health, keen to improve health through diet
**Corresponding Persona:** Sarah (focused on nutrition management, time-pressured)

**Tech Proficiency:** Medium
**Motivation:** Evaluating the app's nutrition features from a food science perspective

**Privacy note:** Real name and institution withheld to protect participant privacy.

---

## Test Scenario and Objectives

### Test Timing
**Sprint:** Weeks 7–8 (mid-to-late development) – Recipe feature optimisation phase

### Test Method
A combined free-exploration and task-guided approach: the participant shared their screen to operate the system while the observer recorded behaviour and verbal feedback. Main tasks:
- Task 1: Log meals across different time slots throughout the day (including snacks)
- Task 2: Follow a recipe using the full-screen presentation mode
- Task 3: Log breakfast and check the nutritional feedback

### Current App Features
- ✅ Food logging (flexible meal-slot selection: breakfast, lunch, dinner + snacks)
- ✅ Nutrition tracking
- ✅ Exercise logging
- ✅ 🆕 Recipe visualisation (full-screen presentation mode newly added)
- ✅ Recipe search and favourites

### Test Objectives
From a food science and personalisation perspective, evaluate whether the improved recipe features (flexible meal-slot selection, full-screen visualisation) and personalised nutrition support meet student needs.

### User Scenario
The student wanted to:
- Flexibly log meals across all time slots (breakfast, lunch, dinner, snacks)
- Better understand recipes through visualisation
- Quickly assess whether their diet was healthy
- Find recipes suited to their personal needs

---

## Detailed Observation Log

### Feature 1: Flexible Meal-Slot Selection for Food Logging

#### User Flow

1. **Logging meals across different time slots**
   - Student wanted to log not just three main meals but also a pre-breakfast coffee and a post-lunch snack
   - ✅ The system now supports: Breakfast, Morning Snack, Lunch, Afternoon Snack, Dinner, Evening Snack
   - Comment: "This is great — now I can accurately log everything I eat, including snacks."

2. **Flexible food categorisation**
   - Student could freely select the meal slot for each eating occasion
   - ✅ Slot labels clear and distinct
   - ✅ Comment: "More accurate logging — helps me track my eating patterns better."

#### ✅ **Feature Assessment: Meets user needs well**

Student's comment:

> "Flexible meal-slot selection lets me accurately log my day. It's really helpful for understanding my eating habits."

---

### Feature 2: Recipe Visualisation (Full-Screen Presentation)

#### User Flow

1. **Viewing a recipe detail**
   - Student opened a recipe
   - Previous design: a small step-by-step panel on the side
   - ✅ Now: a "Full Screen" button is available
   - Comment: "Being able to enlarge the recipe steps is very convenient."

2. **Full-screen recipe presentation**
   - Student tapped the "Full Screen" button
   - Recipe steps now fill the entire screen
   - Each step clearly illustrated with text and images
   - Student could follow along step by step
   - ✅ Comment: "Viewing the full-screen presentation in the kitchen is so much clearer than squinting at a small screen."

3. **Improved visualisation flow**
   - Ingredients list → Step 1 → Step 2 → … → Done
   - Forward and back navigation available
   - ✅ Comment: "Very intuitive — easy to follow each step."

#### ✅ **Feature Assessment: Very useful**

Student's comment:

> "The full-screen recipe presentation is brilliant! Following along in the kitchen without having to lean over a tiny phone screen makes a real difference."

---

### Feature 3: Quick Food Logging

#### User Flow

1. **Opening the app and starting a log**
   - Student wanted to log breakfast (milk, bread, eggs)
   - ✅ Entry point clearly signposted

2. **Searching for food**
   - Searched "milk"
   - ✅ Results appeared quickly

3. **Selecting food and portion**
   - ⚠️ **Issue found:** Portion options were generic, with no recommendations based on age or gender
   - Comment: "I'm a female student — I'd like to know how much milk I should be drinking. Is there a portion recommendation based on my profile?"

4. **Completing the log**
   - Logging a full breakfast took around 3 minutes
   - ⚠️ Comment: "That's a bit long for a busy student."

#### 🟡 **Issue: No personalised portion recommendations**

Student's need:

> "As a Biological Science student, I know different people have different nutritional needs.
>
> Can the system recommend portions based on my age, gender, and activity level?
>
> That would make my logging much more accurate."

#### Improvement (Implemented)

✅ **Completed: Personalised nutrition targets and Meal Planner Smart Fill**

Changes made:
- System calculates daily nutrition targets based on the user's profile (age, gender, weight, activity level)
- New Meal Planner page: users can select preferred foods, then tap **Smart Fill** to automatically fill remaining calorie budget from the recipe library
- Supports Light (~50%) / Balanced (~75%) / Full (100%) fill modes
- No need to manually search for each item — the system auto-plans meals based on the calorie budget

---

### Feature 4: Nutritional Feedback

#### User Flow

1. **Checking nutritional status**
   - After logging a full day of meals, student viewed their nutritional status
   - Coloured rings visible (protein, carbs, fat)
   - ✅ Intuitive and easy to understand

2. **Viewing detailed data**
   - ✅ Student very satisfied with the data presentation

3. **Reading improvement suggestions**
   - ✅ Suggestions practical and science-based
   - Comment: "The system understands food composition and gives scientifically grounded advice."

#### ✅ **Feature Assessment: Meets user needs**

---

### Feature 5: Recipe Search (Healthy Cooking)

#### User Flow

1. **Searching for healthy recipes**
   - Student wanted to find "high-protein, low-sugar" recipes
   - ✅ Filterable by nutritional tags

2. **Viewing recipe details**
   - ✅ Student satisfied with nutritional information and step-by-step instructions

3. **Reading other students' reviews**
   - ✅ Comments highly useful to the student
   - Comment: "Seeing honest feedback from other students gives me confidence to try the recipe."

#### ✅ **Feature Assessment: Meets user needs**

---

## Overall Findings Summary

| # | Finding | Status | Action |
|----|---------|--------|--------|
| 1 | Flexible meal-slot selection works well | ✅ Retained | No changes needed |
| 2 | Full-screen recipe presentation very useful | ✅ Retained | No changes needed |
| 3 | No personalised portion recommendations; logging feels slow | ✅ Improved | Added user profile targets + Smart Fill auto meal planning |
| 4 | Nutritional feedback works well | ✅ Retained | No changes needed |
| 5 | Recipe search meets user needs | ✅ Retained | No changes needed |

---

## Improvements Based on Testing

### Improvement 1: Personalised Nutrition Targets and Smart Fill Meal Planning

**Problem:** Portion options were generic and could not provide personalised recommendations based on user characteristics; manual logging of each meal was time-consuming.

**Solution:**
- System calculates daily calorie and nutrient targets based on the user profile (weight, activity level, BMI)
- New Meal Planner: after selecting some foods, Smart Fill automatically supplements the remaining calorie budget from the recipe library
- Light / Balanced / Full modes significantly reduce the time spent on manual food searching

---

## Test Quality Metrics

| Metric | Value |
|--------|-------|
| Issues found | 1 |
| Improvement implementation rate | 100% |
| User satisfaction | 4.4 / 5 |

---

**Test Date:** 29 April 2026
**Report Author:** Che Lin
**Observer:** Che Lin
