# Top 100 Q&A: Record Access & Security Design

**For:** RAIP Dec'26, Admin Session 8 (Amazon E-Commerce use case)

> **About these questions:** RaptBot does not publish a question list, so these are practice questions, not leaked or confirmed ones. They are based on your session notes, common Salesforce Admin interview topics, and typical consulting situations.

**Tags:** 🟢 Basic · 🟡 Intermediate · 🔴 Advanced · 🎯 Scenario

## Contents

| Section | Questions |
|---|---|
| 1. Record access basics | 1–10 |
| 2. Organization-wide defaults | 11–24 |
| 3. Role hierarchy | 25–36 |
| 4. Sharing rules | 37–52 |
| 5. Manual sharing, teams and queues | 53–62 |
| 6. Restriction rules | 63–71 |
| 7. Master-detail access | 72–77 |
| 8. Troubleshooting and the 10 workbook scenarios | 78–91 |
| 9. Project scenarios | 92–100 |

## ⚠️ Read first: 6 gaps in the assignment design

| In the notes | The issue |
|---|---|
| Finance needs Read on order values, but Task 4 has no rule for Finance | Store Order is Private, so **Finance sees no orders**. Add a sharing rule for them. See Q46. |
| Rules 1 and 2 share "Executive A's orders with Executive B" | Sharing rules work with **roles and groups**, not single users. If both have the same role, one rule can cover both. See Q45. |
| Product is Public Read Only, and Catalog Manager maintains products | They could edit only products **they own**. Add a Read/Write sharing rule or make them the owner. See Q20. |
| Rule 4 shares orders with the Operations Manager | The role hierarchy already gives this, so the rule is **not needed** unless hierarchy access is turned off. See Q47. |
| Order Item follows only its primary master | It needs access to **both** masters. This works here because Product is Public Read Only. See Q74. |
| Manual share test with Customer Support | If the order is Shipped, the sharing rule already shows it. Use a **Placed** order so you can see the manual share working. See Q57. |

---

## 1. Record access basics

**Q1. 🟢 What is record-level access?**
It decides **which individual records** a user can see or edit, once they have permission to use the object.

**Q2. 🟢 What is the difference between object access and record access?**
Object access: "Can Riya use Store Orders at all?" Record access: "Can Riya open ORD-00001?"

**Q3. 🟢 Can sharing give more than object permission?**
No. A user with only Read on the object cannot edit a record, even if it is shared Read/Write. The user gets the **lower** of the two.

**Q4. 🟢 List the record access tools, from most restrictive baseline to more open.**
1. Organization-wide defaults (the baseline)
2. Role hierarchy
3. Sharing rules
4. Teams, queues and manual sharing

Restriction rules work the other way and narrow access.

**Q5. 🟢 Which tools can reduce record access?**
Only organization-wide defaults (by setting a strict baseline) and restriction rules. Hierarchy, sharing rules, teams and manual shares only open access.

**Q6. 🟢 What can a record's owner do?**
View, edit, transfer, share and delete it, as long as their object permissions allow it.

**Q7. 🟡 Is it true that every record has an owner?**
No. Detail records in a master-detail relationship have no owner of their own. Other records are owned by a user or a queue.

**Q8. 🟡 What ignores sharing completely?**
View All and Modify All on an object, and View All Data and Modify All Data for the whole org.

**Q9. 🟡 If two tools give different access to the same record, which applies?**
The **most open** one. If a rule gives Read Only and a manual share gives Read/Write, the user has Read/Write, up to their object permission.

**Q10. 🔴 How does Salesforce store sharing?**
Each private or read-only object has a **share table**, such as `Store_Order__Share`. Each row says who has access, what level, and why (owner, rule, manual). Detail objects have none, because they follow the parent.

---

## 2. Organization-wide defaults

**Q11. 🟢 What are organization-wide defaults (OWD)?**
The baseline access users have to records they do **not** own.

**Q12. 🟢 Explain the main settings.**

| Setting | Meaning |
|---|---|
| Private | Only the owner, people above them, and those it is shared with |
| Public Read Only | Everyone with object access can view |
| Public Read/Write | Everyone with object access can view and edit |
| Public Read/Write/Transfer | Also change owner (Leads and Cases) |
| Controlled by Parent | Follows the parent record |

**Q13. 🟢 Why start with the strictest setting the business needs?**
Because most other tools can only open access. If you start open, sharing rules cannot close it.

**Q14. 🟢 How do you choose the setting for an object?**
Ask: is there **any** user who should not see some records? If yes, Private. If all can see but not all can edit, Public Read Only. If all can edit, Public Read/Write.

**Q15. 🟢 Which settings would you choose for our store?**
Store Order: Private. Product Catalog: Public Read Only. Delivery Partner: Public Read Only. Case: Private. Order Item: Controlled by Parent.

**Q16. 🎯 Everyone may see orders, but Finance has one confidential type that only Finance should see. Which setting?**
Private, because at least one group must not see some records. Then share the normal orders with everyone by a criteria-based rule.

**Q17. 🎯 Store Order is Public Read/Write. Can you use a sharing rule to hide VIP orders?**
No. Sharing rules only open access. Change the setting to Private and share the rest, or use a restriction rule.

**Q18. 🎯 You changed Store Order from Public Read/Write to Private, and users say their orders vanished. What happened?**
They can now see only their own and shared orders. Plan it first: list who needs what, prepare roles and sharing rules, test in a sandbox, tell users, and change it at a quiet time.

**Q19. 🟡 Why is Order Item always Controlled by Parent?**
It is a detail record with no owner, so it cannot have its own sharing.

**Q20. 🎯 Products are Public Read Only. Neha, the Catalog Manager, has Edit on the object but cannot edit products loaded by the admin. Why?**
Public Read Only lets only the owner, or someone given edit access, make changes. The admin owns those products. Fix it with a sharing rule giving the Catalog Manager role Read/Write on them, or transfer ownership to her.

**Q21. 🟡 What is the difference between internal and external defaults?**
Internal applies to staff. External applies to portal and partner users. External can never be more open than internal.

**Q22. 🎯 The store plans a customer portal. What do you do about sharing?**
Set external defaults to Private for orders, cases and contacts. Then share only each customer's own records, using the portal's sharing tools. Test as a customer before launch.

**Q23. 🟡 How is Contact access usually set?**
Often Controlled by Parent, so it follows the Account. It can also be set separately, such as Private.

**Q24. 🎯 A user has Private access and owns nothing. What do they see in the Store Orders tab?**
The tab opens but the list is empty, unless records are shared with them or they are above an owner in the hierarchy.

---

## 3. Role hierarchy

**Q25. 🟢 What is the role hierarchy?**
A tree of roles. Users above can access records owned by, or shared with, users below them.

**Q26. 🟢 Is it the same as the company's organisation chart?**
No. It shows who needs to **see whose records**. Several job titles may share one role.

**Q27. 🟢 Aarav is above Riya. What can he do with her private orders?**
The same as Riya as the owner: view, edit and more, but only as far as his own object permissions allow.

**Q28. 🟢 Can Riya see Aarav's records because he is her manager?**
No. Access goes **up**, not down.

**Q29. 🎯 Riya and Rahul have the same role. Orders are Private. Can they see each other's orders?**
No. Having the same role does not share records. Use a sharing rule from the role to the same role.

**Q30. 🟡 What does "Grant Access Using Hierarchies" do?**
It lets managers get their team's records. You can turn it off for **custom objects** only. For standard objects it is always on.

**Q31. 🎯 HR keeps salary reviews in a custom object. Managers above HR must not see them. How?**
Set the object to Private and untick Grant Access Using Hierarchies. Then share it with an HR public group only.

**Q32. 🟡 When adding a public group, what does "Grant Access Using Hierarchies" on the **group** mean?**
It decides whether managers of the group's members also get records shared with the group. Turn it off for confidential groups.

**Q33. 🟡 What is the difference between the Manager field and the role hierarchy?**
The Manager field on a user is used for things like approvals and reporting lines. It does not give record access by itself. The role does.

**Q34. 🎯 A new user can log in but the team lead cannot see the user's records. Why?**
The user probably has no role, or is in the wrong branch. Roles are optional, so this is easy to miss.

**Q35. 🟡 Why keep the hierarchy flat?**
Fewer levels are easier to understand, and sharing recalculates faster when people move.

**Q36. 🎯 Finance needs to see all orders. Should you put Finance above Fulfilment in the hierarchy?**
No. Finance is not their manager, and it would also give Finance the team's other records, with owner-level access. Use a sharing rule giving Read Only on orders.

---

## 4. Sharing rules

**Q37. 🟢 What is a sharing rule?**
An automatic exception that opens records to a group of users.

**Q38. 🟢 What are the two main types?**
- **Owner-based:** depends on who owns the record.
- **Criteria-based:** depends on field values.

**Q39. 🟢 When do you use each?**
Owner-based: "Share the North team's orders with Operations." Criteria-based: "Share all Shipped orders with Support, whoever owns them."

**Q40. 🟢 With whom can you share?**
Public groups, roles, and roles and subordinates. To share with one person, put them in a public group.

**Q41. 🟢 What access can a rule give?**
Read Only or Read/Write.

**Q42. 🟡 When can you not create sharing rules for an object?**
When its default is already Public Read/Write, since there is nothing more to open, or when it is Controlled by Parent.

**Q43. 🎯 Write the rule that lets Support see Shipped or Delivered orders.**
Setup → Sharing Settings → Store Order Sharing Rules → New.
- Type: based on criteria
- Criteria: Order Status equals Shipped, or Order Status equals Delivered (use OR logic)
- Share with: public group `ECOM_Customer_Support`
- Access: Read Only

**Q44. 🎯 You added both conditions, but Support sees no orders. Why?**
The logic is probably AND. One order cannot be Shipped and Delivered together. Change it to OR.

**Q45. 🎯 Executives A and B must see each other's orders as Read Only. How do you build it?**
If both have the role Fulfilment Executive, create **one** owner-based rule: owned by role Fulfilment Executive, shared with role Fulfilment Executive, Read Only. If they have different roles, create two rules, one each way.

**Q46. 🎯 Finance must read all order values. Which rule do you create?**
Orders are Private, so create an owner-based rule: orders owned by the Fulfilment role, shared with the Finance role, Read Only. If other people or a queue can own orders, include them too, or use a public group containing all owners. Finance also needs object Read and field access.

**Q47. 🎯 Do you need a sharing rule for the Operations Manager to see the team's orders?**
No, if the manager is above them and Grant Access Using Hierarchies is on. An extra rule adds upkeep with no benefit. You need one only if the hierarchy does not cover them.

**Q48. 🟡 Can a criteria-based rule use a formula field?**
No. Use a stored field instead. A Flow can copy the formula's result into a normal field.

**Q49. 🎯 An order changes from Shipped to Cancelled. Can Support still see it?**
The rule no longer matches, so that access is removed automatically. If Support still needs cancelled orders, add that status to the rule.

**Q50. 🟡 How many sharing rules can an object have?**
Up to 300, including up to 50 criteria-based rules.

**Q51. 🎯 You created a rule, but users do not see the records yet. Why?**
Sharing may still be recalculating, which takes time with many records. Salesforce emails you when it finishes. Also check the group's members and object permissions.

**Q52. 🎯 Support can see Shipped orders but wants to add a delivery note. The rule is Read Only. What are the options?**
- Let them write the note on the **Case** instead. Often the best choice.
- Change the rule to Read/Write and give object Edit, with other fields read-only.
- Give them a screen Flow that updates only the note field.

---

## 5. Manual sharing, teams and queues

**Q53. 🟢 What is manual sharing?**
Sharing **one record** with a user, group or role, using the Sharing button.

**Q54. 🟢 Who can share a record manually?**
The owner, anyone above the owner in the hierarchy, and administrators.

**Q55. 🎯 The Sharing button is missing. Why?**
- The object is Public Read/Write or Controlled by Parent.
- The button is not on the layout or page.
- The user is not the owner, a manager above, or an admin.

**Q56. 🟡 What happens to manual shares when the owner changes?**
Traditionally they are **removed**, so test and share again. Some recent posts mention a setting to keep them on transfer, so look in Sharing Settings in your org.

**Q57. 🎯 How do you prove manual sharing works in the assignment?**
Choose an order with status **Placed**, because the support rule covers only Shipped and Delivered. Log in as Kabir and confirm he cannot see it. Share it, log in again and confirm he can. Then open the sharing hierarchy to see "Manual sharing" as the reason.

**Q58. 🎯 Riya manually shares 20 orders a day with Kabir. What do you suggest?**
Find the pattern and create a criteria-based sharing rule. Manual sharing is for rare exceptions.

**Q59. 🟢 What are Account, Opportunity and Case Teams?**
Named people who work together on one record, each with a set access level. They are available on those standard objects only, not on custom objects like Store Order.

**Q60. 🎯 The client wants a "team" on Store Order. What can you offer?**
Use manual sharing for rare cases, or a small custom object listing members, with a Flow or Apex that shares the order with them.

**Q61. 🟢 Who can see records owned by a queue?**
The queue's members and people above them in the hierarchy, plus anyone the defaults or rules allow.

**Q62. 🎯 Can you create an `ECOM_Unassigned_Orders` queue for Store Order?**
Yes. Store Order has its own owner, and queues support custom objects like this. Setup → Queues → New → add Store Order as a supported object → add members.

---

## 6. Restriction rules

**Q63. 🟢 What is a restriction rule?**
A rule that **narrows** what certain users can see, even if other sharing gave them access.

**Q64. 🟢 How is it different from a sharing rule?**

| | Sharing rule | Restriction rule |
|---|---|---|
| Effect | Opens access | Narrows access |
| Defines | Which records to share, and with whom | Which users it applies to, and which records they may see |
| Applied | Adds to defaults and hierarchy | Filters the result of all sharing |

**Q65. 🟡 Which objects support restriction rules?**
Custom objects, external objects, contracts, events, tasks, quotes, time sheets and time sheet entries. So `Store_Order__c` is supported. **Case is not.**

**Q66. 🎯 East fulfilment staff should see only East orders. Build the rule.**
Object Manager → Store Order → Restriction Rules → New.
- User criteria: Department equals East Fulfilment
- Record criteria: Delivery Zone equals East

**Q67. 🔴 A user should see East **and** North orders. Can one rule do it?**
Not directly. Restriction rules support only **equals**, with no OR. Add a field that groups zones, such as Region = "North-East", filled by a Flow, and use that in the rule.

**Q68. 🟡 How many active restriction rules can an object have?**
2 in Enterprise and Developer Editions, and 5 in Performance and Unlimited. Only one should apply to a given user on each object. If two match, only one is used.

**Q69. 🎯 Your restriction rule works for Riya but not for the admin. Is it broken?**
No. Users with View All or Modify All on the object, or View All Data or Modify All Data, are not affected.

**Q70. 🎯 A restriction rule lets Riya see only East orders. You then manually share a West order with her. Can she see it?**
No. The restriction rule filters after sharing.

**Q71. 🔴 What is the difference between a restriction rule and a scoping rule?**
A restriction rule **blocks** other records. A scoping rule only sets which records appear by **default**, and users can still find the others.

---

## 7. Master-detail access

**Q72. 🟢 Who owns an Order Item?**
Nobody directly. It takes its ownership from the Store Order, its primary master.

**Q73. 🟢 Can you share one Order Item with a user?**
No. Share the Store Order instead, and its items follow.

**Q74. 🔴 Order Item has two masters. What access does a user need to see it?**
Access to **both** the Store Order and the Product, plus Read on the Order Item object. In our model Product is Public Read Only, so in practice the Store Order decides.

**Q75. 🎯 The admin changes Product Catalog to Private. What might happen to Order Items?**
Users who cannot see a product also lose the order lines for it, even on their own orders. Check junction objects before tightening a master.

**Q76. 🔴 A user has Read Only on the order but can add Order Items. How is that possible?**
Each master-detail field has a sharing setting. **Read Only** means a user needs only Read on the master to create, edit or delete details. **Read/Write** means they need Edit on the master. Set Read/Write on Store Order to prevent this.

**Q77. 🎯 If you changed Store Order → Delivery Partner from lookup to master-detail, what would happen to sharing?**
Store Order would lose its owner, its sharing rules and queue, and would follow the Delivery Partner. The whole design in this session would break. This is another reason to keep it a lookup.

---

## 8. Troubleshooting and the 10 workbook scenarios

**Q78. 🟢 What steps do you follow for "Why can't this user see this record?"**
1. Is the user active and able to log in?
2. Do they have object Read?
3. What is the default? If it is a detail record, check its masters.
4. Who owns the record? Is the user above them?
5. Does a sharing rule, group, queue or team apply?
6. Is there a manual share?
7. Is a restriction rule hiding it?
8. Confirm with the sharing hierarchy and Login As.

**Q79. 🟢 Where do you see who can access a record, and why?**
On the record, open **Sharing Hierarchy**. It lists users with access and the reason.

**Q80. 🎯 The reverse problem: "Why **can** this user see this record?" What do you check?**
View All or Modify All permissions first, then public defaults, a role above the owner, sharing rules, group membership and manual shares.

**Q81. 🎯 A manager can see team records in a dashboard that a user cannot open. How?**
A dashboard runs as a set person, or as the viewer. If it runs as the admin, everyone sees totals from the **admin's** data. Use "The dashboard viewer" for sensitive data.

*Q82–Q91 follow the 10 scenarios in your workbook. The answers assume the assignment design. Make your own prediction first, then prove it with Login As.*

**Q82. 🎯 Scenario 1: Can Executive A see an order owned by Executive B?**
**With only Private defaults: No.** Same role does not share records. **After the Task 4 rule: Yes, Read Only.** Say which stage you mean.

**Q83. 🎯 Scenario 2: Can the Operations Manager edit an order owned by Executive A?**
**Yes**, if the manager is above A, Grant Access Using Hierarchies is on, and the manager has object **Edit**. Without Edit, they can only view.

**Q84. 🎯 Scenario 3: Can Finance edit Order Status with only Read on Store Order?**
**No.** Object permission stops it, whatever the sharing. Finance also needs a sharing rule just to see the order.

**Q85. 🎯 Scenario 4: Can Support see a Shipped order shared by a criteria-based rule?**
**Yes**, if the user is in the public group and has object Read. Layers: object permission, Private default, sharing rule.

**Q86. 🎯 Scenario 5: Can Support edit an order shared Read Only?**
**No**, unless something else gives more, such as owning it or a Read/Write share, and they also have object Edit.

**Q87. 🎯 Scenario 6: Can a user see Order Items without access to the parent order?**
**No.** Order Item is Controlled by Parent.

**Q88. 🎯 Scenario 7: An order is shared Read/Write with a user who has only Read on the object. Can they edit it?**
**No.** Sharing cannot go above object permission.

**Q89. 🎯 Scenario 8: An order goes from Shipped back to Placed. What happens to Support's access?**
**They lose it**, because the rule no longer matches. They keep access only through another route, such as a manual share.

**Q90. 🎯 Scenario 9: The owner changes. What do you check about manual shares?**
Whether they still exist, since a change of owner normally removes them. Share again if needed. The new owner's role also changes which managers and owner-based rules apply.

**Q91. 🎯 Scenario 10: A restriction rule excludes a zone. Can a sharing rule make those records visible to the user?**
**No.** Restriction rules are applied on top of sharing.

---

## 9. Project scenarios

*These are invented practice scenarios and do not describe RaptBot's real projects.*

**Q92. 🎯 Design full record access for our store in one table.**

| Team | Store Orders | How |
|---|---|---|
| Fulfilment Executive | Own: edit. Colleagues': read | Ownership and a sharing rule |
| Operations Manager | All team orders: edit | Role hierarchy |
| Customer Support | Shipped and Delivered: read | Criteria-based rule |
| Finance | All: read | Owner-based rule |
| Catalog Manager | None needed | Product access only |

**Q93. 🎯 A user cannot see one record, and a colleague gives them View All to close the ticket. What is wrong with that?**
It opens every record of that object, breaks least privilege, bypasses restriction rules and hides the real cause. Remove it, follow the Q78 steps and fix the actual gap.

**Q94. 🎯 A hospital client: doctors see only their patients, department heads see their department, billing sees all patients but not diagnoses. Design it.**
- Patient default: Private
- Doctors: ownership or a care-team share
- Heads: role above their department's doctors
- Billing: sharing rule, Read Only
- Diagnosis: hidden from Billing by field-level security

Sharing controls rows. Field-level security controls columns.

**Q95. 🎯 A legal firm must stop lawyers on one side of a case seeing the other side's matters, including senior partners. How?**
Set Matter to Private, turn off Grant Access Using Hierarchies, and share each matter only with its own group. Limit View All Data, check who has it, and test every matter group.

**Q96. 🎯 One integration user owns 500,000 orders, and sharing changes take hours. What is wrong?**
This is **ownership skew**. When one user owns more than about 10,000 records, sharing recalculation gets slow. Spread ownership across real users or queues. If one owner is needed, give it no role, or put it in a separate role at the top.

**Q97. 🎯 The client is reorganising 300 users' roles at the weekend. How do you handle it?**
Test in a full sandbox, export current roles as a backup, change them in one planned window, and consider asking Salesforce about deferring sharing calculations. Check key users on Monday before announcing it is complete.

**Q98. 🎯 A record-triggered Flow updates an order that the user cannot see. How is that possible?**
Record-triggered Flows run in **system context**, so they do not follow the user's sharing. This is useful for updates, but make sure the Flow never shows restricted data to the user.

**Q99. 🎯 How do you gather sharing requirements from a client?**
For each object ask: Who owns it? Who must see it? Who must **never** see it? Who edits it? What happens when someone leaves? Write examples such as "Riya opens Rahul's order: read only", get them approved, and use them as test cases.

**Q100. 🎯 "Explain what you built in this session" (a likely opening question).**
Sample answer in under a minute. Change it to match what you actually did:

> "I designed record access for our online store. Store Orders are Private, so each fulfilment executive starts with only their own. The Operations Manager sees the team's orders through the role hierarchy. A criteria-based sharing rule lets Support read orders that are Shipped or Delivered, and another rule gives Finance read access. Products are Public Read Only, because all staff need them. Order Items follow their parent records. I shared one order manually to see how an exception works, and used a restriction rule to limit staff to their delivery zone. Then I logged in as each user to check my predictions. The main lesson is to start restrictive and open access only where the business needs it."

---

## Quick revision

**Which tool do I use?**

| Need | Use |
|---|---|
| Baseline for everyone | Organization-wide defaults |
| Managers see the team's records | Role hierarchy |
| One team sees another team's records | Owner-based sharing rule |
| Share by status or zone | Criteria-based sharing rule |
| One record, one-time | Manual sharing |
| Unassigned work | Queue |
| Take access away from some users | Restriction rule |
| Hide a field, not a record | Field-level security |

**Three rules that answer most questions**

1. Sharing never goes above **object permission**.
2. Sharing only **opens**. Defaults and restriction rules **limit**.
3. A detail record follows its **parent**.

**The 10 to practise aloud first:** Q3, Q13, Q20, Q29, Q38, Q46, Q64, Q76, Q78, Q100
