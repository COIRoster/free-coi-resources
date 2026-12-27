# COI tracking workbook quick start

Use this guide with `coiroster-coi-tracking-template.xlsx`. Save a working copy and read the Instructions sheet first.

## Clear the fictional examples without deleting formulas

In **COI Register**, clear or replace the example inputs in **A5:J9** and **M5:R9**. Keep the formula columns **K, L and S**.

In **Projects**, clear or replace the two example rows **A5:F6**. Do not use the example organizations, people or dates as real project facts.

## Set up a controlled record

1. Enter your project details in Projects.
2. Add contractor and source-document details in COI Register.
3. Record dates from the actual source. Keep uncertainty visible instead of guessing.
4. Select the human review state separately from date-derived status.
5. Assign the reviewer, next action and follow-up date.

An approaching expiration date is a follow-up signal. It is not a determination that coverage is valid or sufficient.

## Check the prepared boundaries

| Setting or range | What it means |
| --- | --- |
| Register rows 5 to 504 | 500 prepared document/project-contractor records. |
| Projects | 100 prepared project slots. |
| Near-expiration threshold | The supplied Settings default is 30 days. |
| Upcoming follow-up horizon | The supplied Settings default is 7 days. |

These settings affect spreadsheet indicators. They do not schedule email or change software reminder settings.

If you extend the workbook, extend formulas, validation, formatting and bounded dashboard references deliberately. Added rows are not silently included in every summary. Pasted values may bypass validation, so inspect inputs and retain human review.

## Choose the right format

Use XLSX for the workbook's formulas, dashboard and formatting. Use CSV for plain rows you will organize yourself. CSV does not preserve workbook calculations or visual controls.

The original workbook formulas were checked in Microsoft Excel 16.0. No native Google Sheets or universal mobile compatibility result is claimed.

## Keep working records private

Do not upload a populated workbook, insurance document or contractor contact list to GitHub. Share a fictional example if you need to report a resource problem.

For context and the original downloads, see the [COIRoster template guide](https://coiroster.com/resources/coi-templates/).
