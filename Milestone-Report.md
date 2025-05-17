# Milestone Report - Group 9

## 1) Executive Summary  

### Project Goal & Current Status  
**NutriHub** is a web + mobile platform that enables users to  

- compare grocery prices at nearby markets;  
- create cost-effective, balanced meal plans;  
- explore a nutrition-scored database of multiple food items;  
- exchange recipes and dietary advice in a community forum.  

The back-end, both front-ends, and CI/CD pipeline are operational. 

---

### Milestone Targets  

| Deliverable | Status |
|-------------|--------|
| Requirements Specification | ✅ Complete
| Use-Case Diagrams | ✅ Complete
| Class Diagrams | ✅ Complete
| Sequence Diagrams | ✅ Complete
| Individual Effort Reports | ✅ Complete
| Executable Prototype (login, posting, Docker, tests) | ✅ Complete
| Repository Hygiene (issues, PRs, Wiki) |✅ Complete
| Live Demo with Sample Data | ✅ Complete
| Demonstration Video (3–5 min) | ✅ Complete

---

### Key Decisions  

- **Technology Stack:** React (web), React Native (mobile), Django REST, PostgreSQL  
- **Nutrition-Score Algorithm:** 0–10 = 0.30 × protein + 0.30 × carb-quality + 0.40 × nutrient-balance  
- **Data Source:** USDA FoodData Central (scraped & manually validated); 
- **DevOps:** GitFlow branching, Docker Compose, GitHub Actions CI, Render for production preview  
- **Collaboration:** Issue templates, Kanban board, weekly asynchronous stand-ups, minutes archived in Wiki  

---

### Challenges & Mitigations  

| Challenge | Mitigation |
|-----------|------------|
| Initial query latency on large food database | Implemented PostgreSQL GIN indices and lazy loading |
| User misunderstanding of nutrition-score metric | Added tooltip with detailed formula and explanatory modal |
| Limited developer availability during exam period | Adopted micro-task workflow (< 4 h tasks) and nightly merge windows |
| Three-day milestone delay | Deferred non-essential features (e.g., dark-mode toggle) to post-semester sprint |

---

## 2  Project Plan  

* **Roadmap**  
* **GitHub Projects board** 

---

## 3  Team-Member Contributions  

| Member | Wiki Page for Personal Contributions|
|--------|-------------------------------------------------------|
| **Yusuf Akın** | [Personal Contribution: Yusuf Akın](https://github.com/bounswe/bounswe2025group9/wiki/Personal-Wiki:-Yusuf-AKIN#-summary-table-of-contributions) |
| **Arda Saygan** | [Personal Contribution : Arda Saygan](https://github.com/bounswe/bounswe2025group9/wiki/Personal-Contribution:-Arda-Saygan) |
| **Fatih Furkan Bilsel** | [Personal Contribution Report : Fatih Furkan Bilsel](https://github.com/bounswe/bounswe2025group9/wiki/Personal-Contribution-Report-:-Fatih-Furkan-Bilsel) |
| **Berk Göktaş** | [Personal Contribution Report: Berk GOKTAS](https://github.com/bounswe/bounswe2025group9/wiki/Personal-Contribution-Report:-Berk-GOKTAS) |
| **Berkay Bilen** | [Personal Contribution: Berkay Bilen](https://github.com/bounswe/bounswe2025group9/wiki/Personal-Contribution-%E2%80%90-Berkay-Bilen) |
| **Yusuf Anıl Yazıcı** | [Personal Contribution: Yusuf Anıl Yazıcı](https://github.com/bounswe/bounswe2025group9/wiki/Personal-Contribution:-Yusuf-Anıl-Yazıcı) |
| **Taha Topaloğlu** | |
| **Nuri Başar** | [Personal Contribution: Nuri Başar](https://github.com/bounswe/bounswe2025group9/wiki/Personel-Contribution:-Nuri-Ba%C5%9Far)  |
| **Onur Küçük** |  |
| **Hasancan Keleş** | |
| **Mete Damar** |  |

---

## 4  Evaluation of Tools & Processes  
We adopted a structured and consistent development process, utilizing GitHub infrastructure, Docker, and pre-commit tooling to manage our team project effectively.

### Git Workflow and Version Control

We followed a strict Git strategy:

- **No direct pushes to main**: All changes were made through feature branches and Pull Requests (PRs).
- **Atomic PRs**: Each PR addressed a single issue or feature and linked to a corresponding GitHub Issue using Fixes #<issue_number>.
- **Linear commit history**: Merges used squash or rebase to keep history clean and readable.
- **Mandatory PR reviews**: Every PR required at least one reviewer familiar with the related module.

Additional conventions we used:

- **Branch naming**: feat/<desc>, fix/<desc>, chore/<desc>
- **Semantic commit messages**: feat:, fix:, docs:, refactor:, etc.
- **Deleting stale branches** after merge
- **Well-defined issues**: Included deadline, estimated effort, clear description, reproduction steps if applicable, acceptance criteria, single assignee, and appropriate labels (pri:, effort:)

### Project Management

- We used **GitHub Issues** with templates to standardize and organize tasks and bug reports.
- We used **GitHub Discussions** to coordinate and record architecture and design decisions.

This allowed for async communication and clearer project direction.

### Backend Development

- **Pre-commit hook** with black for auto-formatting ensured consistent style across the team.
- **Postman collection** was maintained to document and test backend endpoints.
- Modularized backend using **Django REST Framework** with separate apps (forum, accounts, foods).
- Fully **dockerized backend** with a standalone docker-compose file integrating:
  - Backend
  - Frontend build
  - Nginx reverse proxy

This enabled a consistent and reproducible local development setup.

### Frontend and Mobile Development

- **Frontend** used **React with TypeScript**, bundled via **Vite**.
- **Mobile app** was developed using **Expo**, simplifying development and testing on mobile devices.

### Lessons Learned

- Git discipline, issue templates, and atomic PRs significantly improved code quality and collaboration.
- Auto-formatting via black reduced noise in commits and kept reviews focused on logic, not style.
- Docker simplified onboarding and local development.
- Maintaining the Postman collection helped backend/frontend integration.
- GitHub Discussions provided a central place for design decisions.

These practices were effective and will be retained, with minor refinements in task tracking and CI planned for future work.

---

## 5  Additional Documentation & Progress  

| Artefact | Location |
|----------|----------|
| **Communication Plan** |  |
| **Requirements** | [Requirements](https://github.com/bounswe/bounswe2025group9/wiki/Requirements) |
| **Elicitation Questions** | [Elicitation Questions](https://github.com/bounswe/bounswe2025group9/wiki/Elicitation-Questions:-Affordable-&-Healthy-Eating-Hub)|
| **UML Use Case Diagrams** | [Use Case Diagrams](https://github.com/bounswe/bounswe2025group9/wiki/UML-Use-Case-Diagram) |
| **Class Diagrams** | [Class Diagrams](https://github.com/bounswe/bounswe2025group9/wiki/Class-Diagrams) |
| **Sequence Diagrams** | [Sequence Diagrams](https://github.com/bounswe/bounswe2025group9/wiki/Sequence-Diagrams-(Use-Cases)) | 
| **Mock-ups & Scenarios** |  |
| **Research notes** |  |
| **Meeting notes (12)** |  |
| **Web app** | [`/frontend` directory](https://github.com/bounswe/bounswe2025group9/tree/main/frontend) – live demo at [nutrihub.fit](https://nutrihub.fit/) |
| **Mobile app** | [`/mobile` directory](https://github.com/bounswe/bounswe2025group9/tree/main/mobile) – React-Native |
| **Backend API** | [`/backend` directory](https://github.com/bounswe/bounswe2025group9/tree/main/backend) – Django |
| **Demo video** | [Website](https://www.youtube.com/watch?v=Uglpcuw_Zg0) and [Mobile](https://drive.google.com/file/d/1FJ-BgY_uusbCjsC7Lncxc12e4Ob1NKFR/view?usp=sharing) |

---

*Prepared by Group 9 – CMPE 352 Software Engineering, Spring 2025.*