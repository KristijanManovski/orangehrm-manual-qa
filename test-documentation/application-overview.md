# Application Overview – OrangeHRM

## 1. Introduction

OrangeHRM is a web-based Human Resource Management System (HRMS) designed to help organizations manage employee-related processes.

This portfolio project demonstrates manual QA testing activities performed on the OrangeHRM Open Source Demo application.

The project focuses on functional testing, test documentation, test execution, regression testing, evidence collection, and reporting.

## 2. Application Information

| Field | Details |
|---|---|
| Application Name | OrangeHRM |
| Application Type | Web-based Human Resource Management System |
| Application Version | 5.9.1 (observed during initial review) |
| Application URL | https://opensource-demo.orangehrmlive.com/ |
| Testing Approach | Manual QA Testing |
| Testing Type | Manual Functional Testing |
| Project Type | QA Portfolio Project |

## 3. Main Application Modules

The following modules were identified during the application review:

- Admin
- PIM
- Leave
- Time
- Recruitment
- My Info
- Performance
- Dashboard
- Directory
- Maintenance
- Claim
- Buzz

## 4. Project Testing Scope

This project focuses on three selected modules.

### 4.1 Admin

Areas included:

- User Management
- Job
- Organization
- Qualifications
- Nationalities
- Corporate Branding
- Configuration

### 4.2 PIM – Personnel Information Management

Areas included:

- Employee List
- Add Employee
- Employee Reports
- Configuration

### 4.3 Leave

Areas included:

- Apply
- My Leave
- Leave List
- Assign Leave
- Entitlements
- Reports
- Configuration

## 5. Out of Scope

The following modules are excluded from the current testing project:

- Time
- Recruitment
- My Info
- Performance
- Dashboard
- Directory
- Maintenance
- Claim
- Buzz

## 6. Testing Objectives

The objectives of this project are to:

- Understand the functionality of the selected application modules.
- Identify testable features and workflows.
- Prepare structured test scenarios and detailed test cases.
- Validate search and filtering functionality.
- Verify form fields and visible validation behavior.
- Check navigation and page accessibility.
- Execute manual test cases and record actual results.
- Document confirmed defects when identified.
- Perform regression testing on selected functionality.
- Collect screenshots as supporting test evidence.
- Maintain clear test documentation and reports.

## 7. Testing Activities and Initial Execution Results

The project follows a structured manual testing workflow:

1. Application review.
2. Test planning.
3. Test scenario preparation.
4. Detailed test case preparation.
5. Test data identification.
6. Manual test execution.
7. Execution result documentation.
8. Defect tracking when applicable.
9. Retesting when confirmed defects are available.
10. Regression testing.
11. Evidence collection.
12. Test reporting.

The initial execution cycle covered 16 detailed test cases.

| Module | Total | Passed | Blocked | Failed |
|---|---:|---:|---:|---:|
| Admin | 4 | 4 | 0 | 0 |
| PIM | 6 | 6 | 0 | 0 |
| Leave | 6 | 4 | 2 | 0 |
| **Total** | **16** | **14** | **2** | **0** |

Two Leave test cases were blocked because the expected filtering behavior could not be fully verified with the available demo data and application conditions.

## 8. Regression Testing Results

Regression testing was performed separately using six selected test cases.

| Metric | Result |
|---|---:|
| Total Regression Tests | 6 |
| Passed | 5 |
| Failed | 0 |
| Blocked | 1 |
| Not Run | 0 |

Five regression tests passed. REG-006 remained blocked because matching records for the selected Leave status were not available to reliably verify the Leave Status filter.

The blocked result does not confirm that the filter is defective.

Refer to `regression/regression-results.md` for details.

## 9. Test Evidence

The evidence index documents 10 screenshots covering selected application pages and testing activities.

Evidence covers:

- Admin user management.
- Admin user search.
- Admin user role filtering.
- Nationalities list.
- PIM employee list.
- PIM employee search.
- Add Employee form.
- Employee Reports page.
- Leave List page.
- Assign Leave form.

Screenshots are referenced in `evidence/README.md`.

Form screenshots document the interface only and do not indicate that records were submitted.

## 10. Testing Notes and Limitations

- Testing was performed against a publicly available demo application.
- Existing demo records may change between test sessions.
- Only behavior observed during testing is recorded as an actual result.
- Add Employee and Assign Leave forms were inspected without submitting changes.
- Leave configuration options were inspected without modifying settings.
- Two initial Leave test cases were blocked.
- One regression test remains blocked.
- The 16 detailed test cases do not cover all 79 documented high-level scenarios.
- No confirmed defects have been recorded.

## 11. Related Project Documentation

- `README.md` – Project introduction and repository overview.
- `test-documentation/test-strategy.md` – Testing strategy and approach.
- `test-documentation/test-scenarios.md` – Documented high-level test scenarios.
- `test-documentation/test-cases.md` – Detailed manual test cases.
- `test-documentation/test-environment.md` – Testing environment and browser information.
- `test-data/test-data.md` – Test data documentation.
- `execution/test-execution-results.md` – Initial test execution results.
- `defects/README.md` – Defect tracking structure.
- `regression/regression-results.md` – Regression test results.
- `retesting/retest-results.md` – Retesting results.
- `evidence/README.md` – Test evidence index.
- `reports/final-test-report.md` – Final test report.

## 12. Current Project Status

**Status: Initial Execution and Regression Testing Completed with Blocked Tests**

- 79 high-level test scenarios documented.
- 16 detailed test cases executed.
- 14 initial test cases passed.
- 2 initial test cases blocked.
- 0 failed initial test cases.
- 6 regression tests executed.
- 5 regression tests passed.
- 1 regression test blocked.
- 10 screenshots documented in the evidence index.
- No confirmed defects recorded.

The project demonstrates a structured manual QA workflow. Additional detailed test coverage may be added in future testing activities.
