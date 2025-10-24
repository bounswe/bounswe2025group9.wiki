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
| Requirements (SRS) | | Reflects current product scope |
| Design Documents | | Includes sequence and class diagrams |
| Front-end | | |
| Mobile App |  | Core features functional |
| Backend | | Integrated with database and APIs |
| Deployment | | Available via Docker |
| Testing | | Unit tests ongoing |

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

## 👥 Individual Contributions

Each member should add a subsection below, sorted **alphabetically by surname**.  
Please provide **links to GitHub issues, pull requests, and commits** for validation.

### [Member Name Surname]

- **Responsibilities:**  
  (Brief description of assigned areas and general role)

- **Main Contributions:**  
  (Overview of features or artifacts developed for CM1)

- **Code-related Significant Issues:**  
  - [#Issue_Number – Title](link) – Description  
  - [#Issue_Number – Title](link) – Description  

- **Non-code-related Significant Issues:**  
  - [#Issue_Number – Title](link) – Description  

- **Pull Requests:**  
  - [#PR_Number – Title](link) – Status: Merged/Reviewed  
  - Conflict resolution summary (if any)

- **Additional Information:**  
  (Any extra responsibilities, testing, documentation, or design work)

---

## 🚀 Software Pre-release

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

## 🧾 Summary Checklist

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

## 📎 References & Links

- [GitHub Repository](link_here)  
- [Wiki Home](link_here)  
- [Project Board](link_here)  
- [Release Page](link_here)  

---

**Prepared by:**  
Team 9 – *Affordable & Healthy Eating Hub*  
CMPE451 Fall 2025  
Boğaziçi University
