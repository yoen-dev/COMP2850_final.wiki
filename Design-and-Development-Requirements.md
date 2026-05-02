# Design and Development Requirements

This page records how the team translated the personas and user stories into practical front-end and back-end development tasks. It was used as a planning document to connect user needs with interface design, API design and database requirements.

The aim was to avoid building features in isolation. Each major function was linked to a persona pain point and then divided into front-end and back-end responsibilities.

## Overview by Persona

| Persona | Main User Need | Front-End Focus | Back-End Focus |
|---|---|---|---|
| Rose | Track meals and understand nutrition simply | Food diary, icon dashboard, insight cards, suggestions | Diary API, nutrition calculation, recommendation logic |
| Dr. James Okafor | Monitor clients and send advice efficiently | Client dashboard, status indicators, messages, alerts | Role-based access, client data APIs, messaging, notifications |
| Marco | Find affordable recipes using available ingredients | Ingredient search, recipe cards, ratings, favourites | Recipe search, match ranking, ratings, comments, favourites |
| Sarah | Plan safe and healthy family meals | Allergen filters, family-friendly recipes, accessible UI | Recipe filters, nutrition API, favourites, preference storage |

---

## Rose — Subscriber Requirements

Rose needed a fast and low-effort way to track meals and understand whether her diet was balanced. This led to a focus on diary logging, icon-based nutrition feedback and personalised suggestions.

### Food Diary

| Front-End Requirement | Back-End Requirement |
|---|---|
| Meal entry form with food name, portion and meal slot | API route for creating diary entries |
| Daily view showing logged meals | API route for retrieving diary entries by date |
| Edit and delete controls | API routes for updating and deleting entries |
| Clear validation messages | Server-side validation for incomplete or invalid data |

### Icon-Based Nutrition Summary

| Front-End Requirement | Back-End Requirement |
|---|---|
| Green, amber and red nutrition indicators | Nutrition calculation based on diary entries |
| Plain-language explanation when an icon is selected | API response including nutrient status |
| Weekly trend summary | API route for retrieving weekly nutrition data |

### Personalised Suggestions

| Front-End Requirement | Back-End Requirement |
|---|---|
| Suggestion cards on the dashboard or diary page | Suggestion generation from recent diary patterns |
| Save or dismiss suggestion controls | Storage for suggestion state |
| Simple explanation of why a suggestion appears | Reason text returned by the API |

---

## Dr. James Okafor — Professional Requirements

Dr. Okafor needed to manage clients quickly and safely. The system therefore needed a professional dashboard, client progress indicators, messaging and alerts.

### Client Dashboard

| Front-End Requirement | Back-End Requirement |
|---|---|
| Table or sidebar listing assigned clients | API route returning clients assigned to a professional |
| Colour-coded status indicators | Compliance score and status calculation |
| Client search and filtering | Query support or front-end filtering |
| Client profile page | API route for detailed client data |

### Messaging

| Front-End Requirement | Back-End Requirement |
|---|---|
| Message input and send button | API route for sending messages |
| Conversation history with timestamps | API route for retrieving messages |
| Unread message indicators | Notification or read-state storage |
| Empty message validation | Server-side validation for message body |

### Alerts and Notifications

| Front-End Requirement | Back-End Requirement |
|---|---|
| Alert badge on dashboard | Inactivity detection logic |
| Alert details for inactive clients | Data about last diary entry and alert reason |
| Real-time or refreshed notifications | Notification API or WebSocket support |

---

## Marco — Home Cook Requirements

Marco needed support for practical recipe discovery. The design needed to make recipes easy to compare before opening the full detail page.

### Recipe Search

| Front-End Requirement | Back-End Requirement |
|---|---|
| Ingredient input with removable tags | Recipe search by ingredient list |
| Search results ranked by ingredient match | Match scoring logic |
| Match count shown on recipe cards | API response including match data |
| Clear empty-state or validation message | Validation for empty ingredient search |

### Recipe Cards and Details

| Front-End Requirement | Back-End Requirement |
|---|---|
| Cost and preparation time shown on cards | Recipe data fields for cost and time |
| Recipe detail page with ingredients and steps | API route for individual recipe details |
| Tags such as healthy, vegan or high-protein | Tag storage and filtering logic |

### Community and Favourites

| Front-End Requirement | Back-End Requirement |
|---|---|
| Star rating component | API route for submitting ratings |
| Comment input and comment list | API routes for comments |
| Favourite button on card or detail page | API routes for saving and removing favourites |
| Favourites page | API route for retrieving saved recipes |

---

## Sarah — Parent Subscriber Requirements

Sarah needed fast, safe and accessible family meal support. Her requirements influenced allergen filtering, family-friendly recipe tags and accessibility decisions.

### Family-Friendly Search

| Front-End Requirement | Back-End Requirement |
|---|---|
| Recipe filters for family-friendly or kid-friendly meals | Recipe tags in database |
| Allergen filter controls | Recipe allergen metadata |
| Excluded food settings | User preference storage |

### Nutrition Feedback

| Front-End Requirement | Back-End Requirement |
|---|---|
| Icon-based daily nutrition summary | Shared nutrition calculation API |
| Plain-language explanations | Nutrient status response |
| Quick feedback after logging food | Diary and nutrition data synchronisation |

### Accessibility

| Front-End Requirement | Back-End Requirement |
|---|---|
| Readable colour contrast | No direct back-end dependency |
| Keyboard-accessible controls | No direct back-end dependency |
| Clear labels and semantic buttons | No direct back-end dependency |
| Dark mode support | User preference storage if saved persistently |

---

## Shared Foundation

Some requirements were shared across all personas.

### Authentication and Role Management

| Front-End Requirement | Back-End Requirement |
|---|---|
| Registration form with role selector | User creation endpoint |
| Login form with email and password | Authentication endpoint |
| Password validation feedback | Password validation and hashing |
| Redirect to subscriber or professional dashboard | Role-based routing |
| Protected pages | JWT or session-based access control |

### Client–Professional Relationship

| Front-End Requirement | Back-End Requirement |
|---|---|
| Subscriber can find and request a professional | Bind request API |
| Professional can accept or reject requests | Relationship management endpoint |
| Connected professional shown in subscriber area | Client-professional relationship table |
| Client appears in professional dashboard | Query assigned clients |

---

## Why This Planning Was Useful

This requirements breakdown helped the team see which parts of the system depended on each other. For example, the front-end registration form needed the back-end authentication route before it could work fully. The professional dashboard needed client data, diary summaries and role-based access before it could become more than a static page.

The document also helped connect design decisions to user needs. Instead of adding features randomly, the team could trace many major features back to a persona and a user story. This made the project easier to explain and helped with testing because each important function had a clear expected behaviour.