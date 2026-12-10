
# Test Strategy – OrangeHRM

## 1. Purpose

This document defines the testing strategy for the OrangeHRM Open Source demo application.

It describes the testing scope, objectives, approach, test environment, entry and exit criteria, and testing activities for the selected application modules.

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
- Execute retesting when defects are available.
- Perform regression testing on selected functionality.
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

Detailed coverage is maintained in `test-documentation/test-scenarios.md` and `test-documentation/test-cases.md`.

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

API testing, performance testing, security penetration testing, and automated testing are also outside the scope of this manual testing project.

## 5. Testing Types and Techniques

The following testing activities will be performed where applicable:

- **Functional Testing:** Verify that application features behave as expected.
- **Positive Testing:** Verify behavior with valid inputs.
- **Negative Testing:** Verify behavior with invalid, missing, or unexpected inputs.
- **UI Testing:** Review visible elements, labels, controls, and page behavior.
- **Form Validation Testing:** Verify required fields and input validation.
- **Search and Filter Testing:** Verify search criteria, filtering, and reset functionality.
- **Retesting:** Verify whether a previously reported defect has been resolved.
- **Regression Testing:** Check selected existing functionality after relevant changes or fixes.

Equivalence Partitioning and Boundary Value Analysis will be applied where appropriate.

## 6. Test Environment

Testing will be performed using:

- OrangeHRM Open Source public demo application.
- A desktop web browser.
- Internet connection.
- GitHub for test documentation and result tracking.
- Markdown files for test cases, execution records, and reports.

The exact browser name and version will be recorded in the test environment document before execution.

## 7. Test Data

Test data will be selected carefully to avoid unnecessary changes to shared demo records.

- Existing records may be used for search and display verification.
- Personal or sensitive information will not be included in project documentation.
- New records will only be created when a test requires them and the action is safe and controlled.
- Destructive actions and changes to shared configuration will be avoided.
- Test data and relevant prerequisites will be documented before execution.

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

Any blocked or unexecuted test cases will be clearly reported.

## 10. Defect Management

Defects will be documented when actual application behavior differs from the expected result.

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

Test cases will be executed manually and assigned one of the following statuses:

- **PASS:** Actual result matches the expected result.
- **FAIL:** Actual result differs from the expected result.
- **BLOCKED:** Execution cannot continue because of an external issue or dependency.
- **NOT RUN:** Test case has not yet been executed.

Execution results will be maintained in `execution/test-execution-results.md`.

## 12. Risks and Limitations

- The public demo environment may be reset or modified.
- Existing demo records may change between test sessions.
- Shared demo data may be used by other testers.
- Some actions may be restricted by user permissions.
- Application availability may affect execution.
- Changes to shared records or configuration may affect other users.

Testing will avoid uncontrolled changes to shared demo data.

## 13. Deliverables

The project deliverables include:

- Application overview
- Test strategy
- Test environment documentation
- Test scenarios
- Detailed test cases
- Test data documentation
- Test execution results
- Defect reports
- Retest results
- Regression results
- Testing evidence
- Final test report

## 14. Current Project Status

Test planning and documentation have been prepared.

Test execution has not yet started. Results and defect records will be updated only after actual execution.
