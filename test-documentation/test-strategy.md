# Test Strategy – OrangeHRM

## 1. Purpose

The purpose of this test strategy is to define the approach, scope, objectives, and activities used for manual testing of the OrangeHRM demo application.

The project focuses on evaluating selected functionality within the Admin, PIM, and Leave modules.

## 2. Testing Objectives

The main testing objectives are:

- Verify that selected application features work according to their expected behavior.
- Validate forms, input fields, search functionality, filters, and navigation.
- Identify and document unexpected application behavior.
- Record test execution results accurately.
- Capture screenshots as test evidence.
- Perform regression checks on selected previously tested functionality.
- Document testing limitations and blocked scenarios.

## 3. Testing Scope

### In Scope

The following modules are included:

**Admin**
- User management
- User search
- User role filtering
- Nationalities

**PIM**
- Employee list
- Employee search
- Add employee form
- Employee reports

**Leave**
- Leave list
- Leave search and filtering
- Leave assignment form
- Leave-related validation

### Out of Scope

The following areas are not included in the current testing scope:

- Full application testing
- Payroll module
- Recruitment module
- Performance module
- Full security and performance testing
- Automated testing

## 4. Test Levels

The project focuses on manual functional testing at the application level.

Testing is performed through the OrangeHRM user interface using the available demo environment.

## 5. Test Types

The following testing types and activities are included:

- **Functional Testing:** Verifying that selected features work as expected.
- **Positive Testing:** Checking behavior with valid input.
- **Negative Testing:** Checking validation and behavior with invalid or missing input.
- **UI Testing:** Checking visible elements, labels, forms, and page layout.
- **Search and Filter Testing:** Checking search fields, filters, and displayed results.
- **Regression Testing:** Rechecking selected functionality to confirm that it continues to work as expected.

## 6. Test Approach

Testing follows a structured manual approach:

1. Review the selected application functionality.
2. Identify test scenarios.
3. Prepare detailed test cases.
4. Execute test cases manually.
5. Compare actual results with expected results.
6. Record execution status.
7. Capture screenshots where applicable.
8. Document unexpected behavior and testing limitations.
9. Perform selected regression checks.
10. Summarize the results in the final test report.

## 7. Test Design Techniques

The following test design techniques are considered where applicable:

- **Equivalence Partitioning:** Grouping input values into valid and invalid categories.
- **Boundary Value Analysis:** Checking values at or near defined input limits.
- **Positive and Negative Testing:** Verifying expected behavior with valid and invalid input.
- **Exploratory Testing:** Exploring selected functionality to identify unexpected behavior.

The techniques are applied according to the functionality being tested and the available test data.

## 8. Test Environment

Testing is performed using the publicly available OrangeHRM demo application.

Environment details, browser information, and other relevant configuration details are documented in:

`test-documentation/test-environment.md`

## 9. Test Data

Testing uses the data available in the OrangeHRM demo environment and manually entered values where appropriate.

Test data is selected according to the test case requirements.

Relevant test data information is documented in:

`test-data/test-data.md`

## 10. Entry Criteria

Testing can begin when:

- The OrangeHRM demo application is accessible.
- The required application module is available.
- The tester can access the relevant functionality.
- Test scenarios and test cases are prepared.
- Suitable test data is available.

## 11. Exit Criteria

The current testing activity can be considered completed when:

- Planned test cases for the selected execution scope have been executed or marked as blocked.
- Actual results are documented.
- Available evidence is collected.
- Unexpected behavior and limitations are recorded.
- Execution and regression results are summarized.
- The final test report is updated.

Blocked tests remain documented and are not considered successfully passed.

## 12. Defect Management

Unexpected behavior is reviewed before being recorded as a defect.

A defect should include:

- Defect ID
- Summary
- Preconditions
- Steps to reproduce
- Expected result
- Actual result
- Severity and priority, where applicable
- Supporting evidence
- Current status

Only sufficiently verified issues are recorded as confirmed defects.

No confirmed defects have been recorded in the current project results.

The defect documentation and reporting template are available in:

`defects/README.md`

## 13. Test Evidence and Reporting

Screenshots are collected to support selected test execution results.

The evidence folder contains 10 screenshots related to the executed test cases.

Evidence inventory:

`evidence/README.md`

Test execution results:

`execution/test-execution-results.md`

Regression results:

`regression/regression-results.md`

Final test report:

`reports/final-test-report.md`

## 14. Current Project Status

**Status: Initial Manual Test Execution and Regression Testing Completed with Blocked Tests**

### Initial Test Execution

- 16 detailed test cases executed.
- 14 PASS.
- 2 BLOCKED.
- 0 FAIL.
- 0 confirmed defects recorded.

### Regression Testing

- 6 regression tests executed.
- 5 PASS.
- 1 BLOCKED.
- 0 FAIL.
- 0 NOT RUN.

### Test Documentation and Evidence

- 79 high-level test scenarios documented.
- 16 detailed test cases documented and executed.
- 10 screenshots uploaded to the evidence folder.
- Final test report prepared.

The 16 detailed test cases represent partial execution coverage of the 79 documented scenarios. The project does not claim that all documented scenarios have been executed.

### Remaining Activities

- Investigate blocked Leave tests when suitable demo data is available.
- Expand detailed test case coverage.
- Perform retesting if confirmed defects are identified and fixed.
- Update documentation as additional testing is completed.

## 15. Conclusion

This test strategy provides a structured approach to manual functional testing of selected OrangeHRM modules.

The project demonstrates test planning, scenario design, detailed test case preparation, manual execution, regression testing, evidence collection, and reporting.

All recorded results reflect the actual tested scope and the limitations of the available demo environment. Blocked tests and incomplete coverage are documented transparently.
