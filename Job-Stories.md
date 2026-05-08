# Job Stories

This page records the main job stories used during the NourishWell project. The job stories were developed from the personas and helped the team think about real situations where users would use the system.

Instead of starting only from features, we used job stories to ask: what is the user trying to do, what situation are they in, and why does this matter? This helped connect the final system to user needs rather than treating it as a list of separate functions.

The general format was:

> When I am in a specific situation, I want to do something, so I can achieve a useful outcome.

---

## Why Job Stories Were Useful

NourishWell has several different types of users, so one general user journey would not have been enough. Rose needed quick and simple nutrition feedback after busy workdays. Marco needed recipe search that matched his budget and available ingredients. Dr. Okafor needed a professional dashboard for monitoring clients efficiently. Sarah needed safe, family-friendly recipe support and accessible design.

These job stories helped the team decide which features were important, how they should behave, and how they later connected to user stories and acceptance criteria.

---

# Rose — Subscriber

Rose is a subscriber who works long hours and often chooses takeaway or sugary snacks when she is tired or stressed. Her job stories mainly focus on speed, simple feedback and gradual habit improvement.

## Main Job Stories

- When I come home exhausted after a long workday, I want to log what I ate in under two minutes, so I can keep a food diary without it feeling like another task.

- When I have eaten a sugary snack because of stress, I want to see a healthier alternative suggested automatically, so I can slowly replace the habit without doing my own research.

- When I open the app each morning, I want to see my previous day's nutrition as clear icons rather than numbers, so I can decide how to adjust today's meals without reading complex charts.

- When I sign up for the first time, I want a guided setup that personalises my calorie and macronutrient targets, so I can start with relevant feedback straight away.

- When I feel I need more structured help, I want to find and connect with a nutrition professional inside the platform, so I do not need to search separately.

## Impact on the System

Rose's stories influenced the food diary, six daily meal slots, icon-based nutrition status, daily insight cards, personalised dietary suggestions, onboarding, personal settings and Find a Pro feature. These features were designed to make the app feel quick and supportive rather than overwhelming.

---

# Dr. James Okafor — Health Professional

Dr. Okafor is a registered nutritionist who manages many clients. His job stories focus on saving time, keeping client information in one place and identifying problems early.

## Main Job Stories

- When I sit down between back-to-back appointments, I want to scan all my clients' diary compliance in a single view, so I can quickly identify who needs attention.

- When a client has been inactive for several days, I want to receive an automatic alert, so I can follow up before the issue becomes worse.

- When I want to send follow-up advice after a consultation, I want to message a client directly through the platform, so the advice is recorded in one place.

- When I review a client's progress, I want to see their history, notes, meal plan, fitness plan and health analytics from one profile area, so I do not need to check several tools.

- When a new client asks to connect with me, I want to manage that request from my professional dashboard, so it fits into my existing workflow.

## Impact on the System

Dr. Okafor's stories influenced the professional dashboard, client search, compliance indicators, messaging, notifications, client notes, client history timeline, appointment management, meal plan editing and fitness plan editing. These features support a more efficient professional workflow.

---

# Marco Ferrari — Home Cook Subscriber

Marco is a postgraduate student with a limited budget and beginner cooking skills. His job stories focus on practical recipe discovery, cost, time and confidence when cooking.

## Main Job Stories

- When I have ingredients in my kitchen, I want to search for recipes using those ingredients, so I can cook without buying many extra items.

- When I browse recipes, I want to see cost and preparation time before opening the full recipe, so I can quickly decide whether it fits my budget and schedule.

- When I am unsure whether a recipe is worth trying, I want to read ratings and comments from other users, so I can make a better decision before spending time and money.

- When I find or cook a recipe I like, I want to save it to a favourites list, so I can find it again without repeating the same search.

- When I am actively cooking, I want a focused step-by-step mode, so I can follow the recipe without losing my place on the screen.

## Impact on the System

Marco's stories influenced ingredient-based recipe search, recipe cards with cost and time information, match count badges, recipe ratings, comments, favourites, custom recipe creation, recipe comparison and cooking mode. His needs helped make the recipe area more practical rather than only decorative.

---

# Sarah Thompson — Parent Subscriber

Sarah is a parent who needs quick, safe and accessible meal planning for her family. Her job stories focus on family nutrition, allergens, planning ahead and readability.

## Main Job Stories

- When I cook a meal for my family, I want to log it and immediately see a clear visual indicator, so I can understand whether the meal fits the day's nutrition goals.

- When I plan meals for the week, I want to use a meal planner with a calorie budget, so I can prepare ahead instead of deciding everything at the last minute.

- When I search for recipes, I want to filter out allergens and disliked ingredients, so I do not have to check every recipe manually.

- When I use the app while tired or in low light, I want a clear interface with readable contrast and simple icons, so I can understand the information quickly.

## Impact on the System

Sarah's stories influenced allergen filtering, excluded food settings, meal planning, recipe tag filters, dark mode, keyboard support and clear visual feedback. Her needs also helped justify accessibility-related improvements across the system.

---

# Job Stories to User Stories

The job stories were later converted into user stories with priorities, estimates and acceptance criteria. This made the requirements easier to test and easier to connect to final implementation.

| Job Story Focus | Example Feature | Related User Stories |
|---|---|---|
| Fast meal logging | Food diary | Story 1 |
| Simple nutrition feedback | Icon-based nutrition status | Story 4 |
| Healthier alternatives | Personalised suggestions | Story 5 |
| Recipe discovery | Ingredient search | Story 7 |
| Recipe decision-making | Cost, time, ratings and comments | Story 6, Story 8, Story 17 |
| Saving useful meals | Favourites and custom recipes | Story 9, Story 31 |
| Professional monitoring | Client dashboard | Story 10, Story 11 |
| Professional communication | Messaging and notifications | Story 12, Story 43 |
| Client progress review | Analytics, notes and timeline | Story 19, Story 26, Story 27 |
| Family safety | Allergen and excluded food filters | Story 23, Story 32 |
| Accessibility | Dark mode and keyboard support | Story 42, Story 44 |

## Notes

The job stories helped keep the project focused on real user situations. They also made it easier to explain why each major feature was included. Instead of saying the system has a diary, recipe search or dashboard simply because those are common health app features, the team could link each one back to a specific user need.