# Lab 9: Finalizing Milestone 3 Demo Plan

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

### **0:00 – 0:30 — Introduction**
**Speaker:** Member A
- Overview of NutriHub & M3 goals
- Mention feedback alignment

---

### **0:30 – 1:30 — Login & Dashboard Overview**
**Speaker:** Member A
- Login as Sarah Kim
- Show updated nutrition score with water intake
- Display radar chart for daily nutrients

---

### **1:30 – 2:30 — Healthy Range Validation**
**Speaker:** Member B
- Open high-sodium recipe
- Add to meal plan
- Trigger unhealthy portion warning

---

### **2:30 – 3:30 — Micronutrient Filtering Demo**
**Speaker:** Member B
- Apply filters: Iron > 5 mg, Sodium < 200 mg
- Show results & radar comparison

---

### **3:30 – 4:30 — Future Meal Planner (What-If Planning)**
**Speaker:** Member C
- Switch to next week planner
- Add recipes
- Show weekly nutritional totals & radar comparison

---

### **4:30 – 5:30 — Admin Editing Workflow**
**Speaker:** Member C
- Login as Admin
- Edit incorrect micronutrient values
- Approve proposal

---

### **5:30 – 6:00 — WCAG Accessibility Highlights**
**Speaker:** Member D
- High contrast mode
- Keyboard navigation
- Alt text & ARIA charts

---

### **6:00 – 6:30 — Closing**
**Speaker:** Member A
- Summarize demonstrated requirements
- Connect to Suzan Hoca’s feedback

---