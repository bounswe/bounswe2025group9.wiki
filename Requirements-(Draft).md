# Description

# Glossary

1. Grocery option, any food that can be sold in the platform. For example, apple, rice etc.
2. Nutrition type, is either carbonhydrates, proteins or fat.
3. Nutrition score, a two decimal number given out of 10 for each nutrition type. `Eloborate on how this score is determined`
4. Dietary option, is one of the following: vegetarian, vegan, celiac.
5. Allergies, ...
6. Shopping list, is a list of grocery options, their price, and their nutrition scores
7. Forum, is where user shall be able to interreact with various posts, this interaction shall be
7.1 liking
7.2 commenting
7.3 sharing via a link
8. Post, are content that is shared in the forum and shall be one of the following
8.1  recipe
8.2 nutrition tip
9. Recipe
10. Nutrition Tip
11. Deal, is posted by a producer or market to sell their products. Includes information on which product is sold, for which price, and the location of the market.
12. Chat, is done by two users and is consisted of directed messages between users.

# 1. Functional Requirements

These define what the system shall do.

## 1.1 User Requirements

### 1.1.1 User Features
1. Users shall be able to search grocery options:
   1. by name
   2. by price
   3. by nutrition scores
   4. by dietary options
2. Users shall be able to filter grocery options according to:
   1. nutrition scores
   2. dietary options
   3. price
   4. allergies
3. Users shall be able to view deals.
4. Users shall be able to interact with a deal by:
   1. commenting
   2. sharing via a link
   3. viewing the images
5. For a deal, users shall be able to interact with the deal owner (i.e., market) by creating a chat.
6. Users shall be able to create shopping lists.
7. Shopping lists shall be available to use later.
8. Users shall be able to delete a shopping list.
9. Users shall be able to view posts in the forum. Posts shall be either:
   1. recipes
   2. nutrition tips
10. Users shall be able to interact with posts. This interaction shall include:
    1. liking
    2. commenting
    3. sharing via a link
    4. viewing the images

11. Users shall be able to browse among recipe posts.
12. Users shall be able to filter recipe posts by:
    1. cost
    2. nutrition score
    3. dietary option
13. Users shall be able to post on the forum.

### 1.1.2 Community & Engagement Features
1. Users shall be able to save preferences, meal plans, and recipes.
2. Users shall be able to rate, comment on, and discuss recipes.
3. Users shall be able to submit their own budget-friendly recipes with price estimates.

## 1.2 System Requirements

### 1.2.1 Integration & Data Features
1. The platform shall integrate with local food bank databases for real-time assistance information.
2. The platform shall provide automated nutritional analysis for recipes and meal plans.

### 1.2.2 Technical Features
1. A mobile app shall be available for easier access to meal planning and grocery tracking.

# 2. Non-Functional Requirements

These define how the system shall perform.

## 2.1 Performance & Scalability
1. The platform shall support a high number of concurrent users.
2. Response times for search queries shall be a few seconds.

## 2.2 Usability & Accessibility
1. The interface shall be user-friendly and easy to navigate.

## 2.3 Reliability & Availability
1. The platform shall perform automated backups regularly.
2. The platform shall be fault-tolerant and recover quickly from failures.