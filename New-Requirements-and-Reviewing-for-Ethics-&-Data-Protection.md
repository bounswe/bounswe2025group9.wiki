For the given [issue](https://github.com/bounswe/bounswe2025group9/issues/363) we need to review the current requirements and add new ones since ethical design and responsible data use are non-negotiable requirements for all projects. Here are the list of requirements that can be added into list of requirements.

## 2.4 Ethics & Data Protection Requirements

### 2.4.1 Privacy By Design
- **2.4.1.1** The system shall allow users to post and comment anonymously when the “anonymous posting” option is enabled.  
- **2.4.1.2** The system shall make the following profile fields optional during creation and updates:
  - Home address
  - City
  - Postal Code
- **2.4.1.3** The system shall allow shop owners to mark individual products as “hidden,” in which case these products shall not appear in search results, public listings, or user shopping lists.  
- **2.4.1.4** The system shall ensure that deleting a user account also deletes all associated data, including:  
  - User profile information  
  - Posts and comments  
  - Recipes submitted  
  - Shopping lists created  
  - Inventory items created  
  - Account preferences  

---

### 2.4.2 Transparency & Accountability
- **2.4.2.1** The system shall display references for all nutrition scores, including:  
  - The formula used for Nutri-Score calculation  
  - The source of nutritional data   
  - The date of the last data update  
- **2.4.2.2** The system shall clearly display content sources and their reliability, including:  
  - For nutritional information: dataset name and organization  
  - For dietary guidelines: publishing institution and year  
  - For recipes: author (user or verified contributor)  

---

### 2.4.3 Fairness & Non-Discrimination
- **2.4.3.1** The system shall aggregate nutritional values from at least two independent data sources and calculate averages to reduce bias.  
- **2.4.3.2** The system shall reevaluate the nutrition score algorithm every 6 months against updated datasets to ensure accuracy and fairness. Reevaluation shall include validation tests comparing the algorithm’s output against reference dietary guidelines.  

---

### 2.4.4 Security & Protection
- **2.4.4.1** User passwords shall be hashed using bcrypt(?) before storage.
- **2.4.4.2** The system shall use HTTPS for secure communication if deployed online
- **2.4.4.3** The system shall maintain a backup server with the following:  
  - Daily incremental backups of user data  
  - Weekly full backups of the database  
  - Backup retention for 6 months  
  - Encrypted storage of backups  
- **2.4.4.4** The system shall keep tamper-resistant log records of the following actions:  
  - User logins and logout attempts  
  - Password changes and account recovery requests  
  - Profile updates  
  - Post, comment, and recipe creation or deletion  
  - Shopping list and inventory modifications  
  - Administrative actions (account suspensions, content removals, data updates)  
  Logs shall include timestamp, user ID (or admin ID), and action details.  




## 1.8 Moderation

### 1.8.1 Roles and Privileges
- **1.8.1.1** The system shall assign administrator and moderator privileges to selected users according to their role.  
- **1.8.1.2** The system shall support the following roles:  
  - **General Administrator:** Full access to all system functions, including technical management, content management, data management, and user/community moderation.  
  - **System Administrator:** Access limited to technical infrastructure, backup, and account lifecycle operations.  
  - **Content Administrator:** Access limited to user-generated content management, including review, approval, and removal of posts, recipes, and comments.  
  - **Data Administrator:** Access limited to nutritional databases, food datasets, and algorithm parameter management.  
  - **Community Moderator:** Access limited to community guideline enforcement, report handling, and inappropriate content flagging.  

### 1.8.2 Food Item Submissions
- **1.8.2.1** The system shall allow Content Administrators and Community Moderators to review and approve or reject new food item submissions.  

### 1.8.3 Profession Tags and Certificates
- **1.8.3.1** The system shall allow Community Moderators to verify and approve profession tags and certificates uploaded by users.  

### 1.8.4 Moderation Dashboard
- **1.8.4.1** The system shall provide Community Moderators with access to a moderation dashboard to review reported posts or users.  

### 1.8.5 Report Details
- **1.8.5.1** The system shall display the following details for reported posts or users:  
  - a) Report reason  
  - b) Reporting user details  
  - c) Timestamp of the report  

### 1.8.6 Actions on Reports
- **1.8.6.1** The system shall allow Community Moderators to take action on reported posts or users by:  
  - a) Removing posts  
  - b) Warning users  
  - c) Banning users  

### 1.8.7 Report History
- **1.8.7.1** The system shall maintain a history of previous report records and moderation actions.  

### 1.8.8 Automated Detection
- **1.8.8.1** The system shall use an automated detection model to identify potentially harmful content before a post or comment is published.  

### 1.8.9 User Notification
- **1.8.9.1** The system shall notify a user immediately when their post or comment is flagged by the system, including the reason for the flag.  

### 1.8.10 Appeals
- **1.8.10.1** The system shall allow users to contest a flagging decision by submitting an appeal.  

### 1.8.11 Appeal Tracking
- **1.8.11.1** The system shall allow users to track the status of their submitted appeals in their account.  

### 1.8.12 Flag Overrides
- **1.8.12.1** The system shall allow Community Moderators and General Administrators to override flags by either approving flagged content or enforcing the action.  

### 1.8.13 General Administrator Privileges
- **1.8.13.1** The General Administrator shall have all privileges defined for System Administrators, Content Administrators, Data Administrators, and Community Moderators, in addition to any other system-level authority.  

