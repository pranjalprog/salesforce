# Top 100 Q&A: Lightning Experience UI Customization

**For:** RAIP Dec'26, Admin Session on Record UI & Lightning App Builder (Amazon E-Commerce use case)

> **About these questions:** RaptBot does not publish a question list, so these are practice questions, not leaked or confirmed ones. They are based on your session notes, common Salesforce Admin interview topics, and typical consulting situations.

**Tags:** 🟢 Basic · 🟡 Intermediate · 🔴 Advanced · 🎯 Scenario

## Contents

| Section | Questions |
|---|---|
| 1. Record Types | 1–16 |
| 2. Page Layouts | 17–29 |
| 3. Compact Layouts | 30–38 |
| 4. Apps, tabs and list views | 39–52 |
| 5. Component Visibility and Dynamic Actions | 53–60 |
| 6. Lightning App Builder | 61–74 |
| 7. Dynamic Forms | 75–88 |
| 8. Business and project scenarios | 89–100 |

## ⚠️ Read first: 5 points where the notes need care

| In the notes | What to know |
|---|---|
| "Warehouse Processing" section lists Quantity and Line Total as Store Order fields | They are on `Order_Item__c`, a **child** object. Show them with a related list, not as Dynamic Forms fields. See Q84. |
| Uses Tracking Number, Expected Delivery Date, Delivery Status and Is Damaged | The Session 2 build did not create these on Store Order. **Create them first**, or the demo rules will not work. |
| Compact Layout: 10 fields maximum, first 7 shown | Correct for desktop. The Salesforce mobile app shows only the first **4**. See Q32. |
| Record Type access comes from profiles and permission sets | True, but **page layout assignment** is by profile and Record Type only, not by permission set. See Q22. |
| Standard Product may be used instead of `Product_Catalog__c` | Trailhead lists standard Product as **not** supporting Dynamic Forms. Custom objects do. See Q79. |

---

## 1. Record Types

**Q1. 🟢 What is a Record Type?**
A way for one object to support different business processes. Each Record Type can offer different picklist values and a different page layout.

**Q2. 🟢 Give an e-commerce example.**
On `Store_Order__c`: **Retail Order** for normal customers and **Business / Bulk Order** for companies, which needs extra company and billing details.

**Q3. 🟢 What does a Record Type control?**
1. Which picklist values are available.
2. Which page layout is shown, together with the user's profile.
3. It can also decide which compact layout and which Lightning record page are used.

**Q4. 🟢 Does a Record Type provide security?**
No. It shapes the process and the screen. Security comes from object permissions, field-level security and sharing.

**Q5. 🟡 A user has no access to the "Bulk Order" Record Type. Can they still open an existing Bulk Order?**
Yes, if they have object and record access. Without Record Type access they cannot **create** a record of that type or change a record to it. To hide the records, use sharing settings.

**Q6. 🟢 What is the Master Record Type?**
The built-in default, which includes all picklist values. It applies when no custom Record Type is used. It is not normally offered to users as a choice.

**Q7. 🟢 How do you give users access to a Record Type?**
Through the profile or a permission set. The **default** Record Type is set on the profile.

**Q8. 🎯 A user clicks New but does not see the Record Type selection screen. Why?**
- They have access to only one Record Type, so Salesforce selects it.
- They set a personal default that skips the screen (Settings → Set Default Record Types).
- The Record Type is inactive.

**Q9. 🎯 You added a new Order Status value, "Returned", but users with the Retail Order Record Type cannot see it. Why?**
The value was not added to that Record Type. Open the Record Type, edit the Order Status picklist and add "Returned" to the selected values.

**Q10. 🔴 Opportunity Stage and Case Status cannot be edited directly inside a Record Type. What do you use?**
A **business process**. Create a Sales Process (Opportunity), Support Process (Case) or Lead Process (Lead), choose its values, then link it to the Record Type.

**Q11. 🎯 The client wants one Record Type per city: Jaipur, Delhi and Mumbai. The process is identical. Your advice?**
Do not use Record Types. City is just data, so use a picklist or address field, and use list views and reports to filter. Unneeded Record Types multiply layouts and maintenance.

**Q12. 🟡 When is a Record Type better than a simple picklist field?**
When the choice changes the **process**: different status values, different fields, or different layouts. If you only want to categorise or report, use a picklist.

**Q13. 🎯 How do you load 2,000 Bulk Orders with the right Record Type?**
Include the `RecordTypeId` column in the Data Loader file with the ID of Bulk Order. If you leave it out, the records get the loading user's default Record Type.

**Q14. 🟡 How do you use a Record Type in a validation rule?**
Use the developer name, not a hard-coded ID:

```
AND(
  RecordType.DeveloperName = "Bulk_Order",
  ISBLANK(GST_Number__c)
)
```

Record Type IDs can differ between orgs, while the developer name stays the same.

**Q15. 🎯 An order was created as Retail but should be Bulk. What do you do, and what should you check?**
Change its Record Type on the record (the user needs access to Bulk Order). Then check picklist values: an existing value that is not valid for the new type may need to be updated.

**Q16. 🟡 How would you set up Case Record Types for the store?**
**Delivery Issue** (New → Contacted Courier → Resolved) and **Product Return** (New → Pickup Scheduled → Inspected → Refunded). Create two Support Processes, then two Record Types and two layouts.

---

## 2. Page Layouts

**Q17. 🟢 What is a page layout?**
It controls how fields, sections, buttons, links and related lists are arranged on a record's detail view.

**Q18. 🟢 Which sections would you put on the Store Order layout?**
Order Summary, Customer Details, Delivery Details, an Order Items related list and a Cases related list.

**Q19. 🟢 Can a page layout make a field required or read-only?**
Yes, but only on that layout. API updates, imports and other layouts are not affected.

**Q20. 🟡 A field is editable on the page layout but read-only in field-level security. What does the user get?**
Read-only. The **more restrictive** setting wins. If field-level security hides the field, the user does not see it, whatever the layout says.

**Q21. 🎯 Finance asks you to hide Total Order Value from warehouse staff. You removed it from their page layout. Is that enough?**
No. They could still see it in reports, list views or through the API. Hide it with **field-level security**, then clean up the layout too.

**Q22. 🟢 How is a page layout assigned?**
By **profile + Record Type**. Each combination gets exactly one layout. You cannot assign one with a permission set.

**Q23. 🎯 You have 3 profiles and 2 Record Types. How many layouts do you need?**
There are 3 × 2 = 6 assignments, but one layout can be reused in many of them. You may need only 2 or 3 layouts. Create a new one only when the needs differ.

**Q24. 🎯 A field exists, but one user cannot see it on the record. What do you check?**
1. Field-level security for the user's profile and permission sets.
2. Is it on the layout assigned to their profile and that record's Record Type?
3. If the page uses Dynamic Forms, is the field on the Lightning page, and is a visibility rule hiding it?
4. Is the user seeing a different Lightning record page?

**Q25. 🟡 How do you change which columns appear in the Order Items related list?**
Edit the Store Order page layout → find the related list → wrench icon → choose columns such as Product, Quantity and Line Total, and set the sort order. Editing it on the **parent's** layout is what matters.

**Q26. 🎯 The Order Items related list is not visible on the order. Why?**
- It is not on the page layout.
- The Lightning page has no Related Lists component.
- The user has no Read access to Order Item.
- The tab holding it has a visibility rule.

**Q27. 🟡 What are the limits of a traditional page layout?**
It is mostly fixed. It cannot show or hide a single field based on a record's values, fields stay in one block, and different needs lead to many layouts.

**Q28. 🟡 Compare the page layout editor with Lightning App Builder.**
The layout editor controls fields, sections, actions and related list settings. App Builder controls the **whole page**: components, tabs, columns, visibility and activation. In a page without Dynamic Forms, the Record Detail component shows the fields from the page layout.

**Q29. 🎯 The layout has 80 fields and agents complain. What do you do?**
Ask which fields each team uses, and check field usage. Move key fields to the top, group the rest into sections or tabs, remove unused ones from the layout, and consider Dynamic Forms so each section appears only when needed.

---

## 3. Compact Layouts

**Q30. 🟢 What is a compact layout?**
A list of key fields that Salesforce shows in a short summary, mainly the highlights panel at the top of a record.

**Q31. 🟢 Where do users see it?**
In the highlights panel on desktop, the record header in the mobile app, expanded lookup cards when hovering, and some activity timeline items.

**Q32. 🟡 How many fields can it hold, and how many appear?**

| Place | Fields shown |
|---|---|
| Maximum in the layout | 10 |
| Desktop highlights panel | Up to the first 7 |
| Mobile record header | First 4 |

Smaller screens can show fewer, so put the most important fields first.

**Q33. 🟢 Which fields would you choose for Store Order?**
Order Number, Order Status, Customer Name, Total Order Value, Order Date, Delivery Partner, Expected Delivery Date. The first four matter most because of mobile.

**Q34. 🟢 How do page layouts and compact layouts differ?**

| | Page layout | Compact layout |
|---|---|---|
| Purpose | Full details | Quick summary |
| Contains | Fields, sections, buttons, related lists | Key fields only |
| Assigned by | Profile + Record Type | Object default, or by Record Type |

**Q35. 🎯 You created a compact layout, but the header did not change. Why?**
Most likely you did not assign it. Go to Compact Layout Assignment and set it as **primary**. Also check for a Record Type override, refresh the page, and check whether the page uses a Dynamic Highlights Panel instead.

**Q36. 🟡 Which field types cannot go in a compact layout?**
Text Area, Long Text Area, Rich Text Area and Multi-Select Picklist.

**Q37. 🎯 Support and Warehouse use the same Record Type but want different header fields. Can a compact layout do it?**
No. It is not assigned by profile. Use a separate Lightning page per profile or app with a **Dynamic Highlights Panel**, where you choose the header fields directly and can apply visibility rules.

**Q38. 🎯 A delivery manager on a phone cannot see Expected Delivery Date in the header. Why?**
It is seventh in the list, and mobile shows only the first four. Move it higher.

---

## 4. Apps, tabs and list views

**Q39. 🟢 What is a Lightning app?**
A set of navigation items (tabs), branding and tools grouped for one team. Example: Warehouse Operations with Store Orders, Order Items and Reports.

**Q40. 🟢 What is the difference between an app and a tab?**
An app is the collection. A tab is one item in it, opening an object, a Lightning page or a web page.

**Q41. 🟡 What is the difference between standard and console navigation?**
Standard shows one record at a time. Console opens many records as tabs and subtabs with a split view. Console suits support agents who handle several cases at once.

**Q42. 🟢 What is the utility bar?**
A fixed bar at the bottom of an app for quick tools such as Notes, History, or a phone panel.

**Q43. 🎯 A new user cannot see the Warehouse app in the App Launcher. What do you check?**
1. Is the app assigned to their profile or permission set?
2. Is the app available in Lightning Experience and for desktop?
3. Is it marked visible in App Manager settings for the App Launcher?

**Q44. 🟡 What are the three tab visibility settings on a profile?**
- **Default On:** visible in its apps.
- **Default Off:** not shown by default, but available in the App Launcher.
- **Tab Hidden:** not available to the user in the interface.

**Q45. 🟡 Does hiding a tab block access to the records?**
No. The user can still reach records through search, links or reports if they have permission. Remove object permissions to block access.

**Q46. 🟢 What is a list view?**
A saved filter on one object's records, with chosen columns. Example: "Orders to Pack" where Order Status = Placed.

**Q47. 🟢 Who can see a list view?**
You choose: only me, all users, or selected groups and roles. It never shows records the user has no access to.

**Q48. 🟡 What is the difference between a list view and a report?**
A list view covers one object, for daily work and quick edits. A report can cover related objects, group, summarise and chart.

**Q49. 🎯 Show products where stock is below 10.**
Create a list view on Product Catalog with the filter Stock Quantity **less than** 10. Add columns for SKU, Category and Stock Quantity.

**Q50. 🎯 Now each product has its own Reorder Level. How do you build the Low Stock list?**
A list view filter cannot compare two fields. Create a formula checkbox field, `Is_Low_Stock__c`:

```
Stock_Quantity__c < Reorder_Level__c
```

Then filter the list view on Is Low Stock = True.

**Q51. 🎯 Users cannot edit records inline in a list view that shows Retail and Bulk orders. Why?**
When an object has several Record Types, inline editing works only if the list view is filtered to a **single** Record Type. Add that filter. Also check edit permissions, and avoid OR filter logic.

**Q52. 🟢 How do you make "Orders to Pack" open first?**
Open the list view and click the **pin** icon. Pinning applies to each user individually.

---

## 5. Component Visibility and Dynamic Actions

**Q53. 🟢 What is component visibility?**
Rules that decide when a component appears on a Lightning page. Example: show a warning only when Is Damaged = True.

**Q54. 🟡 What can visibility rules be based on?**
Record field values (on record pages), device type, user details such as profile or role, and permissions. App and Home pages have no record, so they cannot use record field rules.

**Q55. 🎯 Show a red damage warning on damaged orders. Steps?**
1. Edit the Store Order record page.
2. Add a Rich Text component: "Damaged item. Check the related Case."
3. Set Component Visibility → Add Filter → Record field `Is_Damaged__c` equals True.
4. Save, activate, and test with a damaged and an undamaged order.

**Q56. 🎯 Show Delivery Details when status is Shipped OR Delivered. What is the common mistake?**
Leaving the logic as "All filters are true" (AND). Status cannot be both at once, so the section never appears. Choose **Any filters are true** (OR).

**Q57. 🟢 What are Dynamic Actions?**
They let you choose action buttons on the Lightning page itself and show them conditionally, instead of using the fixed list on the page layout.

**Q58. 🎯 Show "Create Replacement Request" only for open cases about damage. How?**
1. Create the quick action or flow.
2. Edit the Case record page, select the Highlights Panel and enable Dynamic Actions.
3. Add the action with filters: Closed = False AND the case reason = Damaged.
4. Activate and test.

**Q59. 🎯 You enabled Dynamic Actions. Now a button added to the page layout does not appear. Why?**
On that page, buttons now come from the Highlights Panel's Dynamic Actions, not the page layout. Add the button there.

**Q60. 🟡 If you hide the Delete button, can the user still delete?**
Possibly, in another place such as a list view, or through the API. To truly prevent it, remove the **Delete permission** on the object.

---

## 6. Lightning App Builder

**Q61. 🟢 What is Lightning App Builder?**
A point-and-click tool to build Lightning pages by dragging components onto a layout, without code.

**Q62. 🟢 What are the three main page types?**

| Page | Purpose | Example |
|---|---|---|
| App Page | A team workspace, opened as a tab | Order Operations |
| Home Page | The landing page | Warehouse tasks and dashboard |
| Record Page | One object's records | Store Order page |

**Q63. 🟢 Which page type is tied to an object?**
Only the Record Page.

**Q64. 🟢 Which components belong on a Store Order record page?**
Highlights Panel, Path (for status), order fields, Order Items related list, Cases related list and Activity.

**Q65. 🟢 What is the difference between saving and activating a page?**
Saving stores your work. Activating makes it available to users and decides who sees it.

**Q66. 🟡 What activation options does a record page have, and which one wins?**
From most to least specific:
1. **App + Record Type + Profile**
2. **App default**
3. **Org default**

The most specific match wins. If nothing is assigned, users see Salesforce's standard page.

**Q67. 🎯 You activated a new page as org default, but support users still see the old one. Why?**
A more specific assignment (app default, or app + Record Type + profile) is pointing to the old page. Check the Activation settings and update or remove it. Also check desktop and phone assignments separately.

**Q68. 🟡 Can a Home Page be assigned by Record Type?**
No, because it has no record. Its options are org default, app default, and app + profile.

**Q69. 🎯 A user needs a different record page, but everyone shares the same profile. Options?**
Pages cannot be assigned by permission set. Instead:
- Use one page with component visibility based on a **custom permission** given through a permission set.
- Or create a separate app and assign the page to that app.

**Q70. 🎯 How do you show the customer's phone number, stored on Contact, on the Case page?**
Add a **Related Record** component that uses the Case's Contact lookup and a quick action to choose the fields. A cross-object formula field also works for display only.

**Q71. 🟡 What is the Path component?**
A visual bar of stages from a picklist, with key fields and guidance for each stage. For Store Order: Placed → Shipped → Delivered. Set it up in Path Settings, then add the component to the page.

**Q72. 🎯 A record page takes a long time to load. What do you do?**
- Use the page analysis tool in App Builder for suggestions.
- Move less-used components into secondary tabs, which load when opened.
- Reduce fields, related lists and embedded reports.
- Check custom components.

**Q73. 🎯 You need to move a page from a 2-column to a 3-column template. Do you rebuild it?**
No. In the page's properties, change the template and map the existing components to the new regions.

**Q74. 🟡 What do you check before activating a page in production?**
Test in a sandbox, with each profile, each Record Type, each status value, and on desktop and phone. Confirm the activation assignments, and keep the old page so you can switch back.

---

## 7. Dynamic Forms

**Q75. 🟢 What are Dynamic Forms?**
A feature that lets you place individual fields and sections directly on a Lightning record page, with visibility rules on each.

**Q76. 🟢 What problem do they solve?**
With a page layout, all fields sit in one Record Detail block and everyone scrolls past fields they do not need. Dynamic Forms splits them up and shows only what is relevant.

**Q77. 🟡 Compare page layouts with Dynamic Forms.**

| | Page layout | Dynamic Forms |
|---|---|---|
| Fields edited in | Page layout editor | Lightning App Builder |
| Position | One detail block | Anywhere on the page |
| Conditional fields | No | Yes |
| Different experiences | Many layouts | Often one page with rules |

**Q78. 🟢 How do you convert an existing page to Dynamic Forms?**
Open a record → gear icon → Edit Page → select Record Detail → **Upgrade Now** → choose the layout to copy from → adjust fields and rules → save and activate.

**Q79. 🟡 Do Dynamic Forms support every object?**
No. They support custom objects and most standard objects that use the newer Lightning framework. Trailhead lists Campaign, Product, Task and Note as unsupported. Support changes by release, so check Salesforce Help first.

**Q80. 🎯 After moving to Dynamic Forms, can we delete all page layouts?**
No. Layouts are still used for:
- Related list setup, in the standard Related Lists component
- Printable view
- Unsupported objects
- Actions, where Dynamic Actions is not used

**Q81. 🎯 You added a field to the page layout, but it does not show on a Dynamic Forms page. Why?**
The page no longer reads fields from the layout. Add the field in Lightning App Builder from the **Fields** tab.

**Q82. 🎯 Build a Delivery Exception section that shows only for damaged orders.**
1. Open the Store Order page in App Builder.
2. Fields tab → drag a Field Section and name it "Delivery Exception".
3. Add Is Damaged's related detail fields, such as Damage Notes.
4. Set visibility on the **section**: `Is_Damaged__c` = True.
5. Keep the Is Damaged checkbox itself in an **always visible** section, or nobody can tick it.

**Q83. 🎯 You hid every field in a section, but the empty heading still shows. Fix?**
Put the visibility rule on the **Field Section**, not on each field.

**Q84. 🎯 Warehouse wants Quantity and Line Total in a Dynamic Forms section on Store Order. Can you do it?**
Not as plain fields. They belong to Order Item, and one order has many items. Use the Order Items related list, or a Dynamic Related List component with chosen columns and filters. For one total figure, use a roll-up field on Store Order.

**Q85. 🔴 A required field is hidden by a visibility rule. What happens on save?**
- **Required only on the page:** it is not enforced while hidden, so the record can save without it.
- **Required on the field itself:** Salesforce still demands it, so the user can get an error about a field they cannot see.

So never hide fields that are required at field level. Use a validation rule for conditional requirements.

**Q86. 🎯 A manager says, "Hide the profit margin with a visibility rule, that is secure enough." Your reply?**
It is not. Visibility rules affect only that page. The value can still appear in reports, list views and the API. Use field-level security.

**Q87. 🟡 Can fields show differently on phone and desktop?**
Yes, using a device (form factor) visibility rule. Dynamic Forms on Mobile must be turned on in the Salesforce Mobile App setup. Check this setting in your org, because defaults change by release.

**Q88. 🟡 Name five Dynamic Forms best practices.**
1. Clear section names.
2. Show only what the task needs.
3. Put rules on sections rather than on many single fields.
4. Test every status and user group.
5. Never use visibility as security.

---

## 8. Business and project scenarios

*These are invented practice scenarios and do not describe RaptBot's real projects.*

**Q89. 🎯 Follow ORD-00001 from order to complaint. Which UI feature helps at each step?**

| Step | Feature |
|---|---|
| Order created | Retail Order Record Type and its layout |
| Warehouse packs | Warehouse app, "Orders to Pack" list view |
| Shipped | Delivery Details section appears by visibility rule |
| Damage reported | Case linked to order, warning component |
| Resolved | Replacement action, high-priority Case list view |

**Q90. 🎯 Support, Warehouse and Finance all want their own Store Order page. One page or three?**
Start with one page, using Dynamic Forms and visibility rules, because it is easier to maintain. Create separate pages only if the structure is very different. If one page collects dozens of rules, splitting it becomes the simpler choice.

**Q91. 🎯 Design a workspace for support agents.**
- **App:** E-Commerce Support with console navigation
- **Tabs:** Cases, Contacts, Store Orders, Reports
- **List view:** High-Priority Delivery Cases
- **Case page:** highlights, customer details, linked order, Dynamic Actions
- **Home page:** open cases dashboard and tasks

**Q92. 🎯 On the Case page, show a warning when the linked order is damaged. The field is on Store Order. Is it possible?**
Yes. A record page filter can follow a lookup: Record → Store Order → Is Damaged equals True.

**Q93. 🎯 A Bulk Order must have a GST number, but a Retail Order must not ask for it. How?**
Show the field only for Bulk Orders, through its layout or a visibility rule. Then enforce it with the validation rule in Q14. The rule matters because layouts do not control imports or API updates.

**Q94. 🎯 The page works for you as an admin but not for users. Why?**
Admins see almost everything. Check the user's object access, field-level security, Record Type access, page assignment, and visibility rules based on profile or permission. Test by using **Login As** that user.

**Q95. 🔴 You deployed a Lightning page with Copado or a change set, but users in production do not see it. Why?**
The page moved, but its **activation** may not have. App default and profile-based assignments are stored with the custom app, and the org default with the object. Include those, or activate the page in production. Also include the fields, actions and permissions that it uses.

**Q96. 🎯 A client has 25 page layouts for one object. How do you simplify it?**
1. List each layout with its profile and Record Type.
2. Find the real differences and remove duplicates.
3. Move conditional sections into Dynamic Forms.
4. Pilot with one team, then retire old layouts.
5. Keep at least one well-maintained layout for areas that still need it.

**Q97. 🎯 Agents say they click too much to log a delivery complaint. How do you improve it?**
Add a "Log Delivery Complaint" quick action on Store Order that creates a Case with the order already linked, and with predefined values for Record Type and Priority. Agents then type only the subject and details.

**Q98. 🎯 How do you gather UI requirements from a client team?**
Watch users work and ask: What do you open first? Which fields do you need to decide? What do you do next? When is each field relevant? Which device do you use? Then show a quick sandbox mock-up and improve it from feedback.

**Q99. 🎯 Users were trained last week, and you want to change the page again. How do you do it safely?**
Build in a sandbox, get approval from a key user, tell users what changes and why, release at a quiet time, and keep the previous page ready. In-App Guidance can point out the change on screen.

**Q100. 🎯 "Explain what you built in this session" (a likely opening question).**
Sample answer in under a minute:

> "I customised the interface for our online store. I created Retail and Bulk Order Record Types, because their processes differ, and gave them suitable page layouts. A compact layout shows order number, status, customer and total at the top. I built a Warehouse app with an Orders to Pack list view, and a Home Page with tasks and a dashboard. On the Store Order page I used Dynamic Forms, so Delivery Details appears only when the order is Shipped or Delivered, and a warning appears when it is damaged. I used field-level security for sensitive fields, because hiding something on a page is not security."

---

## Quick revision

**Which tool do I use?**

| Need | Use |
|---|---|
| Different process or picklist values | Record Type |
| Arrange fields and related lists | Page Layout |
| Key fields at the top | Compact Layout or Dynamic Highlights Panel |
| Show a field conditionally | Dynamic Forms |
| Show a button conditionally | Dynamic Actions |
| Show a component conditionally | Component Visibility |
| Truly hide a field | Field-Level Security |
| Make a field conditionally required | Validation Rule |

**Who gets what**

| Item | Assigned by |
|---|---|
| Page layout | Profile + Record Type |
| Compact layout | Object default or Record Type |
| Record page | Org, app, or app + Record Type + profile |
| Home page | Org, app, or app + profile |
| Lightning app | Profile or permission set |

**The 10 to practise aloud first:** Q4, Q12, Q21, Q34, Q56, Q66, Q80, Q84, Q86, Q100
