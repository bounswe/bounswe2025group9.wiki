# Customer Milestone 1 Report

**Group Name:** Group 9  
**Project:** Affordable & Healthy Eating Hub 

---

## Deliverables Overview

| Deliverable | Link | Notes |
|--------------|------|-------|
| Revised Software Requirements Specification (SRS) | [Requirements](https://github.com/bounswe/bounswe2025group9/wiki/Requirements) | Updated requirements |
| Revised Software Design (UML Diagrams) | [Sequence Diagrams](https://github.com/bounswe/bounswe2025group9/wiki/Sequence-Diagrams), [Class Diagrams](https://github.com/bounswe/bounswe2025group9/wiki/Class-Diagrams), [UML Use Case Diagrams](https://github.com/bounswe/bounswe2025group9/wiki/Use-Case-Diagrams) | Class, Use Case, Sequence |
| Team Development Policies | [Team Policies](https://github.com/bounswe/bounswe2025group9/wiki/Team-Policies) | |
| Communication Plan | [Communication Plan](https://github.com/bounswe/bounswe2025group9/wiki/Communication-Plan) | |
| Project Plan |  |  |
| Weekly Reports & Meeting Notes | [Weekly Reports](https://github.com/bounswe/bounswe2025group9/wiki/Weekly-Reports) & [Meeting Notes](https://github.com/bounswe/bounswe2025group9/wiki/Meeting-Notes) | |
| Milestone Review | (see below) | Summary and reflections |
| Individual Contributions | (see below) | Each member's contribution wiki link placed below |
| Pre-release Software | |  |

---

## Milestone Review

### 1. Project Status Summary
- **Current status:**  
- **Major accomplishments:**
- **Features implemented:** 
- **Features pending or planned:** 
- **Upcoming goals for next milestone:**  

### 2. Customer Feedback and Reflections
Summarize customer demo feedback and key takeaways.  
- **Positive aspects:** 
- **Requested improvements or clarifications:** 
- **Action items derived from feedback:**

### 3. Deliverables Status

| Deliverable | Status | Comments |
|--------------|---------|----------|
| Requirements (SRS) | ✅ Complete | Requirements v1.1.2 finalized with 43 functional requirements across 7 categories. Market features (1.6) removed per scope refinement. Reflects current product scope with clear acceptance criteria. |
| Design Documents | ✅ Complete | Includes comprehensive sequence diagrams, class diagrams, and UML use case diagrams. Models updated to reflect current implementation including FoodProposal, MealPlan, Recipe, and Tag verification workflows. |
| Front-end | 🟡 Functional | React + TypeScript web application fully deployed. Core features implemented: food catalog with proposals, forum with posts/comments/likes, recipe creation with nutrition tracking, meal planner, user profiles with allergens and profession tags. **Missing:** Recipe cost calculation and filtering features. Responsive design with consistent styling. |
| Mobile App | 🟡 Functional | React Native (Expo) app with feature parity to web. Implemented: food browsing and proposals, forum interactions, user profile management, allergen selection, profession tags with certificate upload. Clean UI with theme support. **Missing:** Recipe cost features, meal planner optimization for mobile UX |
| Backend | ✅ Functional | Django REST Framework with MySQL database. Comprehensive API coverage for all implemented features. JWT authentication, file uploads for certificates/images, pagination for performance. **Implemented:** 40+ endpoints across 5 apps (accounts, foods, forum, meal_planner, api). **Missing:** Email service configuration (password reset, verification), recipe cost calculation endpoints, report submission system. |
| Deployment | ✅ Complete | Docker-compose configuration ready with MySQL 8.0, Django (Gunicorn), and Nginx. Health checks implemented. SSL/TLS certificate support via certbot. |
| Testing | ✅ Ongoing | **Backend:** 11 test files covering authentication, profiles, allergens, forum (posts/comments/likes/recipes), food proposals. All tests passing. **Frontend:** Vitest setup with component and page tests. **Mobile:** Jest test suite with service and screen tests. **Coverage:** Core features well-tested, need coverage for cost calculation once implemented. Unit tests ongoing with good foundation established. |

---

### 4. Reflection on Tools & Processes
Evaluate tools, frameworks, and processes used:
- **Version Control:**
- **Project Management:** 
- **Collaboration:**   
- **Design Tools:**  
- **Development Stack:**   
- **Testing:**

**Reflection:**  
What worked well? What needs improvement for the next milestone?

### 5. Requirements Covered in This Milestone
List the user stories or requirements addressed in CM1:  
- R1: User registration and login  
- R2: Recipe browsing and filtering  
- R3: Meal plan creation (mock data)  
- R4: User profile page  
- R5: Basic API integration for recipe search  

### 6. Impact on Project Plan
> Reflect on how the current progress affects the overall plan.  
> - Tasks delayed and reasons 
> - Adjustments made to next milestone’s goals 

Our current progress has highlighted some imbalances and improvement areas in the overall project plan. Initially, our planning placed too much emphasis on the first milestone, which focused heavily on feature development rather than on requirements gathering and elicitation. As a result, later milestones appeared comparatively lighter in scope.

Originally, we intended to complete the core features early and dedicate the remaining milestones to bug fixing and incremental improvements. However, following customer feedback, we decided to adjust our approach. The feedback emphasized delivering **complete, functional features in each milestone** rather than partial implementations. Consequently, we postponed some requirements—particularly those related to **Budget** and **Moderation** features—to the upcoming milestones to ensure higher feature completeness and more meaningful deliverables.

#### Adjustments to Milestone Planning

* The features **“Budget Calculation for Recipes and Meal Plans”** and **“Reporting and Moderation Actions”**—originally planned for the first milestone—will now be completed in the upcoming **MVP milestone**. The team expects faster progress on **Moderation Actions**, while **Budget Calculation** remains a crucial element of the application and will receive focused attention to ensure its inclusion in the MVP.

* We identified several **backend infrastructure issues** that affected both the mobile and web teams. For instance, the `Tag` object was not user-specific—meaning when a tag was verified, it was verified for all users, which was not logical. To resolve this, we are currently revising backend data models and endpoints. These structural improvements will be finalized before the MVP milestone.

* Another key realization is the need to **prioritize user experience (UX)**. For example, although the `Meal Planner` has been implemented for the web, it lacks the functionality and usability required for mobile users. Moving forward, we will place greater emphasis on improving UX and ensuring that our design decisions are informed by user empathy and usability testing.

* Finally, we decided to allocate additional time to ensure compliance with **W3C accessibility standards**. While inclusivity has been a focus from the beginning, adhering to W3C guidelines will help us achieve a more accessible and robust application. Related improvements will be incorporated into the **MVP and final milestones**.


---

## Individual Contributions

| Name | Individual Contribution |
|--------|--------|
| Yusuf Akın | |
| Nuri Başar | [Individual Contribution](https://github.com/bounswe/bounswe2025group9/wiki/Nuri-Ba%C5%9Far-%E2%80%90-Individual-Contribution) |
| Berkay Bilen | |
| Fatih Furkan Bilsel | |
| Mete Damar | |
| Berk Göktaş | [Individual Contribution](https://github.com/bounswe/bounswe2025group9/wiki/Berk-G%C3%B6kta%C5%9F-%E2%80%90-Individual-Contribution)|
| Hasancan Keleş | |
| Onur Küçük | |
| Arda Saygan | [Individual Contribution](https://github.com/bounswe/bounswe2025group9/wiki/Arda-Saygan-%E2%80%90-Individual-Contribution)|
| Yusuf Anıl Yazıcı | |
| Osman Selim Yüksel | |

---

## Software Pre-release

A **pre-release version** of the software should be available in the repository’s *Releases* tab.

| Field | Value |
|--------|--------|
| **Release Name** | `0.x.0-beta` |
| **Tag Name** | `customer-milestone-1_cmpe451-fall2025` |
| **Release Description** | Brief description of implemented features |
| **Assets** | `.apk` (Android package), Docker build files, documentation |

**README Requirements:**  
Your main repository README should include:
- Step-by-step **build and run instructions**
- **Docker** build commands
- **Environment variables** setup
- Clear separation of web and mobile deployment
- Instructions clear enough for a new developer to deploy successfully

---

## Summary Checklist

| Task | Status |
|------|---------|
| Revised SRS uploaded | ☐ |
| Revised design diagrams linked | ☐ |
| Communication and Git policies included | ☐ |
| Project plan updated | ☐ |
| Weekly reports compiled | ☐ |
| Individual contributions section filled | ☐ |
| Demo-ready software pre-release created | ☐ |
| .apk file uploaded | ☐ |
| Docker deployment verified | ☐ |

---
