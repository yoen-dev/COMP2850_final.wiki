## Initial Wireframes and Implementation (Week 4 — 12 March 2025)

On 12 March 2025, the first wireframes were created and immediately implemented in HTML. The hand-drawn sketches established the basic layout, and the initial HTML versions brought those designs to life with simple styling. After reviewing the initial implementation, Che Lin identified accessibility issues with color contrast and revised the design on the same day.

### Landing Page

**Initial wireframe sketch:**

<img src="https://github.com/user-attachments/assets/73a386a0-3ecf-47cd-b558-cda07ce2ffdc" width="600" alt="Landing Page Wireframe" />

**First HTML implementation:**

<img src="https://github.com/user-attachments/assets/cd132abd-12a8-45c5-9065-35fedcbc84f9" width="700" alt="First HTML Landing Page" />

**Design decisions:**
- NourishWell logo and branding in the top-left corner
- Clear "Log in" and "Get Started" buttons in the top-right
- Prominent central tagline: "Good Food & Healthy Eating — Eat with intention. Feel well."
- Brief explanatory text communicating the system's core value: "Log your meals, understand your nutrition at a glance, and discover recipes you'll actually enjoy - without the overwhelming charts."
- "Start for free" call-to-action button guiding users to register
- Dashboard preview mockup on the right side showing nutrition visualization
- Soft pastel color scheme for a calm, welcoming aesthetic

**Design rationale:**
Based on Rose and Sarah's needs — they need to quickly understand the system's value without reading lengthy text. Visual elements (dashboard preview, cards) allow users to immediately see the system's core functionality.

**Revised implementation (improved contrast):**

<img src="https://github.com/user-attachments/assets/4fc63aa7-6c64-45a8-91dc-7eba8f92d3d5" width="700" alt="Revised Landing Page with Better Contrast" />

**Accessibility improvements:**
- Navigation bar changed from light beige to dark teal/black for better text contrast
- "Get started" button changed to solid dark background instead of light green
- Secondary feature navigation bar added below header with dark background
- Dashboard preview mockup switched to dark theme for consistency
- All text now meets WCAG 2.1 AA contrast requirements

**Revision rationale:**
Based on Sarah's accessibility needs and WCAG compliance requirements. The original soft pastel design failed contrast testing, making it difficult for users with visual impairments to read. The darker color scheme ensures readability while maintaining the calm, professional aesthetic.

---

### Login Interface

**Initial wireframe sketch:**

<img src="https://github.com/user-attachments/assets/650da50d-edc8-427b-ad06-7218ea095ea9" width="600" alt="Login Interface Wireframe" />

**First HTML implementation:**

<img src="https://github.com/user-attachments/assets/2d3d80f3-b175-4242-aa1b-4b0a738bb06c" width="700" alt="First HTML Login Page" />

**Design decisions:**
- Left sidebar displaying brand information: "Good Food, Understood" with simple icon
- Right white main content area containing the login form
- Friendly "Welcome back" greeting with subtitle "Sign in to your NourishWell account"
- Standard login form: email address, password (with show/hide toggle)
- "Sign in" primary button
- "Don't have an account? Create one free" prompt at the bottom guiding to registration
- Feature cards on sidebar highlighting key system benefits

**Design rationale:**
Simple and clear login process matching all personas' needs — quick login without complicated steps. Password visibility toggle improves usability. Sidebar feature highlights remind users of the system's value.

**Revised implementation (improved contrast):**

<img src="https://github.com/user-attachments/assets/58ab995b-2e2f-46a1-a21a-8058f8bfdc0a" width="700" alt="Revised Login Page with Better Contrast" />

**Accessibility improvements:**
- Sidebar background darkened from grey to deep teal/green
- "understood" text changed to teal for visual interest while maintaining contrast
- Feature cards on sidebar use darker backgrounds with clearer text
- "Sign in" button changed to solid dark teal with white text
- "Create one free" link uses teal color matching brand identity
- All interactive elements now have clear focus states

**Revision rationale:**
Matching the landing page improvements, the login interface needed higher contrast for better accessibility. The deep teal color scheme creates a cohesive brand identity across both pages while ensuring all text remains readable for users with visual impairments.

---

## Further Refinement — Alignment with Original Vision (19 March 2025)

After the initial accessibility improvements, Che Lin revisited the original wireframe sketches and noticed the implementation had diverged from the hand-drawn concept. On 19 March, a further revision was made to better align with the original design vision.

### Landing Page — Refined Implementation

**Final implementation:**

<img src="https://github.com/user-attachments/assets/eed8a565-c132-4708-9fdc-ab7f305e5c41" width="700" alt="Final Refined Landing Page" />

**Key refinements:**
- Dashboard preview cards repositioned to the right side, matching the original wireframe layout
- "Today's Diary" card added showing logged meals with calorie counts
- "Tonight's Recipe" card displays suggested meal (Quick Shakshuka) with cooking time
- "Gentle Suggestion" card shows personalized dietary advice (swap bubble tea for sparkling water)
- Nutrition status badges ("Sugar high", "Fibre good") provide quick visual feedback
- Feature navigation bar now displays all key system capabilities in a scrolling ticker
- Dashboard mockup uses detailed nutrition breakdown with macronutrient percentages
- Overall layout now closely mirrors the original hand-drawn wireframe design

**Design rationale:**
This revision brought the implementation back in line with the original wireframe concept. The right-side preview cards demonstrate the system's core value proposition more clearly — showing users exactly what they'll see after signing up. The feature ticker addresses Rose's need to understand capabilities at a glance, while the nutrition badges and gentle suggestions align with her preference for simple, non-judgmental feedback.

**Connection to personas:**
- **Rose:** Simple visual feedback (nutrition badges), gentle suggestions instead of strict restrictions
- **Sarah:** Clear calorie tracking visible on diary card, easy-to-understand nutrition status
- **Marco:** Recipe suggestion with time estimate helps quick meal decisions
- **Dr. Okafor:** Professional dashboard feature visible in navigation ticker

---

## Registration Page Design and Multi-Page Integration (22 March 2025)

After completing the landing page and login interface, Che Lin designed and implemented the registration page to allow new users to create accounts and select their role (subscriber or professional).

### Registration Page

**Subscriber registration wireframe:**

<img src="https://github.com/user-attachments/assets/0443b45d-96c6-4d2a-9c80-5cbb05adc4f5" width="600" alt="Professional Registration Wireframe" />

This sketch shows the standard registration flow for subscriber users without the professional license field.

**Professional registration wireframe:**

<img src="https://github.com/user-attachments/assets/ad8864a3-e004-441e-a67d-e0cc02bda76e" width="600" alt="Subscriber Registration Wireframe" />

This sketch includes the additional Professional Licence Number field that appears when the Professional role is selected.

**Design decisions:**
- "Create your account" heading with "Who are you joining as?" subtitle
- Two role selection cards: Subscriber and Professional
- Subscriber card: "Track meals, discover recipes, get personal suggestions"
- Professional card: "Manage clients, monitor progress, send nutritional advice"
- Form fields: First Name, Middle Name (optional), Last Name, Email Address, Password
- Professional License Number field (conditional — only appears when Professional role is selected)
- Password security level indicator
- Terms of Service and Privacy Policy agreement
- "Already have an account? Sign in" link to login page
- "Back" button to return to home page

**Implementation:**

**Subscriber registration:**

<img src="https://github.com/user-attachments/assets/8c8c059c-bd06-48a4-afc3-c32a31b26aa8" width="700" alt="Subscriber Registration Implementation" />

When the Subscriber role is selected, the form displays standard fields without the professional license requirement.

**Professional registration:**

<img src="https://github.com/user-attachments/assets/646e3b39-3d9f-4ae4-bed8-e704b01d2bbb" width="700" alt="Professional Registration Implementation" />

When the Professional role is selected, an additional "Professional Licence No." field appears (e.g., NUT-2024-00123), ensuring only verified professionals can register with this role.

**Interactive features:**
- Role card selection with visual feedback (checkmark icon and orange border highlight on selected card)
- Conditional form field display: Professional License Number field only appears when Professional role is selected
- Password visibility toggle (eye icon)
- Real-time form validation
- Sidebar maintains consistent branding with feature highlights

**Design rationale:**
The registration page needed to clearly differentiate between subscriber and professional users while keeping the process simple. The two-card selection makes the choice obvious, and the conditional license number field ensures professionals provide credentials without cluttering the form for regular subscribers. This aligns with all personas' need for a quick, clear registration process — particularly Rose's need for speed and simplicity.

**Technical integration:**

On 22 March 2025, Che Lin consolidated the three separate HTML files (landing page, login page, registration page) into a single `index.html` file with JavaScript-based dynamic page switching. This created a seamless single-page application experience.

**Integration benefits:**
- No page reloads during navigation between landing, login, and registration
- Consistent branding and styling across all pages
- Simplified deployment (single HTML file instead of three)
- Faster user experience with instant page transitions
- Shared JavaScript functions for validation and API calls

---
## Design Conflict and Resolution (22 March 2025 — Evening)

After Che Lin had successfully consolidated the three-page design into a single HTML file with JavaScript-based page switching, a design conflict arose the same evening.

### The Conflict

On the evening of 22 March, Tengchuan Jiang shared a set of hand-drawn wireframes in the team group chat proposing a different design direction:

**Jiang's proposed wireframes:**

<img src="https://github.com/user-attachments/assets/069da719-1cf3-4c37-bec1-14e72107ee2c" width="700" alt="Jiang's Recipe Page Wireframe" />

<img src="https://github.com/user-attachments/assets/ece4058c-747b-42ef-80fc-2bf3b3ef18ab" width="700" alt="Jiang's Login Page Wireframe" />

<img src="https://github.com/user-attachments/assets/dc89f9c9-b17e-49ad-9fcf-131b4416f15c" width="700" alt="Jiang's Recipe Card Layout - Version 1" />

<img src="https://github.com/user-attachments/assets/ac38442f-9424-45ba-86ff-5d52043ca287" width="700" alt="Jiang's Meal Planner Wireframe - Version 1" />

<img src="https://github.com/user-attachments/assets/93b027e4-d397-4063-9274-34027a26c5c5" width="700" alt="Jiang's Meal Planner Wireframe - Version 2" />

<img src="https://github.com/user-attachments/assets/55cab491-a1d2-481b-ac49-05ef091b95fe" width="700" alt="Jiang's Recipe Card Layout - Version 2" />

<img src="https://github.com/user-attachments/assets/adf75d1c-4da5-4d6f-a5e7-299ecd8030e9" width="700" alt="Jiang's Personal Details Page Wireframe" />

**Jiang's proposed features:**
- Separate recipe submission page ("Submit Your Healthy Food")
- Different login page layout with simpler structure
- Recipe cards showing photo, method, calorie, nutrient, content
- Meal planner with 6-month calendar view and repeat functionality
- Personal details page for user profile management

### The Problem

By the time Jiang shared these wireframes, Che Lin had already:
- Designed and implemented the three-page authentication flow (landing, login, registration)
- Consolidated them into a single-page application
- Aligned the implementation with the original wireframes from 12 March
- Refined the design based on accessibility requirements

Additionally, Jiang's sketches had significant quality issues:
- **Lack of detail**: The wireframes were too rough and lacked sufficient detail for implementation
- **Missing specifications**: No clear indication of layout dimensions, spacing, or interaction patterns
- **Inconsistent with assessment criteria**: The designs did not address the documented requirements from personas and user stories

### Attempted Resolution

Che Lin attempted to discuss the issues with Jiang in the team chat on the evening of 22 March 2025.

**Key points from the discussion:**

- Che Lin questioned the quality and feasibility of Jiang's rough wireframes
- Che Lin pointed out that the design lacked professional detail and did not align with the project's requirements
- Jiang defended his approach, claiming it followed common web patterns
- When challenged, Jiang asked Che Lin to provide specific evidence from the assessment criteria showing why his design didn't meet the requirements
- Che Lin spent the evening (from 22 March into early 23 March) compiling the relevant sections from the assignment brief and marking rubric, demonstrating how the existing implementation met the required standards while Jiang's proposed redesign did not

**No response was received from Jiang after the assessment criteria documentation was provided (02:40, 23 March 2025).**
### Final Decision

**Decision recorded in Meeting Notes (Meeting 4 — 24 March 2025):**

The team decided to proceed with Che Lin's consolidated single-page design for the following reasons:

1. **Timeline**: The project was already in Week 4, and restarting with a new design would delay progress significantly
2. **Implementation complete**: Che Lin's version was already functional and tested
3. **Alignment with requirements**: The existing design already addressed the core user stories and persona needs documented in the assignment brief
4. **Accessibility compliance**: Che Lin's design had been revised to meet WCAG 2.1 AA standards as required by the rubric
5. **Professional quality**: The implemented version met the expected standard for a final deliverable


---
## Subscriber Dashboard Wireframes (22 March 2025 — Before Meeting 3)

Before Meeting 3 on 22 March, Che Lin created simple wireframe sketches of the subscriber dashboard and key user features to facilitate discussion during the meeting.

### Dashboard Wireframe

<img width="2360" height="1640" alt="未命名作品 4" src="https://github.com/user-attachments/assets/27c34057-219c-4c67-8e55-08b50286e044" />


**Key features illustrated:**
- Sidebar navigation (Record today, Recipe, Plan)
- Central calorie display (1920 kcal today)
- Weight/exercise analysis chart
- Quick action cards (Food, Sport)
- User menu (Personal details, Preferences, Log out)

### Meal Plan Wireframe

<img width="2360" height="1640" alt="未命名作品 2" src="https://github.com/user-attachments/assets/daa37838-4d6e-4bb5-8a68-2666bdf7cc7d" />

**Key features illustrated:**
- Daily meal structure (Breakfast, Lunch, Dinner)
- Meal slot placeholders (three circles per meal)
- "Ca charge" button for adding meals

### Recipe Page Wireframe

<img width="2360" height="1640" alt="未命名作品 3" src="https://github.com/user-attachments/assets/cf44f523-9a5c-4f2f-a754-823af2bc6910" />

**Key features illustrated:**
- Search bar at the top
- Recipe card grid layout
- Photo placeholders for each recipe

These simple sketches helped the team visualize the subscriber user journey 
---
## Additional Features and HTML Implementation (26 March 2025)

Following the design decisions made in Meeting 3 on 22 March, Che Lin expanded the subscriber interface wireframes to include two additional features: Favourites and Recipe Compare.

### My Favourites Wireframe

<img src="https://github.com/user-attachments/assets/c6d4e675-2ab9-4b41-bd25-af4f04778dfc" width="700" alt="My Favourites Wireframe" />

**Key features illustrated:**
- Sidebar navigation updated to include "Favourites" and "Recipe Compare" options
- Saved recipe cards with photo, name, star rating, and heart icon
- User menu in top right (Personal details, Preferences, Log out)

### Recipe Compare Wireframe

<img src="https://github.com/user-attachments/assets/3ce97bc9-156a-4dd4-939d-f8d9481859fd" width="700" alt="Recipe Compare Wireframe" />

**Key features illustrated:**
- Top section: Three recipe image slots with X buttons for removal, plus a table for comparison
- Bottom section: Bar chart comparing nutritional data (Kcal, Sugar, etc.) across selected recipes
- Allows users to compare up to three recipes side by side before choosing which to cook

**Design rationale:**
These features directly addressed Marco's persona needs — he needed a way to save recipes he'd tried and compare options based on cost, time, and nutrition before deciding which meal to prepare.

---

### HTML Implementation (26 March 2025)

On 26 March, Che Lin implemented all five wireframed pages in HTML, bringing the complete subscriber user journey to life.

#### Record Today Page

<img width="1463" height="840" alt="截屏2026-05-08 05 16 23" src="https://github.com/user-attachments/assets/b108e633-ea91-4618-b6f0-425826af5153" />

**Implementation features:**
- Daily food and exercise logging interface
- Quick entry forms for meals and activities
- Real-time calorie and nutrition tracking
- Integration with dashboard data

#### Recipe Page

<img width="1466" height="836" alt="截屏2026-05-08 05 16 44" src="https://github.com/user-attachments/assets/d1dd65ac-c146-43c4-8a50-3f43ac0857fb" />

**Implementation features:**
- Searchable recipe grid layout
- Recipe cards showing photo, name, preparation time, and cost
- Filter and sort functionality
- Integration with favourites system

#### Favourites Page

<img width="1470" height="840" alt="截屏2026-05-08 05 17 00" src="https://github.com/user-attachments/assets/ce9abfb3-7879-48d0-91b4-7752785ac83a" />

**Implementation features:**
- Saved recipes display with star ratings
- Heart icon to toggle favourite status
- Quick access to previously tried recipes
- Responsive card layout

#### Recipe Compare Page

<img width="1467" height="779" alt="截屏2026-05-08 05 17 18" src="https://github.com/user-attachments/assets/5d691933-0c1c-4800-b21f-e95d89b605db" />


**Implementation features:**
- Side-by-side comparison of up to three recipes
- Nutritional data table
- Bar chart visualization for easy comparison
- Add/remove recipe functionality

#### Meal Planner Page

<img width="1470" height="781" alt="截屏2026-05-08 05 17 34" src="https://github.com/user-attachments/assets/1c0f4349-fa48-4650-a9c9-eb634e13ae39" />

**Implementation features:**
- Weekly meal planning interface
- Breakfast, lunch, dinner slots for each day
- Drag-and-drop functionality (planned)
- Calorie budget tracking per day

**Overall implementation:**
These five HTML pages established the complete subscriber user journey and provided a foundation for backend integration in the following weeks. The consistent sidebar navigation and user menu created a cohesive experience across all pages.

---
## Frontend Development Completion (26 March - 15 April 2025)

After completing the initial subscriber interface on 26 March, Che Lin continued frontend development, adding the professional dashboard, help centres for both user types, and onboarding flows for new users. All frontend work was completed by 15 April.

### Professional Dashboard

**Wireframe:**

<img width="2360" height="1640" alt="未命名作品" src="https://github.com/user-attachments/assets/0a93acbf-ba0a-4cc1-903c-9a405c8ca491" />

**Key features illustrated:**
- Client list with status indicators
- Search functionality
- Client metrics overview
- Quick access buttons

**HTML Implementation:**

<img width="1467" height="838" alt="截屏2026-05-08 05 34 28" src="https://github.com/user-attachments/assets/f7f295b9-19b7-4f8f-b07d-3b01edc5f437" />

**Implementation features:**
- Client list showing goal, average kcal, protein, exercise frequency, and status
- Status indicators: "Low protein", "On track", "Missed 3 days", "Review due"
- Search bar for finding specific clients
- Color-coded alerts for at-risk clients
- Messages pending, appointments today, and needs attention summary cards

---

### Client Detail Page

**Wireframe:**

<img width="2360" height="1640" alt="未命名作品 2" src="https://github.com/user-attachments/assets/b4d843db-d6c2-4810-94d1-adf3e72deacd" />

**Key features illustrated:**
- Client profile information
- Data analysis tabs (Data Analysis, Messages, Fitness Plan, Appointments)
- Health metrics display
- Action buttons (Message, Edit Plan)

**HTML Implementation:**

<img width="1468" height="838" alt="截屏2026-05-08 05 35 22" src="https://github.com/user-attachments/assets/f1cd1448-cfe5-4dd4-8537-95945e48de30" />

**Implementation features:**
- Client header with key stats (62kg, 165cm, Weight loss goal, Age 29)
- Tab navigation for different data views
- Avg daily kcal, protein, exercise days, and log streak cards
- BMI & Body Metrics with "Healthy" indicator
- Macro Distribution bar charts (Carbs, Protein, Fat, Sugar vs targets)
- Calorie Intake 30-day chart
- Exercise Frequency weekly bar chart
- Switch to User View button for professionals to preview client experience

---

### Client Messages Tab

**Wireframe:**

<img width="2360" height="1640" alt="未命名作品 3" src="https://github.com/user-attachments/assets/0addcf46-c59f-436c-b640-a109a0b6b85a" />

**Key features illustrated:**
- Chat interface with message bubbles
- Quick suggestion buttons
- Message history
- Text input area

**HTML Implementation:**

<img width="1466" height="836" alt="截屏2026-05-08 06 01 53" src="https://github.com/user-attachments/assets/b43d77b7-5eac-4565-9037-772a6a6ebb53" />

**Implementation features:**
- Private chat channel between professional and client
- Quick suggestion buttons: "Great progress", "Protein reminder", "Check-in reminder", "Plan updated"
- Message history with timestamps showing conversation flow
- Real-time messaging interface
- Text input area with Send button

---

### Client Fitness Plan Tab

**Wireframe:**

<img width="2360" height="1640" alt="未命名作品 5" src="https://github.com/user-attachments/assets/10486c50-5745-4e13-8061-1c7653a0e52a" />

**Key features illustrated:**
- Weekly meal plan layout
- Training schedule grid
- Daily targets display
- Pro notes section

**HTML Implementation:**

<img width="1466" height="826" alt="截屏2026-05-08 06 04 16" src="https://github.com/user-attachments/assets/97a40538-05c7-46de-b3b1-0eced5ba031f" />

**Implementation features:**
- Weekly Meal Plan section with daily meals (MON-SUN): Oats+banana, Chicken salad, Grilled salmon, etc.
- Training Schedule section with weekly workouts: Rest, HIIT 45min, Yoga 30min, Strength Upper/Lower, Cardio 40min
- Daily targets display: 2400 kcal, 120g protein, 240g carbs, 65g fat
- Pro Notes section with editable professional feedback
- Edit Plan buttons for customizing both meal and training schedules

---

### Client Appointments Tab

**Wireframe:**

<img width="2360" height="1640" alt="未命名作品 4" src="https://github.com/user-attachments/assets/986c2982-31d5-456c-8ba5-3d2b59744dcc" />

**Key features illustrated:**
- Upcoming appointments list
- Session history
- Book appointment button
- Appointment cards with status

**HTML Implementation:**

<img width="1470" height="840" alt="截屏2026-05-08 06 03 27" src="https://github.com/user-attachments/assets/ab7f51b1-3447-4d71-bbde-b328f167af8a" />

**Implementation features:**
- Upcoming Appointments section showing scheduled sessions with time, client name, type, and status (Confirmed/Pending)
- Session History showing past appointments: 29 Mar Check-in (On track), 22 Mar Plan Review (Updated macros), 15 Mar Initial Assessment
- Book New Appointment button for scheduling future sessions
- X button on each appointment card for cancellation

---
### Professional Help Centre

**Wireframe:**

<img width="2360" height="1640" alt="未命名作品 6" src="https://github.com/user-attachments/assets/2a914efc-bdb7-4924-aadb-57a2b8e827b5" />

**Key features illustrated:**
- Search functionality
- Category filters
- FAQ accordion

**HTML Implementation:**

<img width="1469" height="838" alt="截屏2026-05-08 05 36 05" src="https://github.com/user-attachments/assets/8f8d85df-9143-4fd8-bb18-266004c5f297" />

**Implementation features:**
- "Pro Q&A" branded heading
- Search bar for questions
- Category filters: All, Client Management, Analytics, Messaging, Plans & Appointments, Account
- Collapsible FAQ items organized by category
- Questions include: "How do I view a client's dashboard?", "How do I search for a specific client?", "How do I update a client's status?", "What does the overall health score mean?"

---

### Subscriber Help Centre

**Wireframe:**

<img width="2360" height="1640" alt="未命名作品 7" src="https://github.com/user-attachments/assets/deae976e-35f4-4c99-a5b1-aa970f49b266" />

**Key features illustrated:**
- Search functionality
- Category filters
- FAQ accordion

**HTML Implementation:**

<img width="1468" height="839" alt="截屏2026-05-08 05 36 24" src="https://github.com/user-attachments/assets/d8563804-bb78-4676-974e-7d9d98585f32" />

**Implementation features:**
- "How can we help you?" branded heading
- Search bar for questions
- Category filters: All, Getting Started

, Food Diary, Recipes, Nutrition, Account
- Collapsible FAQ items organized by category
- Questions include: "How do I set up my profile for the first time?", "What is my daily calorie target based on?", "Can I switch between subscriber and professional mode?"

---

### Subscriber Onboarding Flow

**Wireframe:**

<img width="2360" height="1640" alt="未命名作品 8" src="https://github.com/user-attachments/assets/b932a63b-3beb-49d4-b4c0-b74a21382628" />

**Key features illustrated:**
- Step-by-step profile setup for subscribers
- Body metrics input (height, weight, age)
- Activity level selection
- Goal selection (weight loss/gain/maintain)
- Target calculation explanation

**HTML Implementation:**

<img width="1464" height="828" alt="截屏2026-05-08 06 13 25" src="https://github.com/user-attachments/assets/9475024b-946b-41d3-ad97-c714185f4b38" />

**Implementation features:**
- Welcome screen for new subscribers
- Multi-step form collecting: height, weight, age, activity level, goal
- Automatic BMI, BMR, and TDEE calculation
- Personalized calorie and macro targets
- Smooth transition to subscriber dashboard after completion

---

### Professional Onboarding Flow

**Wireframe:**

<img width="2360" height="1640" alt="未命名作品 9" src="https://github.com/user-attachments/assets/9182a99c-2841-4be5-b874-17b5769acc3c" />

**Key features illustrated:**
- Step-by-step setup for health professionals
- Professional credentials verification
- Practice information input
- Client management preferences

**HTML Implementation:**

<img width="1470" height="829" alt="截屏2026-05-08 06 19 55" src="https://github.com/user-attachments/assets/dca9ecb5-dd04-417e-aba6-ab721bf9fd2f" />

**Implementation features:**
- Welcome screen for new professionals
- Professional license verification
- Practice details collection
- Client management settings configuration
- Introduction to professional dashboard features
- Smooth transition to professional dashboard after completion

---

**Overall frontend completion:**

By 15 April 2025, Che Lin had completed the entire frontend interface for NourishWell, including:
- Subscriber interface (5 main pages)
- Professional interface (dashboard and client management)
- Help centres for both user types
- Onboarding flows for subscribers and professionals

This comprehensive frontend foundation was ready for backend integration in the following weeks.

---