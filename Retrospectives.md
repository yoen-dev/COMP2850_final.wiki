# Sprint Retrospectives
**NourishWell — Good Food & Healthy Eating — COMP2850**

---

## Sprint 1 Retrospective

**Date:** 22 March 2025
**Location:** Online (Microsoft Teams)
**Attendees:** Che Lin, Tengchuan Jiang, Chin Pang Chan, Baiyi He
**Facilitated by:** Che Lin

---

### What went well

- Che Lin completed the first draft of Personas on 25 February and finalised the confirmed version incorporating team feedback on 7 March
- Che Lin published a development plan and task scoring breakdown to the team group on 4 March, giving the team a clear picture of priorities and expectations
- At the 11 March meeting the team discussed the frontend design direction together; Che Lin prepared a design proposal drawing on several reference websites, which the team reviewed and approved; Che Lin shared the finalised proposal with the group after the meeting
- Che Lin published a GitHub collaboration guide on 19 March, establishing shared conventions for version control
- Che Lin updated the project development plan on 22 March to reflect the latest progress
- The GitHub repository was set up and the basic workflow of feature branches and pull requests was established

### What didn't go well

- The team group was created on 13 February but the frontend direction remained unresolved until mid-March, leaving nearly four weeks without substantial progress
- Although the team had approved Che Lin's design direction at the 11 March meeting, Tengchuan Jiang subsequently produced a separate design proposal that diverged significantly from the agreed direction, creating a conflict that required an additional meeting to resolve
- Because the frontend direction was unresolved for an extended period, the backend team was also unable to make meaningful progress, creating a dependency chain that stalled overall development
- Team communication was not proactive enough — messages were slow to receive replies and task progress lacked transparency
- Coordination and progress-tracking work was unevenly distributed across the team throughout the sprint

### What to change — Sprint 2 actions

- **Che Lin to take full ownership of frontend:** Given the extended delay in frontend progress, Che Lin decided to take on all frontend design and development independently
- **Improve communication frequency:** The team agreed to share task updates more proactively in the group chat rather than waiting for scheduled meetings
- **Backend to begin development:** With the frontend direction now confirmed, the backend team should begin actual feature development; Che Lin will provide a clear integration document as a development reference
- **Che Lin to follow up on progress more actively:** As the coordination lead, Che Lin will take a more proactive role in checking in on each member's tasks

---

## Sprint 2 Retrospective

**Date:** 17 April 2025
**Location:** Online (WeChat group)
**Attendees:** Che Lin, Tengchuan Jiang, Chin Pang Chan, Baiyi He
**Facilitated by:** Che Lin

---

### Sprint 1 actions review

| Sprint 1 action | Status | Notes |
|-----------------|--------|-------|
| Che Lin to take full ownership of frontend | ✅ Done | Che Lin uploaded the homepage and login page on 24 March; completed all frontend pages on 16 April |
| Improve communication frequency | ⚠️ Partially improved | Communication improved somewhat but remained inconsistent; some messages still went unanswered promptly |
| Backend to begin development | ⚠️ Partially done | The backend team began work after receiving Che Lin's integration document; the lack of clear guidance earlier contributed to the delayed start |
| Che Lin to follow up on progress more actively | ✅ Done | Che Lin continued to publish progress updates and follow up with the team throughout the sprint |

---

### What went well

- Che Lin completed the homepage and login page frontend on 24 March and uploaded them to GitHub, alongside a frontend–backend integration guide for those pages; the backend team subsequently completed the backend implementation for this section
- Che Lin completed all remaining NourishWell frontend pages by 16 April, including the landing page, subscriber Dashboard (food diary, recipes, favourites, recipe comparison, meal planner), Pro Dashboard (client management, messaging, health analytics, appointment management), and the help centre pages
- After completing the full frontend, Che Lin produced a comprehensive backend integration document detailing the required API endpoints and data formats for all remaining features, published to the team group; the backend team confirmed they would proceed based on the document
- User Stories were updated through to v2 and v3, continuously reflecting the evolving scope of the project

### What didn't go well

- Overall backend progress remained behind schedule; frontend–backend integration has not yet been achieved and the frontend currently runs as a standalone static application
- While team communication improved, proactive progress updates continued to rely mainly on Che Lin
- The frontend was completed entirely by Che Lin alone, which diverged from the original plan of two members sharing frontend responsibilities

### What to change — final sprint actions

- **Backend to prioritise core API development:** The backend team should focus on completing the food diary, nutrition calculation, and other core endpoints based on Che Lin's integration document
- **Schedule a frontend–backend integration session:** A specific date for integration work should be agreed to ensure a functional connected version is available before the submission deadline
- **Arrange UX testing as soon as possible:** Che Lin will organise user testing sessions, collect and record feedback, and use the findings to support the documentation evidence chain
- **Complete remaining Wiki documentation:** Che Lin will continue to finalise outstanding documents including the security strategy, Git conventions, and accessibility audit report

---

## Final Retrospective

**Date:** 7 May 2025
**Location:** Online (Microsoft Teams)
**Attendees:** Che Lin, Tengchuan Jiang, Chin Pang Chan, Baiyi He
**Facilitated by:** Che Lin

---

### Sprint 2 actions review

| Sprint 2 action | Status | Notes |
|-----------------|--------|-------|
| Backend to prioritise core API development | ✅ Done | Backend team completed core endpoints based on Che Lin's integration document |
| Schedule a frontend–backend integration session | ✅ Done | Integration was completed; the system now connects frontend and backend |
| Arrange UX testing as soon as possible | ✅ Done | Che Lin organised and recorded UX testing sessions |
| Complete remaining Wiki documentation | ✅ Done | Che Lin completed and expanded the Wiki documentation on 7 May |

---

### What went well

- By 16 April, Che Lin had completed all core frontend pages including the landing page, subscriber dashboard, pro dashboard, and help centre
- On 27 April, Che Lin completed a major development sprint covering several significant areas:
  - Completed all frontend–backend integration work, connecting the subscriber dashboard, food diary, professional dashboard, messaging system, and binding flow to the backend APIs; this also involved adding and modifying backend logic where necessary to ensure the system ran correctly end-to-end
  - Implemented a community forum feature and a subscriber–professional binding system, including additional backend API endpoints to support messaging between users and professionals, recipe updates, and appointment booking
  - Added a developer changelog section to record and display development updates over time
  - Tengchuan Jiang uploaded the Wiki documents to GitHub that had been written and prepared by Che Lin in advance
- In late April, Che Lin conducted a full frontend accessibility audit and implemented fixes to meet WCAG 2.1 AA standards, and implemented a CSV data export system
- Che Lin completed all project documentation throughout the project, including Personas v1–v4, User Stories v1–v4, meeting notes, sprint retrospectives, and design specification; these were produced incrementally across the project rather than at a single point
- Tengchuan Jiang wrote an initial version of the frontend test code; Che Lin subsequently reviewed and supplemented the tests to ensure adequate coverage
- Baiyi He completed most of the backend implementation; Chin Pang Chan optimised and modified backend functions; both worked together on the database structure
- Che Lin completed the project poster and prepared the demo presentation structure

### What didn't go well

- Documentation and testing evidence could have been collected more consistently throughout the project rather than being concentrated near the final stage
- Frontend and backend integration happened later than planned, which left less time for final testing of the connected system
- Task coordination continued to rely heavily on one team member throughout the project

### What to change — submission actions

- **Complete final Wiki review:** Ensure all documentation accurately reflects the final implemented system
- **Submit poster to Gradescope:** Poster to be submitted before the 8 May deadline
- **Prepare for demo:** Each member to review the demo structure and be ready to present on 11 May
- **Final commits to main branch:** All remaining code changes to be pushed before the deadline

---

### Outcome of final meeting

The team held a final pre-submission meeting on 7 May to confirm that all outstanding tasks had been completed. Each member reported on the status of their assigned work. Che Lin confirmed the poster was ready for submission and presented the demo plan, which was structured around the four personas and their key job stories. The team agreed on the order of the demonstration, discussed which features to highlight for each user type, and prepared responses to likely questions from the assessment panel. Che Lin also completed a final round of Wiki updates on this date to ensure all documentation fully and accurately reflected the final system.

### Lessons learned

- Clear API contracts between frontend and backend should be agreed earlier to reduce integration delays
- Documentation should be updated continuously alongside development rather than retrospectively
- Task ownership should be distributed more evenly across the team from the start of the project