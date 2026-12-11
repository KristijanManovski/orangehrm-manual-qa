# Test Scenarios – OrangeHRM

## 1. Document Information

| Field | Details |
|---|---|
| Project | OrangeHRM Manual QA Testing |
| Application | OrangeHRM Open Source Demo |
| Version | OrangeHRM OS 5.9.1 |
| Document | Test Scenarios |
| Testing Type | Manual Functional Testing |
| Status | Prepared – Partial Execution Completed |

## 2. Test Scope

This document contains 79 high-level functional test scenarios for the following OrangeHRM modules:

- Admin
- PIM (Personnel Information Management)
- Leave

Scenarios are based on the functionality and navigation observed in the public OrangeHRM demo environment.

Only functionality confirmed as available during the initial application review is included.

## 3. Admin Module

### 3.1 User Management

| ID | Test Scenario | Priority |
|---|---|---|
| ADM-TS-001 | Verify that the System Users page displays the available user records. | High |
| ADM-TS-002 | Verify that users can be searched by username. | High |
| ADM-TS-003 | Verify that users can be filtered by User Role. | Medium |
| ADM-TS-004 | Verify that users can be filtered by Status. | Medium |
| ADM-TS-005 | Verify that the Add button opens the Add User form. | High |

### 3.2 Job Configuration

| ID | Test Scenario | Priority |
|---|---|---|
| ADM-TS-006 | Verify that Job Titles are displayed. | Medium |
| ADM-TS-007 | Verify that Pay Grades are displayed. | Medium |
| ADM-TS-008 | Verify that Employment Status records are displayed. | Medium |
| ADM-TS-009 | Verify that Job Categories are displayed. | Medium |
| ADM-TS-010 | Verify that Work Shifts are displayed. | Medium |

### 3.3 Organization

| ID | Test Scenario | Priority |
|---|---|---|
| ADM-TS-011 | Verify that General Information is accessible. | Medium |
| ADM-TS-012 | Verify that organization Locations are displayed. | Medium |
| ADM-TS-013 | Verify that the organizational Structure is displayed. | Medium |

### 3.4 Qualifications

| ID | Test Scenario | Priority |
|---|---|---|
| ADM-TS-014 | Verify that Skills records are displayed. | Low |
| ADM-TS-015 | Verify that Education records are displayed. | Low |
| ADM-TS-016 | Verify that Licenses records are displayed. | Low |
| ADM-TS-017 | Verify that Languages records are displayed. | Low |
| ADM-TS-018 | Verify that Memberships records are displayed. | Low |

### 3.5 Nationalities

| ID | Test Scenario | Priority |
|---|---|---|
| ADM-TS-019 | Verify that the Nationalities page displays available records. | Low |
| ADM-TS-020 | Verify that nationality records can be searched. | Low |
| ADM-TS-021 | Verify that pagination works on the Nationalities page. | Low |

### 3.6 Corporate Branding

| ID | Test Scenario | Priority |
|---|---|---|
| ADM-TS-022 | Verify that branding configuration fields are displayed. | Low |
| ADM-TS-023 | Verify that supported image formats and file size restrictions are displayed. | Low |
| ADM-TS-024 | Verify that the Preview option is available. | Low |

### 3.7 System Configuration

| ID | Test Scenario | Priority |
|---|---|---|
| ADM-TS-025 | Verify that Email Configuration is accessible. | Low |
| ADM-TS-026 | Verify that Localization settings are accessible. | Low |
| ADM-TS-027 | Verify that Languages and Language Packages sections are accessible. | Low |
| ADM-TS-028 | Verify that Modules configuration is accessible. | Low |
| ADM-TS-029 | Verify that Social Media Authentication settings are accessible. | Low |
| ADM-TS-030 | Verify that OAuth Client registration is accessible. | Low |
| ADM-TS-031 | Verify that LDAP Configuration is accessible. | Low |
| ADM-TS-032 | Verify that Workspace settings are accessible. | Low |
| ADM-TS-033 | Verify that Notification Configuration is accessible. | Low |

## 4. PIM Module

### 4.1 Employee List

| ID | Test Scenario | Priority |
|---|---|---|
| PIM-TS-001 | Verify that the Employee List page displays employee records. | High |
| PIM-TS-002 | Verify that employees can be searched by Employee Name. | High |
| PIM-TS-003 | Verify that employees can be searched by Employee ID. | High |
| PIM-TS-004 | Verify that employees can be filtered by Employment Status. | Medium |
| PIM-TS-005 | Verify that employees can be filtered by Job Title. | Medium |
| PIM-TS-006 | Verify that employees can be filtered by Sub Unit. | Medium |
| PIM-TS-007 | Verify that the Reset button clears search filters. | Medium |
| PIM-TS-008 | Verify that employee list pagination works correctly. | Medium |

### 4.2 Add Employee

| ID | Test Scenario | Priority |
|---|---|---|
| PIM-TS-009 | Verify that the Add Employee form is displayed. | High |
| PIM-TS-010 | Verify that required employee fields are validated. | High |
| PIM-TS-011 | Verify that Employee ID can be entered. | High |
| PIM-TS-012 | Verify that Create Login Details can be selected. | Medium |
| PIM-TS-013 | Verify that the profile picture upload restrictions are displayed. | Low |
| PIM-TS-014 | Verify that the Cancel option is available. | Medium |

### 4.3 PIM Configuration

| ID | Test Scenario | Priority |
|---|---|---|
| PIM-TS-015 | Verify that Optional Fields configuration is accessible. | Low |
| PIM-TS-016 | Verify that Custom Fields configuration is accessible. | Low |
| PIM-TS-017 | Verify that Data Import is accessible. | Low |
| PIM-TS-018 | Verify that Reporting Methods configuration is accessible. | Low |
| PIM-TS-019 | Verify that Termination Reasons configuration is accessible. | Low |

### 4.4 Employee Reports

| ID | Test Scenario | Priority |
|---|---|---|
| PIM-TS-020 | Verify that the Employee Reports page displays available reports. | Medium |
| PIM-TS-021 | Verify that reports can be searched by Report Name. | Medium |
| PIM-TS-022 | Verify that the Add Report option is available. | Low |

## 5. Leave Module

### 5.1 Leave List

| ID | Test Scenario | Priority |
|---|---|---|
| LEAVE-TS-001 | Verify that the Leave List page is accessible. | High |
| LEAVE-TS-002 | Verify that leave records can be filtered by date range. | High |
| LEAVE-TS-003 | Verify that leave records can be filtered by status. | High |
| LEAVE-TS-004 | Verify that leave records can be filtered by Leave Type. | Medium |
| LEAVE-TS-005 | Verify that leave records can be searched by Employee Name. | Medium |
| LEAVE-TS-006 | Verify that the Include Past Employees option is available. | Low |
| LEAVE-TS-007 | Verify that the Reset option clears the search filters. | Medium |
| LEAVE-TS-008 | Verify that the Leave List displays the expected result columns. | Medium |

### 5.2 Assign Leave

| ID | Test Scenario | Priority |
|---|---|---|
| LEAVE-TS-009 | Verify that the Assign Leave form is displayed. | High |
| LEAVE-TS-010 | Verify that an employee can be selected. | High |
| LEAVE-TS-011 | Verify that available Leave Types are displayed. | High |
| LEAVE-TS-012 | Verify that the Leave Balance is displayed. | High |
| LEAVE-TS-013 | Verify that From Date and To Date fields are available. | Medium |
| LEAVE-TS-014 | Verify that Comments can be entered. | Low |
| LEAVE-TS-015 | Verify that required fields are validated before assignment. | High |

### 5.3 Leave Entitlements

| ID | Test Scenario | Priority |
|---|---|---|
| LEAVE-TS-016 | Verify that Add Entitlements is accessible. | Medium |
| LEAVE-TS-017 | Verify that Employee Entitlements is accessible. | Medium |
| LEAVE-TS-018 | Verify that My Entitlements is accessible. | Medium |

### 5.4 Leave Reports

| ID | Test Scenario | Priority |
|---|---|---|
| LEAVE-TS-019 | Verify that Leave Entitlements and Usage Report is accessible. | Medium |
| LEAVE-TS-020 | Verify that My Leave Entitlements and Usage Report is accessible. | Medium |

### 5.5 Leave Configuration

| ID | Test Scenario | Priority |
|---|---|---|
| LEAVE-TS-021 | Verify that Leave Period configuration is accessible. | Low |
| LEAVE-TS-022 | Verify that Leave Types configuration is accessible. | Medium |
| LEAVE-TS-023 | Verify that Work Week configuration is accessible. | Low |
| LEAVE-TS-024 | Verify that Holidays configuration is accessible. | Low |

## 6. Test Case Coverage

The following table maps the detailed test cases to their corresponding high-level test scenarios.

| Test Case ID | Covered Scenario ID |
|---|---|
| TC-ADM-001 | ADM-TS-001 |
| TC-ADM-002 | ADM-TS-002 |
| TC-ADM-003 | ADM-TS-003 |
| TC-ADM-004 | ADM-TS-019 |
| TC-PIM-001 | PIM-TS-001 |
| TC-PIM-002 | PIM-TS-002 |
| TC-PIM-003 | PIM-TS-003 |
| TC-PIM-004 | PIM-TS-007 |
| TC-PIM-005 | PIM-TS-009 |
| TC-PIM-006 | PIM-TS-020 |
| TC-LEAVE-001 | LEAVE-TS-001, LEAVE-TS-008 |
| TC-LEAVE-002 | LEAVE-TS-002 |
| TC-LEAVE-003 | LEAVE-TS-003 |
| TC-LEAVE-004 | LEAVE-TS-009 |
| TC-LEAVE-005 | LEAVE-TS-021, LEAVE-TS-022, LEAVE-TS-023, LEAVE-TS-024 |
| TC-LEAVE-006 | LEAVE-TS-019, LEAVE-TS-020 |

### Coverage Summary

| Module | Total Scenarios | Detailed Test Cases |
|---|---:|---:|
| Admin | 33 | 4 |
| PIM | 22 | 6 |
| Leave | 24 | 6 |
| **Total** | **79** | **16** |

**Note:** The remaining high-level scenarios are not yet covered by detailed test cases. They are documented as potential future test coverage and must not be considered executed.

## 7. Test Execution Summary

The initial execution cycle covered 16 detailed test cases.

| Module | Total Executed | Passed | Blocked | Failed |
|---|---:|---:|---:|---:|
| Admin | 4 | 4 | 0 | 0 |
| PIM | 6 | 6 | 0 | 0 |
| Leave | 6 | 4 | 2 | 0 |
| **Total** | **16** | **14** | **2** | **0** |

- Admin: all four detailed test cases passed.
- PIM: all six detailed test cases passed.
- Leave: four detailed test cases passed and two were blocked because matching demo records were unavailable.
- No failed test cases were recorded.

## 8. Test Execution Notes

- The 79 high-level scenarios are not all executed.
- Only the 16 detailed test cases listed in the execution documentation have been run.
- Actual results are recorded in `execution/test-execution-results.md`.
- Blocked tests remain blocked until suitable test data becomes available.
- Defects will be documented separately when unexpected behavior is confirmed.
- Screenshots will be collected as evidence where applicable.
- Existing employee records and system configuration will not be modified without a controlled test plan.

## 9. Out of Scope

The following modules are not included in the initial test scope:

- Time
- Recruitment
- My Info
- Performance
- Dashboard
- Directory
- Maintenance
- Claim
- Buzz

These modules may be considered for future testing.

## 10. Document Status

**Current Status:** Test scenarios prepared – partial execution completed.

The initial execution cycle covered 16 detailed test cases out of the 79 documented high-level scenarios.

The remaining scenarios are available for future detailed test case design and execution.
