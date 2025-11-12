## Family Expenses — ServiceNow Implementation

This repository documents the ServiceNow "Family Expenses" sample project. It describes the end-to-end steps used to build the solution in a ServiceNow developer instance: creating tables, fields (including auto-number fields), configuring forms, creating a parent-child relationship between tables, adding related lists, and implementing Business Rules to keep values consistent.

Use this README as a step-by-step guide to reproduce the feature set in your own ServiceNow instance and as documentation for the screenshots and update set included with this project.

---

## Table of contents

- Project overview
- Prerequisites
- ServiceNow instance & update set
- Family Expenses table
- Daily Expenses table
- Auto-number configuration
- Form configuration
- Relationship & related list
- Business Rules (examples)
- Screenshots and assets
- Testing & verification
- Troubleshooting
- Conclusion & next steps

---

## Project overview

This sample implements a simple expense tracking model in ServiceNow with two custom tables:

- `Family Expenses` (parent) — represents a monthly or periodic expense summary for a family or household.
- `Daily Expenses` (child) — individual daily expense records that belong to a `Family Expenses` record.

Goals:

- Demonstrate how to create custom tables and fields.
- Configure auto-numbering for unique identifiers.
- Model a parent-child relationship and show the related list on the parent form.
- Implement Business Rules to keep summary values (e.g., totals) accurate.

Contract (simple):

- Inputs: manual data entered into `Daily Expenses` records via the UI.
- Outputs: `Family Expenses` record with a related list of daily expenses and computed total expense.
- Error modes: validation ensures required fields and non-negative amounts.

Edge cases considered: empty expense lists, negative amounts prevented by validation, deleting child records updates the parent total.

---

## Prerequisites

- A ServiceNow developer instance (studio access) or a sandbox with admin privileges.
- Permissions to create/update update sets, tables, and business rules (admin or equivalent role).
- (Optional) ServiceNow Studio or the classic UI for configuration.

If you don't have an instance, request one at https://developer.servicenow.com/ and create a personal developer instance.

---

## ServiceNow instance & update set

Recommended: create a new Update Set to capture all configuration changes.

Steps:

1. Login to your ServiceNow instance as an admin.
2. Navigate to `System Update Sets > Local Update Sets`.
3. Click `New` and fill the Name (e.g., "Family Expenses - v1").
4. Set the new update set as the current update set.
5. Make all object changes while this update set is active so they are captured.

Export / share: When complete, you can export the update set (XML) and include it in the repo or attach it to a ticket.

---

## Family Expenses table

Table (example):

- Table name (label): Family Expenses
- Table name (technical): x_fam_family_expenses (replace `x_fam` with your scoped app prefix)

Suggested fields (columns):

- Number (type: Auto-number / String) — unique identifier for a family expense record (auto-numbered, e.g., FE-{YYYY}-{000}).
- Name (type: String) — e.g., "January 2025 Household Expenses".
- Period Start (type: Date) — start date for the summary period.
- Period End (type: Date) — end date for the summary period.
- Total Amount (type: Currency or Decimal) — computed sum of related `Daily Expenses` amounts (read-only; updated by Business Rule).
- Description (type: String / Journal) — optional notes.

Form configuration:

- Create form sections like Summary and Details.
- Add the related list for `Daily Expenses` to the form (see "Related list" section).

Notes: Mark `Total Amount` as read-only on the form to prevent manual edits.

---

## Daily Expenses table

Table (example):

- Table label: Daily Expenses
- Table name (technical): x_fam_daily_expenses

Suggested fields:

- Number (type: Auto-number / String) — unique identifier for the daily expense (e.g., DE-{YYYY}-{000}).
- Family Expense (type: Reference) — reference to `Family Expenses` table (this creates the connection).
- Date (type: Date) — date of the expense.
- Category (type: Choice or String) — e.g., Groceries, Utilities, Transport.
- Amount (type: Currency / Decimal) — expense amount. Make this required.
- Notes (type: String / Journal) — optional.

Form configuration:

- Place key fields (Date, Category, Amount) prominently.
- Make `Family Expense` reference mandatory if you want child records to always be attached to a parent.

---

## Auto-number configuration

ServiceNow provides an `Auto Number` feature via the `Number` field type or via a Business Rule that sets a generated number on insert.

Simple approach (recommended):

1. Create the `Number` field on each table and set the type to `Auto-number` (if your instance offers it) and provide a format, such as `FE-{YEAR}-{RAND:000}`.
2. If your instance doesn't have the built-in field type, create a `String` field and add an `onInsert` Business Rule that assigns a unique token using `GlideRecord` / `gs.generateGUID()` or a sequence table.

Example server-side snippet (onBefore insert, synchronous):

```javascript
// Assign an auto-number if empty
if (current.number.nil()) {
	// simple auto-number using timestamp + sys_id slice (not collision-safe for high concurrency)
	current.number = 'FE-' + gs.nowDateTime().toString().replace(/[^0-9]/g,'').substr(0,14) + '-' + current.getUniqueValue().substr(0,6);
}
```

For production, prefer a dedicated counter or the `sys_unique_value` pattern for safe sequential generation.

---

## Form configuration & Related List

To display Daily Expenses on the Family Expenses record:

1. Open the `Family Expenses` form in Form Designer or Form Layout.
2. Click the Related Lists tab.
3. Add the `Daily Expenses` related list. If the `Daily Expenses` table has a reference field pointing to `Family Expenses`, it will appear as an available related list.
4. Configure related list columns to show Date, Category, Amount, and any actions you need (Add, Edit, Delete).

Behavior:

- Adding a `Daily Expense` from the related list will automatically set the reference to the parent.
- Deleting or updating child records should trigger Business Rules to recalc the parent `Total Amount`.

---

## Relationship configuration

Implementation steps:

1. On `Daily Expenses`, create a `Reference` field that points to `Family Expenses` (Label: Family Expense, Type: Reference).
2. Use dictionary settings if you need specific referential behavior (e.g., dependent fields).
3. Optionally, add a UI action on `Family Expenses` to create a new `Daily Expense` prepopulated with the parent reference.

---

## Business Rules (examples)

Several Business Rules are useful here:

1. Recalculate `Total Amount` on parent when a child is inserted/updated/deleted.
2. Prevent negative `Amount` values on `Daily Expenses` (validation rule or Business Rule).
3. When a `Family Expenses` record is deleted, optionally cascade-delete its `Daily Expenses` (use carefully).

Example: Recalculate parent total (Business Rule on `Daily Expenses` — after insert/update/delete)

```javascript
// Name: BR_Recalculate_Family_Total
// Table: x_fam_daily_expenses
// When: after (insert/update/delete)

if (previous) {
	// on update/delete, previous.family_expense may be used
}

var parentId = (current.operation() == 'delete') ? previous.family_expense : current.family_expense;
if (!parentId) {
	// nothing to do
	gs.log('No parent found for expense record ' + (current.getDisplayValue('number') || current.getUniqueValue()));
	answer;
}

var gr = new GlideAggregate('x_fam_daily_expenses');
gr.addQuery('family_expense', parentId);
gr.addAggregate('SUM', 'amount');
gr.query();
var sum = 0;
if (gr.next()) {
	sum = parseFloat(gr.getAggregate('SUM', 'amount')) || 0;
}

var parent = new GlideRecord('x_fam_family_expenses');
if (parent.get(parentId)) {
	parent.total_amount = sum;
	parent.update();
}
```

Notes:

- On delete events you must use `previous` to find the parent reference.
- Consider using asynchronous update (events/queues) if recalculation is heavy.

Validation example (prevent negative amount):

```javascript
// Business rule: before insert/update on x_fam_daily_expenses
if (current.amount < 0) {
	gs.addErrorMessage('Amount cannot be negative');
	current.setAbortAction(true);
}
```

---

## Screenshots and assets

Place screenshots and exported update sets in a `screenshots/` and `update_sets/` folder respectively. Suggested filenames:

- `screenshots/family-expenses-form.png` — shows the Family Expenses form with related list.
- `screenshots/daily-expenses-form.png` — Daily Expenses form.
- `screenshots/related-list.png` — related list view populated with sample data.
- `update_sets/family-expenses-u.set.xml` — exported update set for easy import.

Add images to the repo and reference them in this README with relative paths.

---

## Testing & verification

Manual test steps:

1. Open a `Family Expenses` record and click New in the related list to add `Daily Expenses`.
2. Add several `Daily Expenses` with known amounts.
3. Verify `Total Amount` on the parent updates to the sum of child amounts.
4. Edit a child amount and verify the parent total updates.
5. Delete a child record and verify parent total updates.
6. Attempt to insert a negative amount — ensure the validation prevents it.

Automated checks (suggestion):

- Create a small Automated Test Framework (ATF) test that inserts children and asserts the parent total.

---

## Troubleshooting

- If related lists don't appear: ensure the child table has a reference field to the parent and the related list is added to the form layout.
- If totals are not updating: verify Business Rule execution order and that the script runs for insert/update/delete. Check `System Logs > System Log > All` for errors.
- If auto-number collisions happen: switch to a sequence-based approach or a dedicated counter record.

---

## Conclusion & next steps

This README documents how to create a small parent-child expense tracker in ServiceNow, including tables, fields, relationships, form configuration, and Business Rules for totals and validation.

Next improvements you may consider:

- Add role-based access control to restrict who can create or edit expenses.
- Add reporting and dashboards (Performance Analytics or Reports) for expense trends.
- Create ATF tests to automatically verify core behaviors.
- Add import/export templates for bulk data population.

If you want, I can also:

- Export the update set XML and add it to this repository.
- Add ATF tests or example Business Rules as separate script files.

---

## Files & assets (suggested)

- `ReadMe.md` — this document.
- `screenshots/` — add PNGs showing the UI.
- `update_sets/` — exported update set XML(s).

---