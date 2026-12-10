
# Test Execution Results – OrangeHRM

## 1. Document Information

| Field | Details |
|---|---|
| Project | OrangeHRM Manual QA Testing |
| Application | OrangeHRM Open Source Demo |
| Version | OrangeHRM OS 5.9.1 |
| Testing Type | Manual Functional Testing |
| Execution Status | Not Started |

## 2. Execution Overview

This document records the results of manual test case execution for the Admin, PIM and Leave modules.

Test results will be updated after each test case has been executed.

No test case will be marked as Passed or Failed without actual execution.

## 3. Test Execution Summary

| Metric | Count |
|---|---:|
| Total Test Cases | 16 |
| Passed | 0 |
| Failed | 0 |
| Blocked | 0 |
| Not Run | 16 |

## 4. Test Execution Results

### 4.1 Admin Module

| Test Case ID | Test Case | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC-ADM-001 | Verify System Users Page | User records and table columns are displayed. | Not executed | Not Run |
| TC-ADM-002 | Verify User Search by Username | Matching user records are displayed. | Not executed | Not Run |
| TC-ADM-003 | Verify User Role Filter | Records matching the selected role are displayed. | Not executed | Not Run |
| TC-ADM-004 | Verify Nationalities List | Nationality records and pagination are displayed. | Not executed | Not Run |

### 4.2 PIM Module

| Test Case ID | Test Case | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC-PIM-001 | Verify Employee List | Employee records and search fields are displayed. | Not executed | Not Run |
| TC-PIM-002 | Verify Employee Search by Name | Matching employee records are displayed. | Not executed | Not Run |
| TC-PIM-003 | Verify Employee Search by Employee ID | Employee matching the ID is displayed. | Not executed | Not Run |
| TC-PIM-004 | Verify Employee Search Reset | Search fields return to default values. | Not executed | Not Run |
| TC-PIM-005 | Verify Add Employee Form | Add Employee form and fields are displayed. | Not executed | Not Run |
| TC-PIM-006 | Verify Employee Reports Page | Available employee reports are displayed. | Not executed | Not Run |

### 4.3 Leave Module

| Test Case ID | Test Case | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC-LEAVE-001 | Verify Leave List Page | Leave List filters and result columns are displayed. | Not executed | Not Run |
| TC-LEAVE-002 | Verify Leave List Date Filters | Results match the selected date range. | Not executed | Not Run |
| TC-LEAVE-003 | Verify Leave Status Filter | Results match the selected leave status. | Not executed | Not Run |
| TC-LEAVE-004 | Verify Assign Leave Form | Assign Leave form and fields are displayed. | Not executed | Not Run |
| TC-LEAVE-005 | Verify Leave Configuration Options | Four configuration options are accessible. | Not executed | Not Run |
| TC-LEAVE-006 | Verify Leave Reports Options | Two leave report options are displayed. | Not executed | Not Run |

## 5. Test Status Definitions

| Status | Description |
|---|---|
| Pass | Actual result matches expected result. |
| Fail | Actual result does not match expected result. |
| Blocked | Test execution cannot continue because of an issue or dependency. |
| Not Run | Test case has not been executed. |

## 6. Defect Tracking

Any confirmed defects discovered during execution will be documented separately in the `defects/` directory.

Each defect should include:
- Defect ID
- Summary
- Module
- Preconditions
- Steps to Reproduce
- Expected Result
- Actual Result
- Severity
- Priority
- Status
- Evidence

## 7. Evidence

Screenshots will be collected for relevant test executions.

Evidence files will be stored in the `evidence/` directory and referenced from the corresponding execution records.

## 8. Execution Notes

- Execute test cases using the documented test steps.
- Record actual results accurately.
- Attach screenshots where applicable.
- Do not modify existing employee records.
- Do not submit leave assignments or change system configuration during read-only testing.
- Record environmental issues separately from application defects.

## 9. Final Execution Status

**Current Status:** Execution not started.

All 16 test cases are currently marked as Not Run.

This document will be updated as manual testing progresses.
