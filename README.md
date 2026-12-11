# OrangeHRM – Manual QA Testing Portfolio

## Project Overview

This project demonstrates practical manual QA testing of the OrangeHRM web application.

The goal was to create structured test documentation, execute functional tests, record actual results, and document testing evidence using a realistic QA workflow.

## Application Under Test

- **Application:** OrangeHRM
- **Testing Type:** Manual Testing
- **Testing Scope:** Admin, PIM, and Leave modules
- **Testing Approach:** Functional and regression testing

## Project Scope

The project includes three application modules:

| Module | Test Scenarios |
|---|---:|
| Admin | 33 |
| PIM | 22 |
| Leave | 24 |
| **Total** | **79** |

## Test Execution Summary

A total of 16 detailed test cases were executed.

| Result | Count |
|---|---:|
| PASS | 14 |
| FAIL | 0 |
| BLOCKED | 2 |
| **Total** | **16** |

Two test cases were blocked because the expected behavior could not be reliably verified with the available application data and conditions.

## Regression Testing

Six regression checks were documented and executed.

| Result | Count |
|---|---:|
| PASS | 5 |
| BLOCKED | 1 |
| FAIL | 0 |
| NOT RUN | 0 |
| **Total** | **6** |

## Defect Status

No confirmed defects were identified during the documented test execution.

Since no confirmed defects were available, no defect retesting was performed.

## Test Documentation

The repository contains the following QA documentation:

- Test strategy
- Application overview
- Test scenarios
- Detailed test cases
- Test execution results
- Regression test results
- Retest results
- Final test report
- Test evidence index

## Test Evidence

Screenshots are documented in the `evidence` folder and linked to their corresponding test cases.

See [Evidence README](evidence/README.md).

## Project Structure

```text
orangehrm-manual-qa/
│
├── test-documentation/
│   ├── application-overview.md
│   ├── test-strategy.md
│   └── test-cases.md
│
├── execution/
│   └── test-execution-results.md
│
├── regression/
│   └── regression-results.md
│
├── retesting/
│   └── retest-results.md
│
├── reports/
│   └── final-test-report.md
│
├── evidence/
│   └── README.md
│
└── README.md
```

## Key Takeaways

This project demonstrates practical experience with:

- Creating structured test documentation.
- Writing test scenarios and detailed test cases.
- Executing manual functional tests.
- Validating application functionality and user input.
- Recording actual results and execution status.
- Performing regression testing.
- Documenting blocked tests and testing limitations.
- Organizing test evidence and reporting results.

## Disclaimer

This is an independent QA portfolio project created for learning and demonstration purposes. OrangeHRM is used as the application under test.
