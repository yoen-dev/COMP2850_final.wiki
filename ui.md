## Initial Wireframes and Implementation (Week 4 — 12 March 2025)

On 12 March 2025, the first wireframes were created and immediately implemented in HTML. The hand-drawn sketches established the basic layout, and the initial HTML versions brought those designs to life with simple styling. After reviewing the initial implementation, the team identified accessibility issues with color contrast and revised the design on the same day.

### Landing Page

**Initial wireframe sketch:**

<img src="https://github.com/user-attachments/assets/73a386a0-3ecf-47cd-b558-cda07ce2ffdc" width="700" alt="Landing Page Wireframe" />

**First HTML implementation:**

<img width="1467" height="838" alt="截屏2026-05-08 03 54 36" src="https://github.com/user-attachments/assets/cd132abd-12a8-45c5-9065-35fedcbc84f9" />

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

<img width="1469" height="839" alt="截屏2026-05-08 03 58 12" src="https://github.com/user-attachments/assets/4fc63aa7-6c64-45a8-91dc-7eba8f92d3d5" />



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

<img src="https://github.com/user-attachments/assets/650da50d-edc8-427b-ad06-7218ea095ea9" width="700" alt="Login Interface Wireframe" />

**First HTML implementation:**

<img width="1468" height="839" alt="截屏2026-05-08 03 54 19" src="https://github.com/user-attachments/assets/2d3d80f3-b175-4242-aa1b-4b0a738bb06c" />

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

<img width="1469" height="839" alt="截屏2026-05-08 03 58 42" src="https://github.com/user-attachments/assets/58ab995b-2e2f-46a1-a21a-8058f8bfdc0a" />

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

After the initial accessibility improvements, the team revisited the original wireframe sketches and noticed the implementation had diverged from the hand-drawn concept. On 19 March, a further revision was made to better align with the original design vision.

### Landing Page — Refined Implementation

**Final implementation:**

<img width="1469" height="838" alt="截屏2026-05-08 04 03 11" src="https://github.com/user-attachments/assets/eed8a565-c132-4708-9fdc-ab7f305e5c41" />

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

**Initial wireframe sketch (first draft):**

<img width="2360" height="1640" alt="未命名作品" src="https://github.com/user-attachments/assets/ad8864a3-e004-441e-a67d-e0cc02bda76e" />

This initial sketch included the Professional Licence Number field as a permanent visible field for all users.

**Revised wireframe sketch:**

<img width="1274" height="886" alt="用户注册手绘" src="https://github.com/user-attachments/assets/0443b45d-96c6-4d2a-9c80-5cbb05adc4f5" />


After reviewing the initial design, Che Lin revised the wireframe to make the Professional Licence Number field conditional — only appearing when the Professional role is selected. This kept the subscriber registration form cleaner and less intimidating.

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

<img width="1469" height="839" alt="截屏2026-05-08 04 10 15" src="https://github.com/user-attachments/assets/8c8c059c-bd06-48a4-afc3-c32a31b26aa8" />

When the Subscriber role is selected, the form displays standard fields without the professional license requirement.

**Professional registration:**

<img width="1470" height="837" alt="截屏2026-05-08 04 10 38" src="https://github.com/user-attachments/assets/646e3b39-3d9f-4ae4-bed8-e704b01d2bbb" />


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