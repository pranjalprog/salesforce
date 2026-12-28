# Top 100 Q&A: Users, Object & Field Access

**For:** RAIP Dec'26, Admin Session 7 (Amazon E-Commerce use case)

> **About these questions:** RaptBot does not publish a question list, so these are practice questions, not leaked or confirmed ones. They are based on your session notes, common Salesforce Admin interview topics, and typical consulting situations.

**Tags:** 🟢 Basic · 🟡 Intermediate · 🔴 Advanced · 🎯 Scenario

## Contents

| Section | Questions |
|---|---|
| 1. Security layers | 1–8 |
| 2. Users and licences | 9–25 |
| 3. Login controls, MFA and SSO | 26–39 |
| 4. Profiles and permission sets | 40–52 |
| 5. Object permissions | 53–63 |
| 6. Field-level security | 64–75 |
| 7. Groups, muting and custom permissions | 76–83 |
| 8. Public groups, queues and testing | 84–91 |
| 9. Project scenarios | 92–100 |

## ⚠️ Read first: 7 points to fix before the assignment

| In the notes | The issue |
|---|---|
| Use field-level security to restrict **Unit Price** | Session 2 made Unit Price **Required on the field**. Required fields always have read and edit in field-level security, so you cannot restrict them. See Q68. |
| `PS_Ecom_Order_Read` = Store Order + Order Item only | Order Item is a detail of **both** Store Order and Product. It also needs **Read on Product Catalog**. See Q60. |
| Order Item is governed by its primary master | Users need access to **both** masters. See Q59. |
| Matrix gives Catalog Manager Read on orders, items and partners | Their group contains only the two Product sets. Add the sets, or change the matrix. |
| Fulfilment group includes "Delivery Partner Read" | That set is not in the Task 1 list. Order Fulfilment already gives that Read, so you can leave it out. |
| Store Operations Manager uses `PSG_Ecom_Operations` | Task 2 never defines this group, and the matrix has no row for it. Design it yourself. See Q82. |
| `PS_Ecom_Case_Agent` gives Contact Read | Contact Read also depends on **Account Read**, so add it. See Q61. |

---

## 1. Security layers

**Q1. 🟢 What are the four layers of Salesforce security?**
1. **Org:** who can log in, from where and when.
2. **Object:** which objects they can create, read, edit or delete.
3. **Field:** which fields they can see or edit.
4. **Record:** which individual records they can see.

**Q2. 🟢 Give one tool for each layer.**
Org: MFA, login hours, IP ranges. Object: profiles and permission sets. Field: field-level security. Record: sharing settings, roles and sharing rules.

**Q3. 🟢 What is the principle of least privilege?**
Give each user only the access their job needs, and nothing extra.

**Q4. 🟢 What is the difference between authentication and authorisation?**
Authentication proves **who you are** (password, MFA, SSO). Authorisation decides **what you can do** (permissions, field security, sharing).

**Q5. 🎯 An order is shared with Riya, but she has no Read permission on Store Order. Can she see it?**
No. Object permission is checked first, and sharing cannot give object access.

**Q6. 🎯 Riya has Read on Store Order but sees no records. Why?**
Object access allows her to use the object, but record access may be private. If she does not own the orders and nothing shares them with her, the list is empty.

**Q7. 🟡 Do permissions add up, or does the strictest win?**
Permissions from the profile, permission sets and groups **add up**. If any one of them grants access, the user has it. Muting is the exception, and only inside its own group.

**Q8. 🎯 Do our store's customers need Salesforce users?**
No. They are Contact records. They would need a login only if the company built a customer portal with Experience Cloud, using special external licences.

---

## 2. Users and licences

**Q9. 🟢 What is needed to create a user?**
Last name, alias, email, username, nickname, licence and profile. Also set the time zone, locale and language.

**Q10. 🟢 Must the username be a real email address?**
No. It only needs an email **format** and must be unique across all Salesforce orgs. The email field must be real, because password and verification messages go there.

**Q11. 🎯 "Duplicate Username" appears, but your org has no such user. Why?**
Usernames are unique across **every** Salesforce org, including sandboxes and Trailhead orgs. Add a suffix, such as `riya@store.com.training`.

**Q12. 🟢 Can you delete a user?**
No. You can only deactivate, because records, history and ownership refer to that user.

**Q13. 🟢 What is the difference between freezing and deactivating a user?**

| | Freeze | Deactivate |
|---|---|---|
| Blocks login | Yes, at once | Yes |
| Frees the licence | No | Yes |
| Typical use | Urgent, or while reviewing ownership | Permanent leaver |

**Q14. 🎯 Kabir resigns today with immediate effect. What do you do?**
1. Freeze him at once.
2. List what he owns: open Cases, records, reports, scheduled jobs and queue memberships.
3. Transfer open work to his manager or a queue.
4. Remove him from settings such as default case owner.
5. Deactivate him, and remove access to connected systems.

**Q15. 🎯 Salesforce will not let you deactivate a user. Why?**
They are used in a setting, such as default case owner, default lead owner or an approval or workflow recipient. Replace them there first. Freeze them in the meantime.

**Q16. 🟡 What happens to records owned by a deactivated user?**
They stay and are still owned by that user. Others can see them if sharing allows. Transfer the open ones so work continues.

**Q17. 🟢 What is a user licence?**
It sets the maximum features and objects a user can have. Each user has exactly one.

**Q18. 🟡 What is the difference between user, permission set and feature licences?**
- **User licence:** the base, one per user.
- **Permission set licence:** adds a specific product capability, used with permission sets.
- **Feature licence:** a checkbox on the user, such as Knowledge User or Marketing User.

**Q19. 🟢 What is the difference between the Salesforce and Salesforce Platform licences?**
The full Salesforce licence includes standard Sales and Service objects such as Lead, Opportunity and Case. Platform is mainly for custom apps plus some core objects such as Account and Contact, and costs less. Check the exact limits in your org.

**Q20. 🎯 Which licence does each persona need?**
Support works on Cases, so a full Salesforce licence. Catalog, Fulfilment, Finance and Operations use custom objects, so Platform may be enough.

**Q21. 🎯 You gave a Platform user a permission set with Case access, and it failed. Why?**
A permission set cannot go beyond the user's licence. Move them to a full licence, or remove Case from their job.

**Q22. 🎯 Your training org does not have enough licences for all five personas. What do you do?**
Check Setup → Company Information for what is left. Deactivate an unused user to free one, then reuse it for the next persona. Freezing does not free a licence. Record this fallback in your assignment.

**Q23. 🟢 Where do you check licence usage?**
Setup → Company Information → User Licenses shows total, used and remaining.

**Q24. 🟡 What is the difference between a role and a profile?**
A profile controls what a user can **do**. A role controls which records they can **see**, through the hierarchy. Profile is mandatory, role is optional.

**Q25. 🎯 A new user did not get the welcome email. What do you check?**
The email address for typing mistakes, spam folder, whether "Generate new password and notify user immediately" was ticked, the email deliverability setting (sandboxes often restrict it), and whether the user is active. Then click Reset Password.

---

## 3. Login controls, MFA and SSO

**Q26. 🟢 Where are login hours set?**
On the profile. Users cannot log in outside those hours.

**Q27. 🟡 A user is working when their login hours end. What happens?**
They cannot continue working. They may still see the current page, but any further action is blocked.

**Q28. 🟢 What is the difference between profile Login IP Ranges and org-wide Trusted IP Ranges?**

| | Profile Login IP Ranges | Trusted IP Ranges (Network Access) |
|---|---|---|
| Applies to | Users with that profile | Whole org |
| Login from outside the range | **Blocked** | **Allowed**, with identity verification |

**Q29. 🎯 You added your office IP to Trusted IP Ranges. Does it stop staff logging in from home?**
No. It only reduces verification prompts at the office. To block other places, use Login IP Ranges on the profile.

**Q30. 🎯 How can you lock yourself out while testing IP ranges, and how do you avoid it?**
By adding a range to your **own** profile that does not include your current IP. Test on a separate test profile, and keep another admin session open.

**Q31. 🟡 What does "Lock sessions to the IP address from which they originated" do?**
If the user's IP changes during a session, the session ends. It is safer, but it can annoy users on mobile networks or VPNs.

**Q32. 🟢 What is MFA?**
Multi-factor authentication: two or more proofs of identity, usually something you know (a password) and something you have (a phone app or security key).

**Q33. 🟢 Which MFA methods does Salesforce accept?**
Salesforce Authenticator, other authenticator apps with time-based codes, security keys, and built-in methods such as fingerprint or face recognition. Codes by email or SMS do not count as MFA.

**Q34. 🔴 What changed for MFA in 2026?**
Salesforce began enforcing two levels from mid-2026:
- **All employee users:** MFA on interface logins, both direct and SSO.
- **Privileged users** (System Administrator profile, or permissions such as Modify All Data, View All Data, Customize Application or Author Apex): **phishing-resistant** MFA, such as passkeys, security keys or built-in authenticators.

Enforcement dates were staged, so check Salesforce Help for your org.

**Q35. 🔴 Why are app codes not enough for admins now?**
A fake login page can trick someone into typing a code or approving a prompt. Passkeys and security keys work only on the genuine website, so a fake page cannot use them.

**Q36. 🟢 What is SSO?**
Single Sign-On lets staff log in once through a company identity provider, such as Microsoft Entra ID or Okta, and open Salesforce without a separate password.

**Q37. 🟡 In SSO, what are the identity provider, service provider, SAML and My Domain?**
- **Identity provider:** checks the user (Okta).
- **Service provider:** the app being opened (Salesforce).
- **SAML / OpenID Connect:** the standards they use to exchange trust.
- **My Domain:** your org's own login address, needed for SSO.

**Q38. 🎯 A user says "I can't log in". What is your first step?**
Open **Login History** on the user and read the status. It shows the reason, such as invalid password, locked out, restricted IP, outside login hours or frozen. Fix that cause rather than guessing.

**Q39. 🎯 The company's SSO provider is down and nobody can log in. How should you have prepared?**
Keep at least one admin account that can log in directly with its own strong MFA, stored and monitored securely. If you enforce "SSO only", exclude that emergency account.

---

## 4. Profiles and permission sets

**Q40. 🟢 What is a profile?**
The base set of settings for a user. Every user has exactly one.

**Q41. 🟢 What is a permission set?**
An extra bundle of access added on top of the profile. A user can have none or many.

**Q42. 🟢 Compare them.**

| | Profile | Permission set |
|---|---|---|
| Per user | Exactly one | Zero or many |
| Login hours, login IP ranges | Yes | No |
| Page layout assignment, default record type | Yes | No |
| Object and field permissions | Possible | Recommended |
| Can remove access | No | No |

**Q43. 🟢 Why is a minimum access profile plus permission sets better than many custom profiles?**
You build each capability once and reuse it. Changes are made in one place, access is easier to audit, and people start with nothing they do not need.

**Q44. 🟡 Is Salesforce removing permissions from profiles?**
It planned to in Spring '26 but **cancelled that deadline**. Permissions still work on profiles. Salesforce still recommends permission sets, so use them for new work.

**Q45. 🎯 One permission set gives Read on Store Order and another gives Edit. What does the user have?**
Read and Edit, because permissions add up.

**Q46. 🎯 The profile gives Delete on Store Order. Can a permission set take it away?**
No. Permission sets only add. Remove Delete from the profile, and grant it by permission set to the few who need it.

**Q47. 🟢 Can you edit the standard profiles?**
Mostly not: their object permissions cannot be changed. Clone one, ideally Minimum Access, and edit the copy.

**Q48. 🎯 A teammate clones System Administrator for the Finance Analyst and plans to untick things. Your view?**
It is risky. The clone starts with powerful permissions such as Modify All Data, and it is easy to miss one. Start from Minimum Access and add only what Finance needs.

**Q49. 🎯 Neha needs Finance access for two weeks while Meera is on leave. How?**
Assign the Finance permission set group to Neha with an **expiry date**. It ends by itself, so nobody has to remember.

**Q50. 🟡 Should permission sets be built per person, per job or per capability?**
Per capability, such as "Manage Product Catalog". Then combine them into a permission set **group** per job, such as Catalog Manager.

**Q51. 🎯 A user has Read on an object but cannot find it in the app. Why?**
The tab is hidden, or the app is not assigned. Give tab visibility and app access in the permission set as well.

**Q52. 🎯 A user can create orders but gets the wrong page layout. Can you fix it with a permission set?**
No. Layouts are assigned by profile and Record Type. Change the assignment on the profile, or use Dynamic Forms with visibility rules based on a permission.

---

## 5. Object permissions

**Q53. 🟢 What are the basic object permissions?**
Create, Read, Edit and Delete, plus View All and Modify All.

**Q54. 🟢 What do View All and Modify All do?**
View All lets the user see every record of that object, ignoring sharing. Modify All lets them also edit, delete, transfer and share every record.

**Q55. 🟡 What is the difference between "Modify All" on an object and "Modify All Data"?**
Modify All applies to one object. Modify All Data is a system permission that covers **every** object and should stay with administrators.

**Q56. 🟢 Which permissions depend on others?**
Edit needs Read. Delete needs Read and Edit. Modify All needs all of them. Salesforce ticks these automatically.

**Q57. 🎯 A user cannot see one order, and a colleague suggests View All. Your reply?**
No. That opens every order to fix one. Find out why the record is not shared, and use a role, sharing rule or manual share.

**Q58. 🎯 Riya can Read and Edit orders, but her Delete button is missing. Is it a bug?**
No. She has no Delete permission, which is what our design intends. Orders are cancelled through Order Status, not deleted.

**Q59. 🔴 What access does a user need to see an Order Item?**
Read on Order Item, plus access to **both** masters: the Store Order and the Product. The primary master sets the owner and look, but access depends on both.

**Q60. 🎯 You try to save `PS_Ecom_Order_Read` with Read on Order Item, and Salesforce asks for Read on Product Catalog too. Why?**
Order Item is a detail of Product Catalog. Permission to a detail object depends on Read for its masters. Add Product Catalog Read to the set.

**Q61. 🎯 You give the support team Contact Read, and Salesforce also requires Account Read. Why?**
Contacts belong to Accounts, so Contact permission depends on Account Read. Include both in the Case Agent set.

**Q62. 🎯 Kabir can see the Case, but the Store Order lookup shows only a name or cannot be opened. Why?**
He lacks Read on Store Order or access to that order record. Give Order Read, and check record sharing.

**Q63. 🟡 Do reports and Data Loader respect object permissions?**
Yes. They show and change only what the user is allowed to. Users also need extra permissions, such as Run Reports, Export Reports or API Enabled.

---

## 6. Field-level security

**Q64. 🟢 What is field-level security?**
It controls whether a user can see or edit a field: hidden, read-only or editable.

**Q65. 🟢 Where does it apply?**
Record pages, list views, reports, search, API and Data Loader.

**Q66. 🟢 Why is it stronger than removing a field from the layout?**
A layout changes only one screen. The field can still be reached in reports, list views or the API. Field-level security applies in all of them.

**Q67. 🟡 A field is required on the page layout but read-only in field-level security. What does the user see?**
Read-only. Field-level security overrides the page layout.

**Q68. 🔴 You try to make Unit Price read-only for Fulfilment, but the field-level security boxes cannot be changed. Why?**
Unit Price is **Required at field level**. Such fields always have read and edit, because Salesforce must be able to save a value.

**What to do:**
- If you only need to stop **editing**: give Fulfilment only Read on the Product object.
- If you need to **hide** the price: untick Required on the field, make it mandatory for catalog users with a validation rule, then set field-level security.

**Q69. 🟡 Which fields can you never make editable through field-level security?**
Formula, roll-up summary and auto number fields, and most system fields such as Created By. You can still choose who **sees** formulas and roll-ups.

**Q70. 🎯 Fulfilment must not edit Total Order Value. Do you need to do anything?**
Not for editing, because roll-ups are always read-only. You only decide whether they may see it.

**Q71. 🔴 Total Order Value is hidden from a user, but they can see each Line Total. Is the data safe?**
No. They can add up the lines. Protect every field that reveals the same information, including Line Total, item price, formulas and reports.

**Q72. 🎯 You set a field to read-only on one permission set, but the user can still edit it. Why?**
Another permission set, group or the profile grants Edit, and access adds up. Open the user's access summary, find what grants it, and remove it there.

**Q73. 🔴 Can a Flow show or change a field that the user cannot access?**
Yes, if it runs in **system context**. Record-triggered Flows do this, and screen Flows can be set to. Check what a Flow displays, and choose the right "How to Run the Flow" setting.

**Q74. 🎯 You created a new field, but users cannot see it, even though it is on the layout. Why?**
Field-level security was not granted. Add Read, and Edit if needed, in the right permission set. Admins often miss this because their own access is wide.

**Q75. 🎯 Finance can see order values but must not change status. How do you set it up?**
Give only **Read** on Store Order. Without object Edit, no field can be edited. If Finance later needs to edit one field, grant object Edit, then keep every other field read-only.

---

## 7. Groups, muting and custom permissions

**Q76. 🟢 What is a permission set group?**
A bundle of permission sets for one job. You assign the group once rather than assigning many sets.

**Q77. 🟢 What is a muting permission set?**
A set inside a group that switches off chosen permissions **for that group only**. The original permission sets do not change. Each group can have one.

**Q78. 🎯 Remove Delete from the Fulfilment persona without changing the reusable permission set.**
Open the group → Muting Permission Set in Group → New → mute Delete on Store Order → wait for status Updated → test.

**Q79. 🎯 You muted Delete, but Riya can still delete orders. Why?**
She gets Delete from somewhere else: her profile, a directly assigned permission set or another group. Muting does not affect those.

**Q80. 🟡 What do the group statuses mean?**
**Updated:** ready. **Outdated:** changes need recalculating. **Updating:** in progress. **Failed:** there is a problem to fix. Test only when it says Updated.

**Q81. 🟢 What is a custom permission?**
A named yes/no switch that you create and give through a permission set. Validation rules, Flows, page visibility rules and Apex can check it. Example: `Bypass_Ecommerce_Validations`.

**Q82. 🎯 Design `PSG_Ecom_Operations` for the Store Operations Manager.**
Combine: Product Catalog Read, Order Read, Order Fulfilment and Delivery Partner Manage. Mute Delete. Do not include Case access on a Platform licence. To see every order, use the role hierarchy or sharing rules instead of View All.

**Q83. 🎯 `View_Order_Financials` hides the financial section on the page. Is the data secure?**
No. It changes only what the page shows. Field-level security must also be set. Use the custom permission for the user experience, and field-level security for protection.

---

## 8. Public groups, queues and testing

**Q84. 🟢 What is a public group?**
A named collection of users, roles or other groups. It is used to share records and report folders with many people at once.

**Q85. 🟢 What is a queue?**
A shared holding place that **owns** records until someone takes them. Example: new Cases wait in `ECOM_Unassigned_Cases`.

**Q86. 🟢 What is the difference between a public group and a queue?**
A queue can own records. A public group cannot, and is used only for giving access.

**Q87. 🎯 Can an Order Item be owned by a queue?**
No. It is the detail in a master-detail relationship, so it has no Owner field.

**Q88. 🟡 Can a Store Order be placed in a queue?**
Yes. It has its own owner, because its link to Delivery Partner is only a lookup. Add Store Order to the queue's supported objects, for example an "Orders to Pack" queue.

**Q89. 🟢 What is Login As?**
It lets an admin log in as another user to see what they see. Turn on "Administrators Can Log in as Any User" in Login Access Policies, or have the user grant access.

**Q90. 🟢 How do you see all the access a user has?**
Open the user and use the access summary, which shows combined object, field, user and custom permissions, and helps you find which set grants them.

**Q91. 🟡 How should you test access?**
Log in as each persona. Test what they **can** do and what they must **not** be able to do. Check record pages, reports, list views and search, then record the results.

---

## 9. Project scenarios

*These are invented practice scenarios and do not describe RaptBot's real projects.*

**Q92. 🎯 A client has 40 profiles for 120 users. How do you clean this up?**
1. List the users and permissions of each profile.
2. Find what jobs people really do.
3. Build capability permission sets and one group per job.
4. Move one team first and test with real users.
5. Move them to a minimum access profile, then retire old profiles.

**Q93. 🎯 Twelve people have the System Administrator profile. What is the risk, and what do you do?**
Any of them can export, delete or change everything by mistake, or if their account is stolen. Ask what each one needs, keep only a few real admins, and give the others specific permissions. Privileged users also need stronger MFA.

**Q94. 🎯 A manager emails, "Give Riya admin access urgently, she can't edit an order." What do you do?**
Find the real problem first. Check her Edit permission, field access, record access and any validation error. Give the smallest fix. Admin access is not a troubleshooting tool.

**Q95. 🎯 Kabir moves from Support to Finance. What do you change?**
**Remove** the Support group and add the Finance one. Also update his role, public groups, queues, manager and licence, and hand over open Cases. Forgetting the removal lets access pile up over time.

**Q96. 🎯 An integration connects the website to Salesforce. Which user should it use?**
A dedicated integration user, not a person's account. Give it only the objects and fields it needs, ideally with an integration licence and API-only access. If a person leaves, the integration then keeps working, and its changes are easy to trace.

**Q97. 🎯 You deployed permission sets to production, but users still have no access. Why?**
Deployment moves the permission set, not the **assignment**. Assign the sets or groups to users in production. Also check the licences and that the group status is Updated.

**Q98. 🎯 How do you gather access requirements from a client?**
Make a matrix: jobs across one side and objects across the other, with Create, Read, Edit and Delete in each cell. Then list sensitive fields and ask who sees and edits each. Get it approved before building, then use it as your test plan.

**Q99. 🎯 An auditor asks, "Who can edit product prices, and who approved it?" How do you answer?**
Show the permission sets that give Edit on Product, the users assigned, the approved access matrix, the Setup Audit Trail for recent changes, and field history on Unit Price. Remember that because the field is required, anyone with object Edit can change it.

**Q100. 🎯 "Explain what you built in this session" (a likely opening question).**
Sample answer in under a minute. Change it to match what you actually did:

> "I set up secure access for our online store's team. I created users for each job with suitable licences, and controlled login with hours, IP ranges and MFA. Everyone has a minimum access profile. I built permission sets for each capability, such as reading orders or managing products, and grouped them by job. For example, Fulfilment can edit orders but not delete them, and Finance can only read. I used field-level security for sensitive fields, because a page layout only hides them on screen. I also learned that required fields can't be restricted this way. Finally, I logged in as each user to check what they could and could not do."

---

## Quick revision

**Which tool do I use?**

| Need | Use |
|---|---|
| Block login outside working hours | Login Hours on the profile |
| Block login from other places | Login IP Ranges on the profile |
| Reduce verification at the office | Trusted IP Ranges |
| Stop someone logging in right now | Freeze |
| Extra access for some users | Permission set |
| All access for one job | Permission set group |
| Remove one permission from a group | Muting permission set |
| Truly hide a field | Field-level security |
| Temporary access | Assignment with expiry date |
| Shared ownership of new work | Queue |

**"Why can't the user see it?" checklist**

1. Licence supports the object?
2. Object Read permission?
3. Access to both masters, if it is a junction?
4. Record shared with the user?
5. Field-level security?
6. Tab and app visible?
7. Page layout or visibility rule?

**The 10 to practise aloud first:** Q1, Q13, Q28, Q34, Q43, Q45, Q66, Q68, Q79, Q100
