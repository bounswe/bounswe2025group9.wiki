# 📅 Weekly Meeting: Lab Notes

**Date**: 2025-11-09

**Location**: Online / Lab

**Time**: —

**Duration**: —

---

## 👥 **Participants**

| Member | Participated |
| :--- | :---: |
| Arda SAYGAN | ✅ |
| Berk GÖKTAŞ | ✅ |
| Berkay BİLEN | ✅ |
| Fatih Furkan BİLSEL | ✅ |
| Hasancan KELEŞ | ✅ |
| Nuri BAŞAR | ✅ |
| Onur KÜÇÜK | ✅ |
| Osman Selim YÜKSEL | ✅ |
| Yusuf Anıl YAZICI | ✅ |
| Yusuf AKIN | ✅ |
| Mete DAMAR | ✅ |

*(Note: Participant list is based on the template; please adjust attendance as necessary.)*

---

## 🗣️ **Discussion Summary: Demo Features & Scenarios**

### **1. Feature Brainstorming & Decisions**
* **Demo Scope:**
  * **Private Food:** Confirmed for inclusion.
  * **Micronutrient Filter:** Confirmed for inclusion.
* **Feature Logic ("What if I hadn't eaten this?"):**
  * **Problem:** Users see micronutrient values in the food catalog but lack context regarding their daily limits (e.g., "What does this value actually mean for me?").
  * **Resolution:** Berk confirmed that the existing **Warning Feature** in the food catalog already addresses this issue by alerting users if a food exceeds healthy ranges.
* **Nutrition Score:**
  * **Update:** The calculation must be updated to include **water intake**. (Assignee: Berk).
* **Food Comparison:**
  * **Visuals:** A **Micronutrient Spider Web Chart** needs to be implemented on the frontend (mirroring the existing macro chart).
  * **Data:** Micronutrients must be added to the comparison logic.

### **2. System Integration & Workflow**
* **Meal Planner & Nutrition Tracking:**
  * **Workflow:** The transition between planning and tracking needs to be smoother.
  * **Feature:** Implement a "Consumed" action for planned meals (e.g., converting "Planned" items to "Achieved/Eaten" in the tracker).
* **Food Catalog:**
  * **Functionality:** Add ability to change serving sizes and log the food directly.
  * **Data:** A migration is required to add **Allergen Information** to the database.
* **Mobile Specifics:**
  * **New Feature:** "Saved Meal Plans" to be added.
  * **New Feature:** "Private Food" to be added.

### **3. Scenario Planning (Mobile vs. Web)**
The team split into two groups to define scenarios.
* **Mobile Scenario Focus:** Emphasize **Private Food** and **Nutrition Tracking**.
* **Drafted Scenario:**
  * **Context:** A user has a Vitamin C deficiency and wants to eat a pie.
  * **Action:** They check the app for "Apple Pie," but it lacks Vitamin C. They decide to make an "Orange Pie" instead.
  * **Resolution:** "Orange Pie" is not in the system, so the user adds it as a **Private Food** item.
* **Persona Idea:** A Professional Sumo Wrestler whose chefs use the app to create and track private food items specific to his rigorous diet.

---
## 📝 **Task Distribution**

| Section / Task | Details | Assignee |
| :--- | :--- | :--- |
| **Nutrition Score Logic** | Update calculation to include water intake ratio. | **Berk** |
| **Food Comparison Visuals** | Implement Micronutrient Spider Web Chart on Frontend. | **Frontend Team** |
| **Food Catalog Data** | Write migration to include allergen information. | **Backend Team** |
| **Meal Planner UX** | Improve "Planned" to "Eaten" workflow (smoother integration). | **Arda + Team** |
| **Mobile Features** | Implement Saved Meal Plans and Private Food entry. | **Mobile Team** |