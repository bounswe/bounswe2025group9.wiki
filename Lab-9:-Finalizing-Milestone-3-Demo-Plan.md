## Demo-data strategy (Content & Use-case Alignment)

### User Roles
#### **Primary User – “Sarah Kim”**
- Tracks meals, logs water intake
- Uses filtering to find healthy foods
- Plans next week’s meals with the updated meal planner
- Interacts with recipe and food detail pages containing radar charts

#### **Admin User – “Dr. Levin”**
- Reviews pending food proposals
- Edits micronutrient inaccuracies
- Approves/rejects entries

---

### Pre-populated System State
To ensure the demo is smooth and consistent, we will prepare:

#### 1. RecipeModel Refactor Dataset (Requirement 1.3.x)
We will pre-populate **10–12 recipes** with:
- Correct macro values
- Full micronutrient profiles
- Radar-chart compatible nutrient sets
- Valid nutritionScore values

#### 2. Micronutrient Filtering Data (Requirement 1.1.x)
We will seed **15+ foods** with complete micronutrient data to demonstrate advanced filtering.

#### 3. Water Intake Data for Nutrition Score (Requirement 1.9.x)
Sarah’s daily state:
- Logged: **1500 ml**
- Target: **2000 ml**
- Score impact is visible immediately

#### 4. Healthy Range Validation (Requirement 1.1.9)
Edge recipes:
- High sodium
- Low vitamin
- High sugar breakfast

#### 5. Future Meal Planner Data (1.5.x)
- A partially filled **current week** meal plan
- A blank **next week** plan for planning demo

#### 6. Admin Panel Items (1.4.x)
- 3 pending proposals
- 1 proposal with incorrect micronutrients
- 1 missing-field proposal

---

### Edge-Case Data
We include:
- Recipe exceeding sodium range → warning
- Food missing micronutrient value → validation error
- Future plan causing vitamin deficiency → comparison imbalance

---

## 2. Demo Plan (Presentation Flow & Key Scenarios)

### Mobile Scenario: High-Performance Nutrition Planning  
**Note:** When the Web scenario ends and we switch to mobile, the **Mobile Demo Timer resets to 0:00**.  
This scenario focuses on high-performance nutrition management for elite athlete **Kaito**, a professional Sumo Wrestler.

---

#### User Profile: Kaito (Professional Sumo Wrestler)
- Preparing for an upcoming Grand Tournament.
- Requires **7000+ kcal/day** with strict macro control.
- Uses mobile for on-the-go nutrition tracking during intense training.
- Needs private food logging + predictive tools.

---

#### Why the Private Food Feature Matters
##### **Private Food: “Chef’s Special Chanko Nabe (Stable Secret)”**
- Confidential recipe developed by Kaito’s stable chef.
- Cannot be in public DB → **private item** required.
- **Nutritional Profile (per bowl)**:
  - 1200 kcal  
  - 85g Protein  
  - 110g Carbs  
  - 60g Fat  

---

#### Pre-Populated State
- **Morning Training Meal logged:** 2500 kcal  
- **Targets:**  
  - Calories 7000 kcal  
  - Protein 400g  
  - Fat ≤200g  
  - Water 5000 ml  
- **Current Progress:**  
  - Calories: 2500 kcal  
  - Water: 1500 ml  

---

##### **MOBILE DEMO BEGINS → TIMER STARTS AT 0:00**

---

###### **0:00 – 0:20 — Introduction to Mobile Scenario**
**Speaker:** B  
- “This scenario shows high-performance nutrition planning for Kaito using private foods, simulation tools, hydration-aware scoring, and future planning.”

---

###### **0:20 – 1:00 — Water Intake & Updated Nutrition Score**
1. Open home dashboard.  
2. Show **water progress bar** (1500 / 5000 ml).  
3. Open **Nutrition Score** → highlight hydration effect.  
4. Explain hydration importance for high-performance athletes.

**Requirement:** Nutrition Score Update (1.9.x)

---

###### **1:00 – 1:45 — Private Food: Secret Chanko Nabe**
1. Navigate to **My Foods → Private Foods**.  
2. Show **“Chef’s Special Chanko Nabe (Stable Secret)”**.  
3. Display nutritional profile.  
4. Add one bowl to today’s lunch.

**Calorie update:**  
→ 2500 → **3700 kcal**

**Requirement:** Private Food Item Creation & Tracking

---

###### **1:45 – 2:25 — Micronutrient & Calorie Filtering**
1. Open **Foods** → apply filters:  
   - Calories > 500  
   - Protein > 30g  
   - Sodium < 800 mg  
2. Show filtered foods.  
3. Open item → display mini radar chart.

---

###### **2:25 – 3:05 — Healthy Portion Warning**
1. Open high-sodium recipe.  
2. Increase servings 1 → 2 → 3.  
3. Trigger:  
   - **Red sodium warning**  
   - Explanation tooltip  
   - Highlighted nutrient bar  

---

###### **3:05 – 4:00 — Nutrition Tracking + NEW “What if I don’t eat this?”**
###### Navigate to **Nutrition Tracking Dashboard**
Show:
- Daily energy intake (3700 kcal)  
- Macro distribution  
- Radar chart imbalance  

###### Open “Today’s Detailed Log”
Meals shown:
- Morning Training Meal  
- Secret Chanko Nabe  

Next to each meal is the new checkbox:

###### **☐ What if I don’t eat this?**

**Demonstration:**
1. Uncheck **Chanko Nabe**.  
2. System instantly recomputes:
   - Calories drop → **3700 → 2500 kcal**  
   - Radar chart shrinks  
   - Protein deficit appears  
   - Nutrition score decreases  
3. Re-check the item → return to 3700 kcal.

**Purpose:**  
Simulate how removing a meal impacts performance nutrition.

---

###### **4:00 – 4:45 — Future Meal Planner (Mobile)**
1. Switch to **Next Week**.  
2. Add 2 bowls of Chanko Nabe to training days.  
3. Weekly nutrition totals animate.  
4. Show radar comparison: **Current Week vs Next Week**.  
5. Explain how athletes optimize caloric cycles.

---

###### **4:45 – 5:00 — Final Closing (Mobile)**
**Speaker:** B  
- Summarize key features demonstrated:
  - Private foods  
  - Hydration-aware score  
  - Micronutrient filtering  
  - Healthy portion warnings  
  - **What-if simulation**  
  - Future meal planning  
  - Visual athlete-centric analytics

---
