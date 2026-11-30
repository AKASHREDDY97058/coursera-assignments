# coursera-assignments
coursera assignment test
I need to implement a new Gift Card (GC) breakage revenue distribution query for APP CLP (Amazon Payment Products - Customer Level Profitability), using the existing files in this workspace as reference.

First, read the existing SQL queries in the 1 P&L (APP CLP) folder, the Quip notes, and the attached Excel workbook (`Example` / `Logic` tabs) to understand the table schemas, column names, and current Off-Amazon GC logic.

Then, write a NEW SQL query (and/or generate a sample output file) following these exact requirements:

1. **Do NOT modify existing files:** Leave all existing SQL queries and Excel files untouched. Create a brand-new query file for this logic.
2. **Goal:** Reallocate GC breakage revenue (`Issuance - Redemption`) internally within Amazon at the **APP customer level** instead of allocating it to Off-Amazon.
3. **Same-month filter:** Filter strictly at the **month level** where `purchase_month = spend_month`. Ignore any cross-month or future-month spends.
4. **Cohort-level normalized inverse ratio:**
   - Group customers into cohorts (check the existing APP CLP flat file / Quip doc for the exact cohort definition, and tell me which column you used).
   - Compute each cohort's `Issuance - Redemption` share (`s_i`).
   - Invert each share (`100% - s_i`, or `1 - s_i`) and normalize the inverted values across cohorts so they sum to 100%.
   - Example: If 3 cohorts have shares `30% : 30% : 40%` (`3:3:4`), invert to `70% : 70% : 60%` (`7:7:6`), then normalize to `35% : 35% : 30%` (`3.5 : 3.5 : 3`).
5. **Customer-level distribution:** Distribute the GC revenue uniformly across all customers within each cohort using that cohort's normalized inverse ratio. Customers with zero spend (`R(c) = 0`) should receive the same cohort-level allocation—no separate exclusion or special-case logic needed.
6. **Output scope:** Produce **only** the APP CLP customer-level distribution matching the normal APP CLP flat-file structure. Do NOT include destination roll-ups or bill-payment percentage breakdowns.

Before writing the final query, briefly summarize:
- Which tables/columns define the cohort, issuance, redemption, and customer ID.
- Any gaps or ambiguities in the current SQL/schema.
