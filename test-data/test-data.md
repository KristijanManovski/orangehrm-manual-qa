
# Test Data – OrangeHRM

## 1. Document Information

| Field | Details |
|---|---|
| Project | OrangeHRM Manual QA Testing |
| Application | OrangeHRM Open Source Demo |
| Version | OrangeHRM OS 5.9.1 |
| Document Type | Test Data |
| Testing Type | Manual Functional Testing |
| Status | Prepared – Execution Pending |

## 2. Purpose

This document defines the test data required for executing manual test cases in the OrangeHRM demo application.

Only test data needed for the planned Admin, PIM and Leave testing activities is included.

No real personal or confidential employee information will be used.

## 3. Admin Test Data

### 3.1 User Management

| Data ID | Field | Test Data | Purpose |
|---|---|---|---|
| ADM-DATA-001 | Username | Existing demo username | Verify username search |
| ADM-DATA-002 | User Role | Admin | Verify role filtering |
| ADM-DATA-003 | User Role | ESS | Verify role filtering |
| ADM-DATA-004 | Status | Enabled | Verify status filtering |
| ADM-DATA-005 | Username | Non-existing username | Verify search with no matching records |

Note: Existing demo usernames should only be used for read-only search testing.

### 3.2 Nationalities

| Data ID | Field | Test Data | Purpose |
|---|---|---|---|
| ADM-DATA-006 | Nationality | Albanian | Verify nationality records |
| ADM-DATA-007 | Nationality | American | Verify nationality records |
| ADM-DATA-008 | Nationality | Non-existing nationality | Verify search behavior, if search is available |

## 4. PIM Test Data

### 4.1 Employee Search

| Data ID | Field | Test Data | Purpose |
|---|---|---|---|
| PIM-DATA-001 | Employee Name | Abdulrahman Mohammed Alturaigi | Verify employee name search |
| PIM-DATA-002 | Employee ID | 1234567 | Verify Employee ID search |
| PIM-DATA-003 | Employment Status | Full-Time Permanent | Verify employment status filter |
| PIM-DATA-004 | Employee Name | Non-existing employee | Verify no matching results |

The listed employee data was observed in the public demo during the initial application review. Verify that it is still available before execution.

### 4.2 Add Employee Form

| Data ID | Field | Test Data | Purpose |
|---|---|---|---|
| PIM-DATA-005 | Employee First Name | QA Test | Example test value |
| PIM-DATA-006 | Employee Middle Name | Demo | Example test value |
| PIM-DATA-007 | Employee Last Name | User | Example test value |
| PIM-DATA-008 | Employee ID | Unique test ID | Verify Employee ID input |
| PIM-DATA-009 | Profile Picture | Valid JPG/PNG image under 1 MB | Verify upload restrictions |

Note: These are proposed values only. Do not save a new employee record without an approved, controlled test plan.

## 5. Leave Test Data

### 5.1 Leave List

| Data ID | Field | Test Data | Purpose |
|---|---|---|---|
| LEAVE-DATA-001 | From Date | Valid date | Verify date filtering |
| LEAVE-DATA-002 | To Date | Valid date after From Date | Verify date filtering |
| LEAVE-DATA-003 | Leave Status | Pending Approval | Verify status filtering |
| LEAVE-DATA-004 | Leave Type | Available demo leave type | Verify Leave Type filtering |
| LEAVE-DATA-005 | Employee Name | Existing demo employee | Verify employee filtering |

### 5.2 Assign Leave

| Data ID | Field | Test Data | Purpose |
|---|---|---|---|
| LEAVE-DATA-006 | Employee Name | Existing demo employee | Verify employee selection |
| LEAVE-DATA-007 | Leave Type | Available demo leave type | Verify Leave Type selection |
| LEAVE-DATA-008 | From Date | Valid future date | Verify date field |
| LEAVE-DATA-009 | To Date | Valid date after From Date | Verify date field |
| LEAVE-DATA-010 | Comments | QA test comment | Verify comments input |

Note: Assign Leave data is for planning and form inspection only. Do not submit an assignment or modify leave balances during this initial testing phase.

## 6. Negative Test Data

| Data ID | Module | Test Data | Purpose |
|---|---|---|---|
| NEG-DATA-001 | Admin | Non-existing username | Verify no matching user results |
| NEG-DATA-002 | PIM | Non-existing Employee ID | Verify no matching employee results |
| NEG-DATA-003 | PIM | Non-existing employee name | Verify no matching employee results |
| NEG-DATA-004 | Leave | Invalid date range | Verify date validation, where safe to test |
| NEG-DATA-005 | Leave | Empty required fields | Verify required field validation without submitting changes |

## 7. Test Data Management

- Use only publicly available demo data or clearly identified test values.
- Do not use real employee personal information.
- Do not modify existing employee records.
- Do not change system configuration.
- Do not assign leave or alter leave balances without an approved test plan.
- Verify that test data remains available before executing each test case.
- Record any unavailable or changed test data in the execution results.

## 8. Document Status

**Current Status:** Test data prepared – execution pending.

Test data will be updated when additional requirements or execution needs are identified.
