
# OrangeHRM – Test Data

## 1. Overview

This document describes the test data required for manual testing of the Admin, PIM, and Leave modules in the OrangeHRM Open Source demo application.

Test data will be selected from the available demo application records during test execution.

No real personal or sensitive information will be documented in this project.

## 2. Test Data Guidelines

- Use existing demo records whenever possible.
- Verify that selected records are available before executing a test.
- Record the selected test data in the execution results when necessary.
- Do not assume that demo records remain unchanged between sessions.
- Do not create, delete, or modify records unless the test explicitly requires a controlled action.
- Do not submit leave assignments during form verification.
- Do not modify shared application configuration.
- Do not include real personal information in screenshots or documentation.

## 3. Admin Module Test Data

| Test Case ID | Required Data | Selection Method |
|---|---|---|
| TC-ADM-001 | None | Page and UI verification |
| TC-ADM-002 | Existing username | Select an available username from the System Users table |
| TC-ADM-003 | Available user role | Select an existing role, such as Admin or ESS |
| TC-ADM-004 | None | Review the available Nationalities list |

## 4. PIM Module Test Data

| Test Case ID | Required Data | Selection Method |
|---|---|---|
| TC-PIM-001 | None | Page and UI verification |
| TC-PIM-002 | Existing employee name | Select an available employee from the Employee List |
| TC-PIM-003 | Existing Employee ID | Select an available ID from the Employee List |
| TC-PIM-004 | Existing search criteria | Use available search values before testing Reset |
| TC-PIM-005 | None | Form and UI verification only |
| TC-PIM-006 | None | Review available Employee Reports |

## 5. Leave Module Test Data

| Test Case ID | Required Data | Selection Method |
|---|---|---|
| TC-LEAVE-001 | None | Page and UI verification |
| TC-LEAVE-002 | Valid From Date and To Date | Select a date range appropriate for the available demo records |
| TC-LEAVE-003 | Pending Approval | Select the available status from the dropdown |
| TC-LEAVE-004 | None | Form and UI verification only |
| TC-LEAVE-005 | None | Review available configuration options without changing settings |
| TC-LEAVE-006 | None | Review available Leave Reports |

## 6. Test Data Selection Record

The following information should be recorded during execution when applicable:

| Field | Value |
|---|---|
| Test Case ID | To be completed during execution |
| Selected Username | To be completed if applicable |
| Selected Employee Name | To be completed if applicable |
| Selected Employee ID | To be completed if applicable |
| Selected User Role | To be completed if applicable |
| Selected Date Range | To be completed if applicable |
| Execution Date | To be completed during execution |

## 7. Data Safety

The OrangeHRM demo environment may be shared with other users.

For this reason:

- Existing records will be preferred for search and filter testing.
- Add Employee and Assign Leave tests will be limited to form inspection unless a safe, controlled test is planned.
- No existing employee records will be deleted or edited.
- No leave requests will be approved, rejected, or cancelled.
- No configuration settings will be changed.
- Any unexpected change to shared demo data will be avoided and documented if observed.

## 8. Current Status

Test data requirements have been documented.

Specific usernames, employee names, employee IDs, and date ranges will be selected and recorded during actual test execution.
