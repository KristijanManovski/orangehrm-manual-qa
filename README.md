# OrangeHRM Manual QA Testing

## Project Overview

This project demonstrates a structured manual QA testing process using the OrangeHRM Open Source Demo application.

The project focuses on three application modules: Admin, PIM (Personnel Information Management), and Leave.

It includes test planning, test scenario design, detailed test cases, manual test execution, execution results, defect documentation, retesting, regression planning, and test reporting.

The goal is to demonstrate practical manual QA skills through a documented testing project.

## Application Under Test

| Item | Details |
|---|---|
| Application | OrangeHRM Open Source Demo |
| Application URL | https://opensource-demo.orangehrmlive.com/ |
| Observed Application Version | 5.9.1 |
| Testing Type | Manual Functional Testing |
| Test Environment | Web Browser |
| Tested Modules | Admin, PIM, Leave |

## Project Objectives

- Understand the application and its functionality.
- Identify testable features within the selected modules.
- Design positive and negative test scenarios.
- Create detailed test cases with clear steps and expected results.
- Validate search, filtering, forms, navigation, and UI behavior.
- Execute test cases and document actual results.
- Record confirmed defects when identified.
- Document blocked tests and testing limitations.
- Maintain organized test documentation and execution reports.

## Testing Scope

### In Scope

**1. Admin**
- User Management
- Job
- Organization
- Qualifications
- Nationalities
- Corporate Branding
- Configuration

**2. PIM (Personnel Information Management)**
- Employee List
- Add Employee
- Reports
- Configuration

**3. Leave**
- Apply
- My Leave
- Entitlements
- Reports
- Configure
- Leave List
- Assign Leave

The project contains 79 high-level test scenarios and 16 detailed test cases prepared for execution.

### Out of Scope

The following modules are excluded from the current testing scope:

- Time
- Recruitment
- My Info
- Performance
- Dashboard
- Directory
- Maintenance
- Claim
- Buzz

## Testing Approach

The project follows a structured manual testing workflow:

- Application review
- Test planning
- Test scenario design
- Test case preparation
- Test data identification
- Manual functional testing
- Search and filter validation
- Form and UI validation
- Test execution documentation
- Defect reporting
- Retesting and regression testing planning

Only observed behavior is recorded as an actual test result. Unverified behavior is not reported as a confirmed defect.

## Test Execution Summary

The first execution cycle covered 16 detailed test cases across Admin, PIM, and Leave.

| Module | Total | Passed | Blocked | Failed |
|---|---:|---:|---:|---:|
| Admin | 4 | 4 | 0 | 0 |
| PIM | 6 | 6 | 0 | 0 |
| Leave | 6 | 4 | 2 | 0 |
| **Total** | **16** | **14** | **2** | **0** |

### Execution Notes

- All four Admin test cases passed.
- All six PIM test cases passed.
- Four Leave test cases passed.
- Two Leave filter test cases were blocked because matching demo records were unavailable.
- No failed test cases were recorded in this execution cycle.

The two blocked tests require another execution attempt when suitable demo data is available.

## Repository Structure

```text
orangehrm-manual-qa/
│
├── README.md
│
├── test-documentation/
│   ├── application-overview.md
│   ├── test-cases.md
│   ├── test-environment.md
│   ├── test-scenarios.md
│   └── test-strategy.md
│
├── test-data/
│   └── test-data.md
│
├── execution/
│   └── test-execution-results.md
│
├── defects/
│   └── README.md
│
├── retesting/
│   └── retest-results.md
│
├── regression/
│   └── regression-results.md
│
├── evidence/
│   └── README.md
│
└── reports/
    └── final-test-report.md
```

## Current Project Status

**Initial manual test execution completed.**

- Test planning and documentation prepared.
- 16 detailed test cases executed.
- 14 test cases passed.
- 2 test cases blocked.
- 0 failed test cases recorded.
- Defect reporting, retesting, regression execution, and evidence collection remain subject to further testing activities.

The project is ongoing. Test documentation and reports will be updated as additional testing is performed.

## Author

QA Testing Portfolio Project
