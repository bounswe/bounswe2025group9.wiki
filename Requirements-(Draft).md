# 1. Software Requirements Specification (SRS)

## 1.1 Description

## 2. Glossary

2.1 **Grocery option**: Any food item available for sale on the platform, e.g., apple, rice, etc.
2.2 **Nutrition type**: One of the following categories: carbohydrates, proteins, or fat.

2.3 **Nutrition score**: A numerical rating (two decimal places, out of 10) assigned to a food item based on its nutritional profile. This score is calculated considering calorie density, micronutrient values, and processing levels.

2.4 **Dietary option**: One of the following: vegetarian, vegan, or celiac.

2.5 **Allergies**: User-defined dietary restrictions that prevent ingredient selection.

2.6 **Shopping list**: A list containing grocery options, their prices, and their nutrition scores.

2.7 **Forum**: A discussion space where users can interact with posts through:
- 2.7.1 Liking
- 2.7.2 Commenting
- 2.7.3 Sharing via a link

2.8 **Post** :  A user-generated content item shared in the forum, which can be:
- 2.8.1 Recipe
- 2.8.2 Nutrition Tip

2.9 **Recipe** : A structured post containing a list of ingredients, step-by-step instructions, nutrition information, cost breakdown, and optional store recommendations.

2.10 **Nutrition Tip**:  A post containing dietary advice or food recommendations.

2.11 **Deal** :  A promotional offer posted by a producer or market, including product details, price, and location.

2.12 **Chat** : A direct messaging system between users for private discussions.

## 3. Functional Requirements

### 3.1 User Requirements

#### 3.1.1 User Features

3.1.1.1 Users shall be able to search grocery options by:
- 3.1.1.1.1 Name
- 3.1.1.1.2 Price
- 3.1.1.1.3 Nutrition scores
- 3.1.1.1.4 Dietary options

3.1.1.2 Users shall be able to filter grocery options by:
- 3.1.1.2.1 Nutrition scores
- 3.1.1.2.2 Dietary options
- 3.1.1.2.3 Price
- 3.1.1.2.4 Allergies

3.1.1.3 Users shall be able to view deals.

3.1.1.4 Users shall be able to interact with deals by:
- 3.1.1.4.1 Commenting
- 3.1.1.4.2 Sharing via a link
- 3.1.1.4.3 Viewing images

3.1.1.5 Users shall be able to communicate with deal owners through chat.

3.1.1.6 Users shall be able to create shopping lists.

3.1.1.7 Shopping lists shall be saved for future use.

3.1.1.8 Users shall be able to delete a shopping list.

3.1.1.9 Users shall be able to browse and filter forum posts.

3.1.1.10 Users shall be able to interact with forum posts by:
- 3.1.1.10.1 Liking
- 3.1.1.10.2 Commenting
- 3.1.1.10.3 Sharing via a link
- 3.1.1.10.4 Viewing images

3.1.1.11 Users shall be able to save favorite recipes for later.

3.1.1.12 Users shall be able to rate and review recipes.

3.1.1.13 Users shall be able to submit budget-friendly recipes with price estimates.

3.1.1.14 Users shall be able to receive ingredient substitution suggestions.

#### 3.1.2 Community & Engagement Features

3.1.2.1 Users shall be able to save preferences, meal plans, and recipes.

3.1.2.2 Users shall be able to report false information on products and deals.

3.1.2.3 The system shall implement a ranking system for sellers, dietitians, and recipes based on ratings and interactions.

3.1.2.4 Users shall be able to set macronutrient priorities for meal planning.

3.1.2.5 Users shall be able to track optional spending history on groceries.

### 3.2 System Requirements

#### 3.2.1 Integration & Data Features

3.2.1.1 The platform shall integrate with local food bank databases for real-time assistance information.

3.2.1.2 The platform shall provide automated nutritional analysis for recipes and meal plans.

#### 3.2.2 Technical Features

3.2.2.1 A mobile app shall be available for meal planning and grocery tracking.

3.2.2.2 The system shall provide API support for third-party budgeting tools.

3.2.2.3 The system shall ensure real-time updates for product availability and pricing.

## 4. Non-Functional Requirements

### 4.1 Performance & Scalability

4.1.1 The platform shall support a high number of concurrent users.

4.1.2 Search queries shall return results in under 3 seconds.

4.1.3 The system shall support scalable cloud storage for recipe and deal data.

### 4.2 Usability & Accessibility

4.2.1 The platform shall have a user-friendly and intuitive interface.

4.2.2 The system shall support accessibility features such as screen readers and keyboard navigation.

4.2.3 The platform shall provide a multilingual interface.

### 4.3 Reliability & Availability

4.3.1 The platform shall perform automated backups daily.

4.3.2 The system shall be fault-tolerant and recover from failures within 5 minutes.

4.3.3 The uptime of the platform shall be at least 99.9%.

## 5. Security & Privacy

### 5.1 Data Security

5.1.1 User data shall be encrypted in transit and at rest.

5.1.2 User authentication shall be implemented using secure protocols (e.g., OAuth, 2FA).

5.1.3 Personal data shall not be shared without explicit user consent.

### 5.2 User Privacy

5.2.1 Users shall be able to control visibility of their posts and interactions.

5.2.2 The platform shall comply with GDPR and relevant data protection laws.

## 6. Compliance & Regulations

### 6.1 Food Safety Compliance

6.1.1 The platform shall require sellers to disclose food safety certifications where applicable.

6.1.2 The system shall warn users of potential allergens in grocery items and recipes.

### 6.2 Marketplace Regulations

6.2.1 The platform shall enforce fair pricing policies for sellers.

6.2.2 A reporting mechanism shall be available for fraudulent or misleading product listings.

