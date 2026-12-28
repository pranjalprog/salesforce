# RAIP Dec'26 -- Salesforce Admin Session 1

## Top 100 Training, Interview and Scenario-Based Questions with Answers

**Focus:** Salesforce Ecosystem, Cloud Computing, CRM, Salesforce
Clouds, Editions, Orgs, Trailhead, Admin roles, Company-Wide Settings,
AgentExchange and RaptBot-oriented scenarios.

**How to use this document:** First understand the concept, then
practise answering aloud in your own words. Scenario answers show a
sensible Admin approach; actual implementation should always be
validated against the client's requirements, Salesforce edition,
licences, security policies and release documentation.

## RaptBot context used for company-oriented questions

RaptBot publicly describes itself as a Salesforce and AWS partner
focused on advisory and engineering. Its published practices include
Salesforce consulting and advisory, cloud/data/AI transformation,
product and software engineering, and managed services. Its Salesforce
capabilities span Sales, Service, Experience, Marketing and Commerce
Cloud, Revenue Cloud/CPQ, Data Cloud, Agentforce, ITSM and integrations.
It also describes work involving AWS, MuleSoft, Dell Boomi, Copado and
custom Salesforce products/accelerators.

This document uses those public service descriptions to create realistic
training scenarios. These are **practice questions, not claims about
RaptBot's confidential interview bank or internal processes**.

Useful company references: - RaptBot website: https://raptbot.com/ -
About RaptBot: https://raptbot.com/about - Salesforce services:
https://raptbot.com/services/salesforce-services - Cloud, Data and AI:
https://raptbot.com/services/digital-transformation - Products and
accelerators: https://raptbot.com/products/ - Careers:
https://raptbot.com/careers

------------------------------------------------------------------------

# Section A -- Cloud Computing, CRM and Salesforce Fundamentals

### 1. What is Salesforce?

**Answer:** Salesforce is a cloud-based Customer Relationship Management
(CRM) platform. It helps businesses manage customer information, sales,
service requests, marketing, commerce and business processes in one
connected system. Organisations can configure standard features, create
custom applications, automate work with Flow and extend the platform
with code and integrations.

### 2. What is cloud computing?

**Answer:** Cloud computing means using computing resources---such as
software, storage, databases and servers---over the internet instead of
owning and maintaining all the infrastructure locally. For example, a
Salesforce user can access customer records through a browser without
installing and maintaining a CRM server.

### 3. What is SaaS?

**Answer:** SaaS stands for Software as a Service. The provider hosts
and maintains the application, and customers use it through the
internet. Salesforce Sales Cloud and Service Cloud are examples. The
customer configures the application and manages its users and data,
while Salesforce manages the underlying platform infrastructure.

### 4. What is PaaS?

**Answer:** PaaS means Platform as a Service. It provides a managed
platform on which developers can build and run their own applications
without managing the complete underlying infrastructure. Salesforce
Platform is an example because developers can build custom objects, Flow
automation, Apex code and Lightning Web Components on it.

### 5. What is the difference between SaaS and PaaS?

**Answer:** SaaS provides a ready-to-use application; PaaS provides a
platform for building or extending applications. For example, a sales
representative uses Sales Cloud as SaaS, while a developer builds a
custom order-management application on Salesforce Platform using PaaS
capabilities.

### 6. What does multi-tenant architecture mean in Salesforce?

**Answer:** Multi-tenancy means multiple Salesforce customers use a
shared underlying infrastructure and platform, while each customer's
data and configuration are logically isolated in its own org. Salesforce
can deliver platform upgrades centrally, while each organisation's
custom metadata remains part of its own org.

### 7. If Salesforce is multi-tenant, can one company see another company's records?

**Answer:** No. Multi-tenancy does not mean customers share access to
each other's business records. Salesforce uses org boundaries and
security controls such as authentication, organisation-level isolation,
object permissions, field-level security and record-level sharing to
protect customer data.

### 8. What is metadata in Salesforce?

**Answer:** Metadata is information that describes how an application is
structured and configured. Objects, fields, page layouts, validation
rules, flows, profiles and permission sets are examples. Metadata
describes the application; business records are the actual data stored
in it.

### 9. What is the difference between metadata and data?

**Answer:** Metadata defines the structure and behaviour of the
application, whereas data represents business information entered into
that structure. In an e-commerce org, a Product object and its SKU field
are metadata; a particular laptop product record is data.

### 10. Why does Salesforce provide three major releases each year?

**Answer:** Salesforce delivers major seasonal releases---Spring, Summer
and Winter---to introduce platform improvements, features and security
or usability changes. Admins should review release notes, assess impacts
on customisations and integrations, and test important business
processes before changes reach production.

### 11. What is CRM?

**Answer:** CRM stands for Customer Relationship Management. It is a
strategy and system for managing a company's relationships and
interactions with current and potential customers across sales,
marketing and customer service. A CRM gives teams a shared view of
customer history and activity.

### 12. Why does a company need a CRM instead of spreadsheets?

**Answer:** Spreadsheets often create duplicate records, disconnected
information, manual updates and limited access control. A CRM
centralises customer information, supports role-based access, provides
activity history, automates processes and offers reports. For an online
store, customer, order and support information can be connected instead
of being scattered across files and emails.

### 13. Give a real-life example of CRM in an e-commerce business.

**Answer:** A customer buys a phone, contacts support because the screen
is damaged and requests a replacement. A CRM can connect the customer's
profile, order details and support Case so the service agent can
understand the issue without searching separate spreadsheets or email
threads.

### 14. What are the main benefits of Salesforce?

**Answer:** Common benefits include centralised data, configurable
business processes, automation, reporting, role-based access,
integration capabilities, scalability and a broad ecosystem of
applications. The actual benefit depends on good requirements, data
quality, security design and user adoption.

### 15. Is Salesforce only used by sales teams?

**Answer:** No. Salesforce supports sales, customer service, marketing,
commerce, partner/customer portals, analytics, integration and custom
business applications. Different Salesforce clouds support different
business functions, and they can be connected where appropriate.

------------------------------------------------------------------------

# Section B -- Salesforce Clouds, Platform and Editions

### 16. What is Sales Cloud used for?

**Answer:** Sales Cloud helps manage sales activities and revenue
pipelines. Typical records include Leads, Accounts, Contacts,
Opportunities, activities and forecasts. For example, a RaptBot
consultant could use Sales Cloud to track a prospective client's journey
from initial enquiry to a signed implementation project.

### 17. What is Service Cloud used for?

**Answer:** Service Cloud helps organisations manage customer support.
It includes capabilities such as Cases, queues, service consoles,
knowledge, routing and service automation. In an e-commerce business, a
damaged-product complaint can be recorded and tracked as a Case.

### 18. What is Marketing Cloud used for?

**Answer:** Marketing Cloud supports customer engagement through
campaigns and personalised communications across channels such as email
and mobile. For example, an online store may send relevant product or
order-related campaigns to eligible customer segments, subject to
consent and communication preferences.

### 19. What is Commerce Cloud?

**Answer:** Commerce Cloud supports digital commerce experiences for B2B
and B2C businesses. Depending on the product and architecture, it can
support storefronts, product catalogues, shopping experiences,
promotions, orders and commerce integrations.

### 20. What is Experience Cloud?

**Answer:** Experience Cloud is used to build secure digital experiences
such as customer portals, partner portals and self-service sites. For
example, an e-commerce customer could log in to a portal to view order
information or raise a support request, subject to the access model.

### 21. What is Data 360, formerly Data Cloud?

**Answer:** Data 360 is Salesforce's data platform for connecting and
unifying data from different sources to create more complete customer
profiles and support activation and AI use cases. It is useful when
customer information is spread across CRM, commerce, marketing and
external systems.

### 22. What is Agentforce?

**Answer:** Agentforce is Salesforce's platform for building and
deploying AI agents that can reason over permitted business context and
perform configured actions. An agent may help answer customer questions
or assist a service team, but its actions must be grounded in reliable
data and governed by permissions, testing and human oversight where
needed.

### 23. What is Salesforce Platform?

**Answer:** Salesforce Platform is the foundation used to create custom
applications and extend Salesforce. Admins can use clicks such as
objects, fields and Flow; developers can use Apex, Lightning Web
Components and APIs when declarative tools are not sufficient.

### 24. What are Tableau, MuleSoft and Slack used for?

**Answer:** Tableau is used for analytics and data visualisation;
MuleSoft supports integration between systems and APIs; Slack supports
workplace collaboration. They complement Salesforce by helping teams
analyse information, connect applications and communicate.

### 25. What is Revenue Cloud or CPQ used for?

**Answer:** Revenue Cloud supports revenue processes across areas such
as quoting, pricing, subscriptions and related commercial workflows. CPQ
means Configure, Price, Quote: it helps sales teams configure products,
apply pricing rules and generate accurate quotes.

### 26. What is an edition in Salesforce?

**Answer:** An edition determines which Salesforce features,
capabilities and limits are available to an organisation. Examples
include Starter, Pro Suite, Enterprise and Unlimited, along with
specialised bundles. The right edition depends on business requirements,
scale, feature needs and budget.

### 27. What is Developer Edition?

**Answer:** Developer Edition is a free, standalone Salesforce org
intended for learning, development and prototyping. It is not a
production environment for running a company's live business. It has
limits and should be used within its intended purpose.

### 28. What is the difference between Enterprise and Unlimited editions?

**Answer:** Both are commercial Salesforce editions, but Unlimited
generally provides a broader set of capabilities, support and limits
than Enterprise. The exact differences can change by product and
contract, so an Admin or consultant should verify the current Salesforce
edition comparison and licence terms before advising a client.

### 29. Can every Salesforce feature be used in every edition?

**Answer:** No. Feature availability and limits vary by edition,
product, licence, add-on and configuration. Before designing a solution,
confirm that the required feature is supported and that the organisation
has the necessary licences and entitlements.

### 30. A client asks for an AI agent. Should an Admin immediately enable Agentforce?

**Answer:** No. First understand the business problem, data readiness,
expected outcomes, permitted actions, security requirements, licence
availability and risks. Then assess whether Agentforce is appropriate,
define guardrails, prototype safely and test before production
deployment.

------------------------------------------------------------------------

# Section C -- Orgs, Environments and Trailhead

### 31. What is a Salesforce org?

**Answer:** An org is an individual Salesforce environment containing
its own users, data, metadata and configuration. A company uses an org
to manage its Salesforce business processes. Different orgs may be used
for production, testing, development or training.

### 32. What is a Production org?

**Answer:** A Production org is the live environment where authorised
users perform real business operations using actual business data.
Changes in production can affect customers and employees, so changes
should follow approval, testing and deployment controls.

### 33. What is a Sandbox?

**Answer:** A sandbox is a separate environment used to develop, test or
validate changes without directly affecting the live production
environment. Sandbox types differ in the amount of data copied and the
storage or refresh capabilities they provide.

### 34. What is a Developer sandbox?

**Answer:** A Developer sandbox is primarily intended for development
and testing of configuration and code. It contains a copy of production
metadata but generally no production business data. It is suitable for
individual development tasks and unit testing.

### 35. What is a Developer Pro sandbox?

**Answer:** Developer Pro provides the same general development purpose
as a Developer sandbox but with more storage capacity. It is useful when
development or testing requires more data or larger test assets, within
the sandbox's limits.

### 36. What is a Partial Copy sandbox?

**Answer:** A Partial Copy sandbox includes production metadata and a
selected sample of production data based on a sandbox template. It is
useful for testing business processes with representative data and for
user acceptance testing.

### 37. What is a Full sandbox?

**Answer:** A Full sandbox is intended to provide a complete copy of
production metadata and data at the time of creation or refresh. It is
useful for realistic staging, performance testing and training. It
requires more storage and has a longer refresh interval than smaller
sandbox types.

### 38. What is the difference between a Developer sandbox and a Full sandbox?

**Answer:** A Developer sandbox is smaller and mainly contains metadata,
making it suitable for development and unit testing. A Full sandbox
copies production data as well as metadata, making it more suitable for
end-to-end, performance and staging tests.

### 39. What is a Trailhead Playground?

**Answer:** A Trailhead Playground is a free Salesforce org connected to
a Trailhead learning account. Learners use it to complete hands-on
challenges and practise Salesforce configuration without using a
company's live production environment.

### 40. What is the difference between Developer Edition and Trailhead Playground?

**Answer:** Both are free learning/development orgs, but they are
created and managed differently. Developer Edition is a standalone org,
while a Trailhead Playground is linked to a Trailhead account and
designed for hands-on learning challenges.

### 41. What is a Scratch org?

**Answer:** A scratch org is a temporary, source-driven Salesforce
environment created for a specific development task. It is commonly used
with Salesforce DX workflows and can be created and discarded as needed.
It is different from a long-lived training Playground.

### 42. Why should we never develop directly in production?

**Answer:** Direct development in production can disrupt live users,
expose incomplete functionality, damage data or cause downtime. A safer
process is to build in a development environment, test changes, obtain
approval and deploy through a controlled release process.

### 43. What is Trailhead?

**Answer:** Trailhead is Salesforce's learning platform. It provides
modules, projects, trails and superbadges that teach Salesforce concepts
through lessons and practical challenges. Learners earn points and
badges as they complete activities.

### 44. What is the purpose of connecting a Playground to Trailhead?

**Answer:** Connecting the correct Playground allows hands-on challenges
to check and validate the configuration made in that org. It also helps
the learner practise in a consistent lab environment across multiple
training sessions.

### 45. A Trailhead challenge says the required field is missing, but you created it in another org. What should you do?

**Answer:** Check which Playground is selected for the challenge. Switch
to the correct RAIP lab org, confirm the field exists there with the
exact required API name and settings, save the configuration, and run
the challenge again.

------------------------------------------------------------------------

# Section D -- Salesforce Roles and Responsibilities

### 46. What does a Salesforce Administrator do?

**Answer:** An Admin configures and maintains the Salesforce org.
Responsibilities include user management, profiles, permission sets,
objects, fields, page layouts, automation, reports, dashboards, data
quality and user support. Admins translate business requirements into
secure, maintainable configurations.

### 47. What does a Salesforce Developer do?

**Answer:** A Developer builds custom functionality when declarative
configuration is insufficient. Common tools include Apex, Lightning Web
Components, SOQL, APIs, integrations and automated tests. Developers
also follow source control and deployment practices.

### 48. What does a Salesforce Consultant do?

**Answer:** A Consultant works with clients to understand business
requirements and design solutions using Salesforce products. A
consultant may lead discovery, process mapping, solution design,
implementation guidance, testing and user adoption.

### 49. What does a Salesforce Architect do?

**Answer:** An Architect owns the high-level technical design. This
includes data modelling, security, integrations, scalability, platform
limits, governance and alignment with business goals. Architects
consider long-term maintainability, not only whether a feature can be
built.

### 50. What does a Business Analyst do?

**Answer:** A Business Analyst gathers and documents business needs,
identifies stakeholders, maps current and future processes, writes user
stories and defines acceptance criteria. This helps the Admin, Developer
and Consultant build the correct solution.

### 51. What does a Release or DevOps Engineer do in Salesforce?

**Answer:** A Release or DevOps Engineer manages source control,
branching, build and deployment pipelines, release approvals and
environment coordination. Tools such as Salesforce DX and Copado can
support controlled, repeatable releases.

### 52. How do Admins and Developers work together?

**Answer:** The Admin usually handles declarative configuration such as
fields, layouts, permissions and Flow. The Developer handles code-based
requirements such as complex Apex logic, custom UI or integrations. They
collaborate on design, testing, security and deployment.

### 53. How is AI changing Salesforce Admin work?

**Answer:** AI can assist with documentation, formula suggestions,
automation design, data analysis and support workflows. However, Admins
still need to validate outputs, understand the data model, enforce
permissions, test behaviour and remain accountable for the solution.

### 54. Will AI replace Salesforce Admins?

**Answer:** AI may automate repetitive configuration and support tasks,
but it does not remove the need for business understanding, security
decisions, solution design, governance, testing and stakeholder
communication. Admins who learn automation, data, integrations and AI
governance can take on more advanced responsibilities.

### 55. A business stakeholder asks for a feature that conflicts with security requirements. What should an Admin do?

**Answer:** Do not bypass security to satisfy the request. Clarify the
business need, explain the risk, consult the security or solution
architect, and propose a safer design such as restricted access,
approval steps or a controlled integration. Document the decision.

------------------------------------------------------------------------

# Section E -- Company-Wide Org Settings

### 56. Where can an Admin update Company Information?

**Answer:** Navigate to **Setup → Company Settings → Company
Information**. This page contains organisation details and important
defaults such as locale, language, time zone and currency locale, along
with information about the org and its licences or storage.

### 57. What is the purpose of the Organization Name?

**Answer:** The Organization Name identifies the Salesforce organisation
in its settings and related system contexts. For the RAIP e-commerce
case study, the required name is **Amazon-Style E-Commerce Store Pvt.
Ltd.**

### 58. What is Default Locale?

**Answer:** Default Locale controls regional formatting conventions such
as dates, numbers and names for new users. For the Jaipur e-commerce
org, English (India) is appropriate so that default formatting follows
Indian conventions.

### 59. What is Default Language?

**Answer:** Default Language determines the default language used for
new users and supported Salesforce user-interface text. In this
assignment, the required language is English.

### 60. What is Default Time Zone?

**Answer:** Default Time Zone sets the default time zone for new users.
For a Jaipur-headquartered business, the required setting is India
Standard Time (Asia/Kolkata), GMT+05:30. Existing users may have their
own personal time-zone settings.

### 61. What is Currency Locale?

**Answer:** Currency Locale controls the currency formatting and, when
the org uses single currency, the organisation's currency setting. For
the RAIP e-commerce case study, use English (India) -- INR.

### 62. Why should we also update our own user locale and time zone?

**Answer:** Company defaults primarily affect new users; existing users
may retain their personal settings. Updating the training user's
personal locale and time zone ensures dates, times and number formats
appear consistently during the assignment and testing.

### 63. What is the Organization ID?

**Answer:** The Organization ID is a unique identifier for a Salesforce
org. It is useful when identifying an environment for support,
integrations or administrative tasks. It should not be confused with a
user's username or an individual record ID.

### 64. What is a fiscal year?

**Answer:** A fiscal year is the 12-month accounting or reporting period
used by an organisation. It may differ from the calendar year.
Salesforce uses fiscal-year settings in reports, dashboards and
forecasting periods.

### 65. What is a standard fiscal year?

**Answer:** A standard fiscal year is a 12-month period based on a
selected starting month. For example, an April-starting year runs from
April through the following March. It is configured using the standard
fiscal-year settings rather than custom fiscal-year periods.

### 66. Why does the RAIP e-commerce org use an April--March fiscal year?

**Answer:** The assignment specifies an Indian financial-year pattern
beginning in April. This aligns fiscal reports and quarter filters with
the organisation's stated reporting calendar.

### 67. What does "named by the ending month" mean for the fiscal year?

**Answer:** It means the fiscal year label is based on the calendar year
in which the fiscal year ends. For example, an April 2026 to March 2027
fiscal year is labelled according to its ending year, subject to the
org's fiscal-year naming option.

### 68. What is the difference between calendar year and fiscal year?

**Answer:** A calendar year runs January to December. A fiscal year is
the business's accounting year and can start in another month. For this
assignment, the fiscal year runs April to March.

### 69. What are Business Hours in Salesforce?

**Answer:** Business Hours define the days and times when an
organisation or team is considered operational, along with a time zone.
Salesforce features such as entitlement milestones and case escalation
can use business hours to calculate working time.

### 70. Why are Business Hours important for support teams?

**Answer:** They help calculate service commitments based on working
time rather than simply elapsed clock time. For example, a support SLA
may count Monday-to-Saturday working hours and pause outside those hours
or during linked holidays, depending on the configured feature.

### 71. What Business Hours are required in the RAIP e-commerce assignment?

**Answer:** Create **E-Commerce Operations** with Monday to Saturday,
9:30 AM to 6:30 PM, Sunday closed, using India Standard Time. Make it
the default Business Hours record.

### 72. What is a Holiday record?

**Answer:** A Holiday record represents a date or period when normal
business operations are suspended. Holidays can be associated with
Business Hours so relevant Salesforce service calculations exclude those
dates or periods.

### 73. Why must holidays be linked to Business Hours?

**Answer:** Creating a Holiday alone does not necessarily make every
Business Hours schedule observe it. Linking the holiday to the relevant
Business Hours record tells the applicable business-time calculations to
treat that date as non-working time.

### 74. Which holidays are specified in the RAIP assignment?

**Answer:** Republic Day -- 26 January 2027; Holi -- the date confirmed
from the applicable 2027 holiday calendar; Independence Day -- 15 August
2027; and Gandhi Jayanti -- 2 October 2027. Verify the Holi date against
the calendar or official holiday list used by the organisation before
creating the record.

### 75. What is single currency in Salesforce?

**Answer:** In single-currency mode, the org uses one corporate currency
for monetary values. For the assignment, the e-commerce org remains on
INR, so product prices and order totals are represented in Indian
rupees.

### 76. What is multi-currency?

**Answer:** Multi-currency allows records to use different currencies.
Salesforce stores currency values with currency context and uses
configured conversion rates for reporting and other supported
calculations. It is useful for organisations operating across countries.

### 77. Why should an Admin obtain client sign-off before enabling multi-currency?

**Answer:** Enabling multi-currency is an important org-level decision
and cannot simply be switched off again. It affects data entry,
reporting, integrations, conversion rates and financial processes, so
the client must approve the design and understand the long-term
implications before activation.

### 78. What is Advanced Currency Management?

**Answer:** Advanced Currency Management supports dated exchange rates
for opportunities, allowing conversion rates to vary over time for
supported opportunity reporting. It is not a general replacement for
designing the organisation's full financial or accounting system.

### 79. What happens if a user's time zone is different from the org's default time zone?

**Answer:** The user may see date/time values displayed according to
their personal time zone. This can cause apparent differences in
displayed times, even though the stored date/time represents the same
point in time. Admins should check both org defaults and user settings
when troubleshooting.

### 80. Scenario: A support Case created after 6:30 PM must count toward SLA from the next working period. What should you configure or verify?

**Answer:** Verify the correct Business Hours record, time zone, working
days and start/end times. Then verify that the relevant entitlement or
milestone is configured to use those Business Hours. Test cases created
before, during and after working hours, including linked holidays.

------------------------------------------------------------------------

# Section F -- AgentExchange and App Evaluation

### 81. What is AgentExchange?

**Answer:** AgentExchange is Salesforce's marketplace for discovering
apps, components, agent-related solutions and services. It helps
organisations find existing solutions rather than building every
capability from scratch.

### 82. What was AppExchange?

**Answer:** AppExchange was Salesforce's established marketplace for
third-party apps and components. Salesforce now uses the AgentExchange
name for its evolving marketplace experience. In training, learners may
encounter both names in older material and current Salesforce resources.

### 83. Why should an Admin search AgentExchange before building a custom solution?

**Answer:** An existing, supported app may solve the requirement faster
and at lower total cost than custom development. The Admin should
compare functionality, security, licensing, compatibility, support and
long-term maintenance before choosing it.

### 84. What should you check before installing an AgentExchange app?

**Answer:** Review the app's purpose, publisher, reviews, rating,
pricing model, security review status, supported Salesforce editions,
required permissions, integrations, update history and support. Confirm
that it meets the client's requirements and can be tested safely.

### 85. What does Salesforce security review mean for a marketplace app?

**Answer:** It indicates that the app has gone through Salesforce's
applicable security review process. It is a useful evaluation signal,
but it does not mean the app is automatically risk-free or that the
customer can skip its own security, privacy and architecture review.

### 86. Should an Admin install an app directly into production?

**Answer:** Not as the default approach. Evaluate and test it in a
sandbox or suitable Playground first, review permissions and
integrations, obtain approvals, and plan a controlled production
installation if the app is accepted.

### 87. Scenario: A client needs delivery tracking in Salesforce. How would you evaluate marketplace solutions?

**Answer:** Search AgentExchange for delivery or shipment tracking
solutions. Compare supported carriers, tracking updates, API or
middleware requirements, security review, permissions, pricing, edition
compatibility, support and customer reviews. Test a shortlisted solution
in a non-production org before recommending installation.

### 88. Scenario: A marketplace app has a high rating but requests broad access to customer data. Would you install it?

**Answer:** Not without further review. A high rating does not override
security requirements. Identify why the permissions are required, assess
the data accessed and transmitted, review the publisher and security
documentation, involve the security team and test with least-privilege
access.

------------------------------------------------------------------------

# Section G -- RaptBot-Oriented Company and Project Scenarios

### 89. What does RaptBot do, based on its public website?

**Answer:** RaptBot describes itself as a Salesforce and AWS partner
providing advisory and engineering services. Its public service areas
include Salesforce consulting, cloud/data/AI transformation, product and
software engineering, and managed services. It also describes work
across Salesforce clouds, integrations, Agentforce and DevOps.

### 90. Why is Salesforce relevant to a company like RaptBot?

**Answer:** RaptBot works in Salesforce advisory, implementation and
engineering. Salesforce knowledge helps its teams understand client
business processes, configure CRM solutions, design data models,
automate workflows, manage security and support integrations across
Salesforce and other platforms.

### 91. Scenario: A RaptBot client stores leads in spreadsheets and wants Salesforce. What would you do first as an Admin trainee?

**Answer:** I would first understand the client's lead-management
process and identify the data currently stored in spreadsheets. I would
clarify required fields, ownership, duplicate rules, access requirements
and reporting needs. Then I would propose a suitable Salesforce data
model and migration approach for review by the project team.

### 92. Scenario: A client wants one view of customers across Sales Cloud, Service Cloud and Commerce Cloud. Which Salesforce capabilities may help?

**Answer:** The solution may use shared CRM records and appropriate
integrations between the clouds. Data 360 may help unify data from
multiple sources where the use case requires it. The design should first
define customer identity, data ownership, synchronisation, consent,
access and the system of record for each data element.

### 93. Scenario: A customer places an order and later reports a damaged product. How would Salesforce support the process?

**Answer:** The customer and order information should be available to
the service team. A Case can record the damaged-product issue, link it
to the customer and relevant order or order item, and track status,
ownership and resolution. Flow can automate appropriate notifications or
follow-ups, subject to the business process.

### 94. Scenario: A client asks for automatic order-status updates from a delivery partner such as BlueDart or Delhivery. What would you investigate?

**Answer:** I would identify the delivery partner's tracking API or
integration option, the data fields required, update frequency,
authentication method, error handling and system of record. Salesforce
APIs or an integration platform such as MuleSoft may connect the
systems. I would also consider monitoring, retries, duplicate events and
security.

### 95. Scenario: A client wants an AI agent to answer order-status questions. What must be ready before implementation?

**Answer:** Order and customer data must be accurate, accessible and
appropriately related. The team must define which customers can see
which orders, the actions the agent may perform, escalation rules,
response boundaries and audit requirements. The agent should be tested
with realistic cases before production use.

### 96. Scenario: A client has Salesforce and AWS systems. Why might integration be required?

**Answer:** Salesforce may manage customer and service workflows while
AWS hosts applications, files, data pipelines or other infrastructure.
Integration allows approved information to move between systems. The
architecture should define APIs, authentication, data mapping, error
handling, monitoring and ownership.

### 97. Scenario: A client says its Salesforce implementation is slow, difficult to maintain and full of unused customisations. How would RaptBot's advisory approach be relevant?

**Answer:** A sensible advisory approach would begin with an assessment
rather than immediately adding more features. Review architecture,
customisations, automation, integrations, data quality, security and
technical debt. Prioritise changes by business impact and risk, then
propose a phased improvement roadmap.

### 98. Scenario: A Salesforce release is approaching and a client has important custom automation. What should the project team do?

**Answer:** Review Salesforce release notes and identify potentially
affected features. Test important flows, Apex, integrations and user
journeys in a suitable sandbox. Record defects, obtain business approval
and follow the release or deployment process. After the release, monitor
critical operations.

### 99. Scenario: A client wants to give every employee System Administrator access because it is easier. What would you recommend?

**Answer:** I would not recommend giving everyone System Administrator
access. I would identify job roles and required tasks, then design
least-privilege access using profiles, permission sets, permission set
groups and record-sharing controls. This reduces accidental changes and
exposure of sensitive data.

### 100. Why do you want to learn Salesforce Administration, and how does it connect with RaptBot's work?

**Answer:** Salesforce Administration helps me understand how business
requirements become secure and usable CRM solutions. I want to learn
data modelling, access control, automation, reporting and platform
fundamentals first, then understand how these connect with development,
integrations and AI. These skills are relevant to RaptBot's publicly
described Salesforce consulting, engineering and cloud/AI work.

------------------------------------------------------------------------

# Quick Revision -- Important Differences

  -----------------------------------------------------------------------
  Topic                               Key difference
  ----------------------------------- -----------------------------------
  SaaS vs PaaS                        Ready-to-use software vs platform
                                      for building applications

  Data vs Metadata                    Business records vs application
                                      structure/configuration

  Production vs Sandbox               Live business environment vs
                                      isolated development/testing
                                      environment

  Developer vs Full sandbox           Mainly metadata and development use
                                      vs production data plus metadata
                                      for realistic testing

  Developer Edition vs Playground     Standalone free org vs
                                      Trailhead-linked learning org

  Admin vs Developer                  Declarative configuration and org
                                      management vs code-based
                                      customisation and engineering

  Sales Cloud vs Service Cloud        Sales pipeline and revenue vs
                                      customer support and Cases

  Service Cloud vs Experience Cloud   Internal/service-agent support
                                      capabilities vs external portals
                                      and digital experiences

  Business Hours vs Holidays          Working schedule vs dates/periods
                                      excluded from that schedule

  Locale vs Language                  Regional formatting conventions vs
                                      user-interface language

  Default time zone vs User time zone Org default for new users vs an
                                      individual user's setting

  Single currency vs Multi-currency   One corporate currency vs records
                                      using multiple currencies

  Multi-currency vs Advanced Currency Multiple currencies and conversion
  Management                          rates vs dated exchange rates for
                                      supported opportunity use cases

  AgentExchange listing vs security   Marketplace discovery and app
  approval                            details vs a security-review signal
                                      that does not replace customer due
                                      diligence
  -----------------------------------------------------------------------

# Practical Admin Checklist -- RAIP Session 1

-   [ ] Trailhead account created and profile completed.
-   [ ] RAIP Lab Playground created and connected as the default
    challenge org.
-   [ ] Playground username and direct login credentials verified.
-   [ ] Agentforce 360 Platform Basics completed.
-   [ ] Salesforce User Basics completed.
-   [ ] Trailhead Playground Management completed.
-   [ ] Company name set to Amazon-Style E-Commerce Store Pvt. Ltd.
-   [ ] Jaipur address entered.
-   [ ] Default Locale set to English (India).
-   [ ] Default Language set to English.
-   [ ] Default Time Zone set to India Standard Time (Asia/Kolkata).
-   [ ] Currency Locale set to English (India) -- INR.
-   [ ] Personal user locale and time zone checked.
-   [ ] Standard fiscal year configured to start in April; custom fiscal
    year not enabled.
-   [ ] E-Commerce Operations Business Hours created: Monday--Saturday,
    9:30 AM--6:30 PM; Sunday closed; IST.
-   [ ] E-Commerce Operations made the default Business Hours record.
-   [ ] Four specified 2027 holidays created and linked.
-   [ ] Multi-currency left disabled; two-line client sign-off
    explanation prepared.
-   [ ] Two relevant AgentExchange listings researched; neither
    installed.
-   [ ] RAIP lab org retained for later sessions; not deleted or reset.

## Two-line multi-currency sign-off note

Enabling multi-currency is a significant org-level decision that cannot
simply be reversed, and it affects reporting, integrations and financial
data handling.\
We should obtain written client approval after reviewing currency
requirements, conversion-rate ownership, reporting impact and downstream
system compatibility.

## Suggested oral practice

For each scenario, structure your response in five steps:

1.  **Understand:** Clarify the business requirement and expected
    outcome.
2.  **Analyse:** Identify users, data, process, security and
    integrations involved.
3.  **Design:** Select the appropriate Salesforce feature or
    architecture.
4.  **Test:** Validate positive, negative, access and edge cases in a
    sandbox.
5.  **Deploy and monitor:** Obtain approval, deploy safely, document and
    monitor.

**Accuracy note:** Salesforce features, product names, edition
entitlements and release behaviour can change. Verify current details in
Salesforce Help and official release notes before applying them in a
client org. RaptBot-specific questions above are based on public website
descriptions and are intended for training practice.
