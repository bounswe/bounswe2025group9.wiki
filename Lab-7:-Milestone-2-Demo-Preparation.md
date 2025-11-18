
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

#### 3.1 Food Entity Table

A primary catalog for foods, storing high-level metadata:

- `id` (PK)
- `fdc_id` (USDA FNDDS identifier)
- `name` / description
- `category`
- Base price, price unit, and price category (`$`, `$$`, `$$$`) where applicable

This table remains **lightweight** to keep search and filtering fast.

#### 3.2 Nutrient Entity Table

A separate, normalized table for nutrients:

- `id` (PK)
- `code` / short name (e.g., `CA`, `FE`, `VITC`)
- `name` (e.g., “Calcium”, “Iron”, “Vitamin C”)
- `unit` (mg, mcg, IU, g, etc.)

Benefits:

- Avoids adding a new column each time we track a new nutrient
- Makes it easier to map FNDDS nutrient codes
- Supports dynamic micronutrient expansion

#### 3.3 Food–Nutrient Associative Table (Many-to-Many)

A join table capturing **quantities** and **portion basis**:

- `food_id` → FK to Food
- `nutrient_id` → FK to Nutrient
- `amount` → numeric value of nutrient for the reference portion (e.g., `125`)
- `portion_basis` → e.g., `"per_100g"`, `"per_serving"`

This is the core of our nutrition logic:

- Normalizes macro- and micro-nutrient data from FNDDS
- Allows us to standardize to 100 g or a specific serving
- Enables calculations for user-defined quantities in logs

> **Micronutrient expansion:**  
> This structure allows us to go beyond MVP macros (protein, fat, carbs) and include micronutrients such as **Calcium (mg), Iron (mg), Vitamin C (mg), Sodium (mg)** and others required by the SRS, without schema changes.

---
  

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

**Scenario 1: Healthy Meal Decision & Tracking Flow (Mobile)**
**Persona:** Elderly user (Ahmet) with cholesterol/hypertension restrictions.

**Flow:**
1. **Food comparison:** User compares two fridge items (Item A vs. Item B). The app highlights the lower fat/cholesterol values of Item B, prompting the user to select it.
2. **Search recipe by ingredient:** User immediately searches for recipes using the selected healthy ingredient (Item B).
3. **Filter recipes by budget:** Upon seeing expensive options ($$$), the user applies a budget filter ($) to find an affordable recipe and opens the detail page.
4. **Following:** Impressed by the recipe, the user navigates to the creator's profile and taps the "Follow" button.
5. **Nutrition tracker:** User consumes the meal and logs it in the tracker, instantly updating their daily progress bars for specific nutrients (fat/sodium).


**Scenario 2: Missing Food Proposal & Verification Loop (Mobile & Web)**
**Persona:** Dedicated user expanding the database.

**Flow:**
1. **Meal planner:** User attempts to plan a meal but finds a specific ingredient missing from the database.
2. **Food proposal:** User proposes the new food item publicly but inputs incomplete/estimated nutritional values.
3. **Admin rejection (Web):** Admin reviews the proposal, notices the incorrect data, and rejects the public addition.
4. **Private food item:** To continue planning immediately, the user adds the item as a "Private Food" (visible only to them) and completes their meal plan.
5. **Re-proposal:** (Mobile) Later at the supermarket, the user checks the physical product label, corrects the data on the rejected proposal, and resubmits it.
6. **Admin approval (Web):** Admin verifies the corrected data and approves the global food item.
7. **Gamification:** The user receives a "Contributor Badge" on their profile for successfully adding a valid item to the database.
8. **Meal planner to nutrition tracker:** In the evening, the user consumes the planned meal and logs it directly from the planner to the tracker.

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