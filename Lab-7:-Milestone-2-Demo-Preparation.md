
Demo data strategy

1. Goals & Principles  
        • Validate the core MVP features: user moderation, user feed, price & micro nutrititients, budgeting, and nutritional tracking  
        • Use data aligned with your target personas: users with limited budget, health-conscious users, users with dietary restrictions  
        • Include “realistic but not production-scale” volume: enough entries to demonstrate filtering, search, and aggregation, but not so much that performance overshadows feature showcase  

2. Data sources  
        • Synthetic users: create ~5–10 demo users (different profiles: student, working adult, family)  
        • Food data: use FatSecret API (or your existing food-database schema) to generate a realistic catalog — include common cheap staples, more expensive healthy items, and processed foods  
        • Meal logs: pre-populate each demo user with a few days’ worth of meals, budget vs. spend, nutrition metrics  
        • Budget data: create demo budgets (weekly / monthly), track how much they “spent” on food  

3. Data population plan  
        • Write seed scripts (or Django fixtures) to load users, food items, budget entries, and logs into your demo environment  
        • Use meaningful names / realistic timestamps (e.g., “Alice, student, Berlin”, “Bob, working, Frankfurt”)  
        • Include edge cases: a user with zero budget, a user who goes over budget, a user only eating from cheap staples, a user eating “luxury” healthy items  

4. Refresh strategy  
        • Reset the DB before each demo run (or nightly) using the seed scripts  
        • Maintain a “golden state” snapshot (dump + restore) so everyone demos from the same baseline  
        • Allow ad-hoc injection: during the demo, if you want to show a bug or a recovery flow, be able to manually insert or modify data  

Demo cases

    1. Persona-based scenarios  
        • **Persona A – The Budget-Conscious Student**: uses NutriHub to plan meals within a tight weekly budget, search for cheap but nutritious foods, log meals, and track how close they are to their budget.  
        • **Persona B – The Health Seeker**: cares more about nutrition than cost; uses food search to pick high protein or low-carb foods, logs meals, gets nutritional insights.  
        • **Persona C – The Over-Spender / Edge-Case User**: intentionally goes over budget, or logs a very expensive food, to trigger “budget exceeded” or “warning” flows.  

    2. Key use-case scripts  
        • **Onboarding & Budget Setup**: show sign-up flow → set weekly/monthly budget → initial default food suggestions or user’s first search  
        • **Food Search & Logging**: search for foods (using demo catalog), add items to a meal, log them, and update budget usage  
        • **Nutritional Insights**: after logging, show how user's diet looks (macro breakdown, cost/nutrition tradeoffs)  
        • **Budget Violation Handling**: demonstrate what happens if user tries to log meals that push them over budget (warning, suggestions, recovery)  
        • **User Settings / Profile Flow**: show how a user can adjust budget, dietary preferences, or view past logs  

    3. Data-driven value demonstration  
        • Use pre-populated meal logs + budget usage to render charts / summaries (weekly spend, nutrition, deviation)  
        • Show how NutriHub helps a user optimize: e.g., “if you replaced this item with a cheaper but similar nutrition item, you could save X €”  

    4. Backup / fallback flows  
        • “Happy path”: clean user, logs meals, under budget — everything works  
        • “Error path”: user logs something invalid (e.g., negative quantity), or data load fails — show validation / error handling  
        • “Recovery path”: user over-budget, then modifies budget or deletes a logged meal to recover  

Demo plan (presentation flow, key scenarios)

    1. Opening / Context (Intro)  
        • Brief presentation: “This is NutriHub MVP — helping budget-conscious, health-aware users plan and track food under budget”  
        • Agenda slide: Onboarding, Core flow, Insights, Edge cases, Q&A  

    2. Narrative setup (why)  
        • Present a user problem: “Students often don’t eat healthily because of cost; people on tight budgets struggle between cheap filling food vs healthy but expensive items”  
        • Show “current pain”: manual budgeting, spreadsheets, or not knowing nutritional tradeoffs  

    3. Walkthrough (show)  
        • **Persona A**: onboard → set budget → search for staple foods → log a week of meals → view budget-used vs remaining  
        • **Persona B**: search for high-nutrition items → log a day → show nutrition dashboard  
        • **Persona C / edge**: try to over-log → show error/warning → adjust or fix  

    4. Highlight value & differentiators  
        • Emphasize insight: “With NutriHub you can clearly see cost vs nutrition tradeoffs”  
        • Show how the budgeting feature prevents overspending, or nudges the user to cheaper alternatives  

    5. Q&A or interactive moment  
        • Invite stakeholders to propose a meal or scenario (e.g., “what if I log a restaurant meal?”) → show how the system handles it live  
        • Or hand off to a teammate to try a quick flow  

    6. Summary & CTA (next steps)  
        • Recap: what was built, what was demonstrated, and the core value for users  
        • Next steps: ask for feedback, define scope for next milestone, or discuss production readiness (data quality, performance, features)  

# Status of software requirements compliance


# Backend 

## 1. Overview

This report summarizes the current backend compliance status with the software requirements. Compliance items are categorized into **Not Implemented**, **In Progress**, and **Won’t Do**, with detailed explanations under each section.

## 2. Not Implemented Requirements

### 2.1 Food Database & Nutrition

-   Backend does not store **micronutrient data** for food items.
    
-   No **Daily Value (DV)** reference table for nutrient coverage calculations.
    
-   Missing per-micronutrient **DV% calculation**, capped at 100%.
    
-   No **serving definitions** (slice, piece, cup, etc.).
    
-   No backend fields for:
    
    -   Base price
        
    -   Serving size
        
-   Food items do not include:
    
    -   Price
        
    -   Price category
        
-   **Price categories** are not recomputed (missing tertile-based classification logic).
    
-   **Price change audit logs** not implemented.
    

### 2.2 Recipes

-   Recipe price cannot be computed due to missing food price data.
    
-   Recipe nutrition score is not updated to include micronutrient contributions.
    

### 2.3 Food Comparison

-   No backend support for comparing two or more foods based on nutritional values or price.
    

## 3. Missing Functional Modules

### 3.1 Post Frequency Limiting

-   Requirement 1.4.13 is missing:
    
    > “System shall limit posting frequency to promote constructive dialogue.”
    

### 3.2 “Top This Week” Content Module

-   The module for **Top 5 posts** in the last 7 days, refreshed every 15 minutes, is not implemented.
    

### 3.3 Automated Harmful Content Detection

-   Requirement 1.8.10 missing:
    
    > “Automated model for harmful content detection before publishing.”
    

## 4. Nutrition Tracking System (Completely Missing)

### 4.1 Meal Logging (1.9.x)

-   Not implemented:
    
    -   Nutrition Tracking Page
        
    -   Daily meal logs
        
    -   Meal categories (Breakfast, Lunch, Dinner, Snacks)
        
    -   Food entries linked to Food Database
        
    -   Serving-size-based nutrient calculations
        

### 4.2 Computation

-   Missing automated computation for:
    
    -   Macronutrients: calories, protein, carbs, fats
        
    -   Micronutrients: vitamins, minerals
        
    -   Serving-size adjustments
        

### 4.3 Personalized Targets

-   No support for:
    
    -   Automatic macro/micronutrient target generation
        
    -   User-defined personalized targets
        
    -   Safe upper-limit logic for micronutrients
        
    -   Backend/UI warnings for threshold breaches
        

### 4.4 Historical Data

-   Missing functionality:
    
    -   Day-by-day persistence of logs
        
    -   Historical navigation
        
    -   Sync across devices
        

### 4.5 Editing

-   Not implemented:
    
    -   Add/edit/delete meal entries
        
    -   Real-time recalculation of nutrient totals during edits
        

### 4.6 Integration With Food Database

-   Missing:
    
    -   Canonical lookup
        
    -   Moderator approval workflow for custom foods
        
    -   Toggle logic for serving vs. 100g views
        

### 4.7 Testing

-   No tests implemented for:
    
    -   Unit tests (target ≥ 80% coverage)
        
    -   Integration tests for meal/nutrient data persistence
        

## 5. In Progress

### 5.1 User & Moderator Roles (1.8.2)

-   Work in progress for:
    
    -   General Administrator
        
    -   System Administrator
        
    -   Content Administrator
        
    -   Data Administrator
        
    -   Community Moderator
        

### 5.2 Moderation Tools (1.8.8)

-   Partial implementation of:
    
    -   Post removal
        
    -   User warnings
        
    -   User bans
        

## 6. Won’t Do

These requirements are explicitly excluded from scope:

-   Password change
    
-   Email verification

### Frontend

1. **Price & Budget Features**  
   The UI currently lacks any manual price or budget category functionality.

2. **Micronutrient Display**  
   Micronutrient info needs to be added to:
   - Food items,
   - The food comparison chart,
   - Recipe detail pages.

3. **Serving Definitions**  
   Serving definition UI should appear on the Foods page and the Propose New Food page.

4. **User Profiles**  
   - Badges aren’t implemented yet.  
   - Personal recipes aren’t visible to users.  
   - There’s no way for users to see warnings, post removals, bans, or suspensions on their account.  
   - Following other users isn’t possible.

5. **Recipe Features**  
   - Cost calculation is missing.  
   - No cost-based filter exists.  
   - There’s no aggregate nutrition score.  
   - Sorting options (by nutrition score, ranking, or date) are missing.

6. **Forum Functionality**  
   - You can’t search posts by food-item keyword.  
   - There’s no report post option.  
   - Anonymous posting is unavailable.  
   - Forum lacks moderation actions.  
   - No personalized feed (adding one to the home page would help).

7. **Meal Planner**  
   - It uses hardcoded data; no backend connection.  
   - Budget settings are absent.  
   - Sharing meal plans as posts isn’t supported.  
   - A nutritional summary is missing.

8. **Account Management**  
   - There’s no change password option.  
   - Users can’t save account settings.

9. **Moderation Page**  
   - Currently uses mock data (no backend connection).

10. **Nutrition Tracking**  
    - Also using mock data, not yet connected to the backend.


### Mobile
    1. Issue #432: Impl 1.2.13 - Personal contribution dashboard — Not Demonstrable: ❌
    2. Issue #577: Add Budget and Micronutrient Details to Food Catalog Requirements and Design — Not Demonstrable: ❌
    3. Issue #586: Implement Nutrition Tracking Page Mobile — Not Demonstrable: ❌
    4. Issue #593: Social (Forum + Profile): User Feed Mobile Implementation — Not Demonstrable: ❌
    5. Issue #599: Implement Nutrition Help Button (Mobile) — Not Demonstrable: ❌
    6. Issue #603: Implement Target and Current Nutritional Values for Meal Plans (Mobile) — Not Demonstrable: ❌
    7. Issue #393: Impl. 1.8.11 - Immediate User Notification on Flag — Not Demonstrable: ❌
    8. Issue #395: Impl. 1.7.4 - Password Change — Not Demonstrable: ❌
    9. Issue #432: Impl 1.2.13 - Personal contribution dashboard — Not Demonstrable: ❌
    10. Issue #431: Impl 1.2.12 - view warnings in their profile — Not Demonstrable: ❌
    11. Issue #430: Impl 1.2.11 - Report user panel in their profile — Not Demonstrable: ❌
    12. Issue #422: Impl 1.2.4 - Contact information in profile — Not Demonstrable: ❌
    13. Issue #421: Impl 1.2.3 - Personal recipes in profile — Not Demonstrable: ❌
    14. Issue #417: Impl 1.3 Recipe Management — Not Demonstrable: ❌
    15. Issue #416: Impl. 1.3.5 - Calculate and Display Total Recipe Cost — Not Demonstrable: ❌
    16. Issue #413: Impl. 1.3.4 - Link recipe ingredients to food items with stored price — Not Demonstrable: ❌
    17. Issue #376: Impl. 1.4.11 — Report Status Tracking — Not Demonstrable: ❌
    18. Issue #380: Impl. 1.4.14 — Posting Responsibility Prompt — Not Demonstrable: ❌
    19. Issue #379: Impl. 1.4.13 — Limiting Post Frequency — Not Demonstrable: ❌
    20. Issue #397: Impl. 1.7.5 - Account Recovery — Not Demonstrable: ❌
    21. Issue #629: Social (Forum + Profile): Follow Feature Mobile Implementation — Not Demonstrable: ❌
    22. Issue #632: Social (Forum + Profile): Badges for Good Tip Givers Mobile Implementation — Not Demonstrable: ❌
    23. Issue #610: Implement Price & Budget Category (Mobile) — Not Demonstrable: ❌
    24. Issue #604: Implement Comparing Food Items in Mobile — Not Demonstrable: ❌ 
    25. Issue #582: Search by Food Item- Demonstrable ✅ 
         
    • Estimated time to deliver: 6 days of hard work
