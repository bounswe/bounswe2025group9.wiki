November 4 Lab Notes
Goals and Objectives for MVP:
* We might keep the minor updates for the last milestone.
* We should handle the Market API for MVP, to show the prices of the food items in the app.
* Report system(Moderation Part) should also will be implemented for MVP.
* Private food items also will be implemented to let the users create their own food items for their own usage.
* Allergen tags should be included.
* For the filtering for user’s preferences (e.g halal+vegan+gluten-free etc.) we will implement a system that the user will filter the foods/recipes according to their combination of the preferences. No need to adjust several filters everytime. This auto-filter feature will be enabled/disabled by the user, in case that they will search some other foods, even though it does not aligns with their preferences. (The reason here to make the user be able to search food/recipe for someone else from their own account.)

IMPLEMENTATION PLAN:
* Budget will be one of the most important critical points.
* We will assign someone to track the opened issues, to ensure progress. That person also will summarize the progresses across the all issues. They will check the status board every two days, and poke the ones that not active enough.

LESSONS LEARNED & MITIGATION:
* We should add tests for the new implementation, especially for the frontend/mobile. Selenium is suggested, we will discuss and consider it. Also we should add a documentation for the tests.
* We need to ensure not merging a PR without tests(unit test for backend, test documentation for frontend).
* We will add a part about how nutrition score is calculated, as it asked in the last milestone.
* We will redistribute the issues to mitigate/address the remaining problems.
