## [Milestone 1](https://github.com/bounswe/bounswe2025group9/milestone/1?closed=1)
Date: Apr 25 2025

### Goals 
**Main Goal:** Present the requirements and initial design of the application to the customer. Demonstrate a basic version of the application with partial feature implementation to gather early feedback.

**Sub-goals**
- Complete requirements and design related documentation.
- Learn the basics of backend, frontend and mobile development. 
- Set up the skeleton of the implementation.

**Deliverables**
- Requirements Specification Document
- Scenarios
- Use Case Diagrams
- Class Diagrams
- Sequence Diagrams

### Milestone Achievements
Glossary
Requirements
SRS
Elicitation Questions
Use Case Diagrams
Deciding on communication platform
Contribution guide
Class Diagram
Mockups
Scenarios
Create database, add 500 common foods initial designs of frontend pages
Setting up mobile app
Frontend test structure trial
Creating mock apis and usage
mySQL migration
Backend API introduction and base structure 
Login/Signup backend
Researching Dockerization deployment




## [Milestone 1.5](https://github.com/bounswe/bounswe2025group9/milestone/3?closed=1)
Date: May 11 2025

### Goals 
**Main Goal:** Speed up implementations and retain the momentum we lost due to unexpected events. Implement the selected subset of the requirements, which can be found in Milestone 2.

**Sub-goals**
- Determine and implement backend endpoints required in the milestone requirements.
- Start the integration of endpoints to frontend and mobile.
- Research how to deploy our website and release mobile apk.

### Milestone Achievements
Backend forum app bootstrap
Writing the common endpoints and connecting them to the frontend
Adding nutrition scores to the DB
Tag support for posts in backend
Admin panel
Pagination backend


## [Milestone 2](https://github.com/bounswe/bounswe2025group9/milestone/2)
Date: May 14, 2025

### Goals
 The final stage of the project for the semester. The selected requirements will be implemented and a populated and functional demo will be presented to demonstrate the system’s capabilities.

**Sub-goals**
- Implement missing endpoints if any and integrate with frontend and mobile.
- Deploy the application and release mobile apk.
- Populate the database with real-world data.

**Deliverables**
- Final Milestone Report
- Project Repository (including Issues, Wiki, and implementation)
- Live Demo with Sample Data

### Milestone Achievements
Enforce users to login in frontend
Refactoring the codebase for improved structure, reusability, consistency
Integrating endpoints from backend to frontend and mobile
Populate the food database Dockerfile 
Creating recipe models in backend and integrating it to frontend
Creating APK for mobile
Style consistency with web frontend and mobile
Functional consistency with web frontend and mobile


#### Requirements to be implemented

##### 1.1. Food Database
- **1.1.1 The system shall include a list of at least 500 common food items with nutritional details, including protein, fat, and caloric content.**
- **1.1.3 The system shall calculate and display a nutrition score (scale of 0.00-10.00) for each food item based on:**
  *   **Protein content (30% of score)**
  *   **Carbohydrate quality (30% of score, favoring complex carbs over simple sugars)**
  *   **Nutrient balance (40% of score, representing the overall balance of macro and micronutrients)**
- 1.1.4 The system shall support the following dietary options: 
- (If posible a subset)
    - a) Low-fat
    - b) High-protein
    - c) Vegetarian
    - d) Vegan
    - e) Celiac-friendly
    - f) Gluten-free
    - g) Lactose-free

##### 1.4. Forum & Nutrition Tips
**- 1.4.1 Posts shall have tags, and the post owners shall be able to edit those tags.**  
- **1.4.2 Users shall be able to write free-text forum posts.**  
- **1.4.3 Nutrition tips shall be provided to guide users on healthy eating habits.**  
- **1.4.4 Users shall be able to browse forum posts.**  
- **1.4.5 Users shall be able to filter posts by tags and sort them by rating.**  
- **1.4.6 Users shall be able to interact with forum posts by,**   
    - **a) Liking posts**  
    - **b) Commenting on posts**  
    - **c) Sharing posts via a link**
    - **d) Unliking liked posts**
- **1.4.7 Posts can have tags that could be used for filtering the following tags:**  
    - **a) Dietary tip**  
    - **b) Recipe**  
    - **c) Meal plan**  

##### 1.7. Account Management
**- 1.7.1 Users shall be able to sign up by giving their mail address, choosing a unique username and a secure password.**
**- 1.7.2 Users shall be able to log in using their username and password.**
**- 1.7.3 Users shall be able to log out of their account.**


