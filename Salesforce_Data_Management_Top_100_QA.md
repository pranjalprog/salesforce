# Top 100 Q&A: Data Management & Data Quality

**For:** RAIP Dec'26, Admin Session 5 (Amazon E-Commerce use case)

> **About these questions:** RaptBot does not publish a question list, so these are practice questions, not leaked or confirmed ones. They are based on your session notes, common Salesforce Admin interview topics, and typical consulting situations.

**Tags:** 🟢 Basic · 🟡 Intermediate · 🔴 Advanced · 🎯 Scenario

## Contents

| Section | Questions |
|---|---|
| 1. Import tools | 1–14 |
| 2. Preparing CSV files | 15–24 |
| 3. Loading related records | 25–34 |
| 4. External IDs and upsert | 35–43 |
| 5. Duplicate management | 44–57 |
| 6. History and feed tracking | 58–66 |
| 7. Data quality | 67–80 |
| 8. Data 360 and AI | 81–90 |
| 9. Project scenarios | 91–100 |

## ⚠️ Read first: 6 points to fix before the assignment

| In the notes | The issue |
|---|---|
| `order_items.csv` has only Store Order ID, Product ID and Quantity | In Session 2, **Line Total is a required Currency field**. Every row fails unless you add a Line Total column, or have already changed it to a formula or a Flow-filled field. See Q31. |
| Delhivery's Partner Code is **DH-001** | Session 2 used **DL-002**. If that record exists, loading DH-001 creates a second Delhivery. Use DL-002. |
| "SKU is not marked as an External ID" | Session 2 lists it as Required, Unique **and External ID**. Check your org. You may be able to upsert already. |
| Use XLOOKUP to find Store Order IDs | Orders have only an auto number and a customer name, so the file has no reliable key. Add a `Legacy_Order_Number__c` External ID. See Q32. |
| Report on Data Quality Score **below 60** | SKU and Unit Price are required, so every product already scores 40. Only products missing all three other fields appear. Use **below 100**. See Q73. |
| Data Loader handles up to 5 million records | Right for Bulk API. Salesforce's current page says up to **150 million** with Bulk API 2.0. See Q3. |

---

## 1. Import tools

**Q1. 🟢 Which tools can import data into Salesforce?**
Data Import Wizard (in Setup), Data Loader (desktop app), dataloader.io (web) and integration tools such as MuleSoft. For a few records, users can type them in directly.

**Q2. 🟢 Compare Data Import Wizard and Data Loader.**

| | Data Import Wizard | Data Loader |
|---|---|---|
| Where | Browser, in Setup | Installed app |
| Volume | Up to 50,000 records | Millions |
| Objects | Accounts, Contacts, Leads, Campaign Members, custom objects and a few others | Almost all, including Case and Opportunity |
| Delete and export | No | Yes |
| Duplicate matching | Built in | By ID or External ID |
| Can be automated | No | Yes, by command line on Windows |

**Q3. 🟡 How many records can Data Loader handle?**
Salesforce's current page says up to 5 million with Bulk API and 150 million with Bulk API 2.0. Many courses still teach only "5 million", so give both.

**Q4. 🎯 Load 120,000 Order Items. Which tool, and why?**
Data Loader. It is over the wizard's 50,000 limit, needs two parent IDs per row, and gives success and error files.

**Q5. 🎯 Marketing gives you 800 Contacts, and some already exist. Which tool?**
Data Import Wizard. The volume is small, and it can match on Email. Choose "Add new and update existing records".

**Q6. 🟢 Explain insert, update, upsert and delete.**
- **Insert:** create new records.
- **Update:** change existing records. Needs the Salesforce ID.
- **Upsert:** update if a match is found, otherwise insert.
- **Delete:** move records to the Recycle Bin. Needs the ID.

**Q7. 🟡 What is the difference between Delete and Hard Delete?**
Delete sends records to the Recycle Bin, usually for 15 days. Hard Delete removes them permanently. It needs the Bulk API setting and a special permission.

**Q8. 🟡 What is the difference between Export and Export All?**
Export returns active records. Export All also includes records in the Recycle Bin and archived activities.

**Q9. 🟢 What are the success and error files?**
Data Loader creates both after each load. The success file has the ID of each saved record. The error file has the failed rows with the reason. Fix those rows and load only them again.

**Q10. 🟡 If 5 rows out of 1,000 fail, are the other 995 saved?**
Normally yes. Data Loader saves the good rows and reports the bad ones.

**Q11. 🎯 You need to load Cases, but the Data Import Wizard does not offer that object. What do you do?**
Use Data Loader. The wizard does not support Case or Opportunity.

**Q12. 🟢 How do you back up data?**
Setup → Data Export, once or on a schedule, gives CSV files in a zip. You can also export with Data Loader or use a dedicated backup product. Always export before a mass update or delete.

**Q13. 🎯 You ran an update with the wrong file and overwrote 2,000 prices. How do you recover?**
Tell your lead at once and stop further loads. If you exported first, update again from that file using the IDs. If not, use field history for Unit Price if it was tracked, or your latest backup. Then make "export before update" a fixed step.

**Q14. 🟡 What do you check before a large load?**
Backup, field mapping, required fields, validation rules, Flows and triggers, duplicate rules, emails that might be sent, storage space, and a small test load in a sandbox.

---

## 2. Preparing CSV files

**Q15. 🟢 What makes a good import file?**
One row per record, clear headers, no blank or merged rows, correct formats, no duplicates, and saved as CSV UTF-8.

**Q16. 🟢 Why UTF-8?**
It keeps characters such as ₹, é and Hindi text correct. In another format they can turn into symbols like "Ã©".

**Q17. 🟢 Which date format is safest?**
`YYYY-MM-DD`, for example 2026-12-28. A date like 05/06/2026 can be read as 5 June or 6 May.

**Q18. 🎯 Partner Code 00123 became 123 after opening the CSV in Excel. How do you prevent it?**
Excel treated it as a number. Import the file with that column set to **Text**. The same applies to phone numbers and PIN codes, and long numbers can turn into 9.87E+09.

**Q19. 🟢 How do you load a checkbox?**
Use TRUE/FALSE or 1/0.

**Q20. 🟢 How do you load a multi-select picklist?**
Separate the values with semicolons: `Black;White;Blue`.

**Q21. 🎯 A load fails with "bad value for restricted picklist field". What does it mean?**
The file has a value that is not in the list, such as "NORTH" or "North " with a space. Correct the file. Add a new value to Salesforce only if the business approves it.

**Q22. 🎯 Same error, but the value does exist on the field. Why?**
It may be inactive, or not available for the record's **Record Type**.

**Q23. 🔴 You left a column blank to clear old values, but nothing changed. Why?**
By default Data Loader ignores blank cells. Turn on **Insert Null Values** in its settings, or use `#N/A` in the cell when using the Bulk API.

**Q24. 🎯 A client sends an Excel file with merged cells, three sheets and totals. What do you do?**
Keep the original untouched. Make a copy, split it into one file per object, remove totals and merged cells, standardise values, remove duplicates, and ask the client about anything unclear.

---

## 3. Loading related records

**Q25. 🟢 In what order do you load our e-commerce data?**
1. Delivery Partners
2. Products
3. Store Orders
4. Order Items

Contacts are separate, because Store Order has no Contact lookup. They can go at any time.

**Q26. 🟢 Why must parents be loaded before children?**
A child must point to a parent that already exists. An Order Item without an order or product is rejected, because both are master-detail.

**Q27. 🟢 Can you put "BlueDart Express" in the Delivery Partner column?**
Not with Data Loader. It needs the partner's Salesforce ID or an External ID. Names are not unique.

**Q28. 🟢 How do you find parent IDs?**
Export the parents with their key and ID, then use XLOOKUP in Excel to bring the ID into the child file.

**Q29. 🟡 Write the XLOOKUP that finds a Product ID from an SKU.**

```
=XLOOKUP(B2, Products!$A:$A, Products!$B:$B, "NOT FOUND")
```

Column A holds the SKUs and column B the IDs. "NOT FOUND" makes missing parents easy to filter before loading.

**Q30. 🔴 VLOOKUP gives the wrong parent for some rows when using 15-character IDs. Why?**
15-character IDs are case-sensitive, but Excel lookups are not, so two different IDs can look the same. Use **18-character** IDs, which Data Loader exports.

**Q31. 🎯 All 50 Order Items fail with "Required fields are missing: [Line_Total__c]". Why, and what are the fixes?**
Line Total is a required Currency field, and the file has no such column. Either:
- Add a Line Total column, calculated in Excel as quantity × price.
- Or use the Session 4 design: copy the price onto the item with a Flow and make Line Total a formula.

**Q32. 🎯 You loaded 25 orders. How do you match their new IDs to rows in order_items.csv?**
Order Number is generated by Salesforce, so it is not in your file, and customer names can repeat. Add `Legacy_Order_Number__c` (Text, Unique, External ID), fill it in both files, and match on it. For a one-time load, the success file also shows each original row with its new ID.

**Q33. 🔴 Loading Order Items gives "UNABLE_TO_LOCK_ROW" errors. Why?**
Batches running at the same time are updating the same parent, for example its roll-up. **Sort the file by Store Order ID**, so items of one order stay together. Then try smaller batches or serial mode.

**Q34. 🎯 You loaded orders before their partners, and Delivery Partner is blank. Do you delete and reload?**
No, because the field is a lookup and the orders were saved. Load the partners, then run an **update** with the Order ID and Delivery Partner ID. For Order Items this could not happen, because master-detail would have rejected them.

---

## 4. External IDs and upsert

**Q35. 🟢 What is an External ID?**
A field that holds a record's key from another system, such as a SKU or partner code. It is indexed and can be used to match records.

**Q36. 🟢 Which field types can be External IDs?**
Text, Number, Email and Auto Number.

**Q37. 🟢 How does upsert use it?**
It searches for the value. One match: update. No match: insert. More than one match: that row fails.

**Q38. 🟡 Why should an External ID also be Unique?**
To prevent two records having the same key, which would make upsert fail.

**Q39. 🎯 You ran an insert twice by mistake and now have 60 products instead of 30. How could upsert have prevented this?**
With SKU as the External ID, the second run would have updated the same 30. If SKU is Unique, the second insert would also have failed instead of creating copies.

**Q40. 🔴 Can you link a child to its parent without looking up Salesforce IDs?**
Yes. In a Data Loader upsert, map the relationship to the parent's External ID. For example, map Delivery Partner through `Partner_Code__c`, and put BD-001 in the file. No XLOOKUP is needed.

**Q41. 🎯 Is customer Email a good External ID for Contacts?**
It works for simple cases but has risks: people change emails, families share one, and some have none. A customer number from the source system is better. Use Email for duplicate matching.

**Q42. 🎯 The website sends order updates every hour. Insert, update or upsert?**
Upsert with the website's order number as the External ID. It handles both new and changed orders, and running it again does not create copies.

**Q43. 🎯 SKU was "sku-1001" in one file and "SKU-1001" in another. Same product?**
It depends on the field setting. A unique text field can treat values as case-insensitive or case-sensitive. Choose **case-insensitive** and standardise to capitals before loading.

---

## 5. Duplicate management

**Q44. 🟢 What is the difference between a matching rule and a duplicate rule?**
A matching rule defines **how** to spot a duplicate, such as same Email. A duplicate rule defines **what to do** about it, such as block or alert.

**Q45. 🟢 Which do you activate first?**
The matching rule, because the duplicate rule uses it.

**Q46. 🟢 What actions can a duplicate rule take?**
**Block** the save, or **Allow** it, with an optional alert to the user and an optional report entry. You set this separately for create and edit.

**Q47. 🟢 What is the difference between exact and fuzzy matching?**
Exact needs identical values. Fuzzy finds similar ones, such as "Jon" and "John". Use exact for Email and fuzzy for names.

**Q48. 🟡 Which objects support duplicate rules?**
Accounts, Contacts, Leads and custom objects. For other objects, use a unique field, Flow, Apex or an AppExchange tool.

**Q49. 🎯 Create a rule to stop two Contacts having the same Email.**
1. Setup → Matching Rules → New → Contact, with Email = Exact. Activate it.
2. Setup → Duplicate Rules → New → Contact.
3. On create: Block. On edit: Allow with alert and report.
4. Choose the matching rule, write a clear message and activate.
5. Test by creating and editing.

**Q50. 🟡 Should a matching rule treat two blank Emails as a match?**
No. If "Match Blank Fields" is on, every Contact without an email could match the others. Leave it off.

**Q51. 🎯 A family shares one email address, and your rule blocks the second member. What would you change?**
Use Allow with alert instead of Block, or match on Email **and** First Name. Agree the rule with the business.

**Q52. 🎯 Contacts loaded by Data Loader failed because of a duplicate rule set only to "alert". Why?**
A bulk load has no screen to show an alert or let someone click Save, so alerts can end up blocking import rows. Test this before a big load. Options are to clean the file first, use a rule condition that excludes the migration user, or handle the flagged rows separately.

**Q53. 🟡 Do duplicate rules clean up existing duplicates?**
No, they act on create and edit. Find old ones with duplicate jobs (in editions that have them), reports or a tool, and then merge.

**Q54. 🟢 How do you merge Contacts?**
Open the record → View Duplicates → select up to 3 → choose the master and the values to keep → Merge. Related records such as Cases move to the master.

**Q55. 🟡 Which objects have built-in merge?**
Accounts, Contacts and Leads, and Cases if case merge is turned on. Custom objects do not have it.

**Q56. 🎯 How do you decide which Contact is the master in a merge?**
Agree rules first: usually the most complete, most recently active, or linked to the source system. Check each field, because the best phone may be on one record and the best email on another. Export both first, since a merge is hard to undo.

**Q57. 🟡 What are Duplicate Record Sets?**
Groups of records that Salesforce flagged as possible duplicates. They are created when the rule's "Report" option is on. You can review and report on them.

---

## 6. History and feed tracking

**Q58. 🟢 What is Field History Tracking?**
It records changes to chosen fields: old value, new value, who and when.

**Q59. 🟢 What are its limits?**
Up to 20 fields per object. History is kept for 18 months in the interface and up to 24 months through the API.

**Q60. 🟢 How is Feed Tracking different?**
It posts changes to the record's Chatter feed so followers notice them. History is for **auditing**. Feed is for **awareness**.

**Q61. 🟢 How do you turn on history for Store Order?**
Turn on "Track Field History" on the object → Fields & Relationships → Set History Tracking → choose the fields → add the History related list to the page.

**Q62. 🎯 A manager asks who changed ORD-00001 to Shipped last month, but tracking was turned on yesterday. Can you tell?**
No. Tracking starts only when enabled and is not backdated. Last Modified By shows only the latest edit. Turn on tracking for important fields early in a project.

**Q63. 🟡 Which fields cannot be tracked?**
Formula, roll-up summary and auto number fields, plus Created By and Last Modified By. For long text and multi-select picklists, Salesforce records that a change happened but not the values.

**Q64. 🎯 The client wants to track Total Order Value, which is a roll-up. What do you suggest?**
It cannot be tracked directly. Track Quantity and price on Order Item, or use a Flow to copy the total into a normal Currency field and track that.

**Q65. 🎯 A legal client must keep change history for 7 years. Is standard tracking enough?**
No. Use **Field Audit Trail**, a paid add-on, which keeps history until you delete it and tracks up to 200 fields per object. Or export history regularly to external storage.

**Q66. 🟡 What is the difference between Field History and the Setup Audit Trail?**
Field History tracks changes to **records**. The Setup Audit Trail tracks **configuration** changes, such as an admin editing a validation rule, for about 6 months.

---

## 7. Data quality

**Q67. 🟢 Name the six data quality dimensions with examples.**

| Dimension | Example of a problem |
|---|---|
| Completeness | A product has no Category |
| Accuracy | A laptop listed at ₹5,500 instead of ₹55,000 |
| Consistency | "North", "NORTH" and "Northern" |
| Uniqueness | Two Contacts for Priya Verma |
| Timeliness | A delivered order still marked Placed |
| Validity | A quantity of zero |

**Q68. 🟡 What is the difference between accuracy and validity?**
Validity means the value follows the rules. Accuracy means it is true. ₹5,500 is a valid price but wrong for a ₹55,000 laptop. Validation rules catch invalid data, but accuracy needs human or source checks.

**Q69. 🟢 How do you find incomplete records?**
Create a report filtered on blank key fields, such as Category equals blank.

**Q70. 🎯 Your report on products with a blank SKU returns nothing. Is it broken?**
Probably not. SKU is a required field, so new records cannot be blank. Report on **optional** fields such as Category, Sub-Category and Stock Quantity.

**Q71. 🟡 Write a Data Quality Score formula for Product.**

```
IF(ISBLANK(SKU__c), 0, 20) +
IF(ISBLANK(TEXT(Category__c)), 0, 20) +
IF(ISBLANK(TEXT(Sub_Category__c)), 0, 20) +
IF(ISBLANK(Unit_Price__c), 0, 20) +
IF(ISBLANK(Stock_Quantity__c), 0, 20)
```

Return type: Number, 0 decimals. Blank handling: **Treat blank fields as blanks**.

**Q72. 🎯 Products with no stock value still get 20 points for stock. Why?**
The formula is set to "Treat blank fields as zeroes", so the blank looks like 0. Change it to "Treat blank fields as blanks".

**Q73. 🎯 Nearly every product scores above 60, but the data still has gaps. What is wrong with the score?**
SKU and Unit Price are required, so every product starts at 40. Score only **optional** fields, or report on scores below 100. Also remember that the score measures completeness only, not accuracy.

**Q74. 🟢 What is picklist hygiene?**
Keeping values clean: restricted picklists, shared global value sets, no near-duplicates, unused values deactivated and wrong ones replaced.

**Q75. 🟡 Why is "Other" a risky picklist value?**
People choose it to save time, and you learn nothing. Pair it with a required "Please specify" field, and turn common answers into proper values.

**Q76. 🎯 Find orders that may be stuck: marked Placed but more than 7 days old.**
Create a Store Order report: Order Status = Placed AND Order Date less than `LAST 7 DAYS`. Subscribe the operations manager to it weekly.

**Q77. 🎯 Find Shipped or Delivered orders with no Delivery Partner. Why might they exist despite your validation rule?**
They could have been created before the rule, or loaded with the migration bypass. A lookup is also cleared if the partner record is deleted, without the rule running. Correct them with an update.

**Q78. 🟡 Which Salesforce features prevent bad data?**
Required fields, correct data types, restricted picklists, dependent picklists, validation rules, duplicate rules, unique fields, lookup filters, default values and help text.

**Q79. 🎯 The client says, "Just clean the data once before go-live." Your reply?**
Cleaning once helps, but data goes bad again as people move, prices change and users make mistakes. Suggest prevention rules, a data owner for each object, a monthly quality dashboard and regular reviews.

**Q80. 🎯 You found 500 problems but have time for only a few. How do you prioritise?**
By business impact. First, what stops orders, deliveries or payments. Next, what affects management reports or AI answers. Last, cosmetic issues. Fix the cause as well, so the problem does not return.

---

## 8. Data 360 and AI

**Q81. 🟢 What is Data 360?**
Salesforce's data platform, formerly called **Data Cloud**. It connects data from many systems, unifies it into customer profiles, and makes it available to reports, marketing, automation and Agentforce.

**Q82. 🟢 Why would an online store need it?**
Customer data is spread out: contacts in Salesforce, payments in a gateway, browsing on the website and shipments with couriers. Data 360 joins these into one view.

**Q83. 🟡 Explain the flow of data through Data 360.**
1. **Data streams** connect the sources.
2. Data lands in **Data Lake Objects (DLOs)**.
3. It is mapped to **Data Model Objects (DMOs)**.
4. **Identity resolution** links records of the same person.
5. This produces a **unified profile**.
6. **Insights and segments** are built.
7. **Activation** sends them to other tools.

**Q84. 🟡 What is the difference between a DLO and a DMO?**
A DLO stores data in its original structure. A DMO is the standard model it is mapped to, such as Individual or Contact Point Email, so different sources look alike.

**Q85. 🟡 What is identity resolution?**
Matching rules find records of the same person across sources, and reconciliation rules decide which value to show. The result is a unified profile.

**Q86. 🔴 How is identity resolution different from CRM duplicate rules?**
Duplicate rules prevent or flag duplicates **inside one CRM**, and merging removes the extra records. Identity resolution **links** records across systems into a profile and leaves the source records as they are.

**Q87. 🟡 What is zero-copy?**
Data 360 reads data where it already sits, such as Snowflake, Databricks or BigQuery, without copying it first. It reduces duplicate storage and data pipelines.

**Q88. 🟡 What is the difference between a calculated insight and a segment?**
A calculated insight is a measure, such as lifetime spend per customer. A segment is a group, such as customers with three or more orders in 90 days.

**Q89. 🟢 Why does clean data matter for Agentforce?**
The agent answers from your records. If an order is wrongly marked Placed, it tells the customer the wrong thing. With two Priya Vermas, it may use the wrong one.

**Q90. 🎯 A client wants Data 360 to "fix our bad data". What do you say?**
Data 360 connects and unifies data. It does not correct wrong prices or fill in missing categories. Clean the source and add prevention rules first, or at least alongside it.

---

## 9. Project scenarios

*These are invented practice scenarios and do not describe RaptBot's real projects.*

**Q91. 🎯 Describe your full plan for migrating a store's data from Excel to Salesforce.**
1. Study the files and agree what to move.
2. Map each column to a field.
3. Clean and remove duplicates.
4. Back up, and prepare the validation bypass.
5. Test in a sandbox.
6. Load parents, then children.
7. Check counts, totals and sample records with the client.
8. Remove the bypass and hand over the error log.

**Q92. 🎯 How do you prove to the client that a migration succeeded?**
Compare record counts by object, compare totals such as sum of Line Total, check 20 random records field by field, check relationships, and get the client's written sign-off.

**Q93. 🎯 A teammate wants to turn off all validation rules for the load. Your view?**
Avoid it. Users could save bad data meanwhile, and someone may forget to turn them back on. Use a custom permission bypass for the migration user, and correct as much data as possible first.

**Q94. 🎯 During a test load, 3,000 customers received a welcome email. What went wrong, and how do you prevent it?**
An automation ran on create. In sandboxes, keep email deliverability at "System email only". Before a production load, list every Flow and alert on the object and bypass them for the migration user.

**Q95. 🎯 Old orders must keep their original created date. Is it possible?**
Yes. Turn on the permission **"Set Audit Fields upon Record Creation"** and map Created Date when **inserting**. It cannot be changed later. A separate "Original Order Date" field is a simpler choice.

**Q96. 🎯 The client wants all 10 years of orders moved, 8 million records. What do you advise?**
Ask who uses the old ones. Often the last 2 to 3 years are enough in Salesforce, with older data archived in a cheaper store such as AWS S3. This saves storage cost and keeps reports fast.

**Q97. 🎯 A user wants to delete 5,000 old products. What do you check first?**
Product is a master of Order Item, so deleting products also deletes their **order lines** and changes order totals. Export a backup and suggest marking them inactive instead.

**Q98. 🎯 An export contains customer names, emails and phone numbers. How do you handle it safely?**
Export only the columns you need, keep the file in an approved secure place, never send it by personal email or chat, use test data in demos, and delete copies when finished. Follow the client's privacy rules.

**Q99. 🎯 Present your data quality audit to a manager in a few lines.**
Use finding, impact, fix and prevention:

> "12 of 30 products had no Sub-Category, so they were missing from category reports. I filled in all 12 from the supplier list. To prevent it, I suggest making Sub-Category required for new products."

*The numbers are only an example. Use the counts from your own org.*

**Q100. 🎯 "Explain what you did in this session" (a likely opening question).**
Sample answer in under a minute. Change it to match what you actually did:

> "I loaded our online store's data and checked its quality. I loaded delivery partners and products first, then orders, then order items, because children need their parents. I used the Import Wizard for contacts, matching on email, and Data Loader for orders and items, and I corrected failed rows from the error file. I set up a matching rule and a duplicate rule to block contacts with the same email, and tracked changes to order status and delivery partner. Finally, I built reports to find missing or outdated data. I learned that preventing bad data is much easier than cleaning it."

---

## Quick revision

**Common load errors**

| Error | Usual cause |
|---|---|
| REQUIRED_FIELD_MISSING | A required column is empty or not mapped |
| INVALID_OR_NULL_FOR_RESTRICTED_PICKLIST | Value is not in the picklist |
| FIELD_CUSTOM_VALIDATION_EXCEPTION | A validation rule blocked it |
| DUPLICATE_VALUE | A unique field value already exists |
| DUPLICATES_DETECTED | A duplicate rule found a match |
| MALFORMED_ID | A name or wrong value in an ID column |
| UNABLE_TO_LOCK_ROW | Batches updating the same parent |

**Numbers to remember**

| Item | Value |
|---|---|
| Data Import Wizard | 50,000 records |
| Data Loader | 5 million (Bulk API), 150 million (Bulk API 2.0) |
| History tracked fields | 20 per object |
| History kept | 18 months in the interface, 24 by API |
| Records merged at once | 3 |
| Recycle Bin | 15 days |

**The 10 to practise aloud first:** Q2, Q6, Q26, Q32, Q37, Q44, Q60, Q67, Q86, Q100
