
# OrangeHRM – Test Execution Results

## 1. Overview

This document records the manual test execution results for the OrangeHRM Open Source demo application.

Test execution covers the Admin, PIM, and Leave modules.

Admin and PIM test execution is complete. Leave test execution is pending.

## 2. Test Execution Summary

| Metric | Count |
|---|---:|
| Total Test Cases | 16 |
| Passed | 10 |
| Failed | 0 |
| Blocked | 0 |
| Not Run | 6 |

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
| TC-LEAVE-001 | Verify Leave List Page | High | Not executed | Not Run |
| TC-LEAVE-002 | Verify Leave List Date Filters | Medium | Not executed | Not Run |
| TC-LEAVE-003 | Verify Leave Status Filter | Medium | Not executed | Not Run |
| TC-LEAVE-004 | Verify Assign Leave Form | High | Not executed | Not Run |
| TC-LEAVE-005 | Verify Leave Configuration Options | Medium | Not executed | Not Run |
| TC-LEAVE-006 | Verify Leave Reports Options | Medium | Not executed | Not Run |

## 6. Execution Status Definitions

- **PASS:** Actual result matches the expected result.
- **FAIL:** Actual result differs from the expected result.
- **BLOCKED:** Test execution cannot continue because of an external issue or dependency.
- **NOT RUN:** Test case has not yet been executed.

## 7. Execution Notes

- Test results reflect observed application behavior.
- Actual results describe what was observed during execution.
- Failed tests must be reviewed before creating a defect report.
- Screenshots should be collected when they provide useful supporting evidence.
- Shared demo data and configuration must not be changed without a controlled test plan.
- No test result should be marked PASS or FAIL before execution.
- Add Employee form was inspected without saving or creating a new employee record.

## 8. Current Execution Status

Admin module: 4 test cases passed.

PIM module: 6 test cases passed.

Leave module: 6 test cases remain Not Run.

Overall: 10 of 16 test cases passed. No failed or blocked test cases were recorded.
