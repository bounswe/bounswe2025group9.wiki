For the given [issue](https://github.com/bounswe/bounswe2025group9/issues/363) we need to review the current requirements and add new ones since ethical design and responsible data use are non-negotiable requirements for all projects. Here are the list of requirements that can be added into list of requirements.

## 2.6 Ethics & Data Protection Requirements

### 2.6.1 Privacy by Design
- **2.6.1.1** The system shall allow users to post and comment anonymously when the “anonymous posting” option is enabled.  
- **2.6.1.2** The system shall make the following profile fields optional during creation and updates:
  - Home address
  - City
  - Postal Code
- **2.6.1.3** The system shall allow shop owners to mark individual products as “hidden,” in which case these products shall not appear in search results, public listings, or user shopping lists.  
- **2.6.1.4** The system shall ensure that deleting a user account also deletes all associated data, including:  
  - User profile information  
  - Posts and comments  
  - Recipes submitted  
  - Shopping lists created  
  - Inventory items created  
  - Account preferences  

---

### 2.6.2 Transparency & Accountability
- **2.6.2.1** The system shall display references for all nutrition scores, including:  
  - The formula used for Nutri-Score calculation  
  - The source of nutritional data   
  - The date of the last data update  
- **2.6.2.2** The system shall clearly display content sources and their reliability, including:  
  - For nutritional information: dataset name and organization  
  - For dietary guidelines: publishing institution and year  
  - For recipes: author (user or verified contributor)  

---

### 2.6.3 Fairness & Non-Discrimination
- **2.6.3.1** *(moved to Moderation requirements, not part of Fairness)*  
- **2.6.3.2** The system shall aggregate nutritional values from at least two independent data sources and calculate averages to reduce bias.  
- **2.6.3.3** The system shall reevaluate the nutrition score algorithm every 6 months against updated datasets to ensure accuracy and fairness. Reevaluation shall include validation tests comparing the algorithm’s output against reference dietary guidelines.  

---

### 2.6.4 Security & Protection
- **2.6.4.1** The system shall maintain a backup server with the following:  
  - Daily incremental backups of user data  
  - Weekly full backups of the database  
  - Backup retention for 6 months  
  - Encrypted storage of backups  
- **2.6.4.2** The system shall keep tamper-resistant log records of the following actions:  
  - User logins and logout attempts  
  - Password changes and account recovery requests  
  - Profile updates  
  - Post, comment, and recipe creation or deletion  
  - Shopping list and inventory modifications  
  - Administrative actions (account suspensions, content removals, data updates)  
  Logs shall include timestamp, user ID (or admin ID), and action details.  
- **2.6.4.3** The system shall support administrator roles with differentiated access permissions: 
  - **General Administrator:** Full access to all system functions, including technical management, content management, data management, and                                    
  user/community moderation.  
  - **System Administrator:** Manages technical infrastructure, backup, and account lifecycle operations.  
  - **Content Administrator:** Reviews, approves, and removes user-generated content (posts, recipes, comments).  
  - **Data Administrator:** Manages nutritional databases, food datasets, and algorithm parameters.  
  - **Community Moderator:** Enforces community guidelines, reviews reports, flags inappropriate content.  
  Each administrator role shall be limited to its scope and shall not access functions outside its responsibility.  


