# n8n Workflows

Six n8n workflows I built while learning workflow automation. They are practice and learning projects, not client work. Each one was built to try out a specific idea: forms, Google Sheets, email steps, error handling, and generating a PDF invoice.

Every workflow is here as a plain n8n export (JSON). To use one: in n8n, open **Workflows → Import from File** and pick the JSON file. They were exported from an n8n Cloud trial, so all of them are inactive (`"active": false`).

## Credentials are not included

The exports have had their credential references removed, so nothing connects by itself. After importing, open each node that needs an account and connect your own:

- **Gmail** nodes need a Gmail OAuth2 credential.
- **Google Sheets** nodes need a Google Sheets OAuth2 credential.
- **PDF.co** needs a PDF.co API key.

Google Sheet IDs and email addresses were also replaced with placeholders (`<YOUR_SPREADSHEET_ID>`, `<YOUR_EMAIL>`), so point each node at your own spreadsheet and inbox before running anything.

## The workflows

| File | n8n name | Nodes |
| --- | --- | --- |
| `my-first-workflow.json` | My First n8n Workflow | 3 |
| `scheduled-tasks-email.json` | first project | 3 |
| `form-to-google-sheet.json` | My workflow | 3 |
| `attendance-error-handler.json` | Attendance Error Handler | 2 |
| `attendance-form-submission.json` | Attendance Form Submission | 9 |
| `store-order-management.json` | Store Order Management System | 11 |

### 1. My First n8n Workflow — `my-first-workflow.json`

The first workflow I ever built, to see how data moves between nodes. A Manual Trigger runs a Code node that returns one small record (name, age, track, score). An Edit Fields node then builds a welcome message and a Pass/Fail result from the score.

Nodes: Manual Trigger, Code, Edit Fields (Set).

### 2. first project — `scheduled-tasks-email.json`

A scheduled job: every day at 09:00 it reads a Google Sheet of tasks and emails the task list. This was my first attempt at putting a trigger, a data source and an email step together.

Nodes: Schedule Trigger, Google Sheets (read rows), Gmail (send).

### 3. My workflow — `form-to-google-sheet.json`

A small order form. The form asks for a name and a checkbox of items; the submission is appended to a Google Sheet and an email is sent with the order. Two branches run in parallel from the trigger.

Nodes: Form Trigger, Google Sheets (append row), Gmail (send).

### 4. Attendance Error Handler — `attendance-error-handler.json`

An error workflow for the attendance automation below. n8n's Error Trigger fires when the other workflow fails, and this one emails the details: workflow name, failing node, error message, time and mode. It is meant to be set as the **Error Workflow** in the attendance workflow's settings.

Nodes: Error Trigger, Gmail (send).

### 5. Attendance Form Submission — `attendance-form-submission.json`

Daily student attendance through an n8n form (student ID, student name, online/offline). The workflow reads a student roster and today's attendance from two sheets, then a Code node decides the outcome:

- valid — inside the 9:00–9:10 AM window, the ID is in the roster, the student is active, and no record exists for today;
- late — submitted outside the window;
- unknown — the ID is not in the roster;
- inactive — the student's status is not Active;
- duplicate — attendance already recorded today.

Valid submissions append a row to the attendance sheet. Every branch ends on a form completion page with the matching message, and a failed sheet write goes to its own "could not save" page instead of a generic error.

Nodes: Form Trigger, Google Sheets (read roster, read today's attendance, append record), Code, If, Form (completion ×3).

### 6. Store Order Management System — `store-order-management.json`

The most complete one. A laptop store order form (name, email, product, quantity) feeds into:

1. read the inventory sheet;
2. a Code node matches the product, checks the stock, calculates the total, builds an invoice number and an HTML invoice;
3. if there is enough stock: decrement the sheet, generate the invoice PDF with PDF.co, download it, email the invoice to the customer, then check the low-stock threshold and alert the purchasing manager if the item is running out;
4. if there is not enough stock: email the customer that the order cannot be fulfilled.

Nodes: Form Trigger, Google Sheets (read, update), Code, If ×2, PDF.co (HTML to PDF), HTTP Request (download the PDF), Gmail (send ×3).

## Notes

- These are learning projects. The logic is small and the sheet layouts are simple by design; I would rebuild the data handling and add validation before using any of them for real orders or real attendance records.
- The attendance workflow hardcodes `Africa/Cairo` as the timezone and a 9:00–9:10 AM submission window. Change both in the Code node if you reuse it.
- The store workflow prices are plain numbers formatted with `$` in the invoice HTML; there is no tax, shipping or currency handling.
