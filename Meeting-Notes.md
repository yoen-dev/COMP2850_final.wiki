# Meeting Notes

This page records the main team meetings held during the NourishWell project. The notes include the main discussion points, decisions made, and action items agreed by the team. These meetings helped us organise the project, divide responsibilities, review progress, and adjust our plans during development.

---

## Meeting 1 — Team Introduction and Project Overview

**Date:** 19 February 2025  
**Time:** 18:00–20:00  
**Location:** Laidlaw Library, University of Leeds  
**Attendees:** Che Lin, Tengchuan Jiang, Chin Pang Chan, Baiyi He  
**Organised by:** Che Lin  
**Minutes by:** Che Lin  

### Discussion Points

This was the first in-person meeting for the team. Each member introduced themselves, including their background, technical experience and general availability. This helped the team understand each member’s working style before starting development.

The team then reviewed the COMP2850 project specification together. We identified the core requirements of the healthy eating application, including a food diary and nutrition tracking system for subscribers, tools for health professionals to monitor and advise clients, and a home cooking or recipe section to encourage healthy eating.

We also confirmed that the system would need to support two different user types: subscribers and health professionals. This distinction was important because it affected both the user interface and the back-end structure.

The team briefly discussed the technology direction. At this point, the back-end was provisionally discussed in relation to Kotlin-based development, while the front-end approach was left open for further discussion.

### Action Items

| Action | Owner |
|---|---|
| Set up the GitHub repository and add all members | Che Lin |
| Re-read the project specification individually | All |
| Research back-end project setup | Chin Pang Chan, Baiyi He |
| Draft an initial feature list and development allocation document | Che Lin |

---

## Meeting 2 — Task Allocation and Development Planning

**Date:** 11 March 2025  
**Time:** 16:00–18:00  
**Location:** Online, Microsoft Teams  
**Attendees:** Che Lin, Tengchuan Jiang, Chin Pang Chan, Baiyi He  
**Organised by:** Che Lin  
**Minutes by:** Che Lin  

### Discussion Points

The team reviewed the project specification again and started to prioritise features. We used the MoSCoW method to separate must-have features from should-have features. The must-have features were treated as the minimum version of the system, while the should-have features would be added if time allowed.

A development allocation document was shared and discussed. The team agreed that Che Lin and Tengchuan Jiang would mainly work on the front-end pages, UI components and user interactions. Chin Pang Chan and Baiyi He would mainly focus on the back-end API, database and server logic. We also agreed that the boundaries might shift if one side needed support from the other.

The team also discussed the front-end design direction. A design proposal was presented and reviewed by the team. It was agreed that the design should support a clear, healthy-eating style and make the user journeys easy to follow.

The GitHub workflow was also discussed. The team agreed that development should take place on branches rather than directly on `main`, and that pull requests should be used before merging finished work.

### GitHub Workflow Agreed

- Development should be done on feature branches.
- Code should not be pushed directly to `main`.
- Pull requests should be used before merging into `main`.
- At least one other team member should review a pull request before it is merged.
- Commit messages should clearly describe the change made.

### Action Items

| Action | Owner |
|---|---|
| Begin front-end page structure and navigation | Che Lin, Tengchuan Jiang |
| Set up the back-end project and design the database schema | Chin Pang Chan, Baiyi He |
| Publish the front-end design proposal to the group | Che Lin |
| Update personas and user stories based on team feedback | Che Lin |
| Create user story cards on the GitHub Project Board | Che Lin |

---

## Meeting 3 — Back-End Progress Check

**Date:** 20 March 2025  
**Time:** 16:00–18:00  
**Location:** Online, Microsoft Teams  
**Attendees:** Che Lin, Chin Pang Chan, Baiyi He  
**Organised by:** Che Lin  
**Minutes by:** Che Lin  

### Discussion Points

This meeting focused mainly on back-end progress. Chin Pang Chan and Baiyi He reported that the database schema design was still in progress and that the basic project structure had been set up. However, most feature development had not fully started yet.

Che Lin also explained the current front-end progress and discussed how the front-end and back-end should connect. The team started to identify which API endpoints should be prioritised first, especially those needed for the homepage, login and registration pages.

The team agreed that the back-end should move into feature development as soon as possible so that front-end and back-end integration could begin earlier.

### Action Items

| Action | Owner |
|---|---|
| Continue database schema design and begin feature development | Chin Pang Chan, Baiyi He |
| Complete homepage and login page front-end | Che Lin |
| Prepare an integration guide for connecting front-end pages with back-end APIs | Che Lin |

---

## Meeting 4 — Front-End Design Review and Feature Scope

**Date:** 22 March 2025  
**Time:** 16:00–18:00  
**Location:** Online, Microsoft Teams  
**Attendees:** Che Lin, Tengchuan Jiang, Chin Pang Chan, Baiyi He  
**Organised by:** Che Lin  
**Minutes by:** Che Lin  

### Discussion Points

This meeting focused on front-end design and feature scope. After the earlier design discussion, another design proposal was produced, so the team reviewed the two approaches side by side. The main differences were visual style, component complexity and how clearly each design matched the personas and project requirements.

The team compared the designs against the marking criteria and the personas. The agreed direction was to use a typography-led design with a teal and neutral colour palette, custom cards, sidebar navigation and clear dashboard-style components. The team felt this approach better supported the user needs, especially for users who needed quick visual feedback and simple navigation.

The team also discussed additional features that could be included if the core features were achievable. These included exercise logging, recipe comparison, a meal planner, onboarding guidance, personal settings, appointment management, per-client meal plan editing and client health analytics.

### Action Items

| Action | Owner |
|---|---|
| Continue front-end development using the agreed design direction | Che Lin |
| Update user stories to include extended features | Che Lin |
| Update the design specification document | Che Lin |
| Continue back-end schema and API development | Chin Pang Chan, Baiyi He |

---

## Reflection on Meetings

The meetings helped the team move from early planning to clearer task allocation and implementation. The first meetings were useful for understanding the project requirements and deciding who would work on each area. Later meetings became more focused on integration, design consistency and feature scope.

One issue that appeared during the project was that front-end and back-end progress did not always move at the same speed. Because of this, the team needed to communicate regularly to make sure the pages, API routes and database work could still connect properly. In future projects, it would be useful to record progress more consistently after each meeting and link action items directly to the GitHub Project Board.