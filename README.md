# OrangeHRM – Manual QA Testing Portfolio

## Project Overview

This repository demonstrates practical Manual QA testing of the OrangeHRM Open Source Demo application.

The project focuses on manual testing activities, including test planning, test scenario design, detailed test case creation, test execution, regression testing, evidence collection, and reporting.

**Application Under Test:** OrangeHRM Open Source Demo  
**Testing Type:** Manual Testing  
**Testing Areas:** Admin, PIM, and Leave Management

## Project Objectives

- Create structured test documentation.
- Identify and document functional test scenarios.
- Design detailed test cases with clear steps and expected results.
- Execute test cases and record actual results.
- Perform regression testing on selected application areas.
- Capture screenshots as execution evidence.
- Document testing results and limitations.

## Testing Scope

The project covers the following application modules:

### 1. Admin
- System Users
- User Search
- User Role Filter
- Nationalities

### 2. PIM
- Employee List
- Employee Search
- Add Employee
- Employee Reports

### 3. Leave
- Leave List
- Date Filters
- Leave Status Filters
- Assign Leave

## Test Execution Summary

| Metric | Result |
|---|---:|
| Total Test Scenarios | 79 |
| Detailed Test Cases | 16 |
| Passed | 14 |
| Blocked | 2 |
| Failed | 0 |
| Not Run | 0 |

The two blocked test cases were affected by application data limitations. The required records were not available to complete the intended verification.

## Regression Testing Summary

| Metric | Result |
|---|---:|
| Regression Checks | 6 |
| Passed | 5 |
| Blocked | 1 |
| Failed | 0 |
| Not Run | 0 |

One regression check was blocked because matching Leave records were unavailable for the selected filter.

## Defect Status

No confirmed defects were identified during the documented test execution.

The `defects/README.md` file contains the defect tracking structure prepared for documenting any defects identified during future testing.

## Retesting Status

Retesting was not performed because no confirmed defects were available for retesting.

See `retesting/retest-results.md` for details.

## Test Environment

- **Operating System:** Windows 10
- **Browser:** Google Chrome
- **Browser Version:** 159.0.8154.59 (Official Build) (64-bit)
- **Application:** OrangeHRM Open Source Demo
- **Testing Approach:** Manual Testing

## Project Documentation

| Document | Description |
|---|---|
| [Application Overview](test-documentation/application-overview.md) | Application description and tested modules |
| [Test Strategy](test-documentation/test-strategy.md) | Testing approach, scope, and objectives |
| [Test Scenarios](test-documentation/test-scenarios.md) | Complete list of 79 test scenarios |
| [Test Cases](test-documentation/test-cases.md) | Detailed test cases, steps, and expected results |
| [Test Environment](test-documentation/test-environment.md) | Environment and browser information |
| [Test Data](test-data/test-data.md) | Test data documentation |
| [Execution Results](execution/test-execution-results.md) | Detailed test execution results |
| [Regression Results](regression/regression-results.md) | Regression testing results |
| [Defect Tracking](defects/README.md) | Defect documentation structure |
| [Retest Results](retesting/retest-results.md) | Retesting status and results |
| [Final Test Report](reports/final-test-report.md) | Overall testing summary and conclusions |
| [Evidence](evidence/README.md) | Screenshot evidence for executed test cases |

## Evidence

The repository contains 10 screenshots documenting selected test execution activities across the Admin, PIM, and Leave modules.

All evidence files are located in the `evidence/` folder and are referenced in its README file.

## Project Structure

```text
orangehrm-manual-qa/
├── defects/
│   └── README.md
├── evidence/
│   ├── 10 test evidence screenshots
│   └── README.md
├── execution/
│   └── test-execution-results.md
├── regression/
│   └── regression-results.md
├── reports/
│   └── final-test-report.md
├── retesting/
│   └── retest-results.md
├── test-data/
│   └── test-data.md
├── test-documentation/
│   ├── application-overview.md
│   ├── test-cases.md
│   ├── test-environment.md
│   ├── test-scenarios.md
│   └── test-strategy.md
└── README.md
```

## Key Takeaways

This project demonstrates practical understanding of:

- Manual functional testing
- Test scenario and test case design
- Test execution and result tracking
- Regression testing
- Evidence collection
- Defect documentation
- Test reporting

## Disclaimer

This project was created for learning and portfolio demonstration purposes. Testing was performed on the publicly available OrangeHRM demo application. The results reflect the application behavior and test data available during execution.
