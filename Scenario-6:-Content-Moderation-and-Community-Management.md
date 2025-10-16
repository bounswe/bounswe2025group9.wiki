# **Requirement Scenario: Content Moderation and Community Management**

## **Actor**  
**Community Moderator:** Vildan (A trusted community member responsible for reviewing and moderating content on the platform)

## **User Persona**  
- **Name:** Vildan  
- **Situation:** Vildan is an experienced food industry professional and an active member of the platform. They have been assigned Community Moderator privileges to ensure that all food item submissions, profession tags, and user interactions adhere to the platform's guidelines. Vildan needs an efficient way to review, approve, or take action on reported content.  
- **Goal:** Vildan wants to manage food item approvals, verify professional credentials, review reported posts or users, and take appropriate actions to maintain a safe and trustworthy community.  

## **Preconditions**  
1. Vildan has a registered account on the **Affordable & Healthy Eating Hub** platform. *(Requirement 1.7.2)*
2. Vildan has been assigned the "Community Moderator" role with appropriate privileges as defined in the Glossary. *(Requirement 1.8.1, 1.8.2)*
3. Users have submitted new food items, uploaded profession certificates, and reported posts that require moderation.
4. The moderation dashboard is accessible to Community Moderators. *(Requirement 1.8.6)*

## **Main Flow**  
1. Vildan **logs into the platform** using their moderator credentials. *(Requirement 1.7.2)*  
2. Vildan **accesses the moderation dashboard** to view pending moderation tasks. *(Requirement 1.8.6)*  
3. Vildan **reviews the list of newly submitted food items** proposed by users. *(Requirement 1.8.4)*  
4. Vildan **examines a food item proposal** for "quinoa flour" including its mandatory fields (name, category, macronutrients) and optional micronutrient data. *(Requirement 1.1.2.1, 1.1.2.2)*
5. Vildan **verifies the nutritional data** against reliable sources and **approves the submission**. *(Requirement 1.8.4)*  
6. The system **calculates and displays the nutrition score** for the newly approved food item. *(Requirement 1.1.3)*
7. Vildan **reviews another food item submission** with incomplete or inaccurate data and **rejects it** with feedback to the user.  
8. Vildan **navigates to the profession tag verification section** of the dashboard.  
9. Vildan **reviews users' profession tags and uploaded certificates**, including a dietitian certificate from user "Ece". *(Requirement 1.8.5)*  
10. Vildan **verifies the authenticity** of Ece's university diploma and professional credentials. *(Requirement 1.8.5)*  
11. Vildan **approves the profession tag**, removing the "Unverified" badge from Ece's profile. *(Requirement 1.2.9, 1.8.5)*
12. Vildan **checks the reported posts and users section** in the dashboard. *(Requirement 1.8.6)*  
13. Vildan **views detailed information** about a reported post, including:
    - Report reason: "Spam - Irrelevant promotional content"
    - Reporting user details
    - Timestamp of the report
    *(Requirement 1.8.7)*
14. Vildan **reviews the flagged post** and determines it violates community guidelines by promoting unrelated products.  
15. Vildan **removes the post** from the forum. *(Requirement 1.8.8.a)*  
16. Vildan **issues a warning** to the user who posted the irrelevant content. *(Requirement 1.8.8.b)*  
17. The system **records the warning** in the user's account, visible to the user. *(Requirement 1.2.12)*
18. The system **logs the moderation action** with timestamp, moderator ID, and action details. *(Requirement 1.8.9, 2.4.12)*
19. A few days later, Vildan **sees that the same user has posted another spam post**, despite the previous warning. *(Requirement 1.8.6)*
20. Vildan **reviews the user's moderation history** showing the previous warning. *(Requirement 1.8.9)*
21. Vildan **decides to ban the user** for repeated violations of community guidelines. *(Requirement 1.8.8.c)*  
22. The system **records the ban** with rationale, visible to the banned user. *(Requirement 1.2.12)*
23. The system **logs the ban action** in the moderation history for future reference. *(Requirement 1.8.9, 2.4.12)*
24. Vildan **reviews an appeal** submitted by another user who contested an automated flag on their post. *(Requirement 1.8.14)*
25. Vildan **evaluates the appeal** with consideration for inclusivity and diverse perspectives. *(Requirement 1.8.16)*
26. Vildan **overrides the automated flag** by approving the content, determining it was incorrectly flagged. *(Requirement 1.8.14)*
27. The system **updates the appeal status** to "Accepted" with Vildan's rationale, visible in the user's account. *(Requirement 1.8.13)*
28. All moderation actions are **completed within 48 hours** of report submission. *(Requirement 2.1.4)*

## **Outcome**  
- Vildan has successfully **approved valid food item submissions** with accurate nutritional data, expanding the platform's database.
- Vildan has **rejected incomplete or inaccurate food submissions**, maintaining data quality.
- Vildan has **verified and approved profession tags and certificates**, establishing trust in professional credentials. *(Requirement 1.8.5)*
- Vildan has **reviewed reported posts and users**, ensuring community guidelines are upheld through fair and transparent processes. *(Requirement 1.8.15)*
- Vildan has **removed an irrelevant post** and **issued a warning** to the violating user, enforcing community standards.
- After repeated violations, Vildan has **banned the user** to maintain platform integrity and protect the community.
- Vildan has **processed user appeals** with consideration for inclusivity and diverse perspectives. *(Requirement 1.8.16)*
- The system **maintains a complete record** of all moderation actions including timestamps, moderator IDs, and action details for accountability. *(Requirement 1.8.9, 2.4.12)*
- Users can **view warnings, post removals, and bans** issued to their accounts with clear rationales. *(Requirement 1.2.12)*
- All moderation resolutions were **completed within the 48-hour SLA**, ensuring timely community management. *(Requirement 2.1.4)*
- The platform's **content quality and community safety** have been maintained through effective moderation.

## **Mockups**  
![use-case-7-moderation-dashboard](https://github.com/user-attachments/assets/fff45716-a841-4383-931c-f22a195594e0)
![use-case-7-food-item-review](https://github.com/user-attachments/assets/df16429a-d3f6-4749-bae4-c0351cd64ffe)
![use-case-7-certificate-verification](https://github.com/user-attachments/assets/57ebaa38-840b-417d-ae81-a1df1fbc3f17)
![use-case-7-report-review](https://github.com/user-attachments/assets/97ac84d4-b258-41cf-a438-61a87b955d9f)
![use-case-7-moderation-history](https://github.com/user-attachments/assets/97bf7759-fd5b-44dd-84b1-6c9b7a6408cd)