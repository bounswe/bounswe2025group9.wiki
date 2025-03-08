# **Affordable & Healthy Eating Hub** 🍏 : Software Requirements Specification (SRS)

Table of Contents
=================
* [Revision History](#revision-history)
* [Introduction](#introduction)
* [Glossary](#glossary)
* [Requirements](#requirements)
  * [Functional Requirements](#functional-requirements)
    * [1. Food Database](#1-food-database)
    * [2. User Profile Management](#2-user-profile-management)
    * [3. Recipe Management](#3-recipe-management)
    * [4. Forum & Nutrition Tips](#4-blog--nutrition-tips)
    * [5. Meal Planner](#5-meal-planner)
    * [6. Market](#6-market)
      * [6.1. Producer](#61-producer)
      * [6.2. Consumer](#62-consumer)
        * [6.2.I. Grocery Search & Filtering](#621-grocery-search--filtering)
        * [6.2.II. Grocery Interaction](#622-grocery-interaction)
        * [6.2.III. Shopping List Management](#623-shopping-list-management)
  * [Non-Functional Requirements](#non-functional-requirements)
    * [1. Performance & Scalability](#1-performance--scalability)
    * [2. Usability & Accessibility](#2-usability--accessibility)
    * [3. Reliability & Availability](#3-reliability--availability)
    * [4. Security & Privacy](#4-security--privacy)
    * [5. Compliance & Regulations](#5-compliance--regulations)


## Revision History
| Revision Number | Date       | Author | Reviewer | Description | Revision Hash
|----------------|------------|--------|----------|-------------|---------------|
|0.0.1      |  ||  | Initial draft| [8499e82](https://github.com/bounswe/bounswe2025group9/wiki/Requirements-(Draft)/8499e82f5961d8be4cb80bfd93e79ca5af11280d)
| 0.0.2      | 06/03/2025 |`Yusuf AKIN`|  | **Removed**: 2.1.3, 2.4.4 , 2.4.5, 2.5.3 ; **Revised**: Made 2.\* more manageble/simpler and more quantifyable | [c1462fd](https://github.com/bounswe/bounswe2025group9/wiki/Requirements-(Draft)/c1462fd6a5e935b5f08275b3197630ea514881a1)
| 0.1.0     | 06/03/2025 |`Yusuf AKIN`|`Arda Saygan`,`Berkay Bilen`  | Revised all functional requirements| [beb6a2e](https://github.com/bounswe/bounswe2025group9/wiki/Requirements/beb6a2ebda50484ac970411cc0b7fb5627d25d8d)
| 0.1.1     | 08/03/2025 |`Yusuf AKIN`|| Adjusted the phrasing of `1.\*, 2.\*, 3.\*` without significant semantic change, except providing a minimum data requirement of 500 items for `1.I`. Changed the enumeration of NFR's. Marked `8.I` to be deleted as it is not easily verifiable.  Marked `9.II` to be deleted as it looks like a duplicate of `9.IV` | [6a6e705](https://github.com/bounswe/bounswe2025group9/wiki/Requirements/6a6e705658d649fcf00e133ddfbdb525635b355f)
## Introduction
**Affordable & Healthy Eating Hub** is a platform connecting users with affordable, nutritious food options through smart grocery comparisons and meal planning tools. The system combines community recipe sharing with local food resource integration to promote accessible, healthy eating.

## Glossary

**Grocery option**: Any food item available for sale on the platform, e.g., apple, rice, etc.

**Nutrition type**: One of the following categories: carbohydrates, proteins, or fat.

**Nutrition score**: A numerical rating (two decimal places, out of 10) assigned to a food item based on its nutritional profile. This score is calculated considering calorie density, micronutrient values, and processing levels.

**Dietary option**: One of the following: vegetarian, vegan, or celiac.

**Allergies**: User-defined dietary restrictions that prevent ingredient selection.

**Shopping list**: A list containing grocery options, their prices, and their nutrition scores.

**Forum**: A discussion space where users can interact with posts through:
- Liking
- Commenting
- Sharing via a link

**Post**: A user-generated content item shared in the forum, which can be:
- Recipe
- Nutrition Tip

**Recipe**: A structured post containing a list of ingredients, step-by-step instructions, nutrition information, cost breakdown, and optional store recommendations.

**Nutrition Tip**: A post containing dietary advice or food recommendations.

**Deal**: A promotional offer posted by a producer or market, including product details, price, and location.

**Profession Tags**: `Dieatician` or `Store Owner`.

--- 
## Functional Requirements

### 1. Food Database
#### I. The system shall include a list of at least 500 common food items with nutritional details, including protein, fat, and caloric content.
#### II. Users shall be able to propose new food items that are not already in the system.
#### III. The system shall calculate and display a **nutrition score** for each food item.
#### IV. The system shall support specifying **dietary options** for food items.

---

### 2. User Profile Management
#### I. Users shall be able to store and update their allergy information.
#### II. Users shall have the ability to list their personal **recipes**.
#### III. Users shall be able to store and update their contact information.
#### IV. Users shall be able to view their **shopping list**.
#### V. Users shall be able to view **inventory items** they have listed.
#### VI. Users shall be able to view their liked **posts**.
#### VII. Users shall be able to view their liked **recipes**.
#### VIII. Users shall be able to choose and display **profession tags** such as dietician or store owner.
#### IX. Users shall be able to upload certificates supporting their **profession tags**.
#### X. Users shall be able to report other users for invalid certificates or misleading information.  

---

### 3. Recipe Management
#### I. Recipes shall include a list of ingredients.  
#### II. Recipes shall include links to nutritional values for each ingredient, linking to the relevant food item.  
#### III. Recipes shall include a way to list and detail preparation steps.
#### IV. System shall support a way to display providers for each recipe ingredients that links with the relevant market listings.  
#### V. Users shall be able to filter and sort recipe posts by total cost, with functionality to estimate the average price of recipe ingredients from the available market listings.  
#### VI. Users shall be able to filter and sort recipe posts by nutrition score.  

---

### 4. Forum & Nutrition Tips
#### I. Posts shall have tags, and users shall be able to edit those tags.  
#### II. Users shall be able to write free-text blog posts.  
#### III. Nutrition tips shall be provided to guide users on healthy eating habits.  
#### IV. Users shall be able to browse forum posts.  
#### V. Users shall be able to filter posts by tags and sort them by rating.  
#### VI. Users shall be able to interact with forum posts by:  

- a) Liking posts  
- b) Commenting on posts  
- c) Sharing posts via a link  

#### VII. Posts can have tags that could be used for filtering the following tags:  

- a) Dietary tip  
- b) Recipe  
- c) Meal plan  

#### VIII. Users shall have the ability to report posts.  

---

### 5. Meal Planner
#### I. Users shall be able to select an optional budget for weekly or monthly meal planning.  
#### II. Users shall be able to share their meal plans as a post.  
#### III. Users shall be able to generate meal plans based on dietary preferences and restrictions.  
#### IV. Users shall be able to save and reuse meal plans.  
#### V. Users shall be able to receive nutritional summaries for their meal plans.  

---

### 6. Market  
#### 6.1 Producer  
##### 6.1.1 Inventory Management  
###### I. Users shall be able to maintain an inventory of food items they own, including quantity.  
###### II. Users shall be able to publish a list of food items with stock and price information, and optional images.  
###### III. Each provider must have a registered location.  

#### 6.2 Consumer  
##### 6.2.1 Grocery Search & Filtering  
###### I. Users shall be able to search grocery options by:  

- a) Name  
- b) Price  
- c) Nutrition scores  
- d) Dietary options  

###### II. Users shall be able to filter grocery options by:  

- a) Nutrition scores  
- b) Dietary options  
- c) Price  
- d) Allergies  
- e) Store ratings  

#### 6.2.2 Grocery Interaction  
##### I. Users shall be able to interact with inventory items by:  

- a) Rating items  
- b) Sharing items via a link  
- c) Viewing item details (image, price, stock, etc.)  

#### 6.2.3 Shopping List Management  

##### I. Users shall be able to create shopping lists with the following capabilities:  

- a) Shopping lists shall be saved for future use.  
- b) Users shall be able to delete a shopping list. 

---

## Non-Functional Requirements

### 7. Performance & Scalability
#### I. The platform shall support at least 50 concurrent users without performance degradation.
#### II. Search queries shall return results in under 5 seconds for datasets under 100,000 records.
#### III. The system shall handle up to 500 new recipe submissions per hour without significant degradation in performance.

### 8. Usability & Accessibility
#### I. ~The platform shall provide a basic, clean UI with clear navigation and labels.~
#### II. The system shall support keyboard navigation for key workflows (e.g., form submission, search).
#### III. The platform shall support at least 2 languages, with basic text translation only (not full localization).

---

### 9. Reliability & Availability

#### I. The system shall allow manual database backups to prevent data loss.
#### II. ~The system shall restart automatically if it crashes (e.g., via a simple restart script or a cloud function).~
#### III. The system shall aim for 95% uptime during testing (allowing for debugging and improvements).
#### IV.The system shall automatically restart if the primary process crashes or becomes unresponsive, ensuring minimal downtime without requiring manual intervention.

---

### 10. Security & Privacy

#### I. User passwords shall be hashed using **bcrypt**(?) before storage.
#### II. The system shall use HTTPS for secure communication if deployed online.
#### III. Users shall have basic privacy settings (e.g., ability to make posts private).

---

### 11. Compliance & Regulations
#### I. Sellers shall be able to upload food safety certifications, but they won’t be verified automatically.
#### II. The system shall allow sellers to add allergen information manually, but this won’t be enforced.
#### III. The system shall display a basic Terms of Service upon user registration, requiring users to check a box indicating their agreement before completing signup.
 
