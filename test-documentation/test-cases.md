
# OrangeHRM – Manual Test Cases

## Overview

This document contains detailed manual test cases for the Admin, PIM, and Leave modules of the OrangeHRM Open Source demo application.

Test cases are executed manually. Actual results and statuses are updated based on observed application behavior.

---

# 1. Admin Module

## TC-ADM-001 – Verify System Users Page

| Field | Details |
|---|---|
| Module | Admin – User Management |
| Priority | High |
| Preconditions | User is logged in and has access to Admin. |

**Test Steps:**
1. Open the Admin module.
2. Open User Management.
3. Verify that the System Users page is displayed.
4. Review the search fields and table columns.
5. Check whether the Add button is displayed.

**Expected Result:**
- System Users page loads successfully.
- Username, User Role, Employee Name, and Status search fields are displayed.
- Username, User Role, Employee Name, Status, and Actions table columns are displayed.
- Add button is visible.

**Test Data:** Not required.

**Actual Result:** The System Users page opened successfully. Username, User Role, Employee Name, and Status search fields were displayed. The table contained the expected columns, and the Add button was visible.

**Status:** PASS.

---

## TC-ADM-002 – Verify User Search by Username

| Field | Details |
|---|---|
| Module | Admin – User Management |
| Priority | High |
| Preconditions | User is logged in and the System Users page is accessible. |

**Test Steps:**
1. Open Admin.
2. Open User Management.
3. Enter an existing username in the Username field.
4. Click Search.
5. Review the returned records.

**Expected Result:**
- Search is performed using the entered username.
- Returned records match the entered username.
- No unrelated records are displayed.

**Test Data:** Admin.

**Actual Result:** Searching for username Admin returned one matching user record.

**Status:** PASS.

---

## TC-ADM-003 – Verify User Role Filter

| Field | Details |
|---|---|
| Module | Admin – User Management |
| Priority | Medium |
| Preconditions | User is logged in and the System Users page is accessible. |

**Test Steps:**
1. Open Admin.
2. Open User Management.
3. Open the User Role dropdown.
4. Select Admin.
5. Click Search.
6. Review the returned records.

**Expected Result:**
- The selected role is applied as a search filter.
- Returned records match the selected role.
- Records with a different role are not displayed.

**Test Data:** Admin.

**Actual Result:** Filtering by the Admin user role returned three users with the Admin role.

**Status:** PASS.

---

## TC-ADM-004 – Verify Nationalities List

| Field | Details |
|---|---|
| Module | Admin – Nationalities |
| Priority | Medium |
| Preconditions | User is logged in and has access to Admin. |

**Test Steps:**
1. Open Admin.
2. Open Nationalities.
3. Verify that the Nationalities page is displayed.
4. Review the table headers.
5. Review the pagination controls.

**Expected Result:**
- The Nationalities page loads successfully.
- Country and Actions columns are displayed.
- Available nationality records are displayed.
- Pagination controls are available when multiple pages exist.

**Test Data:** Not required.

**Actual Result:** The Nationalities page opened successfully and displayed 193 records across four pages. The table columns shown were Country and Actions, and pagination controls were visible.

**Status:** PASS.

---

# 2. PIM Module

## TC-PIM-001 – Verify Employee List Page

| Field | Details |
|---|---|
| Module | PIM – Employee List |
| Priority | High |
| Preconditions | User is logged in and has access to PIM. |

**Test Steps:**
1. Open PIM.
2. Open Employee List.
3. Verify that the Employee Information page is displayed.
4. Review the available search fields.
5. Review the employee table headers.
6. Check whether the Add button is displayed.

**Expected Result:**
- The Employee Information page loads successfully.
- Employee Name, Employee ID, Employment Status, Include, Supervisor Name, Job Title, and Sub Unit search fields are displayed.
- The employee table contains ID, First (& Middle) Name, Last Name, Job Title, Employment Status, Sub Unit, Supervisor, and Actions columns.
- The Add button is visible.

**Test Data:** Not required.

**Actual Result:** The Employee Information page displayed all expected search fields and table columns. The Add button was also visible.

**Status:** PASS.

---

## TC-PIM-002 – Verify Employee Search by Name

| Field | Details |
|---|---|
| Module | PIM – Employee List |
| Priority | High |
| Preconditions | User is logged in and the Employee List page is accessible. |

**Test Steps:**
1. Open PIM.
2. Open Employee List.
3. Enter an existing employee name in the Employee Name field.
4. Select the matching autocomplete suggestion.
5. Click Search.
6. Review the returned records.

**Expected Result:**
- Search is performed using the selected employee name.
- Returned records match the selected employee.
- Unrelated records are not displayed.

**Test Data:** Existing employee name selected from available demo records.

**Actual Result:** Searching by employee name returned one matching employee record.

**Status:** PASS.

---

## TC-PIM-003 – Verify Employee Search by Employee ID

| Field | Details |
|---|---|
| Module | PIM – Employee List |
| Priority | High |
| Preconditions | User is logged in and the Employee List page is accessible. |

**Test Steps:**
1. Open PIM.
2. Open Employee List.
3. Enter an existing Employee ID in the Employee ID field.
4. Click Search.
5. Review the returned records.

**Expected Result:**
- Search is performed using the entered Employee ID.
- The returned employee record matches the entered ID.
- Unrelated employee records are not displayed.

**Test Data:** Existing Employee ID from an available demo record.

**Actual Result:** Searching by Employee ID returned the matching employee record.

**Status:** PASS.

---

## TC-PIM-004 – Verify Employee Search Reset

| Field | Details |
|---|---|
| Module | PIM – Employee List |
| Priority | Medium |
| Preconditions | User is logged in and the Employee List page is accessible. |

**Test Steps:**
1. Open PIM.
2. Open Employee List.
3. Enter a value in the Employee ID field.
4. Enter a value in another search field.
5. Click Reset.
6. Review the search fields and employee list.

**Expected Result:**
- Search field values are cleared.
- Default search field values are restored.
- The employee list is displayed without the previous search criteria.

**Test Data:** Search values from available demo records.

**Actual Result:** Clicking Reset cleared the search fields and restored the employee list, displaying 15 records.

**Status:** PASS.

---

## TC-PIM-005 – Verify Add Employee Form

| Field | Details |
|---|---|
| Module | PIM – Add Employee |
| Priority | High |
| Preconditions | User is logged in and has access to PIM. |

**Test Steps:**
1. Open PIM.
2. Open Add Employee.
3. Verify that the Add Employee form is displayed.
4. Review the employee name fields.
5. Review the Employee ID field.
6. Check the Create Login Details option.
7. Review the profile picture upload control.
8. Verify the Save and Cancel buttons.

**Expected Result:**
- The Add Employee form loads successfully.
- Employee name fields and Employee ID are displayed.
- Create Login Details option is available.
- Profile picture upload control is displayed.
- Save and Cancel buttons are visible.
- No employee record is created during this verification.

**Test Data:** Not required.

**Actual Result:** The Add Employee form displayed all expected fields and controls, including employee name fields, Employee ID, Create Login Details, profile picture upload, Save, and Cancel.

**Status:** PASS.

---

## TC-PIM-006 – Verify Employee Reports Page

| Field | Details |
|---|---|
| Module | PIM – Reports |
| Priority | Medium |
| Preconditions | User is logged in and has access to PIM. |

**Test Steps:**
1. Open PIM.
2. Open Reports.
3. Verify that the Employee Reports page is displayed.
4. Review the Report Name search field.
5. Review the available report records.
6. Check whether the Add button is displayed.

**Expected Result:**
- The Employee Reports page loads successfully.
- Report Name search field is displayed.
- Available report records are displayed.
- The Add button is visible.

**Test Data:** Not required.

**Actual Result:** The Employee Reports page displayed the Report Name search field, Reset and Search buttons, the Add button, and four report records.

**Status:** PASS.

---

# 3. Leave Module

## TC-LEAVE-001 – Verify Leave List Page

| Field | Details |
|---|---|
| Module | Leave – Leave List |
| Priority | High |
| Preconditions | User is logged in and has access to Leave. |

**Test Steps:**
1. Open Leave.
2. Open Leave List.
3. Verify that the Leave List page is displayed.
4. Review the available search and filter fields.
5. Review the table headers.
6. Check the available search actions.

**Expected Result:**
- The Leave List page loads successfully.
- From Date and To Date fields are displayed.
- Leave Status, Leave Type, Employee Name, Sub Unit, and Include Past Employees filters are available.
- The table contains Date, Employee Name, Leave Type, Leave Balance, Number of Days, Status, Comments, and Actions columns.
- Reset and Search buttons are visible.

**Test Data:** Not required.

**Actual Result:** Not executed.

**Status:** Not Run.

---

## TC-LEAVE-002 – Verify Leave List Date Filters

| Field | Details |
|---|---|
| Module | Leave – Leave List |
| Priority | Medium |
| Preconditions | User is logged in and the Leave List page is accessible. |

**Test Steps:**
1. Open Leave.
2. Open Leave List.
3. Enter a valid From Date.
4. Enter a valid To Date later than or equal to the From Date.
5. Click Search.
6. Review the returned records.

**Expected Result:**
- The date filter is applied.
- Returned leave records fall within the selected date range.
- No records outside the selected range are displayed.

**Test Data:** A valid date range selected during execution.

**Actual Result:** Not executed.

**Status:** Not Run.

---

## TC-LEAVE-003 – Verify Leave Status Filter

| Field | Details |
|---|---|
| Module | Leave – Leave List |
| Priority | Medium |
| Preconditions | User is logged in and the Leave List page is accessible. |

**Test Steps:**
1. Open Leave.
2. Open Leave List.
3. Open the Show Leave with Status dropdown.
4. Select Pending Approval.
5. Click Search.
6. Review the returned records.

**Expected Result:**
- The selected status filter is applied.
- Returned records match Pending Approval.
- Records with other statuses are not displayed.

**Test Data:** Pending Approval.

**Actual Result:** Not executed.

**Status:** Not Run.

---

## TC-LEAVE-004 – Verify Assign Leave Form

| Field | Details |
|---|---|
| Module | Leave – Assign Leave |
| Priority | High |
| Preconditions | User is logged in and has access to Leave. |

**Test Steps:**
1. Open Leave.
2. Open Assign Leave.
3. Verify that the Assign Leave form is displayed.
4. Review the Employee Name field.
5. Review the Leave Type dropdown.
6. Review the Leave Balance information.
7. Review the From Date and To Date fields.
8. Review the Comments field.
9. Verify that the Assign button is displayed.

**Expected Result:**
- The Assign Leave form loads successfully.
- Employee Name field is displayed.
- Leave Type dropdown is available.
- Leave Balance information is displayed.
- From Date, To Date, and Comments fields are displayed.
- Assign button is visible.
- No leave assignment is submitted during this verification.

**Test Data:** Not required.

**Actual Result:** Not executed.

**Status:** Not Run.

---

## TC-LEAVE-005 – Verify Leave Configuration Options

| Field | Details |
|---|---|
| Module | Leave – Configure |
| Priority | Medium |
| Preconditions | User is logged in and has access to Leave. |

**Test Steps:**
1. Open Leave.
2. Open Configure.
3. Review the available configuration options.
4. Verify that Leave Period is available.
5. Verify that Leave Types is available.
6. Verify that Work Week is available.
7. Verify that Holidays is available.

**Expected Result:**
- Leave configuration options are accessible.
- Leave Period, Leave Types, Work Week, and Holidays are displayed.
- No configuration settings are modified.

**Test Data:** Not required.

**Actual Result:** Not executed.

**Status:** Not Run.

---

## TC-LEAVE-006 – Verify Leave Reports Options

| Field | Details |
|---|---|
| Module | Leave – Reports |
| Priority | Medium |
| Preconditions | User is logged in and has access to Leave. |

**Test Steps:**
1. Open Leave.
2. Open Reports.
3. Review the available report options.
4. Verify that Leave Entitlements and Usage Report is displayed.
5. Verify that My Leave Entitlements and Usage Report is displayed.

**Expected Result:**
- Leave Reports options are accessible.
- Both documented report options are displayed.
- No report data is modified.

**Test Data:** Not required.

**Actual Result:** Not executed.

**Status:** Not Run.

---

# 4. Test Case Summary

| Module | Test Cases | Passed | Not Run |
|---|---:|---:|---:|
| Admin | 4 | 4 | 0 |
| PIM | 6 | 6 | 0 |
| Leave | 6 | 0 | 6 |
| **Total** | **16** | **10** | **6** |

## Execution Status

Admin and PIM execution is complete: 10 test cases passed.

The remaining 6 test cases in the Leave module are Not Run and will be updated after execution.
