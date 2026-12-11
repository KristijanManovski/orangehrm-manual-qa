
# Test Strategy – OrangeHRM

## 1. Purpose

This document defines the testing strategy for the OrangeHRM Open Source Demo application.

It describes the testing scope, objectives, approach, test environment, entry and exit criteria, risks, and testing activities for the selected application modules.

## 2. Application Under Test

- **Application:** OrangeHRM Open Source
- **Demo URL:** https://opensource-demo.orangehrmlive.com/
- **Observed Application Version:** 5.9.1
- **Testing Type:** Manual Functional Testing
- **Test Approach:** Black-box testing

## 3. Testing Objectives

The main objectives are to:

- Verify the functionality of the selected application modules.
- Validate search and filtering functionality.
- Verify form fields and input validation.
- Check expected application behavior using positive and negative scenarios.
- Identify and document reproducible defects.
- Execute retesting when confirmed defects are available.
- Perform regression testing when relevant.
- Maintain accurate test execution records and supporting evidence.

## 4. Testing Scope

### 4.1 In Scope

Testing covers the following modules and their documented functionality.

**Admin**
- User Management
- Job
- Organization
- Qualifications
- Nationalities
- Corporate Branding
- Configuration

**PIM (Personnel Information Management)**
- Employee List
- Add Employee
- Reports
- Configuration

**Leave**
- Apply
- My Leave
- Entitlements
- Reports
- Configure
- Leave List
- Assign Leave

Detailed coverage is maintained in:
- `test-documentation/test-scenarios.md`
- `test-documentation/test-cases.md`

### 4.2 Out of Scope

The following modules are excluded:

- Time
- Recruitment
- My Info
- Performance
- Dashboard
- Directory
- Maintenance
- Claim
- Buzz

API testing, performance testing, security penetration testing, and automated testing are outside the scope of this manual testing project.

## 5. Testing Types and Techniques

The following testing activities are included where applicable:

- **Functional Testing:** Verify that application features behave as expected.
- **Positive Testing:** Verify behavior with valid inputs.
- **Negative Testing:** Verify behavior with invalid, missing, or unexpected inputs.
- **UI Testing:** Review visible elements, labels, controls, and page behavior.
- **Form Validation Testing:** Verify required fields and input validation.
- **Search and Filter Testing:** Verify search criteria, filtering, and reset functionality.
- **Retesting:** Verify whether a previously reported defect has been resolved.
- **Regression Testing:** Check selected existing functionality after relevant changes or fixes.

Equivalence Partitioning and Boundary Value Analysis may be applied where appropriate.

## 6. Test Environment

Testing is performed using:

- OrangeHRM Open Source public demo application.
- Windows desktop environment.
- Google Chrome web browser.
- Internet connection.
- GitHub for test documentation and result tracking.
- Markdown files for test cases, execution records, and reports.

The exact environment details are documented in `test-documentation/test-environment.md`.

## 7. Test Data

Test data is selected carefully to avoid unnecessary changes to shared demo records.

- Existing records are used for search and display verification.
- Personal or sensitive information is not included in project documentation.
- Forms may be inspected without submitting changes.
- Destructive actions and changes to shared configuration are avoided.
- Test data and relevant prerequisites are documented before execution.

## 8. Entry Criteria

Testing can begin when:

- The application is accessible.
- The selected modules are available.
- Test scenarios and detailed test cases are prepared.
- Expected results are documented.
- Test data and prerequisites are identified.
- The test environment is documented.

## 9. Exit Criteria

The testing activity can be considered complete when:

- All planned test cases have an execution status.
- Actual results are documented.
- Failed test cases have supporting defect records where applicable.
- Available defects have been retested where possible.
- Planned regression tests have been executed.
- Relevant evidence has been collected.
- The final test summary has been updated.

Blocked or unexecuted test cases must be clearly reported.

## 10. Defect Management

Defects will be documented when actual application behavior differs from the expected result and the issue is sufficiently verified.

Each confirmed defect should include:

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

Only reproducible and verified issues will be reported as confirmed defects.

## 11. Test Execution and Reporting

Test cases are executed manually and assigned one of the following statuses:

- **PASS:** Actual result matches the expected result.
- **FAIL:** Actual result differs from the expected result.
- **BLOCKED:** Execution or verification cannot continue because of an external issue or dependency.
- **NOT RUN:** Test case has not yet been executed.

Execution results are maintained in `execution/test-execution-results.md`.

### Initial Execution Summary

| Module | Total | Passed | Blocked | Failed |
|---|---:|---:|---:|---:|
| Admin | 4 | 4 | 0 | 0 |
| PIM | 6 | 6 | 0 | 0 |
| Leave | 6 | 4 | 2 | 0 |
| **Total** | **16** | **14** | **2** | **0** |

Two Leave filter test cases remain blocked because matching demo records were unavailable.

## 12. Risks and Limitations

- The public demo environment may be reset or modified.
- Existing demo records may change between test sessions.
- Shared demo data may be used by other testers.
- Some actions may be restricted by user permissions.
- Application availability may affect execution.
- Changes to shared records or configuration may affect other users.
- Some test cases may require additional test data.

Testing avoids uncontrolled changes to shared demo data.

## 13. Deliverables

The project deliverables include:

- Application overview.
- Test strategy.
- Test scenarios.
- Detailed test cases.
- Test environment documentation.
- Test data documentation.
- Test execution results.
- Defect tracking documentation.
- Retesting results.
- Regression testing results.
- Test evidence documentation.
- Final test report.

## 14. Current Project Status

**Status: Initial Manual Test Execution Completed – Further Testing Pending**

Current execution results:

- 16 detailed test cases executed.
- 14 PASS.
- 2 BLOCKED.
- 0 FAIL.
- 0 confirmed defects recorded.

The project also contains 79 documented high-level test scenarios. The 16 detailed test cases represent partial execution coverage, not completion of all scenarios.

The following activities remain outstanding:

- Collect and upload actual test screenshots.
- Execute the prepared regression test cases.
- Investigate and retry the two blocked Leave filter test cases when suitable demo data is available.
- Expand detailed test coverage.
- Perform retesting if confirmed defects are identified.
- Update the final report after further execution.

## 15. Conclusion

This strategy provides a structured approach to manual functional testing of the selected OrangeHRM modules.

The project documents the testing process, observed results, limitations, and remaining activities. Further execution and supporting evidence will improve the completeness of the QA portfolio.
