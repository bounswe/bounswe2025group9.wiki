Demos:
- moderation (1.8)
- nutrition tracking (1.9)
- price & micro nutrititients
- follow, badge, user feed (social)

Demo data strategy

    1. Goals & Principles  
        • Validate the core MVP features: user sign-up, food search, food logging, budgeting, and nutritional tracking  
        • Use data aligned with your target personas: users with limited budget, health-conscious users, users with dietary restrictions  
        • Include “realistic but not production-scale” volume: enough entries to demonstrate filtering, search, and aggregation, but not so much that performance overshadows feature showcase  

    2. Data sources  
        • Synthetic users: create ~5–10 demo users (different profiles: student, working adult, family)  
        • Food data: use FatSecret API (or your existing food-database schema) to generate a realistic catalog — include common cheap staples, more expensive healthy items, and processed foods  
        • Meal logs: pre-populate each demo user with a few days’ worth of meals, budget vs. spend, nutrition metrics  
        • Budget data: create demo budgets (weekly / monthly), track how much they “spent” on food  

    3. Data population plan  
        • Write seed scripts (or Django fixtures) to load users, food items, budget entries, and logs into your demo environment  
        • Use meaningful names / realistic timestamps (e.g., “Alice, student, Berlin”, “Bob, working, Frankfurt”)  
        • Include edge cases: a user with zero budget, a user who goes over budget, a user only eating from cheap staples, a user eating “luxury” healthy items  

    4. Refresh strategy  
        • Reset the DB before each demo run (or nightly) using the seed scripts  
        • Maintain a “golden state” snapshot (dump + restore) so everyone demos from the same baseline  
        • Allow ad-hoc injection: during the demo, if you want to show a bug or a recovery flow, be able to manually insert or modify data  

Demo cases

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

Demo plan (presentation flow, key scenarios)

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

Status of software requirements compliance

    • List of MVP issues / user stories (from GitHub)  
        1. Issue #X: User signup / onboarding — Demonstrable: ✅  
        2. Issue #Y: Budget creation — Demonstrable: ✅  
        3. Issue #Z: Food search endpoint — Demonstrable: ✅  
        4. Issue #W: Meal logging — Demonstrable: ✅  
        5. Issue #V: Nutrition summary / dashboard — Demonstrable: ✅  
        6. Issue #U: Budget warning / overspend — Demonstrable: partially (if you have UI for warning)  
        …  
    • Risk areas:  
        • Data inconsistency (demo data might not reflect real-world oddities)  
        • Edge cases not fully implemented (e.g., deleting logs, adjusting budgets)  
        • Performance concerns if data grows  
