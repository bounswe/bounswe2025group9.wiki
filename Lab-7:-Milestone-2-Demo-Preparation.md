
# Demo data strategy

### 1. Goals & Principles  
- **Validate core MVP features**
  - User moderation, user feed
  - Price & micronutrients (budget tags, base price)
  - Budgeting and spending overview
  - Nutrition tracking (macros + micros, daily targets)

- **Align with target personas**
  - Users with limited budget (students, low-income workers)
  - Health-conscious users (e.g., high-protein / high-fiber focus)
  - Users with dietary restrictions (vegetarian, gluten-free, lactose intolerance)

- **“Realistic but not production-scale” volume**
  - Enough entries to demonstrate filtering, search, aggregation, and visualizations
  - Small enough to keep performance stable and debugging simple

---

### 2. Data Source Transition: USDA FNDDS

To ensure realistic and scientifically grounded nutrition data, we are transitioning to a standards-based strategy using the **USDA Food and Nutrient Database for Dietary Studies (FNDDS 2021–2023)**.

#### 2.1 Local Bulk Seeding Strategy

We will improve our **local seeding** by parsing and importing a curated subset of FNDDS into our own database:

- **Why FNDDS**
  - FNDDS is designed for **dietary studies**, not just raw ingredients.
  - It includes **mixed dishes and prepared foods** (e.g., “Lasagna”, “Whole Milk”), which better match real user behavior and our meal-planner / nutrition tracking flows.
- **Offline capability**
  - All required rows are stored **locally** in our DB.
  - No dependence on external APIs during the demo (no latency, no rate limits).
  - Complex nutritional profiles are available instantly for search, comparison, and logging.

We will maintain a **curated subset** of FNDDS foods that:
- Covers cheap staples (rice, lentils, potatoes, bread)
- Includes more expensive but healthy items (salmon, nuts, yogurt, fresh vegetables)
- Contains processed foods (snacks, sugary drinks) to support “less healthy” scenarios

### 3. Data population plan  
        • Write seed scripts (or Django fixtures) to load users, food items, budget entries, and logs into your demo environment  
        • Use meaningful names / realistic timestamps (e.g., “Alice, student, Berlin”, “Bob, working, Frankfurt”)  
        • Include edge cases: a user with zero budget, a user who goes over budget, a user only eating from cheap staples, a user eating “luxury” healthy items  

### 4. Refresh strategy  
        • Reset the DB before each demo run (or nightly) using the seed scripts  
        • Maintain a “golden state” snapshot (dump + restore) so everyone demos from the same baseline  
        • Allow ad-hoc injection: during the demo, if you want to show a bug or a recovery flow, be able to manually insert or modify data  

# Demo cases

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

# Demo plan (presentation flow, key scenarios)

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

# Status of Software Requirements Compliance

## Backend

### Overview
This report summarizes the current backend compliance status with the software requirements. Items are grouped into **Not Implemented**, **In Progress**, and **Won’t Do** categories.

### Not Implemented

#### Food Database & Nutrition
- Micronutrient data is not stored.
- There is no Daily Value (DV) reference table.
- Per‑micronutrient DV% calculations (capped at 100%) are missing.
- Serving definitions (e.g., slice, piece, cup) are absent.
- Base price and serving size fields are not included.
- Food items lack price and price categories.
- Price categories are not recalculated based on tertiles.
- Price change audit logs are not implemented.

#### Recipes
- Recipe price cannot be computed due to missing food price data.
- Recipe nutrition score does not include micronutrient contributions.

#### Food Comparison
- No backend support for comparing foods by nutrition or price.

### Missing Functional Modules
- **Post frequency limiting (1.4.13)** is not implemented.
- The **“Top This Week”** module for top posts refreshed every 15 minutes is absent.
- **Automated harmful content detection (1.8.10)** is missing.

### Nutrition Tracking System (Completely Missing)
- No nutrition tracking page, daily logs, or meal categories.
- No automated calculations for macro/micronutrients or serving-size adjustments.
- No personalized targets, threshold warnings, or safe upper-limit logic.
- No historical data persistence, navigation, or sync across devices.
- No add/edit/delete meal entries or real-time nutrient recalculations.
- No integration with the food database (lookup, approval workflows, serving vs. 100g views).
- No unit or integration tests for tracking.

### In Progress
- **User & moderator roles (1.8.2)** are under development.
- **Moderation tools (1.8.8)** have partial implementations for removals, warnings, and bans.

### Won’t Do
- Password change
- Email verification

## Frontend

### Overview
This section covers the current state of the user interface for the web application.

### Not Implemented
- **Price & Budget Features**: Manual price or budget category UI is missing.
- **Micronutrient Display**: Micronutrients are absent on food items, comparison charts, and recipe details.
- **Serving Definitions**: No serving definitions on Foods page or the New Food form.
- **User Profiles**:
  - Badges aren’t displayed.
  - Personal recipes can’t be viewed.
  - Users can’t see warnings, bans, or suspensions.
  - Following other users isn’t possible.
- **Recipe Features**:
  - Cost calculation is missing.
  - No cost-based filter.
  - No aggregate nutrition score.
  - Sorting by nutrition score, ranking, or date is absent.
- **Forum Functionality**:
  - Posts can’t be searched by food-item keyword.
  - No option to report posts.
  - Anonymous posting isn’t supported.
  - No moderation actions.
  - No personalized feed (adding one to the home page could help).
- **Meal Planner**:
  - Uses hardcoded data (no backend connection).
  - Lacks budget settings.
  - Can’t share meal plans as posts.
  - No nutritional summary view.
- **Account Management**:
  - No password change option.
  - Users can’t save account settings.
- **Moderation Page**:
  - Uses mock data; not connected to the backend.
- **Nutrition Tracking**:
  - Uses mock data; not connected to the backend.

## Mobile
### Overview
This section summarizes the mobile application’s compliance with requirements.
### Not Implemented
- **Price & Budget Features**: 
  - Budget and micronutrient details in the food catalog [#577](https://github.com/bounswe/bounswe2025group9/issues/577)
  - Price & budget category [#610](https://github.com/bounswe/bounswe2025group9/issues/610)
- **Nutrition Features**:
  - Nutrition tracking page [#586](https://github.com/bounswe/bounswe2025group9/issues/586)
  - Nutrition help button [#599](https://github.com/bounswe/bounswe2025group9/issues/599)
  - Target and current nutritional values for meal plans [#603](https://github.com/bounswe/bounswe2025group9/issues/603)
  - Food comparison functionality [#604](https://github.com/bounswe/bounswe2025group9/issues/604)
- **User Profiles**:
  - Personal contribution dashboard (1.2.13) [#432](https://github.com/bounswe/bounswe2025group9/issues/432)
  - Viewing warnings in user profiles (1.2.12) [#431](https://github.com/bounswe/bounswe2025group9/issues/431)
  - Reporting users from profile (1.2.11) [#430](https://github.com/bounswe/bounswe2025group9/issues/430)
  - Contact information in profile (1.2.4) [#422](https://github.com/bounswe/bounswe2025group9/issues/422)
  - Personal recipes in profile (1.2.3) [#421](https://github.com/bounswe/bounswe2025group9/issues/421)
- **Social Features**:
  - User feed (social feature) implementation [#593](https://github.com/bounswe/bounswe2025group9/issues/593)
  - Follow feature [#629](https://github.com/bounswe/bounswe2025group9/issues/629)
  - Badges for good tip givers [#632](https://github.com/bounswe/bounswe2025group9/issues/632)
- **Recipe Features**:
  - Recipe management (1.3) [#417](https://github.com/bounswe/bounswe2025group9/issues/417)
  - Total recipe cost calculation (1.3.5) [#416](https://github.com/bounswe/bounswe2025group9/issues/416)
  - Linking recipe ingredients to stored food items (1.3.4) [#413](https://github.com/bounswe/bounswe2025group9/issues/413)
- **Account Management**:
  - Password change (1.7.4) [#395](https://github.com/bounswe/bounswe2025group9/issues/395)
  - Account recovery (1.7.5) [#397](https://github.com/bounswe/bounswe2025group9/issues/397)
- **Moderation Features**:
  - Immediate user notifications on flags (1.8.11) [#393](https://github.com/bounswe/bounswe2025group9/issues/393)
  - Report status tracking (1.4.11) [#376](https://github.com/bounswe/bounswe2025group9/issues/376)
  - Posting responsibility prompts (1.4.14) [#380](https://github.com/bounswe/bounswe2025group9/issues/380)
  - Limiting post frequency (1.4.13) [#379](https://github.com/bounswe/bounswe2025group9/issues/379)
- **Search Functionality**:
  - **Search by food item** is implemented, but not merged yet [#582](https://github.com/bounswe/bounswe2025group9/issues/582).

  
*Estimated time to address remaining mobile features: around 6 days of focused work.*