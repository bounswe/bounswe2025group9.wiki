# 🧾 Meeting Notes

📅 **Date**: 2025-10-17  
📍 **Location**: Online Meeting  
⏰ **Time**: 17:00  
⏳ **Duration**: 60 Minutes  

---

## 👥 **Participants**
| Member | Participated |
| :--- | :---: |
| Yusuf AKIN |  |
| Nuri BAŞAR | |
| Berkay BİLEN |  |
| Fatih Furkan BİLSEL |  |
| Mete DAMAR | ✅ |
| Berk GÖKTAŞ |  |
| Hasancan KELEŞ |  |
| Onur KÜÇÜK | ✅ |
| Arda SAYGAN |  |
| Yusuf Anıl YAZICI | |
| Osman Selim YÜKSEL | ✅ |

---

## 📋 **Agenda**
- [x] Review of application performance on Android and iOS  
- [x] Discussion on homepage UI issues  
- [x] Food catalog functionality and sorting  
- [x] Forum page and post creation  
- [x] Meal plan feature design and integration  
- [x] Profile page design

---

## 🗣️ **Discussion Summary**

### ✅ Application Deployment
- Successfully run on both Android and iOS.  
- The pull request was closed and merged.

### 🏠 Homepage
- The bottom section (green area with contact info) is missing.  
- Colors are customizable and functioning as expected.

### 🍽️ Food Catalog
- **Problem:** Sorted version is broken — A–Z scrolling throws an error.  
- **Solution:** Retrieve food items directly from the sorted database.  
- Sort options are missing.  
- Price tag is unnecessary and should be removed.  
- Tag filters are broken — fix or remove since it’s missing in the web version.  
- Scrolling issue continues.  
- Invalid page retry fix partially works — root issue lies in the **search bar**.

### 💬 Forum Page
- Includes “Dietary Tips” and “Nutrition Tips” categories.  
- Verify scrolling functionality when there are multiple pages of posts.  
- Recipe creation: fetch ingredient suggestions dynamically via search bar.

### 🧩 Meal Plan Feature
- Implement post creation using the approved frontend design.

### 👤 Profile Page
- Build according to the finalized frontend design.

---

## 📝 **Action Steps**
| Action | Assignee | Deadline |
| :--- | :--- | :--- |
| Debug and repair food catalog sorting and scrolling | **Mete DAMAR** | 2025-10-21 |
| Remove price tag and review tag filtering functionality | **Mete DAMAR** | 2025-10-21 |
| Implement meal plan posting feature | **Onur KÜÇÜK** | 2025-10-21 |
| Create profile page according to frontend design | **Osman Selim YÜKSEL** | 2025-10-21 |

---
