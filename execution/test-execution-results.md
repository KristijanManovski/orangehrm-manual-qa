# OrangeHRM – Test Execution Results

## 1. Overview

This document records the manual test execution results for the OrangeHRM Open Source demo application.

Test execution covers the Admin, PIM, and Leave modules.

All 16 documented test cases were executed. Fourteen test cases passed, while two Leave test cases were blocked because matching demo records were unavailable.

## 2. Test Execution Summary

| Metric | Count |
|---|---:|
| Total Test Cases | 16 |
| Passed | 14 |
| Failed | 0 |
| Blocked | 2 |
| Not Run | 0 |

## 3. Admin Module

| Test Case ID | Test Case Name | Priority | Actual Result | Status |
|---|---|---|---|---|
| TC-ADM-001 | Verify System Users Page | High | System Users page opened successfully. All expected search fields, table columns, and Add button were displayed. | PASS |
| TC-ADM-002 | Verify User Search by Username | High | Searching for username Admin returned one matching user record. | PASS |
| TC-ADM-003 | Verify User Role Filter | Medium | Filtering by Admin role returned three users with the Admin role. | PASS |
| TC-ADM-004 | Verify Nationalities List | Medium | Nationalities page displayed 193 records across four pages. Country and Actions columns and pagination controls were visible. | PASS |

## 4. PIM Module

| Test Case ID | Test Case Name | Priority | Actual Result | Status |
|---|---|---|---|---|
| TC-PIM-001 | Verify Employee List Page | High | Employee Information page displayed all expected search fields and table columns. The Add button was visible. | PASS |
| TC-PIM-002 | Verify Employee Search by Name | High | Searching by employee name returned one matching employee record. | PASS |
| TC-PIM-003 | Verify Employee Search by Employee ID | High | Searching by Employee ID returned the matching employee record. | PASS |
| TC-PIM-004 | Verify Employee Search Reset | Medium | Reset cleared the search fields and restored the employee list, displaying 15 records. | PASS |
| TC-PIM-005 | Verify Add Employee Form | High | Add Employee form displayed all expected fields and controls, including Save and Cancel. No employee was created. | PASS |
| TC-PIM-006 | Verify Employee Reports Page | Medium | Employee Reports page displayed the Report Name field, Reset and Search buttons, Add button, and four report records. | PASS |

## 5. Leave Module

| Test Case ID | Test Case Name | Priority | Actual Result | Status |
|---|---|---|---|---|
| TC-LEAVE-001 | Verify Leave List Page | High | Leave List page displayed all expected search fields, table columns, and Reset and Search buttons. | PASS |
| TC-LEAVE-002 | Verify Leave List Date Filters | Medium | No leave records were displayed for the selected date range. The filter could not be fully verified because matching records were unavailable. Manually clearing the date fields triggered required-field validation. Reset behavior was not conclusively verified during this execution. | BLOCKED |
| TC-LEAVE-003 | Verify Leave Status Filter | Medium | No leave records were displayed after applying the Pending Approval status filter. | BLOCKED |
| TC-LEAVE-004 | Verify Assign Leave Form | High | Assign Leave form displayed Employee Name, Leave Type, Leave Balance, From Date, To Date, Comments, and Assign button. No leave assignment was submitted. | PASS |
| TC-LEAVE-005 | Verify Leave Configuration Options | Medium | Leave Configuration menu displayed Leave Period, Leave Types, Work Week, and Holidays. | PASS |
| TC-LEAVE-006 | Verify Leave Reports Options | Medium | Leave Reports section displayed both Leave Entitlements and Usage Report and My Leave Entitlements and Usage Report options. | PASS |

## 6. Execution Status Definitions

- **PASS:** Actual result matches the expected result.
- **FAIL:** Actual result differs from the expected result.
- **BLOCKED:** Test execution or verification cannot be completed because required data or an external dependency is unavailable.
- **NOT RUN:** Test case has not yet been executed.

## 7. Execution Notes

- Test results reflect observed application behavior.
- Actual results describe what was observed during execution.
- Two Leave test cases were blocked because matching leave records were unavailable.
- No failed test cases were recorded.
- A total of 10 screenshots were collected as supporting test evidence.
- Shared demo data and configuration must not be changed without a controlled test plan.
- Add Employee form was inspected without saving or creating a new employee record.
- Assign Leave form was inspected without submitting a leave assignment.
- Leave configuration options were inspected without modifying settings.

## 8. Current Execution Status

Admin module: 4 test cases passed.

PIM module: 6 test cases passed.

Leave module: 4 test cases passed and 2 test cases blocked.

Overall: 14 of 16 test cases passed, 2 were blocked, and 0 failed.

## 9. Regression Testing

Regression testing was performed separately after the initial test execution.

- Total regression tests: 6
- Passed: 5
- Failed: 0
- Blocked: 1
- Not Run: 0

Refer to `regression/regression-results.md` for detailed regression results.
