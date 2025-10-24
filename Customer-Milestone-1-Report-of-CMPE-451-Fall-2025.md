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
Reflect on how the current progress affects the overall plan.  
- Tasks delayed and reasons  
- Adjustments made to next milestone’s goals  

We realized that our planning focused too much on the first milestone, although it should have been more on requirements and elicitations. 
Other milestones seem to have much less tasks compared to the first milestone. What we had in mind was that after establishing the basics of the features, we would focus on bug fixing and improvement. However, to be able to present more meaningful scenarios, we decided to leave some of the requirements (on Budget and Moderation features) to the next requirements. This change is also due to the customer feedback, which advised to implement features completely in each milestone, instead of implementing them partially. We will focus on this in the next milestones.

We are making the following adjustments to our milestone planning:
- The planned features **'Budget Calculation for Recipes and Meal Plans'**, **'Reporting and Moderation Actions'** were planned to be viable in the first milestone. These will be viable in the next MVP milestone. Group is expecting have quick progress in `Moderation Actions`, meanwhile `Budget` is a crucial aspect of our application hence group will lock in to make it to the MVP milestone. 
- We realized some **infrastructure problems in our backend**, which caused problems for the mobile and frontend teams. For example, `Tag` object was not attributed to users, hence when a `Tag` was `verified` it was `verified` for every user, which doesn't make much sense. This is why backend data models and endpoints are being renewed since the last milestone. These preparation will be done before MVP.
- Another realization we had was that we should have considered **user experience **primarily. For example, although we have implemented the `Meal Planner` for web, it should have been more functional in the mobile setting. We should focus on the usability of our application and empathize with the user. In the next milestones, we will focus more on user experience.
- Finally, we decided spend more time on integrating our application to **W3C standards**. Although we have been trying to be inclusive as much as possible, we will do this with W3C standards. Related issues will be added in MVP and final milestones.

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
