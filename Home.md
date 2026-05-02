# NourishWell Wiki

## Overview

NourishWell is a web-based healthy eating application developed for the COMP2850 Software Engineering group project. The system is designed to help users record meals, understand calorie intake, search for healthy recipes and receive useful food or meal suggestions.

The idea behind the project was not only to build a calorie calculator, but to create a more complete healthy eating tool. A normal subscriber should be able to use the system to track daily meals and find suitable recipes, while a professional user should be able to support clients through plans, messages, appointments and progress monitoring.

This Wiki records the main documentation for the project, including our planning work, user research, design decisions, diagrams, meeting notes and testing strategy.

## Team Members

Our team has four members:

- Chenzhan Peng
- Che Lin
- Baiyi He
- Tengchuan Jiang

In practice, the work was divided into front-end and back-end areas. Two members mainly focused on the user-facing pages, layout and interface design, while the other two mainly worked on the back-end logic, database and API routes. The two sides still needed to stay connected, because the front-end pages depended on the data and functions provided by the back-end.

## Main Features

The main features of NourishWell include:

- Landing page introducing the system
- User login and registration
- Subscriber and professional role selection
- Food diary and meal logging
- Calorie and nutrition tracking
- Recipe browsing and searching
- Recipe favourites, ratings and comments
- Exercise tracking
- Meal and exercise plan management
- Professional dashboard for client monitoring
- Messages and notifications
- Appointment-related features

These features were chosen because they support the main user journeys identified during the early planning stage.

## Repository and Technologies

The project uses HTML, CSS and JavaScript for the front-end interface. Kotlin and Ktor are used for the back-end server and API routes. The project also uses database integration to store users, recipes, diary entries, plans and other system data.

GitHub was used for version control, code review and project documentation. The Wiki stores planning and design documentation, while the GitHub Project board was used to track user stories, tasks, issues and bugs during development.

## Requirements and User-Centred Design

At the start of the project, we created personas, job stories and user stories to help define what the system should do. These documents helped us think about the system from the user’s point of view rather than only from a technical perspective.

For example, a subscriber persona helped us focus on simple meal logging, clear nutrition information and recipe discovery. A professional persona helped us justify features such as client monitoring, messaging and plan management.

As development continued, some ideas were adjusted because they were too broad for the project timeframe. We focused on the features that best supported the main user needs and could realistically be implemented.

## Front-End Design

The front-end design aimed to make the system clear, modern and easy to use. During the design stage, we looked at similar healthy eating, recipe and calorie-tracking applications for inspiration. We mainly used these references to think about layout, navigation, colours and how nutrition information could be displayed clearly.

The landing page introduces the purpose of NourishWell and guides users towards login or registration. The authentication section supports both subscriber and professional users. When the professional role is selected, the registration form shows an additional licence field, because professional users have different responsibilities from normal subscribers.

Some parts of the design changed during development as the pages were connected to real functions. For example, registration became more detailed after adding role selection, password validation and API integration.

## Testing Strategy

Testing was used to check that the system worked correctly, not just that the pages looked complete. The front-end functional tests focused on user-facing behaviour, especially the landing page and authentication flow.

The tests covered files such as `index.html`, `api.js` and `patch_index.js`. They checked whether the landing page displayed correctly, whether the Log in and Get started buttons opened the correct forms, whether empty forms showed validation errors, and whether password requirements updated when the user typed.

The tests also checked professional role selection, the professional licence field, password visibility toggling, and success or error messages after login and registration. The shared `api.js` client layer was tested to confirm that login and registration requests were sent to the correct endpoints and that returned user data was saved in `sessionStorage`.

One improvement for the future would be to connect tests more directly to user stories and acceptance criteria from the beginning, instead of writing some tests after the pages were already mostly complete.

## Meeting Notes and Retrospectives

The team used meetings and online messages to discuss progress, divide tasks and solve problems. Early meetings focused more on requirements, personas, job stories and the overall project direction. Later meetings focused more on implementation, integration and testing.

During the holiday period, we could not always meet in person, so online communication became more important. We used messages to confirm progress and check whether front-end and back-end work still matched. This worked reasonably well, but it also showed that clearer task tracking would have made progress easier to follow.

Retrospectives were used to reflect on how the team was working. One outcome was that we needed clearer division between front-end and back-end work, while still checking integration points regularly.

## Diagrams

The Wiki includes database and class diagrams to explain the structure of the system.

The database diagram shows how key data is stored and connected, including users, diary entries, recipes, comments, plans, appointments and professional-client relationships.

The class diagram explains the main back-end structure and how the modules relate to each other. These diagrams help make the system easier to understand and also helped the team agree on how data should move between the front-end, API layer, back-end logic and database.

## Wiki Pages

The Wiki is organised into the following pages:

- [Project Overview](Project-Overview)
- [Meeting Notes](Meeting-Notes)
- [Retrospectives](Retrospectives)
- [Personas](Personas)
- [Job Stories](Job-Stories)
- [User Stories](User-Stories)
- [Design and Planning](Design-and-Planning)
- [Wireframes and UI Changes](Wireframes-and-UI-Changes)
- [Database Diagram](Database-Diagram)
- [Class Diagram](Class-Diagram)
- [Testing Strategy](Testing-Strategy)
- [GitHub Project Board](GitHub-Project-Board)
- [Final System Summary](Final-System-Summary)

## Future Improvements

There are still parts of the system that could be improved. More functional tests could be added for the diary, recipe, professional dashboard and client management pages. Accessibility testing could also be extended, especially for smaller screens and different user needs.

Another improvement would be to use the GitHub Project board more consistently throughout the project. This would make it easier to see which tasks are completed, which are still in progress, and which issues are blocking other work.

If we continued the project, we would also improve the link between user stories, acceptance criteria and tests. This would make the documentation and testing process stronger and easier to follow.
