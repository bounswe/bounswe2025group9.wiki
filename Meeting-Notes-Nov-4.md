# 🧾 Meeting Notes

📅 **Date**: 2024-11-04

📍 **Location**: Lab Session

⏰ **Time**: 15:00 - 16.30

⏳ **Duration**: 90 mins

---

## 👥 **Participants**

| Member              | Participated |
| :------------------ | :----------: |
| Yusuf AKIN          |      ✅         |
| Nuri BAŞAR          |      ✅         |
| Berkay BİLEN        |        ✅       |
| Fatih Furkan BİLSEL | ✅              |
| Mete DAMAR          |    ✅           |
| Berk GÖKTAŞ         |       ✅        |
| Hasancan KELEŞ      |          ✅     |
| Onur KÜÇÜK          |✅               |
| Arda SAYGAN         |   ✅            |
| Yusuf Anıl YAZICI   |      ✅         |
| Osman Selim YÜKSEL  |         ✅      |

---

## 📋 **Agenda**

* Goals and objectives for MVP
* Implementation plan
* Lessons learned and mitigation

---

## 🗣️ **Discussion Summary**

### 🎯 Goals and Objectives for MVP

* We might keep the minor updates for the last milestone.
* We should handle the Market API for MVP, to show the prices of the food items in the app.
* Report system(Moderation Part) should also will be implemented for MVP.
* Private food items also will be implemented to let the users create their own food items for their own usage.
* Allergen tags should be included.
* For the filtering for user’s preferences (e.g halal+vegan+gluten-free etc.) we will implement a system that the user will filter the foods/recipes according to their combination of the preferences. No need to adjust several filters everytime. This auto-filter feature will be enabled/disabled by the user, in case that they will search some other foods, even though it does not aligns with their preferences. (The reason here to make the user be able to search food/recipe for someone else from their own account.)

### 🛠️ Implementation Plan

* Budget will be one of the most important critical points.
* We will assign someone to track the opened issues, to ensure progress. That person also will summarize the progresses across the all issues. They will check the status board every two days, and poke the ones that not active enough.

### 📚 Lessons Learned & Mitigation

* We should add tests for the new implementation, especially for the frontend/mobile. Selenium is suggested, we will discuss and consider it. Also we should add a documentation for the tests.
* We need to ensure not merging a PR without tests(unit test for backend, test documentation for frontend).
* We will add a part about how nutrition score is calculated, as it asked in the last milestone.
* We will redistribute the issues to mitigate/address the remaining problems.

---

## 📝 **Action Steps**

| Action                                                            | Issue | 
| :---------------------------------------------------------------- | :------- | 
| Assigned Nuri to track issues & summarize progress every two days | [#565](https://github.com/bounswe/bounswe2025group9/issues/565)       | 
| Add tests for new implementation and documentation for tests      | [#566](https://github.com/bounswe/bounswe2025group9/issues/566)        |
| Add nutrition score explanation                                   | [#549](https://github.com/bounswe/bounswe2025group9/issues/549)     | 


---
