# Top 100 Q&A: Salesforce Data Modelling & Relationships

**For:** RAIP Dec'26, Admin Session 2 (Amazon E-Commerce use case)

> **About these questions:** RaptBot does not publish a question list, so these are practice questions, not leaked or confirmed ones. They come from your Session 2 notes, common Salesforce Admin interview topics, and the kind of work described on raptbot.com (Salesforce consulting, Agentforce, Data Cloud, Copado, AWS).

**Tags:** 🟢 Basic · 🟡 Intermediate · 🔴 Advanced · 🎯 Scenario

## Contents

| Section | Questions |
|---|---|
| 1. Data model basics | 1–10 |
| 2. Standard vs custom objects | 11–20 |
| 3. Fields and data types | 21–32 |
| 4. Picklists | 33–43 |
| 5. Lookup and master-detail | 44–57 |
| 6. Junction objects | 58–65 |
| 7. Roll-ups and converting relationships | 66–77 |
| 8. Schema Builder and custom metadata | 78–85 |
| 9. Business and project scenarios | 86–100 |

## ⚠️ Read first: 5 points where the notes need care

| The notes say | More accurate answer |
|---|---|
| Whoever can see an Order automatically sees all its Order Items | On a junction object, the user needs access to **both** masters (Order **and** Product). See Q61. |
| Roll-up limit is 25 | 25 is the **default** per object. Salesforce can raise it to 40 on request. See Q68. |
| Line Total is a formula (section 4) but a Currency field (section 9) | The demo builds it as **Currency**, typed by hand. Q74 explains why a direct Product price formula would break the roll-up. |
| Lookup child always survives | True by default. An admin can also choose to **block** deletion of the parent. See Q48. |
| Reuse standard objects first, yet the demo builds `Store_Order__c` | Salesforce already has standard Product, Order and Order Product objects. The custom ones are for learning. See Q17. |

---

## 1. Data model basics

**Q1. 🟢 What is a data model in Salesforce?**
The blueprint of how data is structured and connected: the objects, their fields, and the relationships between them.

**Q2. 🟢 Explain object, field, record and relationship using Excel.**
An object is a sheet, a field is a column, a record is a row, and a relationship is a link between two sheets. Example: `Store_Order__c` is the object, Order Date is a field, and ORD-00001 is a record.

**Q3. 🟢 Why not just run an online store on spreadsheets?**
Spreadsheets give you no enforced links, weak validation, duplicate data, limited row-level security and no built-in automation. Salesforce provides all of these on a shared database.

**Q4. 🟢 What is the difference between a field label and an API name?**
The label is what users see and is easy to change. The API name is used by formulas, Flow, Apex and integrations. Changing an API name can break those, so choose it carefully.

**Q5. 🟢 What do these suffixes mean: `__c`, `__r`, `__mdt`, `__e`, `__x`, `__b`?**

| Suffix | Meaning |
|---|---|
| `__c` | Custom object or custom field |
| `__r` | Relationship name, used to reach related records |
| `__mdt` | Custom metadata type |
| `__e` | Platform event |
| `__x` | External object |
| `__b` | Big object |

**Q6. 🟢 What is a Record ID?**
A unique ID that Salesforce gives every record. It has a 15-character case-sensitive form and an 18-character case-insensitive form. Use the 18-character form in Excel and integrations. The first 3 characters identify the object, for example `001` for Account.

**Q7. 🟢 Which system fields does every custom object record get?**
Record ID, Name, Created By, Created Date, Last Modified By and Last Modified Date. It also gets Owner, unless it is the detail in a master-detail relationship.

**Q8. 🟢 What are the options for the Name field on a custom object?**
Text or Auto Number. Use Text when people know the record by name (Partner Name). Use Auto Number for transactions (ORD-00001).

**Q9. 🟡 What is the difference between data and metadata?**
Data is the records, such as Priya's order. Metadata is the configuration, such as objects, fields, layouts and flows. You move metadata with change sets or Copado, and data with Data Loader or the Import Wizard.

**Q10. 🟡 A client describes their business to you. How do you design the data model?**
1. List the nouns (customer, product, order, courier). These are likely objects.
2. Check whether a standard object already fits.
3. List the facts about each one. These are fields.
4. Define how they connect: one-to-many or many-to-many.
5. Ask what should happen on delete, who owns records, who sees them and what must be totalled.
6. Draw it, review it with the client, then build in a sandbox.

---

## 2. Standard vs custom objects

**Q11. 🟢 What is the difference between standard and custom objects?**
Standard objects come with Salesforce (Account, Contact, Case) and have no suffix. Custom objects are created by admins for business-specific data and end in `__c`.

**Q12. 🟢 When do you use a standard object, and when a custom one?**
Use a standard object when its purpose matches the need, because you get built-in features for free. Case, for example, has queues, assignment rules, escalation and email-to-case. Build a custom object only when nothing standard fits, such as `Delivery_Partner__c`.

**Q13. 🟢 What is the difference between Account and Contact?**
An Account is a company or customer. A Contact is a person, usually linked to an Account. Example: TechNova Pvt Ltd is the Account and Amit Mehra is the Contact.

**Q14. 🟢 What is the difference between a Lead and an Opportunity?**
A Lead is an unqualified prospect. An Opportunity is a potential deal with an amount, stage and close date. Converting a Lead creates an Account and Contact, and optionally an Opportunity.

**Q15. 🟢 What is the difference between Task and Event?**
A Task is a to-do with a due date. An Event is a calendar meeting with a start and end time.

**Q16. 🎯 Customers want to report damaged items. A teammate wants to create `Complaint__c`. What do you say?**
Use Case instead. It already has status, priority, queues, assignment and escalation rules, and email-to-case. Add a lookup from Case to `Store_Order__c` so each complaint is tied to its order.

**Q17. 🎯 Salesforce already has standard Product, Order and Order Product objects. Why did we build custom ones?**
For learning. Building from scratch teaches fields, relationships, junctions and roll-ups. In a real project, evaluate `Product2`, `Pricebook2`, `Order` and `OrderItem` first, and go custom only if there is a clear gap.

**Q18. 🟡 Amazon customers are individuals, not companies. How can you model them?**
- **Person Accounts:** combine Account and Contact for B2C. Once enabled, they cannot be turned off, so test in a sandbox first.
- **Contacts under Accounts:** suits B2B or mixed models.

**Q19. 🟡 What optional features can you enable on a custom object?**
Allow Reports, Allow Activities, Track Field History, Allow in Chatter Groups and Allow Search. If "Allow Reports" is off, the object does not appear when you build a report type.

**Q20. 🎯 You created an object, but users cannot find it in the App Launcher. What do you check?**
1. Does the object have a tab?
2. Is the tab visible for the user's profile or permission set?
3. Does the user have at least Read permission on the object?
4. Is the tab added to the app's navigation?
5. Is the object's deployment status "Deployed"?

---

## 3. Fields and data types

**Q21. 🟢 Why do data types matter?**
They block wrong input, control storage and display, and decide what a field can do in reports and formulas. You cannot sum a price stored as Text.

**Q22. 🟢 What is the difference between Text, Text Area, Long Text Area and Rich Text Area?**

| Type | Limit | Use |
|---|---|---|
| Text | 255 characters | Names, codes |
| Text Area | 255 characters, multi-line | Short notes |
| Long Text Area | Up to 131,072 characters | Descriptions |
| Rich Text Area | Up to 131,072 characters, with formatting and images | Formatted content |

Long and rich text fields cannot be used in report filters.

**Q23. 🟢 What does Currency(10, 2) mean?**
Up to 10 digits before the decimal point and 2 after it. In Salesforce the first number is digits to the left of the decimal, not total digits.

**Q24. 🟢 Which type would you use for: PIN code, phone, GST rate, star rating, warehouse location?**
PIN code: Text (you never calculate with it, and other countries use letters or leading zeros). Phone: Phone. GST rate: Percent. Star rating: Number(1,1). Warehouse location: Geolocation.

**Q25. 🟢 What is the difference between Required, Unique and External ID?**
- **Required:** the record cannot be saved without a value.
- **Unique:** two records cannot share the same value.
- **External ID:** marks the field as a key from another system. It is indexed and can be used to match records in imports.

**Q26. 🟡 Does making a field an External ID also make it unique?**
No. They are separate settings. Tick both for a key like SKU, because an upsert fails for a row if its key matches more than one record.

**Q27. 🎯 Every night the warehouse sends 5,000 products. Some are new and some already exist. How do you load them without duplicates?**
Use **upsert** with `SKU__c` as the External ID. If the SKU exists, the record is updated. If not, it is inserted. No Salesforce IDs are needed in the file.

**Q28. 🟡 Compare making a field required on the field itself, on the page layout, and with a validation rule.**

| Method | Applies to |
|---|---|
| Field level | Everywhere, including API and imports |
| Page layout | Only users editing through that layout |
| Validation rule | UI and API, and it can be conditional |

**Q29. 🎯 Delivery Partner must be filled in only when the order is Shipped. How?**
Use a validation rule on `Store_Order__c`:

```
AND(
  ISPICKVAL(Order_Status__c, "Shipped"),
  ISBLANK(Delivery_Partner__c)
)
```

Making the field required everywhere would block new "Placed" orders that have no courier yet.

**Q30. 🟡 What is the difference between a formula field and a roll-up summary field?**
Both are read-only. A formula calculates from the same record or its **parent** records, and works when viewed. A roll-up summarises **child** records, is stored on the master, and needs master-detail.

**Q31. 🟡 What are the risks of changing a field's data type?**
You can lose data (for example Text to Number where values are not numeric), and references in formulas, flows, code or integrations may block the change or break. Export the data, check "Where is this used?", and test in a sandbox.

**Q32. 🎯 An admin deleted a custom field by mistake yesterday. Can you get it back?**
Yes. Deleted custom fields and their data are kept for 15 days. Go to Object Manager → the object → Fields & Relationships → Deleted Fields → Undelete. You may need to add it back to page layouts afterwards.

---

## 4. Picklists

**Q33. 🟢 Why use a picklist instead of a text field?**
It keeps values consistent. With free text you get "Electronics", "Elec" and "Gadgets", and a report on Electronics misses products.

**Q34. 🟢 When should you avoid a multi-select picklist?**
When you need to report, filter or automate on the values. They are stored together, separated by semicolons, so grouping is messy. If each choice needs its own details, use a junction object.

**Q35. 🟢 What is a restricted picklist?**
One that accepts only the defined values, even through API or import. An unrestricted picklist lets the API save new values that are not in the list.

**Q36. 🟢 What is a global value set?**
One shared list of values used by several picklist fields. In our model, Delivery Zone is used by both `Delivery_Partner__c` and `Store_Order__c`. Update it once and both change. Picklists based on one are always restricted.

**Q37. 🟢 What are controlling and dependent picklists?**
The controlling field decides which values the dependent field shows. Choose Category = Fashion and Sub-Category shows only Shoes, Jackets and Watches.

**Q38. 🟡 Which field types can be controlling, and which can be dependent?**

| Field type | Controlling | Dependent |
|---|---|---|
| Checkbox | Yes | No |
| Standard picklist | Yes | No |
| Custom picklist | Yes (fewer than 300 values) | Yes |
| Custom multi-select picklist | No | Yes |

**Q39. 🎯 A user says Sub-Category is empty and has no options. What do you check?**
1. Has a Category been selected?
2. Is Category on the page layout?
3. Are values mapped for that Category in Field Dependencies?
4. Does the record type include those values?
5. Are the values active?

**Q40. 🎯 "Cash on Delivery" is being discontinued as a payment value, but old orders use it. Delete or deactivate?**
Deactivate. New records cannot pick it, while old records keep it for history and reports. Deleting makes you replace or blank the value on existing records.

**Q41. 🎯 Existing products have both "Mobile" and "Mobiles". How do you clean this up?**
Use **Replace** on the picklist field to change "Mobile" to "Mobiles" across records. Then deactivate or delete "Mobile" and restrict the picklist so it does not return.

**Q42. 🟡 Does a dependent picklist stop bad combinations through Data Loader?**
Do not rely on it. The dependency mainly guides users in the UI, so an import could save Category = Books with Sub-Category = Shoes. If the combination matters, add a validation rule.

**Q43. 🎯 The client wants Country → State → City as three picklists. Your advice?**
Technically possible: State depends on Country, and City depends on State. For Country and State, use Salesforce's built-in State and Country picklists. City lists get too big and change often, so use a text field, a lookup to a City object, or address validation.

---

## 5. Lookup and master-detail

**Q44. 🟢 Why do we need relationships at all?**
They connect real records rather than typed names. You get clickable navigation, related lists, accurate reports, parent data in formulas, and no "BlueDart" vs "Blue Dart" duplicates.

**Q45. 🟢 What relationship types does Salesforce have?**
Lookup, master-detail, many-to-many (through a junction object), self-relationship, hierarchical (User object only), external lookup and indirect lookup (both for external data).

**Q46. 🟢 Compare lookup and master-detail.**

| Feature | Lookup | Master-detail |
|---|---|---|
| Parent required | Optional by default | Always |
| Child has Owner | Yes | No |
| Sharing | Independent | Controlled by the parent |
| Parent deleted | Child normally survives | Child is deleted |
| Native roll-up | No | Yes |
| Maximum per object | 40 by default | 2 |

**Q47. 🟢 Where is the relationship field created, on the parent or the child?**
On the **child**. The Delivery Partner lookup is on Store Order because each order points to one partner. The parent shows its children in a related list.

**Q48. 🟡 What can happen to child records when a lookup parent is deleted?**
- **Clear the value (default):** the child stays and the field becomes blank.
- **Don't allow deletion:** the parent cannot be deleted while children exist.
- **Delete the child too:** cascade delete, available for some custom objects and may need Salesforce Support to enable.

A **required** lookup cannot use the "clear" option.

**Q49. 🎯 Order to Delivery Partner: lookup or master-detail? Why?**
Lookup. Orders must survive if a courier leaves, an order can exist before a courier is assigned, and orders need their own owner and sharing.

**Q50. 🎯 Order to Order Item: lookup or master-detail? Why?**
Master-detail. A line item has no meaning without its order, should be deleted with it, should follow its security, and must feed roll-up totals.

**Q51. 🟡 How many master-detail relationships can one object have, and how deep can they go?**
Up to 2 master-detail fields per object. A chain can have up to 3 levels of custom detail objects below the master.

**Q52. 🟡 Can a standard object be the master? Can it be the detail?**
A standard object can be the master of a custom object (with exceptions such as User and Lead). A standard object cannot be the detail of a custom object. That is why Case → Store Order is a lookup.

**Q53. 🟡 What is "Allow reparenting"?**
A setting on the master-detail field. By default a detail record cannot move to another master. Ticking it lets you, for example, move an Order Item from ORD-00001 to ORD-00002.

**Q54. 🟡 What is a self-relationship? Give an example.**
A lookup from an object to itself. Example: a "Replacement For" lookup on `Store_Order__c` pointing to the original order. Account's Parent Account is a standard example.

**Q55. 🟡 What is a hierarchical relationship?**
A special lookup available only on the User object, linking one user to another without a loop. Example: User → Manager.

**Q56. 🟡 What is a lookup filter?**
A rule limiting which records can be picked. Example: on Store Order, show only delivery partners where `Is_Active__c` is true. A required filter blocks other values. An optional filter lets users bypass it.

**Q57. 🎯 Agents keep assigning BlueDart (North) to orders in the South. How do you prevent this without code?**
Add a required lookup filter on `Delivery_Partner__c`: the partner's Delivery Zone equals the order's Delivery Zone, and Is Active = True. The shared global value set keeps the zone values matching.

---

## 6. Junction objects

**Q58. 🟢 What is a junction object?**
A custom object with two master-detail relationships that creates a many-to-many link. `Order_Item__c` links Store Order and Product Catalog.

**Q59. 🟢 Why can't you put a Product lookup directly on Order?**
A lookup holds only one product, but an order can contain many. Adding Product 1, Product 2 and Product 3 fields limits the count and ruins reporting.

**Q60. 🟢 Why store Quantity on Order Item rather than on Product or Order?**
It describes that product **in that order**. Priya bought 2 headphones, while another customer may buy 1. Neither number belongs to the product or to the order as a whole.

**Q61. 🔴 What does the primary master control, and who can see a junction record?**
The first master-detail created is the primary. It controls the look and feel (icon and colour) and the inherited owner. **Visibility depends on both masters:** a user needs at least Read access to the Order and the Product to view the Order Item.

*Your notes say the primary master controls sharing. If the trainer expects that answer, give it, then add the "both masters" detail.*

**Q62. 🎯 A support agent can open ORD-00001 but cannot see its Order Items. Why?**
Likely causes:
1. No access to the related Product records (the second master).
2. No Read permission on the `Order_Item__c` object.
3. The related list is missing from the page layout.

**Q63. 🎯 An admin deletes "Nike Running Shoes" from the catalogue. What happens to past orders?**
Product is also a master, so all Order Items for those shoes are deleted. ORD-00002 stays, but its totals drop to 0 and sales history is lost.

**Prevention:** add an "Is Active" checkbox to Product and deactivate instead, and remove Delete permission from most users. If history must never be lost, consider a lookup to Product with "Don't allow deletion".

**Q64. 🔴 Can a junction use two lookups instead of two master-details?**
Yes, it still links many-to-many. You lose native roll-ups, cascade delete and inherited sharing, but gain independent ownership and safer deletion. Use it when the link record needs its own life.

**Q65. 🎯 A hospital wants to track doctors and patients. A patient can see many doctors. How do you model it?**
Doctor and Patient are many-to-many, so add an **Appointment** object in the middle with date, time, status and notes. Because medical history must not vanish and may need separate security, lookups with deletion blocked may suit better than master-detail.

---

## 7. Roll-ups and converting relationships

**Q66. 🟢 What is a roll-up summary field, and what can it calculate?**
A read-only field on the **master** that summarises its detail records using COUNT, SUM, MIN or MAX.

**Q67. 🟢 What are the results for ORD-00001?**
Laptop 1 × ₹55,000 = ₹55,000. Headphones 2 × ₹2,499 = ₹4,998. Total Order Value (SUM) = **₹59,998**. Total Items (COUNT) = **2**.

**Q68. 🟡 How many roll-up summary fields can an object have?**
25 by default. Salesforce can raise it to a maximum of 40 on request.

**Q69. 🎯 The client says ORD-00001 should show 3 items, not 2. Is the roll-up broken?**
No. COUNT counts line item **records** (2). The client wants **units** (1 + 2 = 3), so create a roll-up using SUM of `Quantity__c`. Also rename the labels: "Number of Lines" and "Total Units".

**Q70. 🟡 There is no AVERAGE in roll-ups. How do you show average line value?**
Use a formula on the master:

```
IF(Total_Items__c = 0, 0, Total_Order_Value__c / Total_Items__c)
```

The IF avoids a divide-by-zero error.

**Q71. 🎯 You need a count of orders on Delivery Partner, but it is a lookup. What are your options?**
- A record-triggered Flow on Store Order that updates the partner's count. It must handle create, change of partner, and delete.
- A report, if the number is needed only for viewing.
- An AppExchange roll-up tool, such as the open-source DLRS.
- Apex for complex logic or high volume.

Do not switch to master-detail only for the count, because deleting a partner would then delete its orders.

**Q72. 🟡 Can you create a roll-up on Account that sums Opportunity amounts, even though it is not a normal master-detail?**
Yes. Some standard relationships have built-in roll-up support: Account → Opportunity, Opportunity → Opportunity Product, and Campaign → Campaign Member.

**Q73. 🟡 How can you exclude some child records from a roll-up?**
Use the roll-up's filter criteria. Example: sum Line Total only where Item Status is not "Returned". The filter uses fields on the **child**, so you cannot filter directly on the order's own status.

**Q74. 🔴 You want Line Total calculated automatically as Quantity × Product Price. Can it be a formula and still roll up?**
Not if the formula reads the price from Product. That is a **cross-object** formula, and roll-ups cannot sum those.

**Better design:**
1. Add a Currency field `Unit_Price__c` to `Order_Item__c`.
2. Copy the product's price into it with a before-save Flow when the item is created.
3. Make Line Total the formula `Quantity__c * Unit_Price__c`. Both fields are on the same record, so it can roll up.

This also protects history: if the laptop's price rises next month, old orders keep the price the customer paid.

**Q75. 🟢 What must be true before converting a lookup to master-detail?**
Every existing child record must have a parent filled in, and the object must have fewer than 2 master-detail fields already. After converting, the child loses its Owner field and follows the parent's sharing.

**Q76. 🎯 An object already has 10,000 records and you need a new master-detail field. Salesforce will not let you create one. What do you do?**
1. Create it as a **lookup**.
2. Fill the lookup on all records with Data Loader.
3. Check with a report that none are blank.
4. Use Change Field Type to convert it to master-detail.

**Q77. 🟡 How do you convert master-detail back to lookup?**
First delete the roll-up summary fields on the master that use that child, then change the field type. If it is still blocked, check Deleted Fields and erase the roll-ups there. Record any formulas, reports or flows that use them first.

---

## 8. Schema Builder and custom metadata

**Q78. 🟢 What is Schema Builder?**
A visual drag-and-drop view of objects, fields and relationships. You can also create objects and fields in it. Blue lines are lookups and red lines are master-details.

**Q79. 🎯 You created a field in Schema Builder, but users cannot see it on the record. Why?**
Schema Builder does not add fields to page layouts. Add it to the layout (or to the Lightning page if it uses Dynamic Forms) and check field-level security.

**Q80. 🟢 What is a custom metadata type?**
A type ending in `__mdt` whose records store configuration, such as shipping rates. The records are metadata, so they can be deployed between orgs.

**Q81. 🟡 Compare custom metadata types, custom settings and custom objects.**

| | Custom metadata | Custom settings | Custom object |
|---|---|---|---|
| Best for | Deployable business rules | Values that differ by user, profile or org | Business data |
| Records deploy with change sets | Yes | No, only the definition | No |
| Per user or profile values | No | Yes (hierarchy type) | No |
| Used by business users daily | No | No | Yes |

**Q82. 🎯 Express shipping changes from ₹120 to ₹150. Compare hard-coding with custom metadata.**
Hard-coded: find every flow that uses 120, edit, test, activate and deploy each. With `Shipping_Rate__mdt`: edit one record, and every flow that reads it uses 150.

**Q83. 🎯 Should orders be stored in a custom metadata type because it deploys easily?**
No. Orders are business data: high volume, created daily by users, and needing owners, sharing and reports. Use an object. Custom metadata is for a small set of rules that admins manage.

**Q84. 🟡 How do you read Shipping Rate in a Flow?**
Add a Get Records element on `Shipping_Rate__mdt`, filter where Delivery Speed equals the order's speed, and use the returned Shipping Charge. Handle the case where no record is found. In a formula, you can use `$CustomMetadata`.

**Q85. 🟡 Name four good data model design principles.**
1. Reuse standard objects first.
2. Store each fact once.
3. Choose relationships by ownership, deletion and roll-up needs.
4. Prefer picklists to free text.

---

## 9. Business and project scenarios

*These are invented practice scenarios. They touch on areas RaptBot's site mentions, but they do not describe its real projects.*

**Q86. 🎯 `Customer_Name__c` on Store Order is a text field. What is wrong, and how do you fix it?**
It repeats the problem in Q44: "Priya Verma" and "Priya V" become two customers, and you cannot list all of Priya's orders. Replace it with a lookup to Contact, or to Account if using Person Accounts. Match and load existing orders, check them, then retire the text field.

**Q87. 🎯 A retail client sells one shoe in 5 sizes and 4 colours, each with its own stock. How do you model it?**
Use a parent **Product** (Nike Running Shoes) and a child **Product Variant** with size, colour, SKU and stock. Order Items then point to the variant. A multi-select picklist for sizes would not work, because it cannot hold stock per size.

**Q88. 🎯 Stock is now kept in several warehouses. Where does Stock Quantity go?**
One product is in many warehouses and one warehouse holds many products, so create a junction, **Warehouse Stock**, with master-detail fields to Warehouse and Product plus a Quantity field. A SUM roll-up on Product gives total stock.

**Q89. 🎯 One order is shipped in two packages by two couriers. Does the current model support it?**
No, because Order has only one Delivery Partner lookup. Add a **Shipment** object as a child of Order, with its own Delivery Partner lookup, tracking number and status. If one line can be split across packages, add a Shipment Item object too.

**Q90. 🎯 Finance must see order totals, but warehouse staff must not. How?**
Use field-level security. Hide Total Order Value, Line Total and Unit Price from the warehouse profile or permission set. Removing fields from the page layout is not enough, because users may still see them in reports or through the API.

**Q91. 🎯 A legal firm wants to link many lawyers to many matters, and each lawyer has a role on each matter. Design it.**
Create a **Matter Assignment** junction between Matter and Lawyer, with fields for Role (Lead, Associate), Start Date and Billing Rate. Create the master-detail to Matter first, so ownership follows the matter.

**Q92. 🎯 You are deploying this data model with Copado or a change set. What order do dependencies follow?**
1. Global value set
2. Custom objects
3. Basic fields and picklist dependencies
4. Lookups and master-details
5. Roll-ups and formulas
6. Layouts, tabs, permission sets
7. Custom metadata records

If everything is in one deployment, Salesforce resolves most of this. The usual cause of failure is a missing component, such as the global value set.

**Q93. 🎯 After deployment, the objects are in Production but the sample orders are not. Did it fail?**
No. Orders are data, and deployments move metadata. Load them with Data Loader. The Shipping Rate records **do** move if included, because they are custom metadata.

**Q94. 🎯 In which order do you load data into this model?**
Parents before children: Delivery Partners and Products → Store Orders → Order Items → Cases. Use External IDs (Partner Code, SKU) to link records. Store Order has no External ID, so add one, such as a legacy order number.

**Q95. 🎯 The client wants an Agentforce agent to answer "Where is my order?" How does the data model affect it?**
The agent needs reliable, connected data: Order linked to a real customer, a clean Order Status picklist, and a linked Delivery Partner or Shipment. Free-text names would make answers unreliable. Also add clear field descriptions, and give the agent only the access it needs so one customer cannot see another's orders.

**Q96. 🎯 Customers upload large photos of damaged items, and file storage is filling up. What would you suggest?**
Store the files in external storage such as AWS S3, and keep a record in Salesforce with the Case lookup, file name, type and link. Salesforce stays the place users work. Use secure, expiring links rather than public ones.

**Q97. 🎯 An org has 2 million orders and reports are slow. What data model steps help?**
- Filter on indexed fields such as External IDs, Created Date and lookups.
- Archive old orders to a big object or external storage.
- Avoid very large numbers of children under one parent. Salesforce's common guideline is no more than 10,000.
- Remove unused fields and roll-ups.

**Q98. 🎯 The client insists on master-detail for Delivery Partner because "we want roll-ups". How do you respond?**
Acknowledge the real need, which is the totals. Explain the risk in business terms: "If someone deletes BlueDart, every BlueDart order is deleted too." Then offer a lookup plus a Flow or report that gives the same number. Record the decision.

**Q99. 🎯 A client asks for 40 new fields on Order. What do you ask before building?**
- Who fills in each field, and when?
- Which report, decision or automation uses it?
- Does it already exist, or can a formula derive it?
- Is it about the order, or does it belong on another object?
- What type is it, and who may see it?

Good consulting means building what is useful, not everything requested.

**Q100. 🎯 "Explain the Amazon data model you built" (a likely opening question).**
Sample answer in under a minute:

> "I built an online store model with four custom objects. Store Order holds the order. Product Catalog holds products, with a Category and Sub-Category dependent picklist. Order Item is the junction between them, using two master-detail relationships, and it stores quantity and line total. Roll-ups on Store Order show the total value and number of items. Delivery Partner is linked by lookup, so orders survive if a courier is removed. Complaints use the standard Case object with a lookup to the order. Shipping rates are in a custom metadata type, so an admin can change them without editing automation. If I improved it, I would replace the customer name text field with a lookup to Contact."

---

## Quick revision

**Choosing a relationship**

```
Can one A have many B AND one B have many A?
 ├─ Yes → Junction object
 └─ No  → Should the child be deleted with the parent,
          follow its security, or feed native roll-ups?
           ├─ Yes → Master-detail
           └─ No  → Lookup
```

**Numbers to remember**

| Item | Value |
|---|---|
| Master-detail fields per object | 2 |
| Roll-up summary fields per object | 25 by default, 40 maximum |
| Text field length | 255 |
| Long Text Area | 131,072 |
| Controlling picklist values | Fewer than 300 |
| Deleted custom field recovery | 15 days |

**The 10 to practise aloud first:** Q12, Q25, Q46, Q49, Q50, Q61, Q63, Q74, Q76, Q100
