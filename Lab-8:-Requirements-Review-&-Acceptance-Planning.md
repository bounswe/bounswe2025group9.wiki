## 1. Revisit Requirements

### 1.1 Requirements we will cover for Final Delivery

These are the requirements **we commit to completing** in the final delivery.  
They align with Suzan Hoca’s feedback (visualizations, healthy ranges, data correctness), backend consistency needs, and team feasibility.


| Req. ID | Requirement Description | Current Status (%) | Priority | Reason for Inclusion |
|--------|--------------------------|--------------------|----------|-----------------------|
| **1.3.x** | **RecipeModel Refactor** (Central DB, remove mock/static data) | **0%** | **High** | Blocker for costing & recipe accuracy; required for architecture maturity |
| **1.9.x Update** | **Nutrition Score Update (include water intake)** | **0%** | **High** | Direct instructor feedback; improves medical accuracy of score |
| **1.1.9 Extension** | **Healthy Range / Portion Safety Validation** | **60%** | **High** | Critical safety element (portion warnings) requested in feedback |
| **1.1.x** | **Micronutrient Range Filtering API** | **0%** | **High** | Enables advanced filtering (“Vitamin C > X mg”) |
| **UI/UX Update** | **Radar (Spider-Web) Charts Everywhere** | **~50%** | **High** | Strong requirement from Suzan Hoca; improves clarity |
| **1.5.x Extension** | **Future-Oriented Meal Planner (What-If Planning)** | **0%** | Medium | Enables next-week and scenario-based nutrition planning |
| **1.4.x** | **Admin Panel: Edit User Food Proposals Before Approval** | **0%** | Medium | Improves moderation workflow; requested explicitly |
| **NFR – Standards** | **W3C / WCAG-Compliant UI Improvements** | **25–30%** | Medium | Required for accessibility & course grading |

#### Additional Notes from Instructor Feedback
 
During the review of the previous milestone, several cross-cutting issues were identified that are not tied to specific functional requirements but significantly impact the overall quality of the software engineering project. These should be resolved before the final demo.

1. **Formatting**
   - **Use Case Diagrams:** Inconsistent formatting across diagrams, with multiple diagrams containing layout and styling issues.
     **Plan:** Re-export all use case diagrams using consistent formatting rules and a standardized layout template.

2. **Planning**
   - **Milestone plan issues:** Many GitHub issues lack start or end dates, making it difficult to track the project timeline accurately.
     **Plan:** Update every issue in GitHub Projects to include explicit start and end dates, assignees (owners), and dependencies where applicable.

### 1.2. Requirements Excluded From Final Delivery

These items will **not** be completed during this milestone due to size, complexity, or low immediate priority.

| Req. ID | Requirement Description | Current Status (%) | Exclusion Reason |
|--------|--------------------------|--------------------|------------------|
| **1.3.5–1.3.6** | Recipe costing (price filters, cost estimation) | **20–40%** | Depends on RecipeModel refactor; cannot be completed in 2 weeks |
| **1.2.13–1.2.19** | Badges, impact metrics, helped count | **25–70%** | Large UI+backend effort; not requested in CM2 feedback |
| **1.8.2–1.8.16** | Moderation roles, appeals, automated detection | **5–45%** | Complex workflows; out of scope for final milestone |
| **1.4.14–1.4.17** | Extra engagement features (responsibility prompt, top posts) | **10–25%** | Enhancements, not core functionality |
| **1.7.5–1.7.6** | Password recovery & email verification | **10–15%** | Low priority; not essential for demo |
| **Full NFR Suite** | Performance testing, load testing, availability | **25–45%** | Too sophisticated to complete; focus only on WCAG fixes |
---

### 1.3. Addressing Plan

 #### Implementation Roadmap (2-Week Timeline)
#### Week 1 Priorities: Critical Foundation

  **RecipeModel Refactor (1.3.x)** - Critical
  - Migrate recipe storage to centralized database with Recipe-Food relationships
  - Create API endpoints and update all clients to remove mock/static data
  - **Team:** Backend (2 devs) + Frontend (1 dev)
  - **Impact:** Unblocks nutrition aggregation and future costing features

  **Nutrition Score Update (1.9.x)** - Critical
  - Add water intake tracking to nutrition model and score calculation
  - Implement UI for water logging (ml/glasses) with daily progress visualization
  - **Team:** Backend (1 dev) + Web/Mobile UI (2 devs)
  - **Rationale:** Direct customer feedback from Suzan Hoca on accuracy

  **Radar Charts (UI/UX)** - High Priority
  - Complete radar chart integration for food comparison and recipe breakdown
  - Implement mobile equivalent (circular/adapted format) in at least 2 contexts
  - **Team:** Frontend (2 devs) + Mobile (1 dev)
  - **Status:** Already 50% complete; strong customer emphasis on visual clarity

  #### Week 2 Priorities: Safety, Filtering & Compliance

  **Healthy Range Validation (1.1.9)** - High Priority
  - Complete backend validation for unsafe portions with visual warnings
  - Integrate tooltips and color indicators into food detail and meal logging
  - **Team:** Backend (1 dev) + Web/Mobile (2 devs)
  - **Status:** Already 60% complete; safety feature explicitly requested

  **Micronutrient Range Filtering (1.1.x)** - High Priority
  - Design API endpoint with min/max filters for top 10-15 micronutrients
  - Create UI components with sliders and preset options
  - **Team:** Backend (1 dev) + Frontend (1 dev) + Mobile (1 dev)
  - **Use Case:** Enable advanced search like "Iron > 5mg" or "Sodium < 200mg"

  **Admin Panel Edits (1.4.x)** - Medium Priority
  - Add edit functionality to food proposal review with audit logging
  - Update approval workflow to notify users of moderator corrections
  - **Team:** Backend (1 dev) + Frontend (1 dev)
  - **Benefit:** Reduces rejection rate and improves data quality

  **Future Meal Planner (1.5.x)** - Medium Priority (Contingent)
  - Extend planner to support multi-week date selection with save/load
  - Implement comparison view for nutritional differences between plans
  - **Team:** Backend (1 dev) + Web/Mobile (2 devs)
  - **Note:** Contingent scope; may be reduced to basic date picker if delays occur

  **WCAG Compliance (NFR)** - Medium Priority
  - Run accessibility audits and fix critical issues (contrast, keyboard nav, ARIA)
  - Add alt text and skip navigation; validate with screen readers
  - **Team:** Frontend (2 devs)

  ---
 #### Resource Allocation

  | Team | Week 1 Focus | Week 2 Focus |
  |------|--------------|--------------|
  | **Backend (3 devs)** | RecipeModel refactor, Water intake tracking | Micronutrient filtering API, Safety validation, Admin edits |
  | **Frontend (3 devs)** | Radar charts, Recipe integration | Range filtering UI, WCAG compliance, Admin panel |
  | **Mobile (2 devs)** | Water intake UI, Radar chart equivalent | Range filtering, Meal planner extension |

  ---

  #### Risk Mitigation & Contingency

  | Risk | Mitigation Strategy |
  |------|---------------------|
  | RecipeModel refactor extends beyond Week 1 | Shift resources from Future Meal Planner; prioritize core functionality over nice-to-have features |
  | Radar charts too complex for mobile | Deliver enhanced bar charts with comparable information density; maintain web radar charts |
  | Micronutrient filtering performance issues | Limit initial rollout to top 10 micronutrients; expand iteratively with optimization |
  | WCAG compliance broader than expected | Focus on critical user flows only; address remaining issues post-submission |
  | Future Meal Planner scope creep | Reduce to single-week date selection with basic save functionality |

  ---

  #### Success Criteria

  | Category | Requirements |
  |----------|-------------|
  | **Must-Have (Critical)** | RecipeModel complete with zero mock data<br>Water intake tracking functional in score calculation<br>Radar charts deployed in minimum 2 contexts<br>Healthy range warnings functional for top 15 micronutrients<br>Micronutrient filtering API operational |
  | **Should-Have (High Priority)** | Admin edit workflow deployed<br>WCAG 2.1 Level AA compliance for critical flows<br>Future meal planner with basic multi-week support |
  | **Nice-to-Have (If Time)** | Extended radar chart coverage<br>Complete WCAG compliance across application<br>Advanced meal plan comparison features |

  ---

  #### Testing Requirements

  All new features must include:
  - Unit tests for backend endpoints (enforced by CI)
  - Component tests for UI visualizations and filtering
  - Accessibility tests integrated into PR review
  - Manual QA session before final submission

---

## 2. Acceptance Test Planning

### 2.1 Acceptance Testing Strategy
Describe the approach:

- Scenario-based testing  
- End-to-end workflow tests  
- Stakeholder-driven acceptance sessions  
- Mapping acceptance tests to SRS  
- Usability validation through user feedback  

---

### 2.2 Acceptance Criteria

| User Story / Requirement | Acceptance Criteria | Tested By | Status |
|--------------------------|----------------------|-----------|--------|
| US-03 | - Given… When… Then… <br> - UI elements visible <br> - Data saved correctly | Stakeholder / Team | Pending |
| ... | ... | ... | ... |

---

### 2.3 Acceptance Test Scenarios (Gherkin Examples)

**Scenario:** User filters items by price  
**Given** the user is logged in  
**When** they apply a price filter  
**Then** items within that range are displayed  
**And** response time is <2 seconds  

---

### 2.4 Traceability to SRS Requirements

| Acceptance Test ID | Related Requirement(s) | Coverage Level |
|---------------------|------------------------|----------------|
| AT-02 | FR-04 Search | Full |
| ... | ... | ... |

---

## 3. Current Standards Compliance Status
### 3.1 Compliance Summary Table

| **Standard / Guideline**                                      | **Current Status** | **Gaps**                                     | **Plan**                                                                                     |
| ------------------------------------------------------------- | ------------------ | -------------------------------------------- | -------------------------------------------------------------------------------------------- |
| **WCAG 2.1 AA (2.2.1)**<br><br>  Text Alternatives            | Deferred           | Missing `alt` attributes on food images      | **Low Priority:** Will rely on adjacent text headings for context; implementation postponed. |
| **WCAG 2.1 AA (2.2.2)**<br><br>  <br>Color Contrast           | Partial            | Inconsistent ratios on secondary UI elements | Audit and adjust hex codes to meet 4.5:1 ratio.                                              |
| **WAI-ARIA 1.2 (2.2.3)**<br><br>Keyboard Navigation           | Descoped           | Focus indicators and tab order undefined     | **Excluded:** Feature deemed non-vital due to primary mobile-touch use case.                 |
| **BCP 47 (2.2.4)**<br><br>  <br><br>Language Tags             | Pending            | No `lang` attributes defined                 | Implement dynamic `lang` tagging (e.g., `tr-TR`) for all pages.                              |
| **W3C i18n (2.2.5)**<br><br>  <br><br>Bidirectional Script    | Pending            | UI currently LTR only                        | Implement `dir="rtl"` logic, specifically for Arabic support.                                |
| **W3C i18n (2.2.6)**<br><br>  <br><br>Locale Formatting       | Pending            | Prices static; no multi-currency logic       | Implement dual-currency storage and locale-aware display formatting.                         |
| **ISO 23662:2021**<br><br>  <br><br>Vegan/Vegetarian Criteria | Pending            | Data model lacks specific dietary flags      | Add fields for dietary compliance verification.                                              |
| **OIC/SMIIC 1:2019**<br><br>  <br><br>General Halal Food      | Pending            | Data model lacks Halal certification flags   | Add fields for Halal compliance verification.                                                |

---

### 3.2 Plan to Ensure Compliance

To address the gaps identified above, the following technical roadmap will be executed:

- **Implement Internationalization (i18n) Core:**
    
    - Apply **BCP 47 Language Tags** to the HTML root based on the user's selected preference.
        
    - Enable Bidirectional support, ensuring the layout mirrors correctly (RTL) when **Arabic** is selected.
        
- **Develop Locale-Aware Currency System:**
    
    - Modify the `FoodItem` data schema to include two distinct price fields: `price_local` (input by user) and `price_usd` (normalized).
        
    - Implement a **nightly background job** to fetch current exchange rates and update the `price_usd` field based on the `price_local` value.
        
    - Ensure the frontend renders prices using W3C locale formatting (e.g., comma vs. decimal points).
        
- **Finalize Visual Accessibility:**
    
    - Conduct a review of the color palette to ensure the **4.5:1 contrast ratio** is met for all text elements (Standard 2.2.2).
        
- **Integrate Dietary Information Models:**
    
    - Update the database schema to support specific dietary standards, citing:
        
        - **ISO 23662:2021:** _Definitions and technical criteria for foods and food ingredients suitable for vegetarians or vegans._
            
        - **OIC/SMIIC 1:2019:** _General Requirements for Halal Food._
            
- **Document Deviations:**
    
    - Formalize the decision to deprioritize **Keyboard Navigation (2.2.3)** and **Text Alternatives (2.2.1)**based on the mobile-first scope and existing UI redundancy.
        

---

## 4. User Experience (UX) Assessment

### 4.1 Summary of User/Stakeholder & Instructor Feedback

| Source | Feedback Summary | Impact (High/Med/Low) | Planned Change |
|--------|------------------|------------------------|-----------------|
| Instructor | Example: “Filter labels unclear” | High | Redesign filter panel |
| Demo Users | “Loading feels slow” | Medium | Add skeleton loading UI |
| ... | ... | ... | ... |

---

### 4.2 UX Issues Identified

- Confusing navigation  
- Inconsistent button styles  
- No loading indicators  
- Mobile version layout issues  
- Limited feedback after actions  

---

## 4. User Experience Assessment

### 4.1 Feedback Received and UX Improvements

#### **1. Food Catalog Safety Warnings and Serving Size Selection**
**Feedback:** The system should warn users if selected quantity/grams exceed healthy ranges, or make this a selectable option/view. Additionally, users should be able to select servings rather than only entering grams.

**UX Impact:** Currently, users can input unsafe portion sizes without any guidance, potentially leading to unhealthy consumption patterns. The lack of serving size options also makes the input process less intuitive, as users typically think in terms of servings (e.g., "1 cup", "2 slices") rather than grams.

**Improvement Plan:**
- Add serving size selection option alongside gram-based input (e.g., "1 serving", "1 cup", "2 slices")
- Implement warning modal system that alerts users when portions exceed recommended daily values
- Add configurable "Safe View" toggle for users who want continuous proactive guidance
- Integrate with RDA (Recommended Dietary Allowance) standards for threshold determination
- **Priority:** High
- **Timeline:** Until final milestone

<img width="472" height="615" alt="image" src="https://github.com/user-attachments/assets/a14ad980-e2b2-4868-80e2-8055c1aad5c0" />


---

#### **2. Future-Oriented Meal Planning**
**Feedback:** The Advanced Meal Planner needs to support future-oriented nutrition planning, allowing users to schedule micronutrition values for future dates and explore "what-if" scenarios.

**UX Impact:** Current retrospective-only logging limits the app's utility for proactive health management. Users cannot plan ahead or model different dietary scenarios, reducing the app's value as a preventive health tool.

**Improvement Plan:**
- Extend meal planner to support future date selection (at least 30 days ahead)
- Implement "what-if" scenario modeling for comparing different meal plans
- Add visual comparison tools showing projected nutritional impact of different choices
- Enable saving and comparing multiple planning scenarios
- **Priority:** High
- **Timeline:** Until final milestone

<img width="1301" height="844" alt="image" src="https://github.com/user-attachments/assets/da67f0d4-c237-4d01-a317-60fa46010c77" />

---

#### **3. Enhanced Data Visualization with Spider Web Charts**
**Feedback:** Use Spider Web (Radar) charts more frequently for nutrition comparisons to better display multi-variable data.

**UX Impact:** Current basic charts and tables struggle to convey complex nutritional profiles across multiple micronutrients simultaneously, making it difficult for users to grasp overall nutritional balance at a glance.

**Improvement Plan:**
- Integrate Spider Web charts as the primary visualization for nutrition comparisons
- Deploy in Daily Summary, Meal Comparison, and Food Profile views
- Add interactive tooltips for nutrient interpretation
- Ensure charts render efficiently (< 500ms) for good user experience
- **Priority:** Medium
- **Timeline:** Until final milestone
<img width="1241" height="766" alt="image" src="https://github.com/user-attachments/assets/e1cc3342-28f4-4f10-aa3f-67568f783e7b" />

---

#### **4. Incomplete Nutrition Score Algorithm**
**Feedback:** Water intake should be included in the nutrition score calculation.

**UX Impact:** Current scoring system is medically inaccurate by omitting hydration as a fundamental pillar of nutrition, potentially misleading users about their overall health status.

**Improvement Plan:**
- Research and define water intake weighting methodology in overall nutrition score
- Refactor scoring algorithm to incorporate hydration metrics
- Update UI to clearly show water's contribution to overall score
- Document the weighting formula for transparency
- **Priority:** High
- **Timeline:** Until final milestone
<img width="342" height="381" alt="image" src="https://github.com/user-attachments/assets/67b00bf1-63f4-47b0-a23d-19b14c211240" />

---

#### **5. Limited Search and Filtering Capabilities**
**Feedback:** Add filtering capabilities by micronutrient range (e.g., "Show foods with > 20mg Vitamin C").

**UX Impact:** Users cannot efficiently search for foods that meet specific nutritional needs, reducing the app's utility for targeted nutrition management, especially for users addressing specific deficiencies.

**Improvement Plan:**
- Design filter UI with range sliders for common micronutrients
- Implement backend filtering logic with efficient database queries
- Add filter presets for common nutritional goals (e.g., "High Iron", "High Protein")
- Enable combining multiple micronutrient filters simultaneously
- **Priority:** Medium
- **Timeline:** Until final milestone
<img width="1013" height="382" alt="image" src="https://github.com/user-attachments/assets/bc43af4a-4043-411f-a081-5ab87c701f1a" />


---

#### **6. Recipe Data Architecture Scalability**
**Feedback:** Recipes are currently hardcoded/local and need to be fetched from a larger, central database.

**UX Impact:** Limited recipe variety, potentially outdated information, and poor scalability affect user experience by restricting meal planning options and preventing dynamic content updates.

**Improvement Plan:**
- Design centralized database schema and API endpoints for recipe management
- Refactor RecipeModel to consume API instead of local data
- Migrate existing recipes to centralized database
- Ensure lightweight client performance while accessing larger recipe library
- **Priority:** Medium
- **Timeline:** Until final milestone
<img width="739" height="501" alt="image" src="https://github.com/user-attachments/assets/f587e860-0efb-43d9-b54b-a0f0f5dabec7" />

---

#### **7. Admin Panel Food Proposal Management**
**Feedback:** Admin panel must include the ability to edit food proposals submitted by users or scrapers before publication.

**UX Impact:** Quality control gap in user-submitted and scraped food data could lead to inaccurate nutritional information reaching users, undermining trust in the app.

**Improvement Plan:**
- Implement food proposal editing interface in admin panel
- Add change tracking and version control for edited proposals
- Create approval workflow with edit history
- **Priority:** Low
- **Timeline:** Until final milestone or post-delivery

---

### 4.2 UX Goals for Final Delivery

**1. Improve Proactive Health Guidance**
- Implement safety warnings for potentially unhealthy portion sizes
- Add intuitive serving size selection to simplify food logging
- Begin supporting future-oriented planning with basic "what-if" scenario modeling
- Move toward enabling users to plan meals in advance, not just record past consumption

**2. Improve Health Assessment Accuracy**
- Incorporate hydration into nutrition scoring alongside macros and micros
- Work toward a more complete representation of overall health status
- Provide users with more comprehensive health metrics

**3. Improve Data Visualization and Comprehension**
- Introduce Spider Web charts for multi-nutrient visualization where appropriate
- Add information tooltips to help non-professionals interpret nutritional data
- Attempt to balance simplicity for beginners with useful detail for more experienced users
- Make complex nutritional profiles easier to understand at a glance

**4. Support More Targeted Nutrition Management**
- Enable micronutrient range filtering for more efficient food discovery
- Continue personalizing recommendations based on user fitness metrics and goals
- Help users more efficiently address specific nutritional needs or deficiencies

**5. Improve System Scalability and Data Quality**
- Migrate to centralized database for recipe management to support future growth
- Work toward maintaining lightweight client performance while accessing larger content
- Establish quality control processes for user-contributed content through admin editing

**6. Adhere to Core Design Principles**
- **Accessibility:** Provide tooltip-based information for non-professionals; offer expandable detailed micronutrient lists for experts; aim for multi-level information architecture
- **Inclusivity:** Ensure health advice considers user background and context; respect individual fitness goals and dietary restrictions; avoid one-size-fits-all recommendations
- **Ethical Data Privacy:** Maintain strict privacy on user body metrics and preferences; prevent public sharing or cross-user visibility of sensitive health data; provide clear data usage policies

**7. Target Delivery Metrics**
- Address all high-priority UX issues identified in feedback
- Implement the critical milestone feedback items
- Complete serving size selection for food items
- Support future-date meal planning for at least 30 days ahead
- Include water intake in nutrition score calculation with documented methodology
- Optimize Spider Web chart rendering for reasonable performance
- Implement micronutrient filtering for key nutrients
- Seek validation that the app provides more proactive guidance than simple retrospective tracking
- Test that safety warnings are helpful without being intrusive
- Verify that serving size input feels more natural than gram-only input
- Work toward visualizations that effectively communicate nutritional complexity
- Aim for users to feel more informed when making nutritional decisions

The feedback has helped us refine our product direction: moving from primarily retrospective logging toward enabling some future planning, from purely displaying data toward providing more contextual guidance, from basic visualizations toward more interpretive charts, from food-only tracking toward including hydration, and from technical gram-based input toward more natural serving sizes. We aim to deliver a tool that helps users make more informed nutritional decisions while remaining realistic about the scope achievable within our timeline.

---