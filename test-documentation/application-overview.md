
# Application Overview – OrangeHRM

## 1. Introduction

OrangeHRM is a web-based Human Resource Management System (HRMS) designed to help organizations manage employee-related processes.

This portfolio project demonstrates manual QA testing activities performed on the OrangeHRM Open Source Demo application.

The project focuses on functional testing, test documentation, test execution, evidence collection, and reporting.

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

The application contains several modules accessible through the main navigation menu.

The following modules were identified during the initial application review:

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

The Admin module provides functionality for managing system users and administrative settings.

Areas included in the project scope:

- User Management
- Job
- Organization
- Qualifications
- Nationalities
- Corporate Branding
- Configuration

### 4.2 PIM – Personnel Information Management

The PIM module provides employee information management functionality.

Areas included in the project scope:

- Employee List
- Add Employee
- Employee Reports
- Configuration

### 4.3 Leave

The Leave module provides functionality related to employee leave management.

Areas included in the project scope:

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

These modules may be considered in future testing activities.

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
- Maintain clear test documentation and execution reports.
- Collect screenshots as supporting test evidence.

## 7. Testing Activities and Current Results

The project follows a structured manual testing workflow:

1. Application review.
2. Test planning.
3. Test scenario preparation.
4. Detailed test case preparation.
5. Test data identification.
6. Manual test execution.
7. Execution result documentation.
8. Defect tracking when applicable.
9. Retesting and regression testing.
10. Evidence collection.
11. Test reporting.

The initial execution cycle covered 16 detailed test cases across Admin, PIM, and Leave.

| Module | Total | Passed | Blocked | Failed |
|---|---:|---:|---:|---:|
| Admin | 4 | 4 | 0 | 0 |
| PIM | 6 | 6 | 0 | 0 |
| Leave | 6 | 4 | 2 | 0 |
| **Total** | **16** | **14** | **2** | **0** |

Two Leave filter test cases were blocked because matching demo records were unavailable.

## 8. Testing Notes and Limitations

- Testing was performed against a publicly available demo application.
- Existing demo records may change between test sessions.
- Only behavior observed during testing is recorded as an actual result.
- Add Employee and Assign Leave forms were inspected without submitting changes.
- Leave configuration options were inspected without modifying settings.
- Blocked test cases require another execution attempt when suitable demo data is available.
- The 16 detailed test cases do not cover all 79 documented high-level scenarios.
- Retesting and regression execution remain outstanding activities.
- Ten supporting screenshots have been uploaded to the `evidence/` folder.

## 9. Test Evidence

The project includes 10 screenshots documenting selected application pages and testing areas.

Evidence is organized in the `evidence/` directory.

The screenshots cover:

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

Screenshots are provided as visual documentation of the application during the testing activities. Form screenshots document the interface only and do not indicate that records were submitted.

## 10. Related Project Documentation

Additional project documentation is available in the following files:

- `README.md` – Project introduction and repository structure.
- `test-documentation/test-strategy.md` – Testing strategy and approach.
- `test-documentation/test-scenarios.md` – High-level test scenarios.
- `test-documentation/test-cases.md` – Detailed manual test cases.
- `test-documentation/test-environment.md` – Test environment details.
- `test-data/test-data.md` – Test data documentation.
- `execution/test-execution-results.md` – Actual test execution results.
- `defects/README.md` – Defect tracking documentation.
- `retesting/retest-results.md` – Retesting results.
- `regression/regression-results.md` – Regression test results.
- `evidence/README.md` – Test evidence guidelines.
- `reports/final-test-report.md` – Final test report.

## 11. Current Project Status

**Status: Initial Manual Test Execution Completed – Further Testing Pending**

- 79 high-level test scenarios documented.
- 16 detailed test cases executed.
- 14 test cases passed.
- 2 test cases blocked.
- 0 failed test cases recorded.
- No confirmed defects recorded.
- 10 evidence screenshots uploaded.
- Retesting and regression testing remain pending.

The project will be extended with additional test coverage, further execution activities, and updated reporting.
