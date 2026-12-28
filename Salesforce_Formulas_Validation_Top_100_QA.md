# Top 100 Q&A: Formulas & Validation Rules

**For:** RAIP Dec'26, Admin Session 4 (Amazon E-Commerce use case)

> **About these questions:** RaptBot does not publish a question list, so these are practice questions, not leaked or confirmed ones. They are based on your session notes, common Salesforce Admin interview topics, and typical consulting situations. Check every formula with **Check Syntax** in your own org, because API names may differ.

**Tags:** 🟢 Basic · 🟡 Intermediate · 🔴 Advanced · 🎯 Scenario

## Contents

| Section | Questions |
|---|---|
| 1. Formula field basics | 1–14 |
| 2. Common functions | 15–32 |
| 3. Cross-object formulas | 33–43 |
| 4. Validation rule basics | 44–58 |
| 5. Write-the-rule scenarios | 59–74 |
| 6. Validation bypass | 75–82 |
| 7. Roll-up summary vs Flow | 83–92 |
| 8. Project scenarios | 93–100 |

## ⚠️ Read first: 6 points where the notes need care

| In the notes | The issue |
|---|---|
| Line Total = `Quantity__c * Product__r.Unit_Price__c`, then Total Order Value = SUM of Line Total | **These two do not work together.** A roll-up cannot sum a cross-object formula. See Q87 for the fix. |
| `Order_Status__c = "Shipped" \|\| Order_Status__c = "Delivered"` in the operators table | A picklist cannot be compared with `=`. Use `ISPICKVAL` or `TEXT`. See Q20. |
| Bypass permission lets you load a legacy product with a **missing price** | Unit Price is **Required on the field**, and a bypass skips only validation rules. The record still fails. See Q79. |
| `Stock_Quantity__c > 0 && Is_Active__c` | Is Active is on Delivery Partner, not Product, in the Session 2 model. Add the field to Product first. |
| Close Reason rule uses only `ISCHANGED(Status)` | A Case **created** as Closed gets through. Add `ISNEW()`. See Q67. |
| `BLANKVALUE(field, 0)` with "Treat blank fields as zeroes" | With that setting, blanks are already 0, so the function does nothing. See Q9. |

---

## 1. Formula field basics

**Q1. 🟢 What is a formula field?**
A read-only field whose value Salesforce calculates from other fields. Users cannot type in it.

**Q2. 🟢 When is it calculated?**
When the record is read: opened, reported on or queried. The value is always current and is not saved in the record like normal data.

**Q3. 🟢 Which return types are available?**
Text, Number, Currency, Percent, Date, Date/Time, Time and Checkbox. There is no picklist return type.

**Q4. 🟢 Write a formula to show stock status.**

```
IF(Stock_Quantity__c = 0, "Out of Stock",
  IF(Stock_Quantity__c < 10, "Low Stock", "In Stock"))
```

**Q5. 🟢 What are the main benefits of formula fields?**
No manual calculation, no typing mistakes, one definition for everyone, and the value updates by itself.

**Q6. 🟡 Can a user, Data Loader or Flow write a value into a formula field?**
No. It is always read-only. To change the result, change the source fields.

**Q7. 🟡 A formula field uses TODAY(). Does the record's Last Modified Date change every day?**
No. The displayed value changes, but the record is not edited. For the same reason, it does not start a record-triggered Flow.

**Q8. 🎯 "Send an email when Days Since Order reaches 7." You already have the formula field. Will a normal record-triggered Flow work?**
No, because nobody edits the record on day 7. Use a **scheduled path** on a record-triggered Flow (7 days after Order Date) or a scheduled Flow that finds matching orders each day.

**Q9. 🟡 Explain "Treat blank fields as zeroes" and "Treat blank fields as blanks".**

| Setting | Effect |
|---|---|
| As zeroes | Blank numbers count as 0. `ISBLANK` and `BLANKVALUE` cannot detect them, because they already look like 0. |
| As blanks | Blank stays blank, and the result may be blank. Use this if you need to detect missing values. |

**Q10. 🎯 A new product with no stock entered shows "Out of Stock". The client wants "Not Counted". Fix?**
Choose **Treat blank fields as blanks**, and check for blank first:

```
IF(ISBLANK(Stock_Quantity__c), "Not Counted",
  IF(Stock_Quantity__c = 0, "Out of Stock",
    IF(Stock_Quantity__c < 10, "Low Stock", "In Stock")))
```

**Q11. 🟡 What are the size limits of a formula?**
3,900 characters, and 4,000 bytes when saved. There is also a separate limit on **compiled size**, which includes every formula it refers to.

**Q12. 🔴 A formula fails with "Compiled formula is too big". Does splitting it into helper formula fields fix it?**
Not usually. Helper formulas still count towards compiled size. Instead, use `CASE` instead of repeated `IF`, avoid repeating the same field, or fill a normal field with a before-save Flow.

**Q13. 🟢 What good habits should you follow with formulas?**
Use Insert Field, click Check Syntax, add a description and help text, start simple, and test with blanks and zero.

**Q14. 🎯 You want to delete a field, but Salesforce says it is used in a formula. What do you do?**
Use **Where is this used?** on the field, update or remove those formulas and rules, test, then delete it.

---

## 2. Common functions

**Q15. 🟢 What does IF do?**
Tests a condition and returns one of two values: `IF(Stock_Quantity__c > 0, "Available", "Unavailable")`.

**Q16. 🟢 What is the difference between AND and OR?**
AND is true only if all conditions are true. OR is true if at least one is. `&&` and `||` are the same as operators.

**Q17. 🟡 When mixing && and ||, why use brackets?**
`&&` is evaluated before `||`, so without brackets the logic may differ from what you meant.
- `A || B && C` means `A || (B && C)`
- If you want "(A or B) and C", write `(A || B) && C`

**Q18. 🟢 What is the difference between ISBLANK and BLANKVALUE?**
`ISBLANK` returns true or false. `BLANKVALUE` returns the field's value, or a substitute if it is blank: `BLANKVALUE(Discount_Amount__c, 0)`.

**Q19. 🟡 What is the difference between ISBLANK and ISNULL?**
`ISBLANK` works with text fields as well. `ISNULL` does not detect empty text. Always use `ISBLANK` in new formulas.

**Q20. 🟢 How do you check a picklist value?**
`ISPICKVAL(Order_Status__c, "Shipped")` or `TEXT(Order_Status__c) = "Shipped"`. Never use `Order_Status__c = "Shipped"`, which gives a syntax error.

**Q21. 🟡 How do you check whether a picklist is empty?**
`ISBLANK(TEXT(Order_Status__c))` or `ISPICKVAL(Order_Status__c, "")`.

**Q22. 🟡 How do you check a multi-select picklist?**
`INCLUDES(Available_Colors__c, "Black")` returns true if Black is one of the selected values.

**Q23. 🟡 When is CASE better than nested IF?**
When you compare one field with many exact values. It is shorter and easier to read:

```
CASE(Order_Status__c,
  "Placed", "Preparing",
  "Shipped", "On the way",
  "Delivered", "Completed",
  "Cancelled", "Cancelled",
  "Unknown")
```

Use IF for ranges such as "less than 10".

**Q24. 🎯 What is wrong with this formula?**

```
IF(Stock_Quantity__c < 10, "Low Stock",
  IF(Stock_Quantity__c = 0, "Out of Stock", "In Stock"))
```

Zero is also less than 10, so the first condition is met and "Out of Stock" never appears. Put the most specific condition (`= 0`) first.

**Q25. 🟢 Write a formula for days since the order was placed.**
`TODAY() - Order_Date__c`, with return type Number and 0 decimals.

**Q26. 🎯 Delivered orders still show Days Since Order going up every day. How do you stop it?**
Store a `Delivered_Date__c` and use it when it is filled in:

```
IF(ISBLANK(Delivered_Date__c), TODAY(), Delivered_Date__c) - Order_Date__c
```

A Flow can set Delivered Date when the status becomes Delivered.

**Q27. 🟡 What is the difference between TODAY() and NOW()?**
`TODAY()` returns a Date. `NOW()` returns a Date/Time. Do not mix the types. To compare them, convert with `DATEVALUE()`.

**Q28. 🔴 Order Placed Timestamp is a Date/Time. `DATEVALUE()` sometimes shows the previous day for early morning orders in India. Why?**
In formulas `DATEVALUE` works in **GMT**. India is 5 hours 30 minutes ahead, so an order at 2:00 AM IST is still the previous day in GMT. For an India-only business:

```
DATEVALUE(Order_Placed_Timestamp__c + (5.5/24))
```

**Q29. 🟡 What is the difference between ROUND, FLOOR and CEILING?**
For 4.6: `ROUND(4.6, 0)` = 5, `FLOOR(4.6)` = 4, `CEILING(4.6)` = 5. For 4.2: ROUND gives 4 and CEILING gives 5.

**Q30. 🟢 How do you avoid a divide-by-zero error?**
`IF(Quantity__c > 0, Line_Total__c / Quantity__c, 0)`.

**Q31. 🟡 What do ISNEW, ISCHANGED and PRIORVALUE do, and can you use them in a formula field?**
- `ISNEW()`: the record is being created.
- `ISCHANGED(field)`: the field changed in this save.
- `PRIORVALUE(field)`: the value before this save.

They **cannot** be used in formula fields, because a formula field has no "before and after". Use them in validation rules and similar save-time logic.

**Q32. 🔴 Calculate an expected delivery date 3 working days after the order date, skipping weekends.**

```
Order_Date__c + CASE(WEEKDAY(Order_Date__c),
  4, 5,
  5, 5,
  6, 5,
  7, 4,
  3)
```

`WEEKDAY` returns 1 for Sunday up to 7 for Saturday. A Wednesday (4) order adds 5 days and arrives on Monday. Public holidays are not handled, so those need Flow or Apex.

---

## 3. Cross-object formulas

**Q33. 🟢 What is a cross-object formula?**
A formula that reads a field from a related **parent** record through a lookup or master-detail.

**Q34. 🟢 Give an example.**
On Store Order, show the courier's phone: `Delivery_Partner__r.Contact_Phone__c`.

**Q35. 🟢 What is the difference between `Delivery_Partner__c` and `Delivery_Partner__r`?**
`__c` is the lookup field, which holds the parent's record ID. `__r` is the relationship path, used to reach fields on the parent.

**Q36. 🟡 How do you write it for standard relationships?**
Without `__r`. On Contact, use `Account.Name`. On Case, use `Contact.Email`. For the custom lookup on Case, use `Store_Order__r.Name`.

**Q37. 🟢 How do you show the partner's Delivery Zone, which is a picklist, on the order?**
`TEXT(Delivery_Partner__r.Delivery_Zone__c)`, because a formula cannot return a picklist directly.

**Q38. 🟡 Can a formula on Store Order read its Order Items?**
No. Formulas only go **up**, from child to parent. To bring child data up, use a roll-up summary or a Flow.

**Q39. 🟡 What are the limits of cross-object formulas?**
Up to 10 levels of relationships, and by default up to 15 unique relationships per object. That count is shared by formula fields, validation rules, lookup filters and more on the object.

**Q40. 🔴 On Order Item, show the courier's name. How many levels is that?**
Two: Order Item → Store Order → Delivery Partner.
`Store_Order__r.Delivery_Partner__r.Name`

**Q41. 🎯 Priya bought the laptop at ₹55,000. The price is now ₹60,000. Her old order's Line Total changed too. Why, and how do you fix it?**
The formula reads the **current** Product price. A past order must keep its original price. Add `Unit_Price__c` on Order Item, copy the product's price into it with a before-save Flow when the item is created, and calculate from that field.

**Q42. 🎯 An order shows a blank courier zone. What do you check?**
1. Is the Delivery Partner lookup empty?
2. Is the zone blank on the partner record?
3. Is the correct path used?
4. Can the user see the formula field through field-level security?

**Q43. 🔴 A user has no field-level access to a parent's field. Can a formula show them that value?**
Yes. A formula shows its result even if the user cannot see the source fields. So never expose sensitive data, such as cost price, through a formula without restricting access to the formula field itself.

---

## 4. Validation rule basics

**Q44. 🟢 What is a validation rule?**
A formula checked on save. If it returns **TRUE**, the save is blocked and an error message appears.

**Q45. 🟢 Why does TRUE mean error?**
You write the condition for **bad** data. TRUE means "bad data found": red light, stop. FALSE is a green light.

**Q46. 🎯 A trainee wrote `Unit_Price__c > 0` to make sure price is positive. What happens?**
Good prices are blocked and bad prices are saved. The logic is reversed. It should be `Unit_Price__c <= 0`.

**Q47. 🟢 What are the parts of a validation rule?**
Rule name, active checkbox, description, error condition formula, error message and error location.

**Q48. 🟢 Where can the error be shown?**
At the top of the page, or next to a field. Use a field when one field is wrong. Use the top when several fields together cause the problem.

**Q49. 🟡 You chose a field location, but the error appears at the top. Why?**
The field is not on the user's page, or is hidden or read-only for them, so Salesforce has nowhere else to show it.

**Q50. 🟢 What makes a good error message?**
It says what is wrong and how to fix it. Good: "Select a delivery partner before moving the order to Shipped." Bad: "Invalid data."

**Q51. 🟡 Do validation rules run for Data Loader, API and Flow?**
Yes, for all of them, not only the screen. This is why they are stronger than page layout requirements.

**Q52. 🎯 You activated a rule today, but old records still have bad data. Why?**
Rules run only on save. Existing records are not checked until someone edits them. Find them with a report and clean them up.

**Q53. 🎯 After a new rule, a user cannot update the phone number on an old order because of an unrelated error. What happened, and how do you fix it?**
The old record already breaks the new rule, and the rule runs on every save. Either clean the old data, or make the rule fire only when the relevant field changes, or only for records created after a certain date.

**Q54. 🟡 If a record breaks three rules, how many errors does the user see?**
All of them. Salesforce checks all active rules and shows every error together.

**Q55. 🟡 Compare a required field with a validation rule.**
A required field is always mandatory. A validation rule can be conditional, for example "required only when Shipped", with your own message.

**Q56. 🟡 Do validation rules run before or after a before-save Flow?**
After. So a before-save Flow can fill in or correct a value first, and the rule then checks the final value.

**Q57. 🟡 Can a validation rule stop a record being deleted?**
No, it runs on create and edit, not delete. Remove the Delete permission, or use a before-delete Apex trigger. For parent records, set the lookup to "Don't allow deletion".

**Q58. 🟢 How do you test a validation rule?**
Test a good record, a bad record, a blank value and the **boundary** values. For a 1 to 10 rule, test 0, 1, 10 and 11.

---

## 5. Write-the-rule scenarios

*Each formula is the error condition: TRUE blocks the save.*

**Q59. 🎯 Product price must be more than zero.**
`Unit_Price__c <= 0`

**Q60. 🎯 Order quantity must be between 1 and 10.**
`OR(Quantity__c < 1, Quantity__c > 10)`

A common mistake is `AND`. No number is both below 1 and above 10, so the rule would never fire.

**Q61. 🎯 An order cannot be Shipped or Delivered without a delivery partner.**

```
AND(
  OR(
    ISPICKVAL(Order_Status__c, "Shipped"),
    ISPICKVAL(Order_Status__c, "Delivered")
  ),
  ISBLANK(Delivery_Partner__c)
)
```

**Q62. 🎯 Block assigning an inactive courier, but let users edit old orders whose courier was deactivated later.**

```
AND(
  OR(ISNEW(), ISCHANGED(Delivery_Partner__c)),
  NOT(ISBLANK(Delivery_Partner__c)),
  NOT(Delivery_Partner__r.Is_Active__c)
)
```

Without the first line, every old order with an inactive courier becomes impossible to edit.

**Q63. 🎯 Order Date cannot be in the future.**
`Order_Date__c > TODAY()`

**Q64. 🎯 Discount cannot be more than 50%.**
`Discount_Percent__c > 0.5`

Percent fields are used as decimals in formulas. Writing `> 50` would allow anything up to 5,000%.

**Q65. 🎯 SKU must look like SKU-1001.**
`NOT(REGEX(SKU__c, "SKU-[0-9]{4}"))`

**Q66. 🎯 Contact Phone must be a 10-digit Indian mobile number.**

```
AND(
  NOT(ISBLANK(Contact_Phone__c)),
  NOT(REGEX(Contact_Phone__c, "[6-9][0-9]{9}"))
)
```

Test this in your org. For users with a US locale, Salesforce may reformat 10 digits as (987) 654-3210, which would fail the pattern.

**Q67. 🎯 Close Reason is required when a Case is closed, including a Case created as Closed.**

```
AND(
  OR(ISNEW(), ISCHANGED(Status)),
  ISPICKVAL(Status, "Closed"),
  ISBLANK(Close_Reason__c)
)
```

If Close Reason is a picklist, use `ISBLANK(TEXT(Close_Reason__c))`.

**Q68. 🎯 A Delivered order cannot be changed to another status.**

```
AND(
  ISCHANGED(Order_Status__c),
  ISPICKVAL(PRIORVALUE(Order_Status__c), "Delivered")
)
```

**Q69. 🎯 An order can be Delivered only if it was Shipped before.**

```
AND(
  ISPICKVAL(Order_Status__c, "Delivered"),
  OR(
    ISNEW(),
    AND(
      ISCHANGED(Order_Status__c),
      NOT(ISPICKVAL(PRIORVALUE(Order_Status__c), "Shipped"))
    )
  )
)
```

**Q70. 🎯 An order with no items cannot be shipped.**

```
AND(
  ISPICKVAL(Order_Status__c, "Shipped"),
  Total_Items__c = 0
)
```

Total Items is a roll-up, and a rule on the same object can use it.

**Q71. 🎯 Item quantity cannot be changed after the order is shipped.** (rule on Order Item)

```
AND(
  ISCHANGED(Quantity__c),
  OR(
    ISPICKVAL(Store_Order__r.Order_Status__c, "Shipped"),
    ISPICKVAL(Store_Order__r.Order_Status__c, "Delivered")
  )
)
```

This does not stop someone adding a new item. Add an `ISNEW()` condition for that.

**Q72. 🎯 Quantity ordered cannot be more than available stock.** (rule on Order Item)

```
AND(
  OR(ISNEW(), ISCHANGED(Quantity__c)),
  Quantity__c > Product__r.Stock_Quantity__c
)
```

This only checks. It does not reduce stock. A Flow must do that.

**Q73. 🎯 Tracking Number cannot be edited once filled in, except by System Administrators.**

```
AND(
  ISCHANGED(Tracking_Number__c),
  NOT(ISBLANK(PRIORVALUE(Tracking_Number__c))),
  $Profile.Name <> "System Administrator"
)
```

A custom permission is better than a profile name, because names can change and differ by language.

**Q74. 🎯 At least one of Email or Phone must be filled in on a Contact.**
`AND(ISBLANK(Email), ISBLANK(Phone))`

Place the error at the top of the page, because two fields are involved.

---

## 6. Validation bypass

**Q75. 🟢 Why would you need to bypass a validation rule?**
For controlled work such as a data migration, where old records do not meet today's rules.

**Q76. 🟢 Why not just deactivate the rules?**
Then nobody is checked. Users could save bad data during the load, and someone may forget to turn the rules back on.

**Q77. 🟡 Explain the custom permission bypass step by step.**
1. Setup → Custom Permissions → create `Bypass_Ecommerce_Validations`.
2. Add it to a permission set.
3. Assign that set only to the migration user.
4. Add the check to each rule:

```
AND(
  NOT($Permission.Bypass_Ecommerce_Validations),
  Unit_Price__c <= 0
)
```

5. Load and check the data.
6. Remove the assignment.

**Q78. 🟡 Do System Administrators automatically bypass validation rules?**
No. Rules apply to everyone, including admins. They need the custom permission assigned as well.

**Q79. 🎯 The migration user has the bypass, but products with a blank price still fail. Why?**
Unit Price is **Required at field level**. A bypass affects only the validation rules it is written into, not required fields, unique fields, data types or duplicate rules.

**Options:** get the missing prices, load an agreed placeholder with a "Needs Review" flag, or replace the field-level requirement with a validation rule that has the bypass.

**Q80. 🎯 Migration is finished and the bypass removed. Now support cannot edit some migrated orders. Why?**
Those records still contain invalid data, so the rules block each edit. Plan a clean-up: report on invalid records, correct them, or make the rules ignore migrated records using an `Is_Migrated__c` flag.

**Q81. 🟡 Why is a custom permission better than hard-coding a user ID or profile name?**
You can assign or remove it without editing any rule. It works across profiles, is easy to audit, and moves between orgs. User IDs may differ between orgs.

**Q82. 🎯 You used AND and OR in a rule and added the bypass, but it does not work properly. What should you check?**
Brackets. This is wrong:

`NOT($Permission.Bypass) && Quantity__c < 1 || Quantity__c > 10`

The bypass applies only to the first part. Correct:

`NOT($Permission.Bypass) && (Quantity__c < 1 || Quantity__c > 10)`

---

## 7. Roll-up summary vs Flow

**Q83. 🟢 What is the difference between a cross-object formula and a roll-up summary?**
A cross-object formula goes **up**: the child reads its parent. A roll-up goes **down**: the master summarises its children.

**Q84. 🟢 When do you use a roll-up summary, and when a Flow?**
Master-detail with COUNT, SUM, MIN or MAX: use a roll-up. Lookup relationship or more complex logic: use a Flow, or Apex for very high volume.

**Q85. 🟢 Which roll-ups does Store Order need?**
Total Items = COUNT of Order Items (2). Total Order Value = SUM of Line Total (₹55,000 + ₹4,998 = ₹59,998).

**Q86. 🟡 Can a roll-up sum a formula field?**
Yes, if the formula uses only fields on the **same child record** and does not use changing functions such as `TODAY()` or `NOW()`.

**Q87. 🔴 Line Total is `Quantity__c * Product__r.Unit_Price__c`. It does not appear when you create the SUM roll-up. Why, and how do you fix it?**
It is a cross-object formula, and roll-ups cannot use those.

**Fix:**
1. Add a Currency field `Unit_Price__c` on Order Item.
2. In a before-save Flow on create, copy the product's price into it.
3. Change Line Total to `Quantity__c * Unit_Price__c`.
4. Create the roll-up.

This also solves the price history problem in Q41.

**Q88. 🎯 Show the number of open Cases on each Store Order.**
Case → Store Order is a lookup, so no roll-up is available. Create a number field `Open_Case_Count__c`, and a record-triggered Flow on Case that finds the order's open cases, counts them and updates the order.

**Q89. 🔴 Which events must that Flow handle?**
1. Case created with an order.
2. Status changed to or from Closed.
3. Case moved to another order: update **both** the old and new order, using `$Record__Prior`.
4. Case deleted: use a before-delete Flow and leave out the case being deleted.
5. Case restored from the Recycle Bin: record-triggered Flows do not run on undelete, so use Apex or a scheduled recount.

**Q90. 🟡 Is it better for the Flow to add 1 and subtract 1, or to recount?**
Recount. Adding and subtracting drifts over time if one update is missed. Recounting corrects itself.

**Q91. 🔴 Adding an Order Item fails with an error about the **Store Order**. Why?**
Saving the item updates the order's roll-up, which saves the order and can run its validation rules. If the order breaks one of its own rules, the item's save fails too. Fix the order's data, or limit the rule with `ISCHANGED`.

**Q92. 🎯 The client wants Total Order Value to include 18% GST. How?**
Keep the roll-up as the subtotal and add formula fields:
- GST Amount: `Total_Order_Value__c * 0.18`
- Grand Total: `Total_Order_Value__c * 1.18`

If rates differ by product, store the rate on each Order Item and roll up the tax per line. Keep the rate in custom metadata if it may change.

---

## 8. Project scenarios

*These are invented practice scenarios and do not describe RaptBot's real projects.*

**Q93. 🎯 The client says, "Orders are often wrong." How do you turn that into validation rules?**
Ask for real examples, group them by cause and count them. For each one, write the business rule, then the bad condition, message and location. Agree exceptions with the client, test in a sandbox, and introduce the most valuable rules first.

**Q94. 🎯 Users complain there are too many validation errors. What do you do?**
List which rules fire most and ask why. Replace some with better design: default values, picklists, lookup filters, or fields shown only when needed. Remove outdated rules, and improve unclear messages.

**Q95. 🎯 An integration from the website started failing after you added a rule. How do you handle it?**
Read the integration error to find the rule. Decide whether the website should send better data or the rule should exclude the integration user through a custom permission. For the future, test integrations in a sandbox before activating rules.

**Q96. 🎯 Formula, validation rule or Flow? Choose for each.**

| Need | Tool |
|---|---|
| Show days since order | Formula |
| Stop negative stock | Validation rule |
| Reduce stock when an order is placed | Flow |
| Show courier phone on order | Cross-object formula |
| Copy price to the item at purchase | Before-save Flow |
| Total of order items | Roll-up summary |

**Q97. 🎯 You are migrating 50,000 old orders. What is your plan for rules and formulas?**
1. Analyse the old data against all rules and required fields.
2. Clean what you can before loading.
3. Give the migration user the bypass.
4. Load a small sample in a sandbox, then the full set.
5. Load parents before children.
6. Compare record counts and order totals.
7. Remove the bypass and fix flagged records.

**Q98. 🎯 A rule works in the sandbox but fails in production. What could differ?**
Different picklist values, missing fields or relationships, hard-coded IDs, a custom permission not assigned, or older production data the sandbox did not have. Deployments move the permission set, but you still need to **assign** it to users.

**Q99. 🎯 A formula shows #Error! on some records. How do you find the cause?**
Compare a working record with a failing one. The usual causes are dividing by zero or blank, and converting invalid text with `VALUE()`. Add checks such as `IF(Quantity__c > 0, ..., 0)`.

**Q100. 🎯 "Explain what you built in this session" (a likely opening question).**
Sample answer in under a minute:

> "I automated calculations and protected data quality for our online store. Formula fields show stock status and days since order. A cross-object formula shows the courier's zone on the order. Each order item stores the price at purchase, and Line Total multiplies it by quantity, so a roll-up can calculate the order total and old orders keep their price. Validation rules block negative prices, invalid quantities and shipping without a courier. For data migration, I used a custom permission so only the migration user skips the rules. Cases are linked by lookup, so I would use a Flow to count open cases on an order."

---

## Quick revision

**Where each function works**

| Function | Formula field | Validation rule |
|---|---|---|
| IF, CASE, ISBLANK, TEXT, ISPICKVAL | Yes | Yes |
| ISNEW, ISCHANGED, PRIORVALUE | No | Yes |
| REGEX | No | Yes |

**Common mistakes**

| Wrong | Right |
|---|---|
| `Status = "Closed"` on a picklist | `ISPICKVAL(Status, "Closed")` |
| `Discount_Percent__c > 50` | `Discount_Percent__c > 0.5` |
| `AND(Qty < 1, Qty > 10)` | `OR(Qty < 1, Qty > 10)` |
| `Unit_Price__c > 0` in a validation rule | `Unit_Price__c <= 0` |
| `Delivery_Partner__c.Name` | `Delivery_Partner__r.Name` |

**The 10 to practise aloud first:** Q2, Q20, Q24, Q41, Q45, Q53, Q61, Q77, Q87, Q100
