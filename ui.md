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