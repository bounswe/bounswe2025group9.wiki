## Göktaş, Berk

**Responsibilities:**
I acted as a core Frontend Developer with a focus on two primary modules: the Social Network / Forum ecosystem and the Food/Nutrition Catalog. My responsibilities involved building the interactive user feed and follow mechanisms for the frontend, implementing proposal forms for detailed food proposals (including micronutrients), and visualizing the application's core feature—the Nutrition Score. I was also responsible for maintaining frontend code quality through urgent bug fixes and documenting the mathematical logic behind our scoring algorithms in the app.

**Main contributions:**
Between CM1 and CM2, I focused on transforming the application from a static tracker into a social platform. I implemented the **User Feed** and **Follow/Unfollow** features, allowing users to interact with the community. On the nutrition side, I enhanced the **Food Proposal** flow to support granular micronutrient data, ensuring our database grows with high-quality entries. I also developed the **Nutrition Score UI**, creating a toggleable view for "Serving Size" vs. "100g" to improve user context. Additionally, I addressed critical technical debt by fixing duplicate imports, resolving urgent privacy issues regarding user profile data and fixing a mistake where the button feature was accidentally removed.

**Significant issues:**

**Code-related:**
* **[#592](https://github.com/bounswe/bounswe2025group9/issues/592) & [#628](https://github.com/bounswe/bounswe2025group9/issues/628) Social (Forum + Profile): User Feed and Forum Follow Frontend Implementation**
    I implemented the frontend logic to fetch and render user activities, effectively creating the main social hub of the application.
* **[#549]** [Explain nutrition score calculation logic](https://github.com/bounswe/bounswe2025group9/issues/549)
    I implemented the dynamic UI that calculates and displays the nutrition score, allowing users to toggle between standard serving sizes and normalized 100g views.
* **[#596]** [Implement Nutrition Help Button (Frontend)](https://github.com/bounswe/bounswe2025group9/issues/596)
    I implemented the button that calculates and displays the macronutrient values considering the foods consumed in the nutrition tracker, allowing users to check the limits of their macronutrients and get warnings if they exceed their goal or daily maximum.

**Non-code-related:**
* **[#745](https://github.com/bounswe/bounswe2025group9/issues/745) Writing Milestone 2 Report - Summary of the Customer Feedback and Reflections**
    I authored the technical documentation detailing the feedbacks and resulting reflections.
* **[#746](https://github.com/bounswe/bounswe2025group9/issues/745) Creating mock posts and arranging nutrition values for the demo**
    I generated and structured mock data to populate the forum and feed, ensuring the social features were demonstrable during the milestone presentation. I also selected specific foods to add to the nutrition tracker to demonstrate our new warning system in the demo.

**Pull requests that you have created, merged, or reviewed:**
* Created **[#724](https://github.com/bounswe/bounswe2025group9/pull/724)** readded removed micronutrient buttons (Bug fix) 
* Created **[#722](https://github.com/bounswe/bounswe2025group9/pull/722)** fixed duplicate imports (Maintenance and Bug fix)
* Created **[#703](https://github.com/bounswe/bounswe2025group9/pull/703)** fix: removed email info from profile (Privacy/Urgent)
* Created **[#698](https://github.com/bounswe/bounswe2025group9/pull/698)** feat: add micronutrient to food proposal (Feature)
* Created **[#691](https://github.com/bounswe/bounswe2025group9/pull/691)** Feat: 596/micronutrients help button (Feature)
* Created **[#654](https://github.com/bounswe/bounswe2025group9/pull/654)** Feat/592/frontend user feed (Feature)
* Created **[#651](https://github.com/bounswe/bounswe2025group9/pull/651)** Follow/unfollow feature for web frontend (Feature)
* Created **[#639](https://github.com/bounswe/bounswe2025group9/pull/639)** Display Nutrition Score for Serving Size & 100g(Feature)
* Created **[#553](https://github.com/bounswe/bounswe2025group9/pull/553)** feat/Nutrition Score UI changes
* Reviewed and Merged **[#674](https://github.com/bounswe/bounswe2025group9/pull/674)** [fix: fix local timing issues in nutrition tracking](https://github.com/bounswe/bounswe2025group9/pull/674)
* Reviewed and Merged **[#671](https://github.com/bounswe/bounswe2025group9/pull/671)** [Fix/edit log error](https://github.com/bounswe/bounswe2025group9/pull/671)
* Reviewed and Merged **[#717](https://github.com/bounswe/bounswe2025group9/pull/717)** [feat: beautify user page](https://github.com/bounswe/bounswe2025group9/pull/717)
* Reviewed and Merged **[#669](https://github.com/bounswe/bounswe2025group9/pull/669)** [fix: fix food log rounding issue](https://github.com/bounswe/bounswe2025group9/pull/669)
* Reviewed **[#655](https://github.com/bounswe/bounswe2025group9/pull/655)** [Feat/add micronutrients in food catalog](https://github.com/bounswe/bounswe2025group9/pull/655)

**Conflict Resolution:**
I experienced minor conflicts regarding duplicate imports in the utility files, which led to build warnings (addressed in **PR #722**). This was caused by concurrent merges of new features that utilized similar libraries. Additionally, during a merge of the UI beautification branch, specific micronutrient selection buttons were accidentally overwritten/removed; I detected this regression and resolved it by restoring the missing components in **PR #724**.

**Additional information:**
I performed a comprehensive review of the features we have, and reflected on the feedback given from the CM2 through commenting on our action steps and generating new feature ideas that are approved by Suzan Hoca.