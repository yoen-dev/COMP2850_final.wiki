# NourishWell Wiki

## Overview

NourishWell is a web-based healthy eating application developed for the COMP2850 Software Engineering group project. The system is designed to help users record meals, understand calorie intake, search for healthy recipes, and receive useful food or meal suggestions.

The project is not only a simple calorie calculator. It is designed as a more complete healthy eating tool. A normal subscriber can use the system to track daily meals, view nutrition information, search for recipes, and manage personal health-related goals. A professional user can support clients through plans, messages, appointments, progress monitoring, and other professional tools.

This Wiki records the main documentation for the project, including planning work, user research, design decisions, meeting notes, testing strategy, diagrams, and development requirements.

## Wiki Contents

### Requirements and Planning
- [Personas v1](Personas-v1) | [v2](Personas-v2) | [v3](Personas-v3) | [v4](Personas-v4)
- [Job Stories](Job-Stories)
- [User Stories v1](User-Stories-v1) | [v2](User-Stories-v2) | [v3](User-Stories-v3) | [v4](User-Stories-v4)
- [Design and Development Requirements](Design-and-Development-Requirements)

### Design and Testing
- [Design Specification](Design-Specification)
- [Backend API Documentation](Backend-API-Documentation)
- [Wireframes and UI Changes](Wireframes-and-UI-Changes)
- [Testing Strategy](Testing-Strategy)
- [Testing - Backend (Integration & Unit)](Testing---Backend-(Integration-&-Unit))
- [Testing - Frontend (Playwright & Accessibility)](Testing---Frontend-(Playwright-&-Accessibility))
- [UX Test Record - UP-001](UX-Test-Record--UP-001)
- [UX Test Record - UP-002](UX-Test-Record--UP-002)
- [UX Test Record - UP-003](UX-Test-Record--UP-003)
- [UX Test Record - UP-004](UX-Test-Record--UP-004)

### Project Management
- [Meeting Notes](Meeting-Notes)
- [Retrospectives](Retrospectives)
- [Git Conventions](Git-Conventions)
- [Database and Class Diagrams](Database-and-Class-Diagrams)
## Team Members

Our team has four members:

- **Che Lin** — Frontend development, documentation, design, and project coordination
- **Tengchuan Jiang** — Frontend testing, Wiki uploads
- **Chin Pang Chan** — Backend development
- **Baiyi He** — Backend development

In practice, the work was divided into front-end and back-end areas. Two members mainly focused on the user-facing pages, layout, interface design, and front-end behaviour, while the other two mainly worked on the back-end logic, database, and API development.

Although the responsibilities were divided, the two sides still needed to stay connected. The front-end pages depended on the data and API routes provided by the back-end, while the back-end functions needed to support the user journeys shown in the interface.

## Main Features

The main features of NourishWell include:

### Core Features
- Landing page introducing the system
- User login and registration
- Subscriber and professional role selection
- Food diary and meal logging
- Calorie and nutrition tracking
- Recipe browsing and searching
- Recipe favourites, ratings and comments
- Exercise tracking
- Meal and exercise plan management

### Professional Features
- Professional dashboard for client monitoring
- Messages and notifications
- Appointment management
- Client health analytics

### Extended Features
- Community forum with posts, comments, and replies
- Subscriber–professional binding system
- CSV data export for diary and progress tracking
- Developer changelog
- Dark mode and WCAG 2.1 AA accessibility compliance

These features were chosen because they support the main user journeys identified during the early planning stage.

## Repository and Technologies

The project uses HTML, CSS and JavaScript for the front-end interface. Kotlin and Spring Boot are used for the back-end server and API routes. H2 is used as the development database. Chart.js is used for chart-based visual summaries, and authentication is supported using JWT and BCrypt.

GitHub was used for version control, code review and project documentation. The Wiki stores planning and design documentation, while the GitHub Project Board was used to track user stories, tasks, issues and bugs during development.

The application can be run locally with:

```bash
cd /workspaces/COMP2850_final/backend/goodfood
./gradlew bootRun
```

## Documentation Version History

This Wiki contains iterative versions of key planning documents:

- **Personas:** v1 (Week 4) → v2 (Week 6) → v3 (Week 8) → v4 (Week 10)
- **User Stories:** v1 (Week 4) → v2 (Week 6) → v3 (Week 8) → v4 (Week 10)

These iterations reflect how the project scope and understanding of user needs evolved throughout development.