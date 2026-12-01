# Promo System — plain-language guide

## The short version

The change is about two connected activities:

1. **Plan a promotion:** choose who and what it applies to, define the dates, products, prices, and offer mechanics, then save it.
2. **Check a compensation claim:** upload the customer's sales/claim spreadsheet, compare the claim with the approved promotion, calculate what should be paid, and let the right people review or adjust it.

The uploaded files describe both the **current Approvals app** and a **proposed upgrade**. They are not all source code, and the HTML screens are marked as demos. Treat the developer reference as the proposed design, not proof that those features already exist in production.

## What each file is for

| File | In ordinary terms |
|---|---|
| [Offers Compensation System Update.pdf](./Offers%20Compensation%20System%20Update.pdf) | The business brief: why the screens are changing and what users need. |
| [Promo Plan Screen.html](./Promo%20Plan%20Screen.html) | A clickable-looking demo of the promotion planning screen. Its Arabic note says it is an experiment, not part of the system. |
| [Promo Compensation Screen.html](./Promo%20Compensation%20Screen.html) | A demo of the compensation screen and the intended claim-upload experience. |
| [Promo Compensation Screen - Before Upload.html](./Promo%20Compensation%20Screen%20-%20Before%20Upload.html) | Another demo of the compensation screen, showing the no-file-yet state. |
| [Promo System - Developer Reference (Sprint Version) (Copy).html](./Promo%20System%20-%20Developer%20Reference%20(Sprint%20Version)%20(Copy).html) | The main guide. Open it in a browser and use its **Start Here**, **Promo Terms Glossary**, **Technical Analysis**, and **Charts** tabs. It contains the detailed build instructions, flow diagrams, formulas, and messages. |
| [Promo System - Sprint Plan.xlsx](./Promo%20System%20-%20Sprint%20Plan.xlsx) | A work tracker: features, implementation steps, bugs, and a timeline sheet. |
| [Extract/](./Extract) | An exported Power Platform solution: the current canvas app, data definitions, environment settings, and automation flows. It also contains components for other Approvals processes, not just promotions. |
| [Current app package](./Extract/CanvasApps/agr_approvals_88eeb_DocumentUri.msapp) | The actual Power Apps canvas app package. It includes existing Promo Plan and Promo Compensation screens. |

The large developer-reference HTML embeds the glossary, technical analysis, and charts. The separate HTML files named in some of its links are not present in this folder; use the tabs in the large reference file instead.

## The business process, start to finish

### A. Someone prepares the promotion

The planner (the business brief names a Unit Manager or Brand Manager) opens a plan in the existing Approvals app. They set the basic context (year, customer or customers, branch, business unit, period, and description), then:

1. Add the products that are included. They can search for one product or use the product tree to select several.
2. Create one or more offers. An offer has a month and start/end dates.
3. Choose the offer type and fill in the values it needs.
4. Save an individual row, an offer, or all changes.

The offer types in the design cover familiar promotion patterns: a percentage discount, buy-some/get-some-free, a discount on an extra unit, a special second-unit price, a bundle price, tiered discounts, and a reward after reaching a group-sales threshold. Some offers apply to one product; others apply across a group of products.

The planner also chooses the price basis:

- **Sales price:** use the product's standard selling price.
- **Invoice price:** use the customer agreement's discount to derive the price. The detailed rule prefers a matching brand agreement, then a product-specific agreement; missing or conflicting discounts must be surfaced rather than silently guessed.

The plan is the reference point for the later claim: it tells the system which products, dates, prices, and offer rules are valid.
The proposed plan rules allow editing in Stages 1 and 2; from Stage 3 onward the plan is read-only. Confirm that this matches the live app's stage permissions.

### B. A customer claim is checked

When a compensation task reaches the claim-check stage, the reviewer enters the claim's **from/to dates** and uploads the claim spreadsheet (the design expects an Excel workbook).

The planned process then:

1. Checks the file can be opened and has the expected layout.
2. Finds the required columns. The design accepts several English and Arabic header names, so a customer's differently named column can still be recognized.
3. Reads each claim row and maps the customer's product code to the system product.
4. Keeps rows that belong to the promotion for the selected period. Rows for products outside that offer are skipped and do not appear in the results.
5. Calculates the customer's sales value and claimed compensation, then calculates the amount expected from the offer.
6. Shows record-level and group-level results, totals, and comparison statuses.

The file checks are meaningful business safeguards, not cosmetic validation. The design expects one visible worksheet, a recognizable header, product and quantity columns, and either a total-compensation column or a compensation-per-unit column. It rejects ambiguous duplicate columns, a file with no complete data row, a damaged/password-protected file, and very large files (over 99,999 data rows). If the total-compensation column is present and populated, it is used; otherwise the per-unit amount is multiplied by quantity.

The allowed header synonyms and exact error messages are in **Technical Analysis → Messages** and the C2/C3 sections. Use the supplied claim template as the safest starting point.

The business brief describes three separate checks: is the product included in the promotion, does the offer information agree with the plan, and does the claimed compensation agree with the system calculation? A recognized product that is not included in that offer is skipped by the detailed design; an unrecognized customer product code is marked for review in the business brief. Repeated product rows count as separate sales records.

### How to think about the calculations

The system first determines the price that applies, then asks “what deal did this product qualify for?” and calculates an expected compensation amount. For example, if the qualifying sales value is 1,000 and the offer is a 20% discount, the expected compensation is 200. Buy/get-free, bundles, and tiers need more careful quantity rules; for a group deal they are calculated across the group, not as unrelated product rows. The design allocates some group benefits starting with the cheapest products, so do not replace that logic with a simple per-row calculation.

The system compares the claim with the expected amount after rounding money to two decimal places. For an expected amount of 100, the 3% allowance means an amount up to 103 can match. For group offers, the group total has its own limit; a line above its individual expectation can still be accepted within a group that is within its total limit. Review the **Calculations** section for exact behavior before changing any formula.

### C. The claim is reviewed and finalized

The proposed screen compares the amount claimed with the amount calculated from the promotion. Lower claims match; a claim can be up to 3% above the system amount and still match. A higher amount does not. It has review stages, branch/management suggestions, a business-unit decision, save-all, and export features. The assigned reviewer can accept the suggested value or enter a different amount, subject to their stage and edit permission.

For comparison, the design allows a **3% margin above expected compensation**. For a group offer, the group total is checked against the group limit. A member line that exceeds its own expected amount may still be marked “matched within group total” if the group's total stays within its limit. This is why group totals and individual rows must be tested together.

The compensation screen also has a monthly-movement view: it brings in product movement for the claim period and the preceding year so a reviewer can see context rather than only the submitted spreadsheet.

The business brief describes the review roles as Due Coordinator → Branch Manager → Unit Management → Department Management. The Department Management step is described as review/release only. The screen distinguishes read-only system data, customer-submitted data, and an earlier-stage proposal from the one amount editable at the current stage. The demo also has an edit pencil, save, and an export-template action.

On the plan screen, invalid or incomplete offer rows should block saving, highlight the offending cell, explain the issue, and take the user to the first error. An unsaved-row counter helps the planner find unfinished work. This is why validation behavior is part of the feature, not just the arithmetic.

## What happens behind the scenes

Think of the system as four cooperating pieces:

- **Power Apps** is the screen people use.
- **Dataverse** stores the promotion, offer, claim, result, and approval records.
- **SharePoint** stores uploaded and generated documents.
- **Power Automate** runs background work such as creating tasks, processing uploads, moving work between stages, and sending notifications. The proposed file-processing design also uses an Excel Office Script to read and validate the uploaded workbook.

In the current export, a workflow creates compensation subtasks for selected customers and periods when the parent compensation reaches a particular status. A monthly workflow then finds eligible pending subtasks, assigns them to matching branch resources, advances their status, writes an approval-history entry, and calls a notification flow. This is the existing task/approval machinery that the new screen must fit into; it is not the same thing as the new claim-calculation design.

## A few words translated

| Term in the files | What it means |
|---|---|
| **Plan** | The approved promotion setup: its customers, products, dates, price basis, and offers. |
| **Offer** | One promotion rule for a period, such as “20% off” or “buy 3, get 1 free.” |
| **Part** | A product/SKU. |
| **Group offer** | A deal calculated across multiple products together. |
| **Claim file** | The customer's spreadsheet describing sold quantities and claimed compensation. |
| **Expected compensation** | What the promotion rules say should be paid for the reported sales. |
| **Suggestion** | A proposed amount for an approval stage to accept or edit. |
| **Stage** | The point in the review process. It also controls who may edit and which amount is currently being reviewed. |
| **Dataverse** | The app's structured record store (similar to related database tables). |
| **Flow** | A background automation; it runs after an event or on a schedule. |
| **Power Fx** | The formula language used inside Power Apps. You do not need to memorize it to understand the business flow. |

## What the sprint plan says to build

The Excel plan divides the work into two sequences:

### Plan screen: P0–P11

Start with the foundation and data connections, then add product search and bulk selection, offer dates, individual and group offer types, price type, saving/deleting rows and offers, and finally save-all.

### Compensation screen: C0–C12

Start with its data and flow foundation, then claim dates and empty state, upload/file checks, extracting claim rows, individual and group calculations, customer/group checks and totals, branch suggestions and saving, stages/decisions, table display controls, export, and monthly movement.

The reference says to build one feature at a time in dependency order, preserving the business rules and calculation results. Screen layout numbers are only examples; the required behavior is what matters.

## Important: the supplied files disagree in a few places

Resolve these with the client/product owner before you hard-code stage logic:

1. **Stage count:** the exported current compensation screen initializes visibility for eight stage galleries. The proposed screen/reference describes a five-stage plan flow and compensation stages 2–5. Confirm whether the eight are old/legacy stages or still required.
2. **What Stage 5 means:** the PDF and compensation demo identify Department Management as the last stage (review/release only), while the technical analysis describes Stage 5's amount as a business-unit decision. The owner needs to say which is correct before stage permissions or saved amounts are built.
3. **Status of the work:** the supplied sprint workbook marks P0–P11 and C0–C12 as **Not started**; the start/end dates are blank and the Bugs sheet is empty. Treat this as the state of that workbook snapshot, not necessarily the live project. Confirm actual progress and the short-term priority.
4. **The extra sprint rows:** X1–X5 are placeholders with no feature names. Ask whether anything is intentionally out of scope or still needs to be added.
5. **Customer spreadsheet reality:** the reference supports English/Arabic synonyms and multiple claim layouts. Get a real, representative customer file and confirm the exact columns, whether claims are per-unit or total, and how product codes map before relying on the template logic.
6. **Price and tolerance rules:** the PDF calls the standard-price option “Public price (RSP),” while the technical analysis calls it “Sales_Price.” Confirm they mean the same source, and confirm the customer-agreement source and 3% tolerance.
7. **Offer-value check:** the business brief says the offer on the claim must match the plan. Confirm which customer-file data represents that offer, since the technical file layout describes product, quantity, and compensation columns.

The guide itself warns that if written instructions and Power Fx disagree, the owner should resolve the discrepancy before implementation. That is a useful safeguard, not a reason to guess.

## Recommended way to use the material

1. Read this guide and the PDF for the user/business objective.
2. Open the big developer-reference HTML. In **Start Here**, read **Read Me → Next Step → How To Build**. Use **Promo Terms Glossary** to identify screen parts and **Charts** to follow a process visually.
3. Use **Technical Analysis** only for the feature you are implementing. Start with **Plan Setup** or **Compensation Setup**, then the relevant P/C sprint; check the **Calculations** and **Messages** sections when changing business logic.
4. Check the matching sprint and implementation steps in the Excel workbook. Confirm current dates/status with the project owner before planning effort.
5. Inspect the exported app/flows to understand what already exists and must be preserved. The app package's YAML is a review/export format; the reference says to make canvas-app changes in Power Apps Studio, not by treating the extracted YAML as the normal editing surface.
6. Before building, write down the open decisions above and get answers. A short confirmation now can prevent rework in calculations, permissions, and approvals.

## The one-minute explanation for your client

“The promotion plan defines the products, dates, price basis, and deal rules. Later, the customer submits a spreadsheet. The app validates it, maps its product rows to the plan, calculates the expected compensation, compares the claim with the expected amount (including the agreed tolerance), and routes the result through the approval stages. The current Approvals app already has promotion screens and task-assignment automation; the supplied HTML is a proposed design and the sprint workbook is a build plan. Before implementation, we need to confirm the stage model, Stage 5's role, the real customer-file format, and the current sprint status.”
