# Customer Milestone 2 Report of CMPE 451 Fall 2025

**Group Name:** [Insert Group Name]
**Project Repository:** [Link to Main Repo]
**Wiki Home:** [Link to Wiki Home]

---

## 1. Deliverables
* **Project Plan:** [Link to Project Plan]
* **Weekly Reports & Meeting Notes:** [Link to folder or page containing reports]
* **Software Pre-release:** [Link to Release 0.2.0-beta]

---

## 2. Milestone Review

### 2.1. Summary of Customer Feedback and Reflections
> Summarize the feedback received during Milestone 1 and previous meetings. Reflect on how this feedback influenced your current direction.
> You can check [the feedback in meeting notes](https://github.com/bounswe/bounswe2025group9/wiki/Meeting-Notes-Nov-27)

### 2.2. List and Status of Deliverables
> List all project deliverables and their current status.
> You can check previous lab reports 

| Deliverable Name | Status | Notes |
| :--- | :--- | :--- |
| Web Application | Completed | Deployed via Docker; forum, recipes, profiles, food catalog; personalized feed (1.4.19). |
| Mobile Application (Dockerized) | Completed | Dockerfile present; Expo/Gradle APK CI pipeline ready and released. |
| Backend API | Completed | Django REST; CI for tests; follow/feed/report endpoints; nutrition tracking implemented. |
| Documentation | Completed | Wiki updated (Requirements, Design, Plans, Policies); SRS reflects new sections (1.9, 1.1.6). |
| CI/CD (Backend Tests) | Completed | GitHub Actions running Django unit tests on PRs/push. |
| Frontend - Selenium Tests | Completed | |
| CI (Mobile APK Build) | Completed | Manual-trigger workflow builds APK and publishes artifact. |
| Data Integration (FNDDS) | Completed | Food DB enriched; enables micronutrient display, serving toggles, comparison. |

### 2.3. Evaluation of Status and Impact (Reflection)
#### Current Status Overview

Customer Milestone 2 represents substantial progress in delivering core platform functionality across web, mobile, and backend systems. The team achieved significant milestones in data integration, user-facing features, and infrastructure stability, positioning the project strongly for final release.

#### Database & Core Infrastructure

The team successfully integrated the **FNDDS (USDA Food and Nutrient Database)** into the food database (1.1), establishing a comprehensive foundation with nutritional data for common food items. This integration was a critical achievement that enabled advanced features including **food comparison capabilities** (1.1.6), **comprehensive micronutrient display** (1.1.7), and serving-based nutrition calculations (1.1.8). The database now supports both per-100g and per-serving nutritional views, providing users with flexible and accurate nutrition information.

#### Feature Completion Highlights

**Nutrition Tracking** (1.9) was fully implemented and demonstrated successfully during the milestone demo. Users can now log meals across breakfast, lunch, dinner, and snacks, with the system automatically computing daily totals and providing visual progress indicators through graphical visualizations. This feature includes color-coded feedback (green/yellow/red) and personalized targets based on user profiles.

**Forum & Community Features** (1.4) are now functional across all platforms with complete support for post creation, commenting, liking, and tagging capabilities. The team delivered important **social features** including user following (1.2.18) and personalized feeds (1.4.19), significantly enhancing community engagement and user interaction patterns.

**Recipe Management** (1.3) is operational with ingredient tracking, nutritional aggregation from linked food items, and nutrition score calculations based on ingredient quality and macronutrient balance. **User Profile Management** (1.2) supports comprehensive allergen tracking (both predefined and custom), profession tags with verification workflows, and impact metrics display showing total recipes shared, posts created, and community engagement.

#### Platform-Specific Achievements

The **mobile application** achieved significant UX enhancements through the implementation of a dedicated food comparison screen with side-by-side nutritional displays and refined micronutrient information panels. The mobile platform now provides users with powerful decision-making tools for comparing food items directly within their workflow.

The **backend infrastructure** was strengthened with reporting functionality (1.4.8), badge system support for recognizing helpful users (1.2.19), and complete follow/feed endpoints (1.2.18, 1.4.19). The Django CI pipeline implementation ensures all backend changes are automatically tested, significantly improving code quality and reducing regression risks. **Deployment** remains stable via Docker with web, mobile, and backend services operational and accessible.

#### Areas Under Active Development

**Recipe cost calculation** (1.3.5-1.3.6) is currently in development, dependent on completing the price model refinements and establishing the base price infrastructure for food items. The **moderation reporting queue** for processing user-submitted reports is being developed to support the full moderation workflow. **Email services** for password recovery (1.7.5) and account verification (1.7.6) are planned for completion in the final milestone. These features have minimal impact on current demo scenarios but are prioritized for production readiness and complete user account lifecycle support.

#### Impact on Project Plan

The current deliverable status positions the project well for final release. Core user journeys—food discovery, recipe exploration, nutrition tracking, and community engagement—are functional, tested, and deployed. The foundation established through FNDDS integration, social features, and automated testing enables rapid completion of remaining requirements. The successful implementation of complex features like nutrition tracking and food comparison demonstrates the team's capability to deliver sophisticated functionality on schedule.

Looking forward, the team will focus on completing price-based filtering and recipe costing, automating moderation workflows with the reporting queue and appeals system, and achieving full feature parity across web and mobile platforms. The strong foundation in place supports confident progression toward final milestone objectives and production deployment.


### **2.4. Evaluation of Tools and Processes**

During this milestone, the team strengthened its development workflow by introducing structured coordination roles and expanding automation through CI pipelines. These changes improved integration quality, reduced manual workload, and increased overall development efficiency.

----------

#### **Version Control & Project Coordination**

A new **Issue and PR Coordinator** role was introduced to streamline workflow management.  
**Nuri Baş** assumed responsibility for:

-   Tracking open issues and pending PRs
    
-   Ensuring timely reviews and merges
    
-   Following progress toward milestone deadlines
    

This role improved visibility across the team and prevented bottlenecks caused by unreviewed or stalled work.

----------

#### **Continuous Integration (CI) Enhancements**

Two GitHub Actions pipelines were implemented this milestone, significantly improving reliability and consistency across backend and mobile development.

##### **Django Backend CI Pipeline**

Implemented by **Yusuf Akın**, this workflow runs automatically on each push or pull request affecting the `backend/` directory. It:

-   Sets up the Python environment
    
-   Installs dependencies
    
-   Executes all Django unit tests
    

**All PRs must now include relevant tests and pass CI before merging**, ensuring code quality and preventing regressions.

##### **Mobile APK Build Pipeline**

A manual-trigger workflow was added to streamline mobile development. It:

-   Builds the Android application using Expo/Gradle
    
-   Generates a downloadable APK artifact
    

This enables quick distribution of mobile builds without requiring local build environments.

----------

#### **Testing Requirements**

A new project-wide policy was introduced:  
**PRs cannot be merged unless they include appropriate unit tests.**

This requirement reinforces test-driven development practices and ensures long-term maintainability.

----------

#### **Reflection**

**What Worked Well**

-   CI pipelines reduced manual testing and improved integration stability
    
-   Introducing the PR/Issue Coordinator increased organization and reduced delays
    
-   Automated APK builds simplified mobile testing and improved demo readiness
    

----------

#### **Summary**

This milestone introduced:

-   Structured oversight for issues and PRs
    
-   Automated backend CI testing
    
-   Automated mobile APK builds
    
-   Mandatory test coverage for all PRs
    

These improvements collectively enhanced code quality, coordination, and development efficiency, establishing a more reliable workflow for the upcoming milestones.


### 2.5. Requirements Addressed
> Provide progress according to requirements. 
> **Note:** "Completed" means implemented, tested, documented, and deployed.

#### 2.5.1 Functional Requirements (1.x)

##### 1.1 Food Database
- 1.1.1 Common food items (≥500): Completed (100%)
- 1.1.2.1 Propose new food (mandatory fields): Completed (100%)
- 1.1.2.2 Optional micronutrients submission: Completed (100%)
- 1.1.3 Nutrition score (tooltip, per 100 g & per serving): Completed (100%)
- 1.1.4 Dietary options (a–g): Completed (100%)
- 1.1.5 Manual Price & Budget Category (Base Price, tertiles, overrides): In Progress (100%)
- 1.1.6 Compare Food Items (radar chart, per 100 g/serving toggle): Completed (100%)
- 1.1.7 Micronutrient Presentation (per 100 g & per serving, DV% & tooltips): Completed (100%)
- 1.1.8 Serving Definition (labels, toggle): Completed (100%)
- 1.1.9 Data Entry & Validation (Base Price + Serving Size validation): In Progress (60%) – validation on proposal approve done; currency/price_unit UI hint & moderator correction history view pending.

##### 1.2 User Profile Management
- 1.2.1 Predefined allergens: Completed (100%)
- 1.2.2 Custom allergens: Completed (100%)
- 1.2.3 Personal recipes list: Completed (100%)
- 1.2.4 Contact info update: Completed (100%)
- 1.2.5 Profile photo upload/update/remove (≤5 MB): Completed (100%)
- 1.2.6 View other users’ profiles: Completed (100%)
- 1.2.7 View liked posts: Completed (100%)
- 1.2.8 View liked recipes: In Progress (70%) – backend endpoint + web UI implemented; mobile view pending.
- 1.2.9 Profession tags with Unverified → Verified: Completed (100%)
- 1.2.10 Certificate upload: Completed (100%)
- 1.2.11 Report other users (options + description): In Progress (55%) – form & reasons implemented; moderation queue detail panel refinement & notification feedback pending.
- 1.2.12 See warnings/removals/bans: Completed (100%)
- 1.2.13 Contributions dashboard: In Progress (40%) – metrics backend aggregation partially; UI badges panel incomplete.
- 1.2.14 Impact metrics (≤60 s update): In Progress (35%) – events captured; real-time push & SLA timer enforcement pending.
- 1.2.15 Helped count for meal plans (≤60 s): In Progress (30%) – action stored; counter display on meal-plan post list pending.
- 1.2.16 Impact Summary badge: In Progress (25%) – rule draft + placeholder icon; issuance job & profile render pending.
- 1.2.17 Optional nutrition profile for DV tailoring: In Progress (30%) – profile fields stored; DV recalculation in tooltips pending.
- 1.2.18 User Following: Completed (100%)
- 1.2.19 Badges for helpful users: In Progress (65%) – backend badge assignment & display on posts done; profile consolidation & mobile rendering pending.

##### 1.3 Recipe Management
- 1.3.1 Ingredient list: Completed (100%)
- 1.3.2 Link ingredient nutrition to food item: Completed (100%)
- 1.3.3 Preparation steps: Completed (100%)
- 1.3.4 Ingredient references food with stored price: In Progress (50%) – price fields available; quantity × unit cost calc wired; missing per-serving price normalization.
- 1.3.5 Recipe cost estimation (sum of ingredient costs): In Progress (40%) – basic sum implemented; geographic scope & fallback logic not started.
- 1.3.6 Filter by cost (a–c): In Progress (20%) – placeholder sorting hook; cost-to-nutrition ratio formula pending.
- 1.3.7 Aggregated nutrition score: Completed (100%)
- 1.3.8 Sort/filter by nutrition score & ranking: Completed (100%)

##### 1.4 Forum & Nutrition Tips
- 1.4.1 Tags editable by owner: Completed (100%)
- 1.4.2 Free-text posts: Completed (100%)
- 1.4.3 Nutrition tips: Completed (100%)
- 1.4.4 Browse/search by title/food keyword: Completed (100%)
- 1.4.5 Filter by tags, sort by rating: Completed (100%)
- 1.4.6 Interactions (like/unlike/comment/share): Completed (100%)
- 1.4.7 Categorization tags: Completed (100%)
- 1.4.8 Report posts (reasons): Completed (100%)
- 1.4.9 Acknowledged & triaged ≤48 h: In Progress (45%) – queue + timestamp logged; SLA checker & dashboard aging visualization pending.
- 1.4.10 Moderation actions (warn/remove/ban): In Progress (35%) – warning & removal via admin; API endpoints for ban + structured action codes pending.
- 1.4.11 Reporter can track status: In Progress (40%) – status list basic; history & filtering pending.
- 1.4.12 Moderator actions on reported posts/users: In Progress (50%) – approve/remove flows; ban escalation & rationale recording pending.
- 1.4.13 Limit post frequency: In Progress (20%) – backend rate data captured; enforcement & UI messaging pending.
- 1.4.14 Responsibility prompt before sharing: In Progress (10%) – text drafted; modal integration pending.
- 1.4.15 Anonymous posting: In Progress (25%) – flag stored; anonymized display & privacy audit pending.
- 1.4.16 “This helped me” for meal plans: In Progress (30%) – counter stored; aggregation & sorting integration pending.
- 1.4.17 Top this week (top 5, refresh 15 min): In Progress (15%) – query draft; scheduler & caching pending.
- 1.4.18 Extended sorting (≤5 s for ≤100k posts): In Progress (25%) – indexes added; performance test & ratio sort pending.
- 1.4.19 Personalized feed (followed users and liked-by-followed): Completed (100%)

##### 1.5 Meal Planner
- 1.5.1 Optional budget: In Progress (30%) – field present; UI input + over-budget warning not implemented.
- 1.5.2 Share meal plans as post: Completed (100%)
- 1.5.3 Deterministic generation (seeded, filters, ±10% targets): Completed (100%)
- 1.5.4 Save & reuse plans: Completed (100%)
- 1.5.5 Nutritional summaries: Completed (100%)

##### 1.7 Account Management
- 1.7.1 Sign up (email, username, password): Completed (100%)
- 1.7.2 Log in (username/password): Completed (100%)
- 1.7.3 Log out: Completed (100%)
- 1.7.4 Change password: Completed (100%)
- 1.7.5 Account recovery via email: In Progress (10%) – endpoint skeleton; email service integration & token flow pending.
- 1.7.6 Email authentication on signup: In Progress (15%) – verification model drafted; dispatch + activation workflow pending.

##### 1.8 Moderation
- 1.8.1 Assign admin/mod privileges: Completed (100%)
- 1.8.2 Role definitions (GA/SA/CA/DA/CM): In Progress (40%) – conceptual mapping; Django groups & granular perms partially applied.
- 1.8.3 GA inherits all privileges: In Progress (35%) – superuser covers; explicit inheritance doc & role tests pending.
- 1.8.4 Review/approve/reject food submissions: Completed (100%)
- 1.8.5 Verify profession tags & certificates: Completed (100%)
- 1.8.6 Moderation dashboard: Completed (100%)
- 1.8.7 Report detail display: In Progress (45%) – core fields shown; multi-filter & pagination pending.
- 1.8.8 Actions (remove/warn/ban): In Progress (30%) – remove/warn; ban endpoint & escalation audit pending.
- 1.8.9 Moderation history: In Progress (25%) – action logs stored; chronological viewer & export pending.
- 1.8.10 Automated detection (pre-publish): In Progress (20%) – model stub; integration & confidence threshold tuning pending.
- 1.8.11 Immediate user notification on flag: In Progress (15%) – backend event hook stub; UI toast/email pending.
- 1.8.12 Appeal submission: In Progress (10%) – data model; form & workflow processing pending.
- 1.8.13 Appeal status tracking: In Progress (10%) – status enum; user dashboard view pending.
- 1.8.14 Override flags (approve/enforce): In Progress (15%) – admin flag override stub; audit record expansion pending.
- 1.8.15 Fair & transparent resolution: In Progress (5%) – policy draft only.
- 1.8.16 Inclusive appeal review: In Progress (5%) – guidelines draft only.
- 1.8.17 Price/serving set during approval + audit: Completed (100%)

##### 1.9 Nutrition Tracking
- 1.9.1 Nutrition Tracking Page (meal categories, logs): Completed (100%)
- 1.9.2 Daily totals & meal-level breakdowns (macro/micro): Completed (100%)
- 1.9.3 Personalized targets & thresholds + warnings: Completed (100%)
- 1.9.4 Visualizations (charts, bars, color-coded, tooltips): Completed (100%)
- 1.9.5 Historical data & persistence (web/mobile sync): Completed (100%)
- 1.9.6 Editing/updating with real-time totals: Completed (100%)
- 1.9.7 Integration with Food Database (canonical data, serving): Completed (100%)
- 1.9.8 Testing & validation (≥80% unit test coverage, integration tests): In Progress (65%) – unit tests substantial; integration + edge cases & coverage threshold pending.

#### 2.5.2 Non-Functional Requirements (2.x)
- 2.1 Performance & Scalability: In Progress (30%) – baseline tests + indexing; load test & stress scenarios pending.
- 2.2 Usability & Accessibility: In Progress (25%) – semantic landmarks & alt text; keyboard trap audit & contrast matrix pending.
- 2.3 Reliability & Availability: In Progress (40%) – docker restart + health checks; backup automation & uptime monitoring pending.
- 2.4 Security, Data Protection & Ethics: In Progress (45%) – bcrypt & HTTPS; multi-source nutrition validation, anonymization review pending.
- 2.5 Compliance & Regulations: In Progress (35%) – ToS acceptance & manual cert upload; allergen manual info & audit display pending.

---
| Section | ID Range | Total | Completed | Avg % | Brief Note |
| :--- | :--- | ---: | ---: | ---: | :--- |
| 1.1 Food Database | 1.1.1–1.1.9 | 10 | 9 | 96% | Data coverage & comparisons done; validation fine-tuning ongoing. |
| 1.2 User Profile Management | 1.2.1–1.2.19 | 19 | 11 | 76% | Core profile flows ready; impact & badge metrics missing. |
| 1.3 Recipe Management | 1.3.1–1.3.8 | 8 | 5 | 76% | Recipe nutrition & steps complete; cost & filter logic in development. |
| 1.4 Forum & Nutrition Tips | 1.4.1–1.4.19 | 19 | 9 | 63% | Forum core ready; SLA & moderation automation lagging. |
| 1.5 Meal Planner | 1.5.1–1.5.5 | 5 | 4 | 86% | Engine ready; budget warnings & UI missing. |
| 1.7 Account Management | 1.7.1–1.7.6 | 6 | 4 | 71% | Auth flows complete; email recovery & verification early-stage. |
| 1.8 Moderation | 1.8.1–1.8.17 | 17 | 5 | 44% | Dashboard & basic approvals in place; automated detection & appeals just starting. |
| 1.9 Nutrition Tracking | 1.9.1–1.9.8 | 8 | 7 | 96% | Tracking & visualization complete; test coverage threshold to be finalized. |
| Total (1.x) | 1.1–1.9 | 92 | 54 | 71% | Overall progress solid; priority: moderation & forum quality metrics. |
---

## 3. Planning and Team Process

### 3.1. Process Changes
> Describe any changes your team has made since Milestone 1 or planned for the future to improve the development process. Explain the impact of these changes.

### 3.2. Project Plan
> Outline the plan for completing the project.
> **Detailed Project Plan:** [Link to detailed plan in Wiki or Repo]

### 3.3. GitHub Projects Board
> Insert screenshots of your GitHub Projects board below.

![GitHub Project Board Screenshot 1](url_to_image)
*[Add caption or context if necessary]*

---

## 4. Utilized Standards
> Document key W3C standards applied (e.g., WCAG 2.1, Activity Streams 2.0, i18n).

### Standard 1: [Name of Standard]
* **Specific Standard Followed:** [e.g., WCAG 2.1 Level AA]
* **Link to Artifacts:** [Link to Issue, PR, or Merge Request]
* **Reasoning:** > Explain how your implementation fulfills the requirements or intent of the standard.

### Standard 2: [Name of Standard]
* **Specific Standard Followed:** ...
* **Link to Artifacts:** ...
* **Reasoning:** ...

---

## 5. UX Design
> Analysis of design philosophy regarding accessibility and inclusivity for smart environments.

### 5.1. Key Use Case Description
**Scenario: Managing a Rare Metabolic Condition (Wilson's Disease)**

Hasancan, a user diagnosed with **Wilson's Disease**, requires a diet strictly limited in **Copper** while ensuring adequate **Zinc** intake to block copper absorption. 
1.  **Profile Update:** Hasancan returns to the app and updates his body weight. The system automatically recalculates his metabolic needs, ensuring his daily goals are current.
2.  **Social Engagement:** He visits the community forum, reads a nutrition professional's advice, and engages (likes) to stay motivated.
3.  **Decision Making & Comparison:** Feeling hungry, he sees a "Pumpkin Seeds" post in his feed. He searches for it but notices a high nutrition score. Curious, he clicks the **Info Icon** to understand the calculation. He then goes into the full nutrient display for pumpkin seeds. He **clicks on the Copper entry**, which triggers a **Daily Recommendation pop-up modal**.  The modal instantly displays his copper target and, in a **warning box**, shows that **"This serving would exceed his daily target by over 100%**. Seeing this immediate, crucial feedback, he realizes the food is too dangerous.. He considers an alternative, **Sunflower Seeds**, and uses the **Food Comparison Feature** to view them side-by-side. The visual charts reveal that both seeds exceed his safety threshold.
4.  **Crowdsourcing & Inclusivity:** He pivots to a safer option in his fridge: "Honey and Yoghurt." He searches the database, but the specific combination isn't found. He utilizes the **Propose Food** feature to input the nutritional values.
5.  **Validation & Tracking:** An admin reviews and approves the proposal to ensure data safety. Once approved, Hasancan verifies the safe Copper/Zinc ratio, consumes the snack, logs it, and checks his daily progress dashboard, confirming he is safe for the day.

### 5.2. Analysis: Connecting Use Case to Principles

* **Accessibility:**
    * **Visualizing Complex Data:** In the *Food Comparison* step, the system uses **Macro Radar Charts** and circular progress bars rather than dense tables of numbers. This reduces cognitive load, allowing Hasancan to instantly grasp that both seed options were "unsafe" without performing mental math.
    * **Transparency (Explainable AI):** When Hasancan questioned the "Nutrition Score," the system provided an immediate explanation via the information tooltip. This ensures the system is not a "black box," making the logic accessible to users who are not nutrition experts.

* **Inclusivity:**
    * **Beyond Standard Diets:** Most apps focus on Calories, Protein, or Carbs. By allowing Hasancan to track and filter specifically for **Micronutrients (Copper and Zinc)**, the system accommodates users with specific medical conditions (Wilson's Disease), catering to a diverse range of health backgrounds beyond generic fitness goals.
    * **Crowdsourcing Database:** The ability to **Propose New Foods** (Honey and Yoghurt) acknowledges that a static database cannot contain every cultural or personal food combination. This feature allows the system to adapt to diverse user contexts and eating habits, rather than forcing the user to fit the system.

* **Ethical Considerations:**
    * **Data Integrity vs. Safety:** Allowing users to add food creates a risk of misinformation (e.g., entering wrong copper values could be dangerous for Hasancan). We mitigated this by implementing an **Admin Approval Mechanism**. The user's proposal is not public/verified until reviewed, balancing user autonomy with the ethical responsibility of providing accurate health data.
    * **Autonomy vs. Nudging:** While the system flagged the Pumpkin Seeds with high copper values, it did not "block" the action or force a decision. It presented the data and the comparison, preserving Hasancan's **User Autonomy** to make the final dietary choice himself.
---

## 6. Testing
> Describe the multi-layered testing approach.

### 6.1. Unit Tests
* **Reasoning:** [Why these specific cases?]
* **Validation:** [What scenarios/failure points are validated?]
* **Core Functionality:** [How do these ensure core functionality?]

### 6.2. Integration Tests
* **Reasoning:** ...
* **Validation:** ...
* **Core Functionality:** ...

### 6.3. End-to-End (E2E) Tests
* **Reasoning:** ...
* **Validation:** ...
* **Core Functionality:** ...

### 6.4. UI/UX Tests (Mobile & Web)
* **Reasoning:** ...
* **Validation:** ...
* **Core Functionality:** ...

---

## 7. The Software (Pre-Release)

**Release Name:** `0.2.0-beta`
**Tag Name:** `customer-milestone-2_cmpe451-fall2025`
**Release Description:** [Brief description of requirements covered]

* **Web App Instructions:** [Link to README section or Docker-compose file]
* **Mobile App Instructions:** [Link to README section or Dockerfile location]

> **Note:** Ensure root README contains step-by-step instructions for building both Web and Mobile apps using Docker.

---
## 8. Individual Contributions

> This section includes personal contributions between Customer Milestone 1 and Customer Milestone 2. Please substantiate all reported work with necessary references (e.g., Pull Requests, Issues) on GitHub. Subsections are sorted by surname.

---

## Akın, Yusuf

**Responsibilities:**

1. DevOps and deployment:
   * Managed the deployment of both web and mobile applications.
   * Implemented CI/CD workflows to improve development safety and reliability, including Django unit tests and APK build automation.
   * Handled database migrations carefully to keep production data intact while applying updates.
   * Dockerized mobile builds and maintained docker-compose configuration with environment variables for reproducible deployments.

2. Backend-Frontend Coordination:

   * Coordinated backend and frontend interaction, reporting frontend bugs, pointing missing endpoints, and addressing optimization problems.
   * Implemented new management endpoints and fixed access restrictions issues using token-based authentication for certificates and other sensitive media.

**Main Contributions:**

1. Implemented a moderation backend and integrated it with the web frontend to allow content management for accounts, foods, and forum posts.
2. Redesigned the backend for media file access (profile images, foods, certificates), enabling:

   * Food image caching to improve frontend performance.
   * Access control for sensitive media like certificates.
   * Better scalability and maintainability for media storage.

**Significant Issues:**

* **Code-related:**

  1. [Cache images to backend #551](https://github.com/bounswe/bounswe2025group9/issues/551) – Food images were served directly from external URLs, hurting performance. Implemented a caching layer with a fallback to the original link.
  2. [Backend stores certificates without name mangling and gives access without authentication #550](https://github.com/bounswe/bounswe2025group9/issues/550) – Fixed certificate storage to enforce authentication and proper filename handling.
  3. [Meal-planner fetches all of the food DB before rendering #601](https://github.com/bounswe/bounswe2025group9/issues/601) – Optimized meal-planner API to return only relevant data, avoiding unnecessary full-database fetches on the frontend.

* **Non-code-related:**

  1. Reported broken food image links bug: [#613](https://github.com/bounswe/bounswe2025group9/issues/613)
  2. Reported meal-planner fetching all food DB before rendering: [#601](https://github.com/bounswe/bounswe2025group9/issues/601)
  3. Reported sensitive data appearing in profile view: [#611](https://github.com/bounswe/bounswe2025group9/issues/611)

**Pull Requests Created, Merged, or Reviewed:**

* **Created:**

- [#548](https://github.com/bounswe/bounswe2025group9/pull/548) – Fixed certificate verification logic with new user-tag relationship.
- [#564](https://github.com/bounswe/bounswe2025group9/pull/564) – Added token-based access control for media files (profile pictures and certificates), closing [#550](https://github.com/bounswe/bounswe2025group9/issues/550).
- [#612](https://github.com/bounswe/bounswe2025group9/pull/612) – Implemented food image caching system, closing [#551](https://github.com/bounswe/bounswe2025group9/issues/551) and [#556](https://github.com/bounswe/bounswe2025group9/issues/556).
- [#605](https://github.com/bounswe/bounswe2025group9/pull/605) – Removed redundant hooks slowing down food load times.
- [#570](https://github.com/bounswe/bounswe2025group9/pull/570) – Fixed missing badges field in profile serializer, closing [#569](https://github.com/bounswe/bounswe2025group9/issues/569).
- [#624](https://github.com/bounswe/bounswe2025group9/pull/624) – Implemented moderation endpoints for accounts, foods, and forum; refactored frontend to use these endpoints.
- [#626](https://github.com/bounswe/bounswe2025group9/pull/626) – Added Django test CI workflow.
- [#672](https://github.com/bounswe/bounswe2025group9/pull/672) – Dockerized mobile app build.
- [#660](https://github.com/bounswe/bounswe2025group9/pull/660) – Refactored docker-compose.yaml to use environment variables with `.env.example` file and updated README instructions.

* **Reviewed:**

- [#625](https://github.com/bounswe/bounswe2025group9/pull/625) – Reviewed and pointed out failing tests, later fixed.
- [#619](https://github.com/bounswe/bounswe2025group9/pull/619) & [#618](https://github.com/bounswe/bounswe2025group9/pull/618) – Code reviews.
- [#568](https://github.com/bounswe/bounswe2025group9/pull/568) – Reviewed backend integration issues; later addressed in [#624](https://github.com/bounswe/bounswe2025group9/pull/624).
- [#652](https://github.com/bounswe/bounswe2025group9/pull/652) – Reviewed new FNDDS DB integration, fixing migration issues.

**Conflict Summary:**

* Mainly migration issues occurred, as two PRs made changes to the same model. These were resolved easily because the features were generally exclusive. Maintaining a linear history and separating parallel, workable tasks also reduced the number of conflicts.
* No significant merge conflicts were encountered except for [#570](https://github.com/bounswe/bounswe2025group9/pull/570) (closing [#569](https://github.com/bounswe/bounswe2025group9/issues/569)), which involved a minor issue with the badge serializer, likely introduced after a previous merge.


**Additional Information:**

* Conducted performance profiling for web frontend and optimized image and API requests.
* Provided mentorship and guidance to frontend team on integrating backend endpoints efficiently.
* Ensured all deployments and CI/CD processes adhered to best practices for production stability.


---

## Başar, Nuri

* **Responsibilities:**
As a member of the team, I took charge of tracking issues and PRs, coordinated requirements updates, oversaw the moderation interface development and price‑and‑budget logic, and ensured issues and pull requests were properly created, documented and tracked. I also wrote the “Project Deliverables List and Requirements Progress” section of the Customer Milestone 2 report. In addition, I monitored teammates’ progress and maintained the tracking report process.

* **Main contributions:**

- Requirements and design updates: Updated requirements to include budget and micronutrient details [#577](https://github.com/bounswe/bounswe2025group9/issues/577) and refined the food comparison feature [#587](https://github.com/bounswe/bounswe2025group9/issues/587) based on customer feedback; subsequently closed these issues after revisions.

- Moderation interface: Implemented a protected web‑based moderation panel and corresponding backend endpoints [#568](https://github.com/bounswe/bounswe2025group9/issues/568) via PR [#568](https://github.com/bounswe/bounswe2025group9/pull/568), ensuring staff‑only access and consistent UI/UX.

- Price & budget logic: Led the backend implementation for price and budget categories [#608](https://github.com/bounswe/bounswe2025group9/issues/608) via PR [#641](https://github.com/bounswe/bounswe2025group9/pull/641), extending models with price fields, computing tertile‑based categories and exposing moderator‑only API endpoints.

- Reporting & coordination: Maintained weekly tracking reports, monitored repository activity, and ensured tasks and issues were recorded and reviewed

Significant issues:

Code‑related:

- Implement Price & Budget Category (Backend) [#608](https://github.com/bounswe/bounswe2025group9/issues/608) via PR [#641](https://github.com/bounswe/bounswe2025group9/pull/641) – Added price fields and automatic price‑category calculation, extended models and implemented moderator‑only API endpoints
- Implemented Protected Moderation Webpage [#568](https://github.com/bounswe/bounswe2025group9/issues/568) via PR [#568](https://github.com/bounswe/bounswe2025group9/pull/568) – Developed a staff‑only moderation panel and APIs, porting Django admin features to the React frontend.
- Add Budget & Micronutrient Details [#577](https://github.com/bounswe/bounswe2025group9/issues/577) – Updated food catalog requirements and design to include budget and micronutrient information
- Mobile improvements: Fixed the mobile feed bug through PR [#708](https://github.com/bounswe/bounswe2025group9/pull/708)by introducing pagination to the getFeed() API and implementing infinite scroll, aligning the mobile experience with the web version.

Non‑code‑related:

- Demo Data Strategy #636 – Designed a detailed demo data strategy for the MVP, identifying data sources and schema changes.
- Update Food Comparison Requirements #587 – Refined requirements and design for comparing food items based on client feedback.
- Reporting & coordination: Maintained weekly tracking reports, monitored repository activity, and ensured tasks and issues were recorded and reviewed.

Pull requests that you have created, merged or reviewed:

Created: [#641 – Pricing logic and price moderation](https://github.com/bounswe/bounswe2025group9/pull/641)
 - [#708 – Mobile Feed Bug Solution](https://github.com/bounswe/bounswe2025group9/pull/708)
 - [#568 – Protected moderation webpage](https://github.com/bounswe/bounswe2025group9/pull/568)
 - [#641 - Price & Budget Category](https://github.com/bounswe/bounswe2025group9/pull/641)

Merged: #641.

---
## Bilen, Berkay

**Responsibilities:**  
Responsible for backend feature development including nutrition tracking and private food endpoints, database schema refinement, backend test maintenance, API design, and participation in moderation planning and demo preparation. Also contributed to pricing-related research and integration of external datasets with system reliability improvements.

**Main contributions:**  
Between Customer Milestone 1 and 2, I implemented the full nutrition tracking module, private food endpoints, and contributed to test coverage improvements by fixing broken tests and adding new ones. I reviewed critical backend PRs, resolved migration and schema inconsistencies, and contributed to the initial integration work for the FNDSS dataset. Additionally, I supported moderation feature planning, researched micronutrients, and helped prepare a consistent demo data strategy.

---

**Significant issues:**  
Only the **most significant top 3** per category are included.

* **Code-related:**
    1. **Nutrition Tracking Backend Implementation** ([#583](https://github.com/bounswe/bounswe2025group9/issues/583)) — Implemented all nutrition-tracking endpoints and designed related models.  
    2. **Private Food Endpoints** ([#675](https://github.com/bounswe/bounswe2025group9/issues/664?issue=bounswe%7Cbounswe2025group9%7C675)) — Added private food functionality and updated associated backend structures.  
    3. **Fixing Broken and Missing Unit Tests** ([#573](https://github.com/bounswe/bounswe2025group9/issues/573)) — Identified failing tests after recent merges, fixed them, and added missing cases.

* **Non-code-related:**
    1. **Demo Data Strategy Preparation** ([#636](https://github.com/bounswe/bounswe2025group9/issues/636)) — Co-designed a demonstrable and consistent demo data strategy.  
    2. **Moderation Feature Planning & Acceptance Test Plan** ([#559](https://github.com/bounswe/bounswe2025group9/issues/559)) — Contributed to planning discussions and authored the acceptance test section.  
    3. **Micronutrient Research** ([#615](https://github.com/bounswe/bounswe2025group9/issues/615)) — Conducted research and provided input on micronutrient taxonomy and dataset alignment.

---

**Pull requests that you have created, merged, or reviewed**

* **Created:**  
  - Nutrition tracking implementation — [#646](https://github.com/bounswe/bounswe2025group9/pull/646)  
  - Private food endpoints — [#665](https://github.com/bounswe/bounswe2025group9/pull/665)  
  - Additional backend test cases — [#625](https://github.com/bounswe/bounswe2025group9/pull/625)  

* **Reviewed:**  
  - Pricing migration fix — [#641](https://github.com/bounswe/bounswe2025group9/pull/641)  
  - General backend PRs — [#667](https://github.com/bounswe/bounswe2025group9/pull/667),  
    [#652 diff](https://github.com/bounswe/bounswe2025group9/pull/652)  
  - Test updates — [#624](https://github.com/bounswe/bounswe2025group9/pull/624)  
  - Cache invalidation — [#564](https://github.com/bounswe/bounswe2025group9/pull/564)  
  - Bug fix — [#570](https://github.com/bounswe/bounswe2025group9/pull/570)

* **Conflict Summary (if applicable):**  
  Encountered schema and migration conflicts during the pricing feature integration (PR [#641](https://github.com/bounswe/bounswe2025group9/pull/641)). These were resolved by regenerating inconsistent migrations, fixing model dependencies, and ensuring schema compatibility across updated models.

---

**Additional information:**  
- Contributed to refining database schemas and initiating the integration of the FNDSS dataset by parsing multiple CSVs and preparing a unified food database structure (Issue [#615](https://github.com/bounswe/bounswe2025group9/issues/615)). Although, the full schema migration could not be completed before the MVP deadline due to its broad effect on the system, the effort will help us for schema refinement in final relase.
---

## **Bilsel, Fatih Furkan**

**Responsibilities:**  
Backend feature development, requirements update, report preparation.

**Main Contributions:**  
Contributed to backend reporting, badge system, social features (follow & feed), and refinement of Nutrition Score requirements.

**Significant issues:**  

-   **Code-related:**
    
    1.  **Backend Report Functionality** — [#561](https://github.com/bounswe/bounswe2025group9/pull/561)  
        Implemented the full report generation and return logic on the backend.
        
    2.  **Badge System Backend Support** — [#563](https://github.com/bounswe/bounswe2025group9/pull/563)  
        Added backend-level badge handling capabilities.
        
    3.  **Follow/Unfollow + Forum Feed Implementation** — [#618](https://github.com/bounswe/bounswe2025group9/pull/618), [#619](https://github.com/bounswe/bounswe2025group9/pull/619)  
        Developed social features and feed aggregation logic.
        
-   **Non-code-related:**
    
    1.  **Nutrition Score Requirement Refinement** — [#588](https://github.com/bounswe/bounswe2025group9/issues/588)  
        Created and updated issues defining serving-size vs. 100g score rules.
        
    2.  **Created Subtask for Nutrition Score Display**  
        Added follow-up issue for UI/logic clarification on displaying both score types.
        
    3.  **Contributed to MVP Report (Backend Testing Strategy)**  
        Assisted preparation of the testing section during lab.
        


-   **Created / Merged:**
    
    -   Report functionality — [#561](https://github.com/bounswe/bounswe2025group9/pull/561)
        
    -   Badge backend support — [#563](https://github.com/bounswe/bounswe2025group9/pull/563)
        
    -   Follow/unfollow functionality — [#618](https://github.com/bounswe/bounswe2025group9/pull/618)
        
    -   Forum feed implementation — [#619](https://github.com/bounswe/bounswe2025group9/pull/619)
        
-   **Reviewed:**
    

**Additional information:**  

---

## Damar, Mete

**Responsibilities:**
> A general description of the responsibilities assigned to you

**Main contributions:**
> The overall description of your contributions to the project until Customer Milestone 2.

**Significant issues:**
> Only share most significant **top 3** issues per category (sharing more will result in a grade penalty).

* **Code-related:**
    1.  [Issue Title] (#IssueNumber) - [Brief explanation]
    2.  ...
    3.  ... (Max 3)

* **Non-code-related:**
    1.  [Issue Title] (#IssueNumber) - [Brief explanation]
    2.  ...
    3.  ... (Max 3)

**Pull requests that you have created, merged, or reviewed**
* **Created:** [Link #1], [Link #2]
* **Merged:** [Link #1], [Link #2]
* **Reviewed:** [Link #1], [Link #2]
* *Conflict Summary (if applicable):* Briefly summarize conflicts along with how they were resolved.

**Additional information:**
> Mention any additional significant task you have performed that is not listed above.

---

## Göktaş, Berk

**Responsibilities:**
> A general description of the responsibilities assigned to you

**Main contributions:**
> The overall description of your contributions to the project until Customer Milestone 2.

**Significant issues:**
> Only share most significant **top 3** issues per category (sharing more will result in a grade penalty).

* **Code-related:**
    1.  [Issue Title] (#IssueNumber) - [Brief explanation]
    2.  ...
    3.  ... (Max 3)

* **Non-code-related:**
    1.  [Issue Title] (#IssueNumber) - [Brief explanation]
    2.  ...
    3.  ... (Max 3)

**Pull requests that you have created, merged, or reviewed**
* **Created:** [Link #1], [Link #2]
* **Merged:** [Link #1], [Link #2]
* **Reviewed:** [Link #1], [Link #2]
* *Conflict Summary (if applicable):* Briefly summarize conflicts along with how they were resolved.

**Additional information:**
> Mention any additional significant task you have performed that is not listed above.

---

## Keleş, Hasancan

**Responsibilities:**
> A general description of the responsibilities assigned to you

**Main contributions:**
> The overall description of your contributions to the project until Customer Milestone 2.

**Significant issues:**
> Only share most significant **top 3** issues per category (sharing more will result in a grade penalty).

* **Code-related:**
    1.  [Issue Title] (#IssueNumber) - [Brief explanation]
    2.  ...
    3.  ... (Max 3)

* **Non-code-related:**
    1.  [Issue Title] (#IssueNumber) - [Brief explanation]
    2.  ...
    3.  ... (Max 3)

**Pull requests that you have created, merged, or reviewed**
* **Created:** [Link #1], [Link #2]
* **Merged:** [Link #1], [Link #2]
* **Reviewed:** [Link #1], [Link #2]
* *Conflict Summary (if applicable):* Briefly summarize conflicts along with how they were resolved.

**Additional information:**
> Mention any additional significant task you have performed that is not listed above.

---

## Küçük, Onur

**Responsibilities:**
> A general description of the responsibilities assigned to you

**Main contributions:**
> The overall description of your contributions to the project until Customer Milestone 2.

**Significant issues:**
> Only share most significant **top 3** issues per category (sharing more will result in a grade penalty).

* **Code-related:**
    1.  [Issue Title] (#IssueNumber) - [Brief explanation]
    2.  ...
    3.  ... (Max 3)

* **Non-code-related:**
    1.  [Issue Title] (#IssueNumber) - [Brief explanation]
    2.  ...
    3.  ... (Max 3)

**Pull requests that you have created, merged, or reviewed**
* **Created:** [Link #1], [Link #2]
* **Merged:** [Link #1], [Link #2]
* **Reviewed:** [Link #1], [Link #2]
* *Conflict Summary (if applicable):* Briefly summarize conflicts along with how they were resolved.

**Additional information:**
> Mention any additional significant task you have performed that is not listed above.

---

## Saygan, Arda

**Responsibilities:**
Project Lead, communication with customers, food comparison in frontend, enhancing database with micronutrients 

**Main contributions:**
I found a new database that enhanced our current food catalog in terms of quantity and detail of food items. This helped us include micronutrients data to our foods. I integrated this new database and updated some of the features, such as food catalog to show micronutrients as well. I also added screens for food comparison, improved admin panel page, and fixed the logic for food proposal.

**Significant issues:**

* **Code-related:**

    1.  [Found New Database For Nutrients, Especially Micro-nutritions](https://github.com/bounswe/bounswe2025group9/issues/615) (#615) - Analyzed and integrated new food database source
    2.  [Implementing Frontend For Comparing Food Items](https://github.com/bounswe/bounswe2025group9/issues/606) (#606 ) - Implemented a food comparison screen, utilizing Radar charts.
    3.  [Connect Food Proposal Backend In Mobile ](https://github.com/bounswe/bounswe2025group9/issues/681) (#681 ) - Integrated food proposal logic into mobile frontend

* **Non-code-related:**
    1.   [Prepare Demo Cases and Plan for Lab 7 Report](https://github.com/bounswe/bounswe2025group9/issues/638) (#638 ) - Contributed to the two demo scenarios that was demonstrated during the milestone presentation
    2.  [Meeting Notes for Customer Meeting 10-11-2025](https://github.com/bounswe/bounswe2025group9/issues/567) (#567 ) - Organized a customer meeting with Suzan hoca, which shaped the milestone goals
    3.  [Writing Section 5 : Acceptence Test Plan for Lab Report](https://github.com/bounswe/bounswe2025group9/issues/559) (#559) - Contributed to creating use cases for the next milestone
        

**Pull requests that you have created, merged, or reviewed**
* **Created:**  
        - [#620 Fix/601 meal planner fetches all of the food db](https://github.com/bounswe/bounswe2025group9/pull/620)
	- [#621 Feat/606 frontend for comparing food items](https://github.com/bounswe/bounswe2025group9/pull/621)
	- [#643 Fix/642 Fix radar chart axis & visuals](https://github.com/bounswe/bounswe2025group9/pull/643)
	- [#652 Feat/622 integrate data in fndds database](https://github.com/bounswe/bounswe2025group9/pull/652)
	- [#655 Feat/add micronutrients in food catalog ](https://github.com/bounswe/bounswe2025group9/pull/655)
	- [#693 Feat/681 connect food proposal backend in mobile](https://github.com/bounswe/bounswe2025group9/pull/693)

* **Merged or Reviewed:** 
	- [#627 Feat/nutrition tracking UI ](https://github.com/bounswe/bounswe2025group9/pull/627)
	- [#657 Feat/connect nutrition tracking backenmd](https://github.com/bounswe/bounswe2025group9/pull/657)
	- [#704 feat: Integrate liked posts API and update filters](https://github.com/bounswe/bounswe2025group9/pull/704)
	- [#711 feat: add migration file to populate database with price tags ](https://github.com/bounswe/bounswe2025group9/pull/711)
    
**Additional information:**
I practiced on demo presentation and populated the data that will be shown in the presentation.

---

## Yazıcı, Yusuf Anıl

**Responsibilities:**
> A general description of the responsibilities assigned to you

**Main contributions:**
> The overall description of your contributions to the project until Customer Milestone 2.

**Significant issues:**
> Only share most significant **top 3** issues per category (sharing more will result in a grade penalty).

* **Code-related:**
    1.  [Issue Title] (#IssueNumber) - [Brief explanation]
    2.  ...
    3.  ... (Max 3)

* **Non-code-related:**
    1.  [Issue Title] (#IssueNumber) - [Brief explanation]
    2.  ...
    3.  ... (Max 3)

**Pull requests that you have created, merged, or reviewed**
* **Created:** [Link #1], [Link #2]
* **Merged:** [Link #1], [Link #2]
* **Reviewed:** [Link #1], [Link #2]
* *Conflict Summary (if applicable):* Briefly summarize conflicts along with how they were resolved.

**Additional information:**
> Mention any additional significant task you have performed that is not listed above.



## Yuksel, Osman Selim
**Responsibilities:**
Mobile Application Development (Frontend), User Interface (UI) Implementation, Feature Testing (Unit/Component), and ensuring high fidelity to UX design specifications. Focused on the Food and Nutrition comparison features.

**Main Contributions:**
The primary contribution during this milestone was the end-to-end implementation of the **Food Comparison Feature** and the enhancement of the **Food Detail Modal** by adding **Micronutrient Display** functionality on the mobile application. This involved designing and implementing several complex UI components, defining new data structures for API consumption, integrating with the backend service layer, and creating comprehensive unit tests for core logic.

### Significant Issues

* **Code-related:**
    1.  **Implements Food Comparison Screen** ([#640](https://github.com/bounswe/bounswe2025group9/issues/640)): Resolved the feature request by developing the `FoodCompareScreen` and its complex sub-components (`MacroRadarChart`, `NutritionCompare`, `FoodSelectorModal`), including routing and state management for comparison logic (duplicate prevention, max-2 selection).
    2.  **Implements Micronutrients Display** ([#696](https://github.com/bounswe/bounswe2025group9/issues/696)): Resolved the requirement to show detailed micronutrient information in the `FoodDetailModal.tsx`. This required updating type definitions, service layer mapping, and implementing sorting/formatting logic for 26 priority micronutrients.
    3.  **Refactoring Food Navigation** ([#645](https://github.com/bounswe/bounswe2025group9/issues/645)): Resolved technical debt by restructuring the mobile application's navigation, replacing the single `FoodScreen` route with a dedicated `FoodStackNavigator` to support new features like comparison.

* **Non-code-related:**
    1.  **Enhance Food Comparison with Micronutrients (Mobile)** ([#702](https://github.com/bounswe/bounswe2025group9/issues/702)) - Defined the requirements for full mobile comparison functionality, including specifying which vitamins/minerals to prioritize ("minerals that show significant differences") and defining the required data analysis scope (per 100g and per serving).
    2.  **Social (Forum + Profile): Badges for Good Tip Givers** ([#598](https://github.com/bounswe/bounswe2025group9/issues/598)) - Led the requirements definition for the Badges system, clearly outlining the **acceptance criteria**, **badge levels/tiers** (e.g., Silver, Gold, Expert), and the **logic for earning/adjusting** the badges before development began.

### Pull requests that you I created, merged, or reviewed

* **Created:**
    * Feat/629 follow mobile [#645](https://github.com/bounswe/bounswe2025group9/pull/645) (Merged)
    * Feat/640 mobile for comparing food items [#644](https://github.com/bounswe/bounswe2025group9/pull/644) (Merged)
    * Feat/696/mobile: Show micronutrients in food display [#701](https://github.com/bounswe/bounswe2025group9/pull/701) (Merged)
* **Merged:** (Same as created list, assuming you merged your own work after review)
    * [#708](https://github.com/bounswe/bounswe2025group9/pull/708): Mobile Feed Bug Solution
    * [#710](https://github.com/bounswe/bounswe2025group9/pull/710): Adding price category badges

* **Reviewed:** 
    * [#708](https://github.com/bounswe/bounswe2025group9/pull/708): Mobile Feed Bug Solution
    * [#710](https://github.com/bounswe/bounswe2025group9/pull/710): Adding price category badges

* **Conflict Resolution:**
    I encountered two conflicts while preparing pull requests. The first conflict involved changes to **test coverage files** generated outside the scope of my direct implementation. As these files are machine-generated and should not typically be committed manually, I resolved the conflict by strictly preserving the existing coverage file content, aligning with team practice to not submit changes to auto-generated files. The second conflict was a minor change in a **comment** captured by Git. This took about 15 minutes to identify as a non-substantive conflict, and I successfully resolved it by accepting the necessary comment modification.

### Additional information:
* Developed complex data visualization components, specifically the `MacroRadarChart` (circular progress rings) to visually represent macro comparison on the mobile platform.
* Managed the mobile app's routing updates to allow for a scalable food navigation structure.