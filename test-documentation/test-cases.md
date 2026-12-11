# Test Cases

## 1. Overview

This document contains the detailed manual test cases prepared for the OrangeHRM Open Source Demo application.

**Application:** OrangeHRM Open Source Demo  
**Application Version:** 5.9.1  
**Test Type:** Manual Functional Testing  
**Test Modules:** Admin, PIM, Leave  
**Test Execution:** December 2026

The test cases cover the main page elements, search functionality, filters, forms, and navigation options within the selected modules.

## 2. Test Execution Summary

| Module | Total | Passed | Blocked | Failed |
|---|---:|---:|---:|---:|
| Admin | 4 | 4 | 0 | 0 |
| PIM | 6 | 6 | 0 | 0 |
| Leave | 6 | 4 | 2 | 0 |
| **Total** | **16** | **14** | **2** | **0** |

## 3. Admin Module

### TC-ADM-001 – Verify System Users Page

**Priority:** High  
**Preconditions:** User is logged in as Admin.  
**Test Steps:**
1. Navigate to Admin.
2. Open User Management.
3. Select Users.
4. Verify the page title, search fields, table columns, and available actions.

**Expected Result:**
- The System Users page is displayed.
- Username, User Role, Employee Name, and Status search fields are visible.
- The table displays Username, User Role, Employee Name, Status, and Actions columns.
- The Add button is visible.

**Actual Result:** The System Users page opened successfully. Username, User Role, Employee Name, and Status search fields were displayed. The table contained the expected columns, and the Add button was visible.

**Status:** PASS

### TC-ADM-002 – Verify User Search by Username

**Priority:** High  
**Preconditions:** User is logged in as Admin and the System Users page is open.  
**Test Data:** Username: Admin

**Test Steps:**
1. Enter Admin in the Username field.
2. Click Search.
3. Review the displayed results.

**Expected Result:** The system displays the matching user record.

**Actual Result:** Searching for username Admin returned one matching user record.

**Status:** PASS

### TC-ADM-003 – Verify User Role Filter

**Priority:** Medium  
**Preconditions:** User is logged in as Admin and the System Users page is open.  
**Test Data:** User Role: Admin

**Test Steps:**
1. Open the User Role dropdown.
2. Select Admin.
3. Click Search.
4. Review the displayed results.

**Expected Result:** Only users with the Admin role are displayed.

**Actual Result:** Filtering by the Admin user role returned three users with the Admin role.

**Status:** PASS

### TC-ADM-004 – Verify Nationalities List

**Priority:** Medium  
**Preconditions:** User is logged in as Admin.  
**Test Steps:**
1. Navigate to Admin.
2. Open Nationalities.
3. Verify the page content, table columns, record count, and pagination.

**Expected Result:**
- The Nationalities page is displayed.
- The table displays Country and Actions columns.
- Records are displayed with pagination controls.

**Actual Result:** The Nationalities page opened successfully and displayed 193 records across four pages. The table columns shown were Country and Actions, and pagination controls were visible.

**Status:** PASS

## 4. PIM Module

### TC-PIM-001 – Verify Employee List Page

**Priority:** High  
**Preconditions:** User is logged in as Admin.  
**Test Steps:**
1. Navigate to PIM.
2. Open Employee List.
3. Verify the search fields, table columns, and Add button.

**Expected Result:** The Employee Information page displays the expected search fields, employee table columns, and Add button.

**Actual Result:** The Employee Information page displayed all expected search fields and table columns. The Add button was also visible.

**Status:** PASS

### TC-PIM-002 – Verify Employee Search by Name

**Priority:** High  
**Preconditions:** User is logged in as Admin and the Employee List page is open.  
**Test Data:** An existing employee name.

**Test Steps:**
1. Enter an existing employee name in the Employee Name field.
2. Select the matching suggestion from the autocomplete list.
3. Click Search.
4. Review the results.

**Expected Result:** The matching employee record is displayed.

**Actual Result:** Searching by employee name returned one matching employee record.

**Status:** PASS

### TC-PIM-003 – Verify Employee Search by Employee ID

**Priority:** High  
**Preconditions:** User is logged in as Admin and the Employee List page is open.  
**Test Data:** An existing Employee ID.

**Test Steps:**
1. Enter an existing Employee ID.
2. Click Search.
3. Review the results.

**Expected Result:** The employee matching the entered ID is displayed.

**Actual Result:** Searching by Employee ID returned the matching employee record.

**Status:** PASS

### TC-PIM-004 – Verify Employee Search Reset

**Priority:** Medium  
**Preconditions:** User is logged in as Admin and the Employee List page is open.

**Test Steps:**
1. Enter a value in the Employee ID field.
2. Enter a value in the Employee Name field.
3. Click Reset.
4. Review the search fields and employee list.

**Expected Result:**
- All search fields are cleared.
- The employee list is restored.

**Actual Result:** Clicking Reset cleared the search fields and restored the employee list, displaying 15 records.

**Status:** PASS

### TC-PIM-005 – Verify Add Employee Form

**Priority:** High  
**Preconditions:** User is logged in as Admin and the PIM module is accessible.

**Test Steps:**
1. Navigate to PIM.
2. Click Add.
3. Review the Add Employee form.
4. Verify the available fields and buttons.
5. Do not save a new employee record.

**Expected Result:** The Add Employee form displays the expected employee information fields, profile picture upload, and available actions.

**Actual Result:** The Add Employee form displayed all expected fields and controls, including employee name fields, Employee ID, Create Login Details, profile picture upload, Save, and Cancel.

**Status:** PASS

### TC-PIM-006 – Verify Employee Reports Page

**Priority:** Medium  
**Preconditions:** User is logged in as Admin.

**Test Steps:**
1. Navigate to PIM.
2. Open Reports.
3. Review the search field, available buttons, and report records.

**Expected Result:** The Employee Reports page displays the Report Name search field, Reset and Search buttons, Add button, and available report records.

**Actual Result:** The Employee Reports page displayed the Report Name search field, Reset and Search buttons, the Add button, and four report records.

**Status:** PASS

## 5. Leave Module

### TC-LEAVE-001 – Verify Leave List Page

**Priority:** High  
**Preconditions:** User is logged in as Admin.

**Test Steps:**
1. Navigate to Leave.
2. Open Leave List.
3. Review the available search fields, filters, table columns, and action buttons.

**Expected Result:** The Leave List page displays the expected search and filter controls, table columns, Reset button, and Search button.

**Actual Result:** The Leave List page displayed all expected search and filter fields, table columns, and Reset and Search buttons.

**Status:** PASS

### TC-LEAVE-002 – Verify Leave List Date Filters

**Priority:** Medium  
**Preconditions:** User is logged in as Admin and the Leave List page is open.  
**Test Data:** From Date: 2026-02-01; To Date: 2026-02-01.

**Test Steps:**
1. Enter 2026-02-01 in the From Date field.
2. Enter 2026-02-01 in the To Date field.
3. Click Search.
4. Review the displayed results.
5. Click Reset and observe the page behavior.

**Expected Result:** The system filters leave records according to the selected date range. Reset should restore the default filter values and results.

**Actual Result:** No leave records were displayed for the selected date range. The filter could not be fully verified because matching records were unavailable. Manually clearing the date fields triggered required-field validation. Reset behavior was not conclusively verified during this execution.

**Status:** BLOCKED

**Blocker:** No matching leave records were available to verify the date filter. Reset behavior requires further investigation.

### TC-LEAVE-003 – Verify Leave Status Filter

**Priority:** Medium  
**Preconditions:** User is logged in as Admin and the Leave List page is open.  
**Test Data:** Status: Pending Approval.

**Test Steps:**
1. Open the Leave Status dropdown.
2. Select Pending Approval.
3. Click Search.
4. Review the displayed results.

**Expected Result:** Leave records matching the selected status are displayed.

**Actual Result:** No leave records were displayed after applying the Pending Approval status filter.

**Status:** BLOCKED

**Blocker:** No matching leave records were available to verify the filter.

### TC-LEAVE-004 – Verify Assign Leave Form

**Priority:** High  
**Preconditions:** User is logged in as Admin.

**Test Steps:**
1. Navigate to Leave.
2. Open Assign Leave.
3. Review the form fields and available actions.
4. Do not submit a leave assignment.

**Expected Result:** The Assign Leave form displays Employee Name, Leave Type, Leave Balance, From Date, To Date, Comments, and Assign button.

**Actual Result:** The Assign Leave form displayed Employee Name, Leave Type, Leave Balance, From Date, To Date, Comments, and Assign button.

**Status:** PASS

### TC-LEAVE-005 – Verify Leave Configuration Options

**Priority:** Medium  
**Preconditions:** User is logged in as Admin.

**Test Steps:**
1. Navigate to Leave.
2. Open Configure.
3. Review the available configuration options.
4. Do not modify any settings.

**Expected Result:** The Leave Configuration menu displays Leave Period, Leave Types, Work Week, and Holidays.

**Actual Result:** The Leave Configuration menu displayed Leave Period, Leave Types, Work Week, and Holidays.

**Status:** PASS

### TC-LEAVE-006 – Verify Leave Reports Options

**Priority:** Medium  
**Preconditions:** User is logged in as Admin.

**Test Steps:**
1. Navigate to Leave.
2. Open Reports.
3. Review the available report options.

**Expected Result:** The Leave Reports section displays:
- Leave Entitlements and Usage Report
- My Leave Entitlements and Usage Report

**Actual Result:** The Leave Reports section displayed both Leave Entitlements and Usage Report and My Leave Entitlements and Usage Report options.

**Status:** PASS

## 6. Status Definitions

| Status | Description |
|---|---|
| PASS | Actual result matches the expected result. |
| FAIL | Actual result does not match the expected result. |
| BLOCKED | Execution or verification cannot be completed because of an external limitation or unavailable test data. |
| NOT RUN | Test case has not been executed. |

## 7. Execution Notes

- Test execution was performed manually using the OrangeHRM Open Source Demo application.
- Only behavior directly observed during execution was recorded as an actual result.
- Two Leave test cases were marked BLOCKED because matching records were not available.
- No failed test cases were recorded during this execution.
- The Add Employee form was inspected without creating a new employee.
- The Assign Leave form was inspected without submitting a leave assignment.
- Leave configuration options were inspected without modifying settings.
- Blocked test cases should be revisited when suitable demo data is available.

## 8. Current Test Execution Status

**Total Test Cases:** 16  
**Passed:** 14  
**Blocked:** 2  
**Failed:** 0  
**Not Run:** 0

The Admin and PIM test cases passed. Four Leave test cases passed, while two Leave filter test cases remain blocked due to unavailable matching records.

This document reflects the test execution performed to date and does not represent complete coverage of all 79 high-level test scenarios.
