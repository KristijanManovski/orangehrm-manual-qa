
# Test Cases – OrangeHRM

## 1. Document Information

| Field | Details |
|---|---|
| Project | OrangeHRM Manual QA Testing |
| Application | OrangeHRM Open Source Demo |
| Version | OrangeHRM OS 5.9.1 |
| Testing Type | Manual Functional Testing |
| Document Status | Prepared – Execution Pending |

## 2. Test Case Structure

Each test case includes:
- Test Case ID
- Test Case Title
- Module
- Priority
- Preconditions
- Test Steps
- Expected Result
- Actual Result
- Status

Actual results and execution status will be completed during test execution.

---

# 3. Admin Module

## TC-ADM-001 – Verify System Users Page

| Field | Details |
|---|---|
| Module | Admin – User Management |
| Priority | High |
| Preconditions | User is logged in and has access to Admin. |

**Test Steps:**
1. Open the Admin module.
2. Select User Management.
3. Observe the System Users page.
4. Review the displayed table columns.

**Expected Result:**
- System Users page is displayed.
- User records are displayed in the table.
- Username, User Role, Employee Name, Status and Actions columns are visible.

**Actual Result:** Not executed.

**Status:** Not Run.

## TC-ADM-002 – Verify User Search by Username

| Field | Details |
|---|---|
| Module | Admin – User Management |
| Priority | High |
| Preconditions | User is logged in and User Management is accessible. |

**Test Steps:**
1. Open Admin → User Management.
2. Enter an existing username in the Username field.
3. Click Search.
4. Review the results.

**Expected Result:**
- Search is performed using the entered username.
- Matching user records are displayed.
- Unrelated records are not displayed.

**Actual Result:** Not executed.

**Status:** Not Run.

## TC-ADM-003 – Verify User Role Filter

| Field | Details |
|---|---|
| Module | Admin – User Management |
| Priority | Medium |
| Preconditions | User Management page is accessible. |

**Test Steps:**
1. Open Admin → User Management.
2. Select an available User Role.
3. Click Search.
4. Review the displayed records.

**Expected Result:**
- The selected role is applied as a filter.
- Displayed records match the selected role.

**Actual Result:** Not executed.

**Status:** Not Run.

## TC-ADM-004 – Verify Nationalities List

| Field | Details |
|---|---|
| Module | Admin – Nationalities |
| Priority | Low |
| Preconditions | User is logged in and has access to Admin. |

**Test Steps:**
1. Open Admin.
2. Select Nationalities.
3. Review the nationality records.
4. Navigate to another page using pagination.
5. Return to the first page.

**Expected Result:**
- Nationalities page is displayed.
- Available records are displayed.
- Pagination allows navigation between result pages.

**Actual Result:** Not executed.

**Status:** Not Run.

---

# 4. PIM Module

## TC-PIM-001 – Verify Employee List

| Field | Details |
|---|---|
| Module | PIM – Employee List |
| Priority | High |
| Preconditions | User is logged in and has access to PIM. |

**Test Steps:**
1. Open PIM.
2. Select Employee List.
3. Review the Employee Information page.
4. Observe the employee table and available search fields.

**Expected Result:**
- Employee List page is displayed.
- Employee records are displayed.
- Search fields and employee table columns are visible.

**Actual Result:** Not executed.

**Status:** Not Run.

## TC-PIM-002 – Verify Employee Search by Name

| Field | Details |
|---|---|
| Module | PIM – Employee List |
| Priority | High |
| Preconditions | Employee List page is accessible. |

**Test Steps:**
1. Open PIM → Employee List.
2. Enter an existing employee name in Employee Name.
3. Select the matching suggestion if autocomplete appears.
4. Click Search.
5. Review the results.

**Expected Result:**
- Search is performed using the selected employee.
- Matching employee records are displayed.

**Actual Result:** Not executed.

**Status:** Not Run.

## TC-PIM-003 – Verify Employee Search by Employee ID

| Field | Details |
|---|---|
| Module | PIM – Employee List |
| Priority | High |
| Preconditions | Employee List page is accessible and a valid Employee ID is available. |

**Test Steps:**
1. Open PIM → Employee List.
2. Enter an existing Employee ID.
3. Click Search.
4. Review the results.

**Expected Result:**
- The employee matching the entered ID is displayed.
- Unrelated employee records are not displayed.

**Actual Result:** Not executed.

**Status:** Not Run.

## TC-PIM-004 – Verify Employee Search Reset

| Field | Details |
|---|---|
| Module | PIM – Employee List |
| Priority | Medium |
| Preconditions | Employee List page is accessible. |

**Test Steps:**
1. Open PIM → Employee List.
2. Enter a value in Employee ID.
3. Select an available Employment Status.
4. Click Reset.
5. Review the search fields.

**Expected Result:**
- Search fields are cleared or returned to their default values.
- Previous search criteria are removed.

**Actual Result:** Not executed.

**Status:** Not Run.

## TC-PIM-005 – Verify Add Employee Form

| Field | Details |
|---|---|
| Module | PIM – Add Employee |
| Priority | High |
| Preconditions | User is logged in and Add Employee is accessible. |

**Test Steps:**
1. Open PIM.
2. Select Add Employee.
3. Review the Employee Full Name fields.
4. Review the Employee ID field.
5. Review the Create Login Details option.
6. Review the profile picture upload information.
7. Select Cancel without saving.

**Expected Result:**
- Add Employee form is displayed.
- Employee Full Name and Employee ID fields are available.
- Create Login Details option is available.
- Profile picture restrictions are displayed.
- Cancel returns the user without creating a new employee.

**Actual Result:** Not executed.

**Status:** Not Run.

## TC-PIM-006 – Verify Employee Reports Page

| Field | Details |
|---|---|
| Module | PIM – Reports |
| Priority | Medium |
| Preconditions | User is logged in and PIM Reports is accessible. |

**Test Steps:**
1. Open PIM.
2. Select Reports.
3. Review the available reports.
4. Observe the Report Name search field.

**Expected Result:**
- Employee Reports page is displayed.
- Available reports are listed.
- Report Name search field and Add option are visible.

**Actual Result:** Not executed.

**Status:** Not Run.

---

# 5. Leave Module

## TC-LEAVE-001 – Verify Leave List Page

| Field | Details |
|---|---|
| Module | Leave – Leave List |
| Priority | High |
| Preconditions | User is logged in and Leave List is accessible. |

**Test Steps:**
1. Open Leave.
2. Select Leave List.
3. Review the available search fields.
4. Review the result table columns.

**Expected Result:**
- Leave List page is displayed.
- Date, status, Leave Type and Employee Name filters are available.
- The result table displays its expected columns.

**Actual Result:** Not executed.

**Status:** Not Run.

## TC-LEAVE-002 – Verify Leave List Date Filters

| Field | Details |
|---|---|
| Module | Leave – Leave List |
| Priority | High |
| Preconditions | Leave List page is accessible. |

**Test Steps:**
1. Open Leave → Leave List.
2. Enter a valid From Date.
3. Enter a valid To Date.
4. Click Search.
5. Review the results.

**Expected Result:**
- Search is performed using the selected date range.
- Displayed leave records match the selected date range.

**Actual Result:** Not executed.

**Status:** Not Run.

## TC-LEAVE-003 – Verify Leave Status Filter

| Field | Details |
|---|---|
| Module | Leave – Leave List |
| Priority | High |
| Preconditions | Leave List page is accessible. |

**Test Steps:**
1. Open Leave → Leave List.
2. Select an available Leave Status.
3. Click Search.
4. Review the results.

**Expected Result:**
- The selected status is applied as a filter.
- Displayed records match the selected status.

**Actual Result:** Not executed.

**Status:** Not Run.

## TC-LEAVE-004 – Verify Assign Leave Form

| Field | Details |
|---|---|
| Module | Leave – Assign Leave |
| Priority | High |
| Preconditions | User is logged in and Assign Leave is accessible. |

**Test Steps:**
1. Open Leave.
2. Select Assign Leave.
3. Review the Employee Name field.
4. Review the Leave Type dropdown.
5. Review the Leave Balance.
6. Review From Date and To Date fields.
7. Review the Comments field.
8. Do not click Assign.

**Expected Result:**
- Assign Leave form is displayed.
- Employee Name and Leave Type fields are available.
- Leave Balance is displayed.
- From Date, To Date and Comments fields are available.
- Assign button is displayed.

**Actual Result:** Not executed.

**Status:** Not Run.

## TC-LEAVE-005 – Verify Leave Configuration Options

| Field | Details |
|---|---|
| Module | Leave – Configure |
| Priority | Medium |
| Preconditions | User is logged in and Leave configuration is accessible. |

**Test Steps:**
1. Open Leave.
2. Expand Configure.
3. Review Leave Period.
4. Review Leave Types.
5. Review Work Week.
6. Review Holidays.

**Expected Result:**
- All four configuration options are displayed.
- Each option can be accessed by an authorized user.

**Actual Result:** Not executed.

**Status:** Not Run.

## TC-LEAVE-006 – Verify Leave Reports Options

| Field | Details |
|---|---|
| Module | Leave – Reports |
| Priority | Medium |
| Preconditions | User is logged in and Leave Reports is accessible. |

**Test Steps:**
1. Open Leave.
2. Expand Reports.
3. Review the available report options.

**Expected Result:**
- Leave Entitlements and Usage Report is displayed.
- My Leave Entitlements and Usage Report is displayed.

**Actual Result:** Not executed.

**Status:** Not Run.

---

# 6. Execution Summary

| Metric | Value |
|---|---|
| Total Detailed Test Cases | 16 |
| Passed | 0 |
| Failed | 0 |
| Blocked | 0 |
| Not Run | 16 |

**Execution Status:** Pending.

No test results or defects have been confirmed yet. All test cases will be executed and updated during the testing phase.
