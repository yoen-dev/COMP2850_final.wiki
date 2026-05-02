# Personas

This page summarises the final personas used for the NourishWell project. The purpose of the personas was to help the team design around real user needs rather than only listing technical features.

The final version of the personas was developed through several iterations. Earlier versions focused on the core project brief, while later versions were updated as the front-end design, user stories and implemented features became clearer.

## Version History

| Version | Stage | Main Change |
|---|---|---|
| v1 | Week 4 | Initial four personas created from the project brief and needs-finding work |
| v2 | Week 6 | Goals updated after new features were identified during front-end development |
| v3 | Week 8 | Personas updated to reflect dashboard insights, allergen filtering, client search and professional notes |
| v4 | Week 10 | Final version checked against the implemented system and linked to final user stories |

---

## Rose — Subscriber

**Role:** Executive Assistant at a media company  
**Main need:** A fast and simple way to log meals, understand nutrition, and receive small practical suggestions.

Rose has long working hours and often chooses takeaway or high-sugar snacks when she is tired or stressed. She does not want a complicated diet app full of numbers and charts. She needs a system that gives quick feedback and helps her make small improvements without making healthy eating feel like another task.

### Key Pain Points

- Complex health apps feel intimidating.
- She often forgets to check separate pages unless the dashboard gives clear prompts.
- Extreme diet attempts are difficult to maintain.
- She lives alone and has limited support for cooking or diet planning.

### Key Job Stories

- When I come home tired after work, I want to log what I ate quickly, so I can keep a diary without it feeling like extra work.
- When I eat a sugary snack because of stress, I want to see a healthier alternative, so I can gradually improve my habit.
- When I open the app in the morning, I want to see clear icons instead of charts, so I can understand my nutrition at a glance.

### Design Impact

Rose influenced the food diary, icon-based nutrition status, daily insight cards, personalised suggestions, onboarding flow, CSV export and Find a Pro feature.

---

## Dr. James Okafor — Health Professional

**Role:** Registered Nutritionist  
**Main need:** A single professional dashboard to monitor clients, identify issues and communicate advice.

Dr. Okafor manages many clients and does not have time to open every profile manually before appointments. He needs quick visual indicators, reliable client data and in-system communication so that advice and progress can be recorded in one place.

### Key Pain Points

- Client information is fragmented across different tools.
- He has to open each profile individually to check progress.
- Advice is often sent through phone or email instead of being recorded in the system.
- Client inactivity may not be noticed until the next appointment.

### Key Job Stories

- When I have appointments close together, I want to scan all client statuses quickly, so I can identify who needs attention.
- When a client has been inactive for several days, I want to receive an alert, so I can follow up earlier.
- When I review a client, I want notes, plans, analytics and messages in one place, so I do not need external records.

### Design Impact

Dr. Okafor influenced the professional dashboard, client compliance indicators, messaging system, appointment management, client notes, client history timeline, fitness plans and real-time notifications.

---

## Marco Ferrari — Subscriber

**Role:** Postgraduate student and beginner home cook  
**Main need:** A practical way to find recipes based on ingredients, time, cost and other users’ feedback.

Marco wants to cook more often but has a limited budget and basic cooking skills. He often has ingredients available but struggles to find recipes that match them. He also wants to know whether a recipe is affordable and quick before opening the full page.

### Key Pain Points

- Generic recipe searches often require ingredients he does not have.
- Cost and preparation time are not always visible early enough.
- He wants to learn from other users before trying a recipe.
- He wants to save recipes he enjoyed so he can find them again.

### Key Job Stories

- When I have ingredients in my kitchen, I want to search by those ingredients, so I can cook without buying many extra items.
- When I browse recipes, I want to see cost and time immediately, so I can choose something realistic.
- When I find a recipe I like, I want to save it quickly, so I can cook it again later.

### Design Impact

Marco influenced ingredient-based recipe search, recipe cards with cost and time badges, favourites, community ratings, comments, replies and custom recipe creation.

---

## Sarah Thompson — Parent Subscriber

**Role:** Parent managing family meals  
**Main need:** A quick and accessible way to check whether family meals are healthy and suitable for children.

Sarah has a busy schedule and needs an interface that is easy to understand during rushed moments. She wants family-friendly recipes, allergen filtering and clear nutrition feedback without needing to read long explanations or interpret complex nutrition labels.

### Key Pain Points

- She has limited time to plan family meals.
- Nutrition labels can be difficult to interpret quickly.
- Children may have allergens, dislikes or food restrictions.
- She needs readable contrast, keyboard support and clear labels.

### Key Job Stories

- When I prepare family meals, I want quick visual feedback, so I can tell whether the meal is suitable.
- When I search for recipes, I want to filter out allergens, so I can avoid unsafe options.
- When I use the app in low-light or rushed moments, I want readable contrast and clear navigation, so I can use it comfortably.

### Design Impact

Sarah influenced the icon-based nutrition dashboard, family-friendly recipe filtering, allergen filtering, excluded food settings, dark mode and accessibility support.

---

## Persona to System Design Impact

| Persona | Pain Point | Design Decision | Related Stories |
|---|---|---|---|
| Rose | Complex apps feel intimidating | Icon-based nutrition status instead of raw numbers | Story 4, Story 22 |
| Rose | Forgets to check separate pages | Daily insight cards on the dashboard | Story 22 |
| Rose | Needs gradual habit change | Personalised suggestions based on logged patterns | Story 5 |
| Dr. Okafor | Must review clients quickly | Professional dashboard with compliance indicators | Story 10, Story 11 |
| Dr. Okafor | Advice is fragmented | In-system messaging and notes | Story 12, Story 26, Story 35 |
| Marco | Wants recipes using available ingredients | Ingredient-based recipe search | Story 7 |
| Marco | Needs cost and time before opening a recipe | Cost and preparation time shown on recipe cards | Story 6, Story 17 |
| Sarah | Needs safe family recipes | Allergen filtering and excluded food settings | Story 23, Story 32 |
| Sarah | Needs accessible use in rushed moments | Dark mode and WCAG 2.1 AA support | Story 42, Story 44 |

## Notes

The final personas were not only used as background descriptions. They were linked to user stories, design decisions and testing priorities. This helped the team justify why features such as the food diary, professional dashboard, allergen filters and accessibility improvements were included in the final system.