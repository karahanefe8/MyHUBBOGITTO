# User Management Screen - UI Specification

## Overview
This document defines the requirements, UI components, page behavior, and initial state of the User Management interface for software developers. The screen consists of a dual-panel layout: a Data Grid on the left for listing user records, and a Details Form on the right for managing user information.

## Initial State
* **Data Loading:** When the page is initially loaded, the current user list is fetched from the backend and populated into the data grid on the left. By default, all users (both enabled and disabled) are listed.
* **Form Panel:** By default, the form fields are empty or disabled until the data grid is loaded. If no user is selected from the grid, the form title remains as "New User".
* **Toolbar:** The "Hide Disabled User" checkbox is unchecked by default.

## UI Components & Behavior

### Top Toolbar
* **`+ New User` Button:** When clicked, any existing row selection in the left data grid is cleared. The form on the right panel is completely cleared and made ready for new data entry. The right panel title is updated to "New User".
* **`Hide Disabled User` Checkbox:** When checked, all users with the "Enabled" column value set to "false" are hidden from the left data grid. When unchecked, the list returns to its initial state.
* **`Save User` Button:** Used to save the data in the right-side form. When clicked, form validation runs first. If validation passes, the data is submitted to the backend. Once the operation is complete, the left data grid is updated.

### Data Grid
* **Columns:** `ID`, `User Name`, `Email`, `Enabled`.
* **Column Features:** Each column header contains sorting and filtering icons.
* **Row Selection:** When a row in the grid is clicked, that row is highlighted. All details of the selected user are automatically populated into the form on the right panel.

### User Details Form
* **`Username`:** Text input. Must be unique.
* **`Display Name`:** Text input.
* **`Phone`:** Text input. Only numbers and valid phone formats should be accepted.
* **`Email`:** Text input.
* **`User Roles`:** Dropdown select. Lists the options: "Guest", "Admin", and "SuperAdmin".
* **`Enabled`:** Checkbox. Controls the user's access status to the system.

## Validation Rules
* The `Username` and `Email` fields are required. If they are left empty and the "Save User" button is clicked, the action must be prevented, and an error message should be displayed below the relevant fields.
* The `Email` field must be validated against standard email formats. The user must be warned if an invalid format is entered.
