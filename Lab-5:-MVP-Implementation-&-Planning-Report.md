# Lab 5: MVP Implementation & Planning

---

## 1. Goals / Objectives for MVP

### 1.1 What are your MVP goals and objectives?
> Clearly state the key goals your MVP aims to achieve.  
> (e.g., Implement core recipe management features, enable user authentication, etc.)

### 1.2 Why are these the right objectives to focus on at this stage?
> Explain your reasoning — why these functionalities are critical for validating your MVP.

### 1.3 Justification
> Provide justification for focusing on these objectives.  
> (e.g., These features represent the core user value proposition and enable testing of essential workflows.)

---

## 2. Implementation Plan

### 2.1 Critical Points
> Identify and describe the most critical components of your MVP.  
> Explain how you determined their importance (e.g., user value, technical dependency, or business impact).

### 2.2 Issue Tracking
> Show how issues are defined, assigned, and managed.  
> - Tool used: (e.g., GitHub Issues / Jira / Trello)  
> - Issue assignment and labeling strategy:  
> - Example issues or links:  

### 2.3 Execution Practice
> Describe your workflow and development practices:  
> - Branching model (e.g., Git Flow, feature branches, etc.)  
> - Code review and PR process  
> - Communication methods (e.g., Discord, weekly standups)  
> - Development tools (e.g., IDEs, frameworks, CI/CD)

### 2.4 Progress Tracking
> Explain how progress is monitored and milestones are ensured:  
> - Assigned progress tracker: Nuri  
> - Tools (e.g., GitHub Projects / Trello)  
> - How updates and task completions are reported  

---

## 3. Lessons Learned & Mitigation

### 3.1 Key Lessons Learned
During the previous milestone, the most important lesson we learned was the importance of **clear team communication and early alignment on task responsibilities**. In the initial phase, some minor delays occurred due to overlapping efforts and misunderstandings about individual deliverables.  
We also realized that **progress tracking** was not sufficient, which caused some tasks to be delayed or unnoticed until later stages.  
Another major lesson came from our **demo**, where we encountered unexpected bugs that had not been caught earlier. This highlighted weaknesses in our testing process and the need for more rigorous test validation before merging PRs.  
Lastly, we learned the importance of **planning database structures, API endpoints, and UI/UX designs earlier** to prevent inconsistencies between frontend and backend components.

---

### 3.2 Mitigation Actions
To address these issues, we took several actions in the current milestone:
- **Assigned Nuri as the progress tracker**, responsible for monitoring issues, ensuring timely updates, and tracking milestone completion.  
- **Strengthened our testing strategy** by increasing the number of tests, improving test documentation, and requiring that **no pull requests (PRs) are merged without adequate test validation**.  
- **Finalized database schemas and API endpoints early** to ensure smooth integration between frontend and backend.  
- **Began designing wireframes and user flows earlier**, supported by short, weekly design review meetings to verify functionality and consistency.  

---

### 3.3 Process Improvements
Based on these lessons, we made the following process changes to enhance our workflow:
- Established **clear task ownership and deadlines** for each team member.  
- Implemented **structured weekly meetings** to review progress and address blockers.  
- Improved **communication and coordination** between team members using tools like Trello and Notion.  
- Introduced **dedicated issue tracking and progress monitoring** led by Nuri.  
- Enhanced our **testing and validation practices** to ensure higher-quality, more stable releases.  
- Finalized **architectural and design decisions earlier** to reduce rework and improve efficiency.  

These improvements have already resulted in **better coordination, more reliable progress tracking, and higher development quality** in the current milestone.


---

## 4. Testing Strategy

### 4.1 Frontend Tests

#### **Quantity: How many tests do you have? What percentage of your codebase is covered?**

We have **58 total unit tests** with the following status:
- Passing: 38 tests (65.5%)
- Failing: 10 tests (17.2%)
- Skipped: 10 tests (17.2%)

**Coverage:**
- Overall Codebase: 43% (12 out of 28 testable files)
- Components: 55% (6 out of 11 components)
- Pages: 31% (5 out of 16 pages)

| Category | Files Tested | Total Files | Coverage % | Test Count |
|----------|--------------|-------------|------------|------------|
| Components | 6 | 11 | 55% | 18 tests |
| Pages | 5 | 16 | 31% | 38 tests |
| Core (App) | 1 | 1 | 100% | 2 tests |
| **Total** | **12** | **28** | **43%** | **58 tests** |

**Tested Areas:**
- Authentication (Login, Signup) - 15 tests
- Navigation & Layout (Navbar, Footer, MainLayout) - 9 tests
- Access Control (ProtectedRoute) - 4 tests
- UI Components (Logo, ThemeToggle) - 5 tests
- Home Page - 4 tests

**Coverage Gaps:**
- Meal Planning (0 tests)
- Food Management (FoodDetail, ProposeNewFood) - 0 tests
- Forum Features (PostDetail, CreatePost) - 7 tests (all skipped)
- User Profiles - 0 tests

---

#### **Quality: Are your tests meaningful? Do they catch real issues?**

**Real Issues Our Tests Catch:**
- Authentication failures and invalid credentials
- Weak password acceptance and validation bypasses
- Unauthorized access to protected pages
- Form validation errors (empty fields, email format, password requirements)
- UI/UX issues (missing content, broken layouts, incorrect navigation)

**Real Issues We Cannot Catch (Due to Coverage Gaps):**
- Meal Planning: Meal plans not saving, incorrect calorie calculations, broken food selection
- Food Management: Detail pages not loading, failed form submissions, incorrect nutritional data
- Forum: Posts not loading, broken like/comment functionality, search/filter issues
- User Profiles: Profile data not loading, failed profile edits, broken image uploads


---

## 5. Acceptance Test Plan

### 5.1 Business / User Acceptance Criteria
> Define what success looks like for your MVP from a stakeholder or user perspective.  
> (e.g., “A user can successfully create, edit, and view recipes with accurate cost estimation.”)

### 5.2 Validation Methods
> How will you validate that the MVP meets intended goals?  
> (e.g., user testing sessions, stakeholder reviews, demo scenarios)

### 5.3 Key Scenarios / Use Cases
> List core scenarios that the MVP must handle successfully:  
> - [ ] User can register and log in  
> - [ ] User can create and view recipes  
> - [ ] System accurately calculates total recipe cost  
> - [ ] Ingredient price updates dynamically adjust total cost  

- **Private Food Items**: User gets into the food catalog and wants to create a private food item that will only be visible in his catalog. User clicks on  "Add a new food item". User provides the information for the private food item, and selects "add as private food item". New food item is shown in the food catalog of the user, but not in other users. This food item can be used in this user's recipes. This food item will be shown with a private tag to other users in recipes.
- **Market Costs in Food Catalog**: User searches a food item in the food catalog. When user selects a food item, they can see the prices of this food item in various markets, retrieved from the MarketFiyati API.
- **Meal Planner with Budget**:  User creates a meal plan. User can see the total cost of the meal plan, calculated using the market prices information in food items. User selects an optional budget and creates a meal plan. Assume the calculated cost of the meal plan exceeds the budget. User is warned with a message. 

---

## 6. Summary

> Conclude with a short summary of your implementation readiness, how lessons have improved your approach, and how you plan to ensure MVP delivery on time.

---
