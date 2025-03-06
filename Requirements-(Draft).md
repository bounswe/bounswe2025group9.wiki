# Software Requirements Specification (SRS)

## Revision History
| Revision Number | Date       | Author | Reviewer | Description |
|----------------|------------|--------|----------|-------------|
| 0.0.1-NFR      | 06/03/2025 |@orbistabilizer|  | |
## Description

**Affordable & Healthy Eating Hub** 🍏

A platform connecting users with affordable, nutritious food options through smart grocery comparisons and meal planning tools. The system combines community recipe sharing with local food resource integration to promote accessible healthy eating.

## 1. Functional Requirements

### 1.1 User Requirements

#### 1.1.1 User Features

1.1.1.1 Users shall be able to search grocery options by:
- 1.1.1.1.1 Name
- 1.1.1.1.2 Price
- 1.1.1.1.3 Nutrition scores
- 1.1.1.1.4 Dietary options

1.1.1.2 Users shall be able to filter grocery options by:
- 1.1.1.2.1 Nutrition scores
- 1.1.1.2.2 Dietary options
- 1.1.1.2.3 Price
- 1.1.1.2.4 Allergies
- 1.1.1.2.5 Store ratings

1.1.1.3 Users shall be able to view deals.

1.1.1.4 Users shall be able to interact with deals by:
- 1.1.1.4.1 Commenting
- 1.1.1.4.2 Sharing via a link
- 1.1.1.4.3 Viewing images

1.1.1.5 Users shall be able to communicate with deal owners through chat.

1.1.1.6 Users shall be able to create shopping lists.

1.1.1.7 Shopping lists shall be saved for future use.

1.1.1.8 Users shall be able to delete a shopping list.

1.1.1.9 Users shall be able to browse forum posts.

1.1.1.10 User shall filter recipe posts by
-	1.1.1.10.1 cost
-	1.1.1.10.2 nutrition score
-	1.1.1.10.3 dietary option

1.1.1.11 Users shall be able to interact with forum posts by:
- 1.1.1.11.1 Liking
- 1.1.1.11.2 Commenting
- 1.1.1.11.3 Sharing via a link
- 1.1.1.11.4 Viewing images
- 1.1.1.11.5 rating 

1.1.1.12 Users shall be able to save favorite recipes for later.

1.1.1.13 Users shall be able to submit posts.

#### 1.1.2 Community & Engagement Features

1.1.2.1 The system shall provide a forum where users, consisting of community members, dietitians, and experienced home cooks can post
-	1.1.2.1.1 dietary tip
-	1.1.2.1.2 recipe

1.1.2.2 Users shall be able to report false or misleading information about deals and forum posts for review and potential removal.

1.1.2.3 Users shall be able to rate and comment on recipes and user profiles in the forum to reflect the credibility or experience of contributors.

1.1.2.4 Users shall receive notifications for new comments on their forum posts.

1.1.2.5 The system shall include a community leaderboard showcasing top contributors based on engagement and ratings.

1.1.2.6 Users shall be able to select their preferred macronutrient priorities to plan their meals.

### 1.2 System Requirements

#### 1.2.1 Integration & Data Features

##### 1.2.1.1 Food Bank & Farmers' Market Integration

1. The system shall integrate with local food bank databases to provide information and latest price and stock updates for each product.
2. The system shall differentiate sellers through user ratings and reviews.
3. The system shall re-direct the user to the local food banks’ marketplace page where users can view products and prices from ingredients in recipes or nutrition tips.

##### 1.2.1.2 Nutritional Analysis & Recipe Management

1. The system shall provide automated nutritional analysis for recipes and meal plans.
2. Every food item shall be stored in the database with its nutritional values, enabling automatic calculations for meals and recipes.
3. The system shall automatically track allergenic foods and provide vegan, vegetarian, and gluten-free tags for recipes.

##### 1.2.1.3 Ranking & Feedback Mechanisms

1. The system shall implement a ranking system for sellers, dietitians, and recipes based on ratings and user interactions.

##### 1.2.1.4 Smart Shopping & Meal Planning

1. The system shall highlight budget-friendly and nutritionally appropriate items.
2. The system shall allow stores to list and update their own prices, while preventing users from submitting or updating store prices.

##### 1.2.1.5 Unit Conversion for Recipes

1. The system shall automatically convert food quantities in recipes, traditional and quantitative values for recipes shall be displayed, for example:
    - 1 tablespoon = 12 grams
    - 1 teaspoon = 4 grams
    - 1 water glass = 200 ml
    - 1 tea glass = 100 ml

#### 1.2.2 Technical Features

##### 1.2.2.1 Mobile Application

1. A mobile app shall be available for meal planning and grocery tracking.

##### 1.2.2.2 API Support

1. The system shall provide API support for third-party budgeting tools.

##### 1.2.2.3 Real-time Updates

1. The system shall ensure real-time updates for product availability and pricing.

## 2. Non-Functional Requirements


### 2.1 Performance & Scalability

2.1.1 The platform shall support a high number of concurrent users.

2.1.2 Search queries shall return results in under 3 seconds.

2.1.3 The system shall support scalable cloud storage for recipe and deal data.

### 2.2 Usability & Accessibility

2.2.1 The platform shall have a user-friendly and intuitive interface.

2.2.2 The system shall support accessibility features such as screen readers and keyboard navigation.

2.2.3 The platform shall provide a multilingual interface.

### 2.3 Reliability & Availability

2.3.1 The platform shall perform automated backups daily.

2.3.2 The system shall be fault-tolerant and recover from failures within 5 minutes.

2.3.3 The uptime of the platform shall be at least 99.9%.

### 2.4 Security & Privacy

2.4.1 User data shall be encrypted in transit and at rest.

2.4.2 User authentication shall be implemented using secure protocols (e.g., OAuth, 2FA).

2.4.3 Personal data shall not be shared without explicit user consent.

2.4.4 Users shall be able to control visibility of their posts and interactions.

2.4.5 The platform shall comply with GDPR and relevant data protection laws.

### 2.5 Compliance & Regulations

2.5.1 The platform shall require sellers to disclose food safety certifications where applicable.

2.5.2 The system shall warn users of potential allergens in grocery items and recipes.

2.5.3 The platform shall enforce fair pricing policies for sellers.

2.5.4 A reporting mechanism shall be available for fraudulent or misleading product listings.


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

**Chat**: A direct messaging system between users for private discussions.