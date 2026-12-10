
# OrangeHRM Manual QA Testing

## Project Overview

This project demonstrates manual quality assurance testing of the OrangeHRM Open Source demo application.

The project focuses on testing three main modules: Admin, PIM, and Leave. It includes structured test planning, test scenario design, detailed test cases, test execution documentation, defect reporting, retesting, and regression testing.

The purpose of this project is to demonstrate a practical manual QA workflow using a real web application.

## Project Objectives

- Review and understand the application functionality.
- Identify testable features within the selected modules.
- Design positive and negative test scenarios.
- Create detailed manual test cases with clear steps and expected results.
- Validate search, filtering, forms, and user interface behavior.
- Record actual test execution results.
- Document reproducible defects when identified.
- Perform retesting and regression testing where applicable.
- Maintain organized testing evidence and reports.

## Application Under Test

- **Application:** OrangeHRM Open Source
- **Demo URL:** https://opensource-demo.orangehrmlive.com/
- **Observed Application Version:** 5.9.1
- **Testing Type:** Manual Functional Testing
- **Testing Environment:** Web Browser

## Testing Scope

### In Scope

Testing covers the following application modules:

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

The detailed coverage is documented in `test-documentation/test-scenarios.md`.

### Out of Scope

The following modules are excluded from this project:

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

The project uses a structured manual testing approach, including:

- Functional testing
- Positive and negative testing
- UI testing
- Form validation testing
- Search and filtering testing
- Test scenario and test case design
- Defect reporting
- Retesting
- Regression testing

Testing activities and results are documented in Markdown files within this repository.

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

## Project Status

**Test planning and documentation prepared — test execution pending.**

Test cases have been documented, but execution results, confirmed defects, retesting, regression testing, and evidence collection will be updated based on actual testing activities.

## Author

QA Testing Portfolio Project
