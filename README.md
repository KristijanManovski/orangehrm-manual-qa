# OrangeHRM – Manual QA Testing Portfolio

## Project Overview

This repository contains a manual QA testing project based on the OrangeHRM demo application.

The project focuses on selected functionality within three modules:

- Admin
- PIM
- Leave

The goal is to demonstrate a structured manual testing process, including test planning, scenario design, test case preparation, execution, regression testing, evidence collection, and reporting.

## Application Under Test

**Application:** OrangeHRM Demo  
**Website:** https://opensource-demo.orangehrmlive.com/

Testing was performed through the application's user interface using the available demo environment.

## Project Scope

### Admin Module
- System users
- User search
- User role filtering
- Nationalities

### PIM Module
- Employee list
- Employee search
- Add employee form
- Employee reports

### Leave Module
- Leave list
- Leave filtering
- Leave assignment form
- Required-field validation

## Testing Approach

The project includes the following testing activities:

- Manual functional testing
- Positive and negative testing
- UI testing
- Search and filter testing
- Form validation testing
- Regression testing
- Test evidence collection
- Test execution reporting

Testing was performed manually. This repository does not claim automated test execution.

## Project Results

### Initial Test Execution

| Result | Count |
|---|---:|
| PASS | 14 |
| BLOCKED | 2 |
| FAIL | 0 |
| Total | 16 |

### Regression Testing

| Result | Count |
|---|---:|
| PASS | 5 |
| BLOCKED | 1 |
| FAIL | 0 |
| NOT RUN | 0 |
| Total | 6 |

### Documentation and Evidence

- 79 high-level test scenarios documented.
- 16 detailed test cases prepared and executed.
- 10 screenshots collected as test evidence.
- 0 confirmed defects recorded.

**Coverage note:** The 16 detailed test cases represent partial execution coverage of the 79 documented scenarios. Not all documented scenarios have been executed.

**Testing limitation:** Some Leave module checks were blocked because the required demo data or conditions were unavailable.

## Repository Structure

```text
orangehrm-manual-qa/
│
├── test-documentation/
│   ├── application-overview.md
│   ├── test-strategy.md
│   ├── test-scenarios.md
│   ├── test-cases.md
│   └── test-environment.md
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
│   ├── README.md
│   ├── TC-ADM-001-system-users-page.png
│   ├── TC-ADM-002-user-search.png
│   ├── TC-ADM-003-user-role-filter.png
│   ├── TC-ADM-004-nationalities-list.png
│   ├── TC-PIM-001-employee-list.png
│   ├── TC-PIM-002-employee-search.png
│   ├── TC-PIM-005-add-employee-form.png
│   ├── TC-PIM-006-employee-reports.png
│   ├── TC-LEAVE-001-leave-list.png
│   └── TC-LEAVE-004-assign-leave-form.png
│
└── reports/
    └── final-test-report.md
```

## Detailed Documentation

| Document | Description |
|---|---|
| [Application Overview](test-documentation/application-overview.md) | Application and tested modules |
| [Test Strategy](test-documentation/test-strategy.md) | Testing objectives, scope, and approach |
| [Test Scenarios](test-documentation/test-scenarios.md) | 79 documented high-level scenarios |
| [Test Cases](test-documentation/test-cases.md) | 16 detailed test cases |
| [Test Environment](test-documentation/test-environment.md) | Environment and browser details |
| [Test Data](test-data/test-data.md) | Data used during testing |
| [Execution Results](execution/test-execution-results.md) | Initial test execution results |
| [Defect Documentation](defects/README.md) | Defect reporting information |
| [Retest Results](retesting/retest-results.md) | Retesting status |
| [Regression Results](regression/regression-results.md) | Regression execution results |
| [Test Evidence](evidence/README.md) | Screenshot inventory |
| [Final Test Report](reports/final-test-report.md) | Overall testing summary |

## Key Takeaways

This project demonstrates practical experience with:

- Creating structured test documentation.
- Writing test scenarios and detailed test cases.
- Executing manual tests.
- Validating application functionality and user input.
- Recording
