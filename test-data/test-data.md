
# OrangeHRM – Test Data

## 1. Overview

This document describes the test data used during manual testing of the Admin, PIM, and Leave modules in the OrangeHRM Open Source demo application.

Existing demo records were used wherever applicable. No real personal or sensitive information is documented in this project.

## 2. Test Data Guidelines

- Use existing demo records whenever possible.
- Verify that selected records are available before executing a test.
- Record relevant test data in the execution results.
- Do not assume that demo records remain unchanged between sessions.
- Do not create, delete, or modify records unless explicitly required by a controlled test.
- Do not submit leave assignments during form verification.
- Do not modify shared application configuration.
- Do not include real personal information in screenshots or documentation.

## 3. Admin Module Test Data

| Test Case ID | Test Data Used | Execution Notes |
|---|---|---|
| TC-ADM-001 | None | Page and UI verification. |
| TC-ADM-002 | Username: Admin | Search returned one matching user record. |
| TC-ADM-003 | User Role: Admin | Filter returned three users with the Admin role. |
| TC-ADM-004 | None | Nationalities list displayed 193 records across four pages. |

## 4. PIM Module Test Data

| Test Case ID | Test Data Used | Execution Notes |
|---|---|---|
| TC-PIM-001 | None | Employee List page and UI verification. |
| TC-PIM-002 | Existing employee name | Existing employee was selected using the autocomplete suggestions. One matching record was displayed. |
| TC-PIM-003 | Existing Employee ID | An Employee ID from the available employee records was used. The matching record was displayed. |
| TC-PIM-004 | Employee ID and Employee Name | Search fields were populated before Reset was selected. Reset cleared the fields and restored 15 records. |
| TC-PIM-005 | None | Add Employee form was inspected. No employee was created. |
| TC-PIM-006 | None | Employee Reports page was inspected. Four report records were displayed. |

The specific employee name and Employee ID used during execution were not retained in the execution notes.

## 5. Leave Module Test Data

| Test Case ID | Test Data Used | Execution Notes |
|---|---|---|
| TC-LEAVE-001 | None | Leave List page and UI verification. |
| TC-LEAVE-002 | From Date and To Date: 01 February 2026 | No leave records were displayed for the selected date. The test was marked BLOCKED because matching records were unavailable. |
| TC-LEAVE-003 | Status: Pending Approval | No matching leave records were displayed. The test was marked BLOCKED. |
| TC-LEAVE-004 | None | Assign Leave form was inspected. No leave assignment was submitted. |
| TC-LEAVE-005 | None | Leave configuration options were inspected without changing settings. |
| TC-LEAVE-006 | None | Leave Reports options were inspected. |

## 6. Test Data Selection Record

The following information was recorded where available:

| Field | Recorded Value |
|---|---|
| Username | Admin |
| User Role | Admin |
| Employee Name | Existing employee selected; exact value not retained |
| Employee ID | Existing Employee ID selected; exact value not retained |
| Leave Status | Pending Approval |
| Date Filter | 01 February 2026 |

## 7. Data Safety

The OrangeHRM demo environment may be shared with other users.

For this reason:

- Existing records were preferred for search and filter testing.
- Add Employee and Assign Leave tests were limited to form inspection.
- No existing employee records were deleted or edited.
- No leave assignments were submitted.
- No leave requests were approved, rejected, or cancelled.
- No configuration settings were changed.
- Shared demo data was not intentionally modified.

## 8. Current Status

Test data was used for all 16 documented test cases.

The execution results were:

- Admin: 4 PASS
- PIM: 6 PASS
- Leave: 4 PASS, 2 BLOCKED

Overall: 14 PASS, 2 BLOCKED, 0 FAIL.

Two Leave test cases could not be fully verified because matching demo records were unavailable.

Refer to `execution/test-execution-results.md` for the complete execution results.
