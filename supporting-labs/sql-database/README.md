# Supporting lab: SQL and Relational Database Lab

**Completed:** September 27, 2026 · **Author:** Luc Senn Hove

| File | Contents |
| --- | --- |
| `SQL_Murder_Mystery_Report.docx` | AI prompt log, full SQL investigation and reflection (Word document) |

## What it is

The SQL Murder Mystery: a relational SQLite database (people, driver's licenses, gym memberships and check-ins, interviews, income, event attendance) queried to solve a case. The report has three parts:

1. **AI prompt log:** five natural-language prompts, the SQL the AI generated, the corrected SQL, and why each fix was needed.
2. **SQL investigation:** the joins across tables, using primary and foreign keys, that identify the suspect and the person who hired him.
3. **Reflection** on database design and AI-written queries.

**Key finding:** the AI's SQL was usually valid but often wrong without raising an error. It stored a date as text when the database uses integers, matched a partial name exactly, and returned the right answer while skipping a required condition.

## How it feeds the WOC recommendation

The WOC tool needs the same structure: capital purchases, assets, locations and revenue in separate tables joined by keys, so that ROI by store and asset type can be queried rather than rebuilt by hand. The lesson about AI-written queries is why our AI governance rules require tested code, not AI, to produce every number executives see.
