# Test Strategy

## 1. Introduction

This document defines the testing approach for the OrangeHRM Manual QA Testing project.

The objective is to evaluate the functionality of the OrangeHRM demo application through structured manual testing.

## 2. Testing Objectives

- Verify that core application features work as expected.
- Validate positive and negative user scenarios.
- Check required field validation and input handling.
- Identify and document reproducible defects.
- Verify that reported defects are resolved after fixes, where possible.
- Perform regression testing on relevant functionality.

## 3. Testing Scope

The planned testing areas are:

| Module | Planned Coverage |
|---|---|
| Login and Authentication | Login, logout, invalid credentials, required fields |
| Employee Management | Employee search, employee records, form validation |
| Leave Management | Available leave-related workflows and validation |
| User Management | User search, user details, available role and permission checks |

The final scope depends on the functionality accessible in the public demo environment.

## 4. Testing Types

### Functional Testing
Verify that application features behave according to their expected functionality.

### Positive Testing
Verify application behavior when valid data and inputs are provided.

### Negative Testing
Verify application behavior when invalid, incomplete, or unexpected data is provided.

### UI Testing
Check page elements, labels, buttons, navigation, and basic layout consistency.

### Validation Testing
Verify required fields, input restrictions, and validation messages.

### Retesting
Repeat previously failed test cases after a defect has been addressed, when a fix is available.

### Regression Testing
Verify that relevant existing functionality continues to work after changes or fixes.

## 5. Test Design Techniques

The following techniques will be used where applicable:

- Equivalence Partitioning
- Boundary Value Analysis
- Positive and Negative Test Scenarios
- Exploratory Testing

## 6. Test Execution Approach

1. Explore the available application functionality.
2. Prepare test scenarios and test cases.
3. Prepare suitable test data.
4. Execute test cases manually.
5. Record actual results and execution status.
6. Capture screenshots as evidence where useful.
7. Report reproducible defects.
8. Perform retesting and regression testing where possible.

## 7. Defect Reporting

Each confirmed defect will be documented with:

- Defect ID
- Summary
- Module
- Preconditions
- Steps to Reproduce
- Expected Result
- Actual Result
- Severity
- Priority
- Evidence
- Status

Only defects reproduced during actual testing will be reported.

## 8. Entry Criteria

- The public demo environment is accessible.
- The application can be opened in the selected browser.
- The relevant functionality is available for testing.
- Test scenarios and test cases are prepared.

## 9. Exit Criteria

- Planned test cases have been executed or marked as blocked/not applicable.
- Execution results are documented.
- Confirmed defects are recorded.
- Retesting and regression results are documented where applicable.
- A final test summary is prepared.

## 10. Limitations

The project uses a public demo environment. Some functionality may be restricted, unavailable, or reset by the demo provider.

Testing results will reflect only the behavior observed during the actual execution period.

## 11. Document Status

**Status:** Initial test strategy  
**Project:** OrangeHRM Manual QA Testing
