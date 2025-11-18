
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
  


### 4. Nutrition Tracking Tables for the Demo

To support realistic nutrition tracking for the MVP and satisfy SRS 1.9, the system introduces two new backend tables:

1. `NutritionLog` — detailed meal/food consumption entries  
2. `DailyNutritionSummary` — aggregated daily totals for fast UI access

This design enables daily logging, per-meal breakdowns, history, and comparison against personalized targets.

#### 4.1 `NutritionLog` (Detailed Consumption Records)

Stores every food or recipe the user consumes on a given day.

Supports three scenarios:
- User logs a **recipe** from the database  
- User logs a **food** from the database  
- User logs a **custom food** (not in database)

#### Table: `NutritionLog`

| Field | Type | Description |
|-------|------|-------------|
| `id` | Integer (PK) | Unique log entry |
| `user` | ForeignKey(User) | Owner of the record |
| `date` | DateField | Day of consumption |
| `recipe` | ForeignKey(Recipe, null=True, blank=True) | If the user consumed a recipe |
| `food` | ForeignKey(FoodEntry, null=True, blank=True) | If the user consumed a database food |
| `custom_food_name` | CharField(null=True, blank=True) | Used when the food is not in the database |
| `quantity` | FloatField | Portion multiplier |
| `calories` | FloatField | Calculated or user-provided |
| `macros` | JSONField | Example: `{ "protein": X, "fat": Y, "carbs": Z }` |
| `micros` | JSONField | Example: `{ "vitamin_a_mcg": X, "iron_mg": Y, ... }` |
| `meal_type` | CharField(default="unspecified") | `breakfast`, `lunch`, `dinner`, `snack` |

**Logic**

- If `recipe` is set → `food` and `custom_food_name` remain empty  
- If `food` is set → `recipe` and `custom_food_name` remain empty  
- If custom food → only `custom_food_name`, `calories`, `macros`, and `micros` are filled  
- All macro/micro values are multiplied by `quantity` when computing totals

#### 4.2 `DailyNutritionSummary` (Aggregated Daily Totals)

A summary table storing **one aggregated row per user per day**.

Used for:
- Daily summary dashboard  
- Macro/micro progress bars  
- Warning indicators (e.g., thresholds exceeded)  
- Historical navigation and charts  

#### Table: `DailyNutritionSummary`

| Field | Type | Description |
|-------|------|-------------|
| `id` | Integer (PK) | Unique summary row |
| `user` | ForeignKey(User) | Owner of the data |
| `date` | DateField | Day the totals represent |
| `total_calories` | FloatField | Daily total calories |
| `total_protein` | FloatField | Daily total protein |
| `total_fat` | FloatField | Daily total fat |
| `total_carbohydrates` | FloatField | Daily total carbohydrates |
| `total_vitamin_a_mcg` | FloatField | Vitamin A total |
| `total_vitamin_c_mg` | FloatField | Vitamin C total |
| `total_vitamin_d_iu` | FloatField | Vitamin D total |
| `total_b12_mcg` | FloatField | Vitamin B12 total |
| `total_iron_mg` | FloatField | Iron total |
| `total_calcium_mg` | FloatField | Calcium total |
| `total_magnesium_mg` | FloatField | Magnesium total |
| `total_potassium_mg` | FloatField | Potassium total |
| `total_sodium_mg` | FloatField | Sodium total |

#### 4.3 Relationship Between the Tables

`NutritionLog` → `DailyNutritionSummary`  
(each record)   (daily aggregation)

- Whenever a `NutritionLog` entry is **created, updated, or deleted**,  
  the totals for that `(user, date)` pair are recalculated.
- `NutritionLog` is used for **detailed meal views** and editing.
- `DailyNutritionSummary` is used for **dashboards, graphs, and target comparisons**.

---

### 5. Demo Data Population Plan

#### 5.1 Synthetic Users

Create ~5–10 demo users with different profiles:

- Students on tight budgets
- Working adults focused on healthy eating
- Families with mixed dietary needs
- At least one moderator account for moderation flows

Each user has:
- Profile data (height, weight, activity level) for target calculations
- Budget constraints (weekly/monthly) to demonstrate overspending / underspending

#### 5.2 Food & Nutrient Data (from FNDDS)

- Parse a **curated subset** of FNDDS into the Food + Nutrient + FoodNutrient tables.
- Ensure coverage of:
  - Cheap staples
  - “Luxury” healthy foods
  - Processed / convenience foods
- Map FNDDS nutrients into our Nutrient table and FoodNutrient join rows.

#### 5.3 Meal Logs and Daily Summaries

For each demo user:

- Pre-populate **3–5 days** of `NutritionLog` entries across meals.
- Use different patterns:
  - User who mostly eats cheap staples
  - User with high-protein healthy meals
  - User with high-sodium / processed foods
- Generate corresponding `DailyNutritionSummary` rows so dashboards load instantly.

#### 5.4 Budget & Price Data

- Assign `base_price`, `price_unit`, and `price_category` ($, $$, $$$) to seeded foods.
- For each user, create **budget entries** and compute “spent” values based on prices in their logs.
- Include edge cases:
  - User with zero budget
  - User exactly at budget
  - User clearly over budget

#### 5.5 Feed, Forum, and Moderation (Optional but Recommended)

- Seed 10–20 forum posts linked to demo users.
- Create follow relationships and likes to populate the **User Feed**.
- Create a few **reports** and corresponding moderation actions (warning, post removal, temporary ban) to demonstrate moderation and audit logging.

---

###  6. Refresh & Maintenance Strategy

- **Seed scripts / fixtures**
  - Implement Django seed scripts (or fixtures) that:
    - Load FNDDS subset into Food/Nutrient/FoodNutrient
    - Create users, budgets, posts, follow relationships
    - Insert NutritionLog + DailyNutritionSummary rows

- **Golden state snapshot**
  - Maintain a clean database dump representing the **canonical demo state**.
  - Before each demo (or nightly), reset the DB to this snapshot.
- **Ad-hoc injection**
  - Keep simple admin or management commands to:
    - Add a new log entry during the demo
    - Adjust a budget
    - Create a new report / moderation action
  - This allows showing live flows (e.g., how overspending or micronutrient thresholds trigger warnings).

### Demo cases

1. **Persona-based scenarios**

   - **Scenario 1 – Elderly User (Ahmet): Healthy Meal Decision & Tracking (Mobile)**  
     Ahmet has dietary restrictions (cholesterol, hypertension). The demo will show:
     1. **Food comparison:** Comparing two fridge items; the app highlights lower fat/cholesterol values and prompts him to pick the healthier option.
     2. **Search recipe by ingredient:** Searching for recipes using the selected healthy item.
     3. **Filter by budget:** Seeing expensive recipes and applying a budget filter to find an affordable one.
     4. **Following creators:** Navigating to the recipe creator’s profile and tapping “Follow.”
     5. **Nutrition tracking:** Logging the meal and watching daily nutrient progress bars update (e.g., fat, sodium).

 # Scenario 2: Missing Food Proposal & Verification Loop (Mobile & Web)

**Persona:** A dedicated user who actively contributes to expanding the global food database.

---

## 1. Meal Planner (Web)
Ava opens the application to create her lunch meal plan.  
While adding ingredients, she searches for **“Organic Almond Energy Bar”**, but the item is **missing** from the database.

The app offers her the option to **propose a new food**.

---

## 2. Food Proposal (Web)
Ava decides to propose the food publicly.  
Because she does not have the package at hand, she enters **estimated** and **incomplete** nutrition values.

Her proposal is submitted to the **Admin Approval Queue**.

---

## 3. Admin Rejection (Web)
The admin reviews the proposal via the **Admin Panel (Web)**.  
Seeing that the nutrition values are unrealistic or incomplete, the admin **rejects** it.

Ava does not receive a notification, but she can later see this status inside the app.

---

## 4. Private Food Item (Web)
Ava still needs to finish planning her lunch.  
To proceed, she adds the item as a **Private Food**, entering approximate values only for personal use.

She completes her meal plan using this private entry.

---

## 5. Re-proposal After Seeing Product in Market (Mobile)

Later that day, Ava goes to a supermarket.  
While shopping, she notices the **Organic Almond Energy Bar** on a shelf.

She opens the mobile app and sees that her previous proposal was rejected because the values were incorrect.  
She picks up the product, checks the nutrition label, and immediately edits her previously rejected proposal with the **correct values**.  
Ava resubmits the proposal from her mobile device.  


---

## 6. Admin Approval (Web)
The admin reviews the updated proposal.  
All data is now valid, so the admin **approves** it.

The item becomes part of the **global food database**.

---

## 7. Gamification – Contributor Badge (Web)
Because Ava successfully contributed a correct global food item, she receives a **Contributor Badge**.  
She can view it in the Achievements section.

---

## 8. Meal Planner → Nutrition Tracker (Web)
In the evening, Ava eats the energy bar she planned earlier.  
From the Meal Planner, she logs the consumed item into the Nutrition Tracker.

Her daily calorie, protein, carbohydrate, and fat totals are updated accordingly.

---

2. **Key use‑case scripts**
   - **Onboarding & setup:** Signing up, setting dietary preferences or budgets, and receiving initial suggestions.
   - **Item selection & logging:** Using the search and comparison features to select foods and log meals.
   - **Budget & nutrition insights:** Viewing breakdowns of costs and nutrition after logging and adjusting selections accordingly.
   - **Moderation & feedback loops:** Demonstrating how proposals get rejected or approved, and how users receive badges or feedback.

3. **Data‑driven value demonstration**
   - Pre‑loaded logs and budgets will generate charts or summaries showing weekly spending, nutrient intake, and suggestions (e.g., “Swap this item for a similar but cheaper option to save money”).

4. **Backup / fallback flows**
   - **Happy path:** A user logs meals, stays under budget, and everything works smoothly.
   - **Error path:** Handling invalid inputs (e.g., negative quantities) with clear validation messages.
   - **Recovery path:** Demonstrating what happens when going over budget or having a proposal rejected, and how the system helps users recover (e.g., adjusting budgets or correcting data). 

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