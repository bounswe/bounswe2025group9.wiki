# **Affordable & Healthy Eating Hub** 🍏 : Software Requirements Specification (SRS)

Table of Contents
=================
* [Revision History](#revision-history)
* [Introduction](#introduction)
* [Glossary](#glossary)
* [Requirements]()
  * [1. Functional Requirements](#1-functional-requirements)
  * [2. Non-Functional Requirements](#2-non-functional-requirements)

## Revision History
| Revision Number | Date       | Author | Reviewer | Description | Revision Hash
|----------------|------------|--------|----------|-------------|---------------|
|0.0.1      |  ||  | Initial draft| [8499e82](https://github.com/bounswe/bounswe2025group9/wiki/Requirements-(Draft)/8499e82f5961d8be4cb80bfd93e79ca5af11280d)
| 0.0.2-NFR      | 06/03/2025 |[ Yusuf AKIN](https://github.com/bounswe/bounswe2025group9/wiki/Personal-Wiki:-Yusuf-AKIN)|  | **Removed**: 2.1.3, 2.4.4 , 2.4.5, 2.5.3 ; **Revised**: Made 2.\* more manageble/simpler and more quantifyable | [c1462fd](https://github.com/bounswe/bounswe2025group9/wiki/Requirements-(Draft)/c1462fd6a5e935b5f08275b3197630ea514881a1)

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

--- 
## Functional Requirements

### 1. Food Database
I. The system shall include common food items with nutritional details such as protein, fat, and caloric content.  
II. Users shall be able to propose new food items that are not already in the system.  
III. The system shall calculate and display a **nutrition score** for each food item.  
IV. The system shall support dietary options such as vegetarian, vegan, gluten-free, etc.  

---

### 2. User Profile Management
I. Users shall be able to store and update their allergy information.  
II. Users shall have the ability to list their personal recipes.  
III. Users shall be able to store and update their contact information.  
IV. Users shall be able to view their shopping list.  
V. Users shall be able to view their inventory items.  
VI. Users shall be able to view their liked posts.  
VII. Users shall be able to view their liked recipes.  
VIII. Users shall be able to choose and display tags such as dietician or store owner.  
IX. Users shall be able to upload certificates.  
X. Users shall be able to report other users for invalid certificates or misleading information.  

---

### 3. Recipe Management
I. Recipes shall include a list of ingredients.  
II. Recipes shall include links to nutritional values for each ingredient, linking to the relevant food database item.  
III. Recipes shall include detailed preparation steps.  
IV. Recipes shall include a list of providers for the ingredients, linking to the relevant market listings.  
V. Users shall be able to filter and sort recipe posts by total cost, with functionality to estimate the average price of recipe ingredients from the available food database.  
VI. Users shall be able to filter and sort recipe posts by nutrition score.  

---

### 4. Blog & Nutrition Tips
I. Posts shall have tags, and users shall be able to edit those tags.  
II. Users shall be able to write free-text blog posts.  
III. Nutrition tips shall be provided to guide users on healthy eating habits.  
IV. Users shall be able to browse forum posts.  
V. Users shall be able to filter posts by tags and sort them by rating.  
VI. Users shall be able to interact with forum posts by:  

>  a) Liking posts  
>  b) Commenting on posts  
>  c) Sharing posts via a link  

VII. Posts can have the following tags:  

>  a) Dietary tip  
>  b) Recipe  
>  c) Meal plan  

VIII. Users shall have the ability to report posts.  

---

### 5. Meal Planner
I. Users shall be able to select an optional budget for weekly or monthly meal planning.  
II. Users shall be able to share their meal plans as a post.  
III. Users shall be able to generate meal plans based on dietary preferences and restrictions.  
IV. Users shall be able to save and reuse meal plans.  
V. Users shall be able to receive nutritional summaries for their meal plans.  

---

### 6. Market  
#### 6.1 Producer  
##### 6.1.1 Inventory Management  
I. Users shall be able to maintain an inventory of food items they own, including quantity.  
II. Users shall be able to publish a list of food items with stock and price information, and optional images.  
III. Each provider must have a registered location.  

#### 6.2 Consumer  
##### 6.2.1 Grocery Search & Filtering  
I. Users shall be able to search grocery options by:  

>  a) Name  
>  b) Price  
>  c) Nutrition scores  
>  d) Dietary options  

II. Users shall be able to filter grocery options by:  

>  a) Nutrition scores  
>  b) Dietary options  
>  c) Price  
>  d) Allergies  
>  e) Store ratings  

#### 6.2.2 Grocery Interaction  
I. Users shall be able to interact with inventory items by:  

>  a) Rating items  
>  b) Sharing items via a link  
>  c) Viewing item details (image, price, stock, etc.)  

#### 6.2.3 Shopping List Management  

I. Users shall be able to create shopping lists with the following capabilities:  

>  a) Shopping lists shall be saved for future use.  
>  b) Users shall be able to delete a shopping list. 

### 1.2 System Requirements

#### 1.2.1 Integration & Data Features

##### 1.2.1.1 Food Bank & Farmers' Market Integration

1.2.1.1.1 The system shall integrate with local food bank databases to provide information and latest price and stock updates for each product.

1.2.1.1.2 The system shall differentiate sellers through user ratings and reviews.

1.2.1.1.3 The system shall re-direct the user to the local food banks’ marketplace page where users can view products and prices from ingredients in recipes or nutrition tips.

##### 1.2.1.2 Nutritional Analysis & Recipe Management

1.2.1.2.1 The system shall provide automated nutritional analysis for recipes and meal plans.

1.2.1.2.2 Every food item shall be stored in the database with its nutritional values, enabling automatic calculations for meals and recipes.

1.2.1.2.3 The system shall automatically track allergenic foods and provide vegan, vegetarian, and gluten-free tags for recipes.
1.2.1.2.4 The system shall automatically convert food quantities in recipes, traditional and quantitative values for recipes shall be displayed, for example:

- 1 tablespoon = 12 grams
- 1 teaspoon = 4 grams
- 1 water glass = 200 ml
- 1 tea glass = 100 ml

##### 1.2.1.3 Smart Shopping & Meal Planning

1.2.1.3.1 The system shall highlight budget-friendly and nutritionally appropriate items.

1.2.1.3.2 The system shall implement a ranking system for sellers, dietitians, and recipes based on ratings and user interactions.

1.2.1.3.3 The system shall allow stores to list and update their own prices, while preventing users from submitting or updating store prices.

## 2. Non-Functional Requirements

### 2.1 Performance & Scalability

2.1.1 The platform shall support at least 50 concurrent users without performance degradation.

2.1.2 Search queries shall return results in under 5 seconds for datasets under 100,000 records.

~~2.1.3 The system shall support scalable cloud storage for recipe and deal data.~~

### 2.2 Usability & Accessibility

#### 2.2.1 The platform shall provide a basic, clean UI with clear navigation and labels.

#### 2.2.2 The system shall support keyboard navigation for key workflows (e.g., form submission, search).

#### 2.2.3 The platform shall support at least 2 languages, with basic text translation only (not full localization).

### 2.3 Reliability & Availability

#### 2.3.1 The system shall allow manual database backups to prevent data loss.

#### 2.3.2 The system shall restart automatically if it crashes (e.g., via a simple restart script or a cloud function).

#### 2.3.3 The system shall aim for 95% uptime during testing (allowing for debugging and improvements).

### 2.4 Security & Privacy

#### 2.4.1 User passwords shall be hashed using **bcrypt** before storage.

#### 2.4.2 The system shall use HTTPS for secure communication if deployed online.

#### 2.4.3 Users shall have basic privacy settings (e.g., ability to make posts private).

#### ~~2.4.4 Users shall be able to control visibility of their posts and interactions.~~

#### ~~2.4.5 The platform shall comply with GDPR and relevant data protection laws.~~

### 2.5 Compliance & Regulations

2.5.1 Sellers shall be able to upload food safety certifications, but they won’t be verified automatically.

2.5.2 The system shall allow sellers to add allergen information manually, but this won’t be enforced.

~~2.5.3 The platform shall enforce fair pricing policies for sellers.~~

2.5.3  A simple reporting button shall allow users to flag suspicious listings.
