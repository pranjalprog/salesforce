# Salesforce record access: top 100 questions and answers

These 100 questions cover Admin Session 8, Record Access & Security Design, using the Amazon-style store objects: `Store_Order__c`, `Order_Item__c`, `Product_Catalog__c` and `Delivery_Partner__c`. Questions 91–100 answer the Security Scenario Workbook; test each one in your org before you record a verified result.

## Contents

- [Record access fundamentals](#record-access-fundamentals) (Q1–Q12)
- [Organization-wide defaults (OWD)](#organization-wide-defaults-owd) (Q13–Q27)
- [Role hierarchy](#role-hierarchy) (Q28–Q39)
- [Sharing rules](#sharing-rules) (Q40–Q54)
- [Manual sharing, teams and queues](#manual-sharing-teams-and-queues) (Q55–Q67)
- [Restriction rules](#restriction-rules) (Q68–Q78)
- [Master-detail and Controlled by Parent](#master-detail-and-controlled-by-parent) (Q79–Q84)
- [Troubleshooting](#troubleshooting) (Q85–Q90)
- [Security scenarios from the workbook](#security-scenarios-from-the-workbook) (Q91–Q100)
- [Sources](#sources)

## Record access fundamentals

### Q1. What is record-level security in Salesforce?

It decides which individual records a user can open or edit. For example, it decides which Store Orders a fulfilment employee can see.

### Q2. How do object-level, field-level and record-level security differ?

Object permissions decide what a user can do with an object. Field-level security decides which fields they see or edit. Record access decides which records those permissions apply to.

### Q3. Can sharing give a user more than their object permission?

No. If a user has only Read on `Store_Order__c`, a Read/Write share still does not let them edit.

### Q4. Name the main record access tools, from baseline to exception.

Organization-wide defaults set the baseline. The role hierarchy, sharing rules, teams and manual sharing open access. Restriction rules narrow it.

### Q5. Which record access tool reduces access instead of opening it?

Restriction rules. The role hierarchy, sharing rules, teams and manual shares only add access.

### Q6. If a user gets Read from one share and Read/Write from another, which applies?

The most permissive one, Read/Write, as long as their object permission includes Edit.

### Q7. What access does a record owner have?

Full access: view, edit, delete, transfer and share. Each action still needs the matching object permission.

### Q8. What are the common record access levels?

Read Only lets a user view. Read/Write lets them view and edit. Full Access also covers delete, transfer and share.

### Q9. Does Read/Write sharing let a user delete the record?

No. Deleting needs Full Access to the record plus the Delete object permission.

### Q10. What do View All and Modify All on an object do?

View All lets a user see every record of that object regardless of sharing. Modify All lets them view, edit, delete, transfer and share every record of it.

### Q11. How do View All Data and Modify All Data differ from those?

They apply across all objects in the org, not just one. Keep them for administrators and similar trusted users.

### Q12. What is the principle of least privilege here?

Give each user only the records their job needs. In our store, Customer Support sees Shipped and Delivered orders, not all orders.

## Organization-wide defaults (OWD)

### Q13. What does OWD control?

The baseline access users have to records they do not own.

### Q14. Where do you set OWD?

Setup → Sharing Settings.

### Q15. Why start with the most restrictive OWD the business needs?

Sharing rules can open access but cannot remove it. If one group must not see some records, the baseline has to be restrictive enough to hide them.

### Q16. What does Private mean?

Only the owner, and users who gain access through the hierarchy, sharing or broad permissions, can see the record.

### Q17. What does Public Read Only mean?

Everyone with Read on the object can view all its records. Only the owner, or users given edit access another way, can edit.

### Q18. What does Public Read/Write mean?

Everyone with the object permissions can view and edit all records.

### Q19. What does Public Read/Write/Transfer add, and where is it available?

It also lets users change the record owner. It is available for Leads and Cases.

### Q20. What does Controlled by Parent mean?

The child record takes its access from the parent. `Order_Item__c` uses it as a master-detail child.

### Q21. Which OWD suits `Store_Order__c`, and why?

Private. Fulfilment employees should not automatically see each other’s orders, and sharing rules can open exactly what is needed.

### Q22. Which OWD suits `Product_Catalog__c`, and why?

Public Read Only. Most staff need to view products, while Catalog Managers maintain them.

### Q23. With `Product_Catalog__c` on Public Read Only, can a Catalog Manager edit a product someone else owns?

Not by Edit permission alone. They also need record access, such as a Read/Write sharing rule, a higher role than the owner, or Modify All on the object.

### Q24. Why is Case set to Private in this design?

Customer issues can be sensitive. Access starts with the owner, then opens to authorised support users.

### Q25. What is external OWD?

A separate baseline for external users, such as customers or delivery partners in a portal.

### Q26. Can external OWD be more open than internal OWD?

No. It must be the same or more restrictive.

### Q27. What should you do before and after changing OWD?

Record the current values and plan for low-usage hours, because Salesforce may recalculate sharing across many records. Wait for recalculation to finish, then test as affected users.

## Role hierarchy

### Q28. What is a role hierarchy?

A structure that gives users access to records owned by, or shared with, users in roles below them.

### Q29. Is it the same as the company’s organisation chart?

No. It should reflect who needs to see whose records, which is often simpler than the HR chart.

### Q30. How does a role differ from a profile?

A role affects which records a user can see. A profile, with permission sets, affects what they can do with objects and fields.

### Q31. What does Grant Access Using Hierarchies do?

It gives users higher in the hierarchy the access held by users below them.

### Q32. Can you switch it off?

Yes for custom objects, in Sharing Settings. For standard objects it is always on.

### Q33. When would you switch it off?

When managers should not automatically see the records. An example is a confidential custom object for staff complaints.

### Q34. An Operations Manager is above a fulfilment employee. What does the manager inherit?

Access to the Store Orders the employee owns, and those shared with the employee. The manager still needs Read or Edit on the object.

### Q35. Do two users in the same role see each other’s records?

Not automatically. With a Private OWD they need a sharing rule or another share.

### Q36. Do users lower in the hierarchy see their manager’s records?

No. Access flows upward only.

### Q37. What hierarchy suits our store?

Store Operations Manager at the top, then Fulfilment Team Lead, then Fulfilment Executives. Keep Catalog Manager, Customer Support and Finance as separate branches.

### Q38. Why keep Finance and Customer Support outside the fulfilment branch?

They should not inherit every fulfilment order. Sharing rules can give them only the records and access level they need.

### Q39. Why keep the hierarchy flat?

Extra levels make access harder to explain and add work when Salesforce recalculates sharing.

## Sharing rules

### Q40. What is a sharing rule?

An automatic exception to OWD that opens a set of records to a set of users.

### Q41. When are sharing rules useful?

When OWD is Private or Public Read Only. With Public Read/Write there is nothing left for them to open.

### Q42. What are the two main types?

Owner-based rules share records by who owns them. Criteria-based rules share records by their field values.

### Q43. Give an owner-based example.

Orders owned by the North Fulfilment Team are shared Read Only with the Operations Manager.

### Q44. Give a criteria-based example.

Store Orders where `Order_Status__c` is Shipped or Delivered are shared Read Only with `ECOM_Customer_Support`.

### Q45. When is criteria-based the better choice?

When access depends on the record’s data, not its owner. Support needs shipped orders whoever owns them.

### Q46. Who can a sharing rule share records with?

Public groups, roles, and roles and subordinates. Some orgs also offer other targets, such as territories.

### Q47. Can a sharing rule target one named user?

Not directly. Put the user in a public group and share with the group.

### Q48. Assignment 8A shares Executive A’s orders with Executive B. How do you build that?

Give each executive a separate role or a one-person public group. Then create one Read Only owner-based rule in each direction.

### Q49. What access levels can a sharing rule grant?

Read Only or Read/Write.

### Q50. Can you use a formula field as sharing rule criteria?

No. Use a supported stored field, such as a picklist, checkbox, text, number or date.

### Q51. How do you share orders that are Shipped or Delivered in one rule?

Set Order Status equals Shipped,Delivered. Commas between values work as OR. You can also use two criteria rows with OR filter logic.

### Q52. If `Store_Order__c` is Public Read/Write, can a sharing rule make some orders private?

No. Sharing rules never remove access. Change OWD to Private, then open what is needed.

### Q53. The Operations Manager is already above both executives. Is a rule sharing their orders with the manager needed?

Usually not, because the hierarchy already gives access. It matters if Grant Access Using Hierarchies is off or the manager sits in another branch.

### Q54. How many sharing rules can an object have?

Up to 300 in total, including up to 50 criteria-based rules. Check current limits for your org.

## Manual sharing, teams and queues

### Q55. What is manual sharing?

Sharing one individual record with a user, group or role by using the Sharing button.

### Q56. Who can manually share a record?

The owner, users above the owner in the hierarchy, and users with Modify All on the object or Modify All Data.

### Q57. When is manual sharing the right choice?

For one-off exceptions, such as sharing one delayed order with a support supervisor. For a repeating pattern, use a sharing rule.

### Q58. What happens to manual shares when the owner changes?

They are removed. Retest access after the transfer and share again if needed.

### Q59. Why might the Sharing button be missing?

Common reasons are a Public Read/Write OWD, a button left off the page layout, or a user without the right to share the record.

### Q60. Can a detail record such as an Order Item be shared manually?

No. It has no sharing of its own, so share the parent Store Order.

### Q61. What are record teams?

Named groups of people working on one record, each with a set access level.

### Q62. Which standard objects support teams?

Account, Opportunity and Case.

### Q63. Can `Store_Order__c` have a team like a Case Team?

No, there is no built-in team feature for custom objects. Use sharing rules, public groups, manual sharing or Apex managed sharing.

### Q64. What is a public group?

A reusable set of users, roles or other groups. Sharing rules and manual shares can target it.

### Q65. What is a queue, and how does it differ from a public group?

A queue can own records until someone takes them. A public group cannot own records and is only used to grant access.

### Q66. Can a queue own Store Orders?

Yes, if `Store_Order__c` is added to the queue’s supported objects. Custom objects can be queue-owned unless they are the detail side of a master-detail relationship.

### Q67. Who can see an order owned by the `ECOM_Unassigned_Orders` queue when OWD is Private?

Queue members and users above them in the hierarchy, plus anyone given access by sharing or broad permissions.

## Restriction rules

### Q68. What is a restriction rule?

A rule that limits selected users to records matching a filter, even when other sharing would show them more.

### Q69. What two things does a restriction rule define?

Which users it applies to, and which records those users are allowed to see.

### Q70. How does it differ from a sharing rule?

A sharing rule adds access. A restriction rule filters the access a user already has and never grants any.

### Q71. When does Salesforce apply it?

After OWD, the hierarchy, sharing rules and other sharing have been worked out.

### Q72. Give an e-commerce example.

Users whose Department is East see only Store Orders where `Delivery_Zone__c` is East.

### Q73. Which objects support restriction rules?

Custom objects, external objects, contracts, events, quotes, tasks, time sheets and time sheet entries.

### Q74. Can you create one on Account or Case?

No, neither is on the supported list. Design their access with OWD and sharing.

### Q75. How many active restriction rules can one object have?

Two in Enterprise and Developer Editions, and five in Performance and Unlimited Editions.

### Q76. What happens if two active rules apply to the same user?

Only one is observed. Design the rules so that each user matches only one.

### Q77. Do restriction rules affect users with View All or Modify All?

No. Users with View All, Modify All, View All Data or Modify All Data bypass them.

### Q78. What are the main filter limits, and where do the rules apply?

Filters support only the equals operator, with no AND, OR or formulas. The rules apply in list views, lookups, related lists, reports, search, SOQL and SOSL.

## Master-detail and Controlled by Parent

### Q79. Does a detail record have its own owner?

No. It has no Owner field of its own and takes its access from its master.

### Q80. What determines who can see an Order Item in our model?

Access to its primary master, `Store_Order__c`, plus Read on `Order_Item__c`. Because it has two masters, the user also needs Read access to the second master record.

### Q81. What makes a master the primary one, and what does it affect?

It is the first master-detail relationship created on the object. The detail takes its ownership and page look from it.

### Q82. Can you create a sharing rule on `Order_Item__c`?

No. Share the parent Store Order, and access to its items follows.

### Q83. A user can edit the Store Order but not add Order Items. What should you check?

Check Create permission on `Order_Item__c` first. Then check access to the second master and the Sharing Setting on each master-detail field.

### Q84. What does the Sharing Setting on a master-detail field do?

It sets the access a user needs on the master, Read Only or Read/Write, to create, edit or delete its detail records.

## Troubleshooting

### Q85. A user cannot see a record. What do you check, in order?

1. Is the user active and able to log in?
2. Do they have Read on the object?
3. What is the OWD, or the master’s access for a detail record?
4. Who owns the record, and is the owner below the user in the hierarchy?
5. Does a sharing rule, public group, queue or team give access?
6. Is there a manual share?
7. Is a restriction rule hiding it?

### Q86. The record opens but a field is missing. Where do you look?

Field-level security first, then the page layout. Record sharing is not the cause.

### Q87. How do you see why a user has access to a record?

Open the record’s Sharing window and choose View Sharing Hierarchy. It lists who has access and the reason.

### Q88. How do you confirm what the user actually sees?

Use Login As, where your org allows it, and open the same record, list view and report.

### Q89. Why not fix one missing record by granting View All?

It exposes every record of that object and bypasses restriction rules. Find the missing layer and use the smallest change, such as a manual share.

### Q90. A sharing rule looks correct, but the user still cannot see the record. What are likely causes?

The user may lack object Read or not belong to the target group. The record may not match the criteria, recalculation may still be running, or a restriction rule may apply.

## Security scenarios from the workbook

These follow the workbook’s order, scenarios 1–10, and assume the Assignment 8A setup with `Store_Order__c` set to Private.

### Q91. Can Fulfilment Executive A see a Store Order owned by Executive B?

Yes, once the Assignment 8A owner-based rule shares B’s orders with A. Without it, no. Layers: object Read, OWD, sharing rule.

### Q92. Can the Operations Manager edit an order owned by Executive A?

Yes, if the manager has Edit on `Store_Order__c` and Grant Access Using Hierarchies is on. Layers: object Edit, role hierarchy.

### Q93. Can Finance edit Order Status with only Read on `Store_Order__c`?

No. Object permission is the ceiling, whatever the sharing. Layer: object permission.

### Q94. Can Customer Support see a Shipped order shared by a criteria-based rule?

Yes, if the user is in the target group, has object Read and is not blocked by a restriction rule. Layers: object Read, OWD, sharing rule.

### Q95. Can Customer Support edit an order shared Read Only?

No, unless another route such as ownership, the hierarchy or a Read/Write share gives edit access. Layers: sharing level, object Edit.

### Q96. Can a user see Order Items when they cannot access the parent Store Order?

No. Access is controlled by the parent. Layer: the master-detail relationship.

### Q97. An order is manually shared Read/Write with a user who has only Read on the object. Can they edit it?

No. They can only view it until they also have Edit on the object. Layers: object permission, manual share.

### Q98. An order changes from Shipped to Placed. What happens to support access?

The order no longer matches the criteria, so the access from that rule is removed. Support keeps access only through another route, such as a manual share. Layer: criteria-based rule.

### Q99. The owner of an order changes. What should you check about its manual shares?

Check whether they were removed, which is the expected result. Share again if still needed, and confirm which owner-based rules now apply. Layers: ownership, manual share, sharing rules.

### Q100. A restriction rule excludes a delivery zone. Can a normal sharing rule make that record visible to the restricted user?

No. The restriction rule filters after sharing is applied. Only changing the rule, or a broad permission such as View All, would show it. Layer: restriction rule.

## Sources

Most answers come from the Admin Session 8 notes and general Salesforce knowledge. These pages were used to check specific points:

- [Salesforce: Restriction Rules](https://developer.salesforce.com/docs/atlas.en-us.restriction_rules.meta/restriction_rules/restriction_rules_about.htm) for Q71, Q73–76 and Q78
- [Salesforce: Understanding Sharing](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_bulk_sharing_understanding.htm) for Q6, Q32, Q56, Q58 and Q66
- [Salesforce Ben: sharing rule tips](https://www.salesforceben.com/tips-for-planning-and-creating-salesforce-sharing-rules/) for Q46, Q54 and Q98
- [Trusted Institute: junction objects](https://trustedinstitute.com/concept/salesforce-advanced-administrator/advanced-objects-and-applications/junction-objects-and-many-to-many-relationships/) for Q80 and Q82–84
