
# OrangeHRM Manual QA - Final Test Report

## 1. Project Overview

This report summarizes the manual testing activities performed on the OrangeHRM Open Source application.

**Application:** OrangeHRM Open Source  
**Application Version:** 5.9.1  
**Test Type:** Manual Testing  
**Testing Areas:** Admin, PIM, Leave  
**Test Environment:** Refer to `test-documentation/test-environment.md`

## 2. Testing Objectives

The objectives of this testing project were to:

- Verify key application functionality.
- Validate search and filtering features.
- Check form fields and input validation.
- Identify and document potential application defects.
- Record test execution results.
- Prepare test cases for future retesting and regression testing.

## 3. Testing Scope

### In Scope

- Admin module
- PIM module
- Leave module

### Out of Scope

- Time
- Recruitment
- My Info
- Performance
- Dashboard
- Directory
- Maintenance
- Claim
- Buzz

## 4. Test Execution Summary

A total of 16 detailed test cases were executed.

| Metric | Result |
|---|---:|
| Total Test Cases | 16 |
| Passed | 14 |
| Failed | 0 |
| Blocked | 2 |
| Not Run | 0 |

**Execution Status:** Partial Execution Completed

### Results by Module

| Module | Total | Passed | Failed | Blocked |
|---|---:|---:|---:|---:|
| Admin | 4 | 4 | 0 | 0 |
| PIM | 6 | 6 | 0 | 0 |
| Leave | 6 | 4 | 0 | 2 |
| **Total** | **16** | **14** | **0** | **2** |

### Blocked Test Cases

The following test cases were blocked because the available demo data did not provide matching leave records:

- **TC-LEAVE-002 – Verify Leave List Date Filters**
- **TC-LEAVE-003 – Verify Leave Status Filter**

These test cases could not be fully verified. They were marked as BLOCKED rather than FAILED because the expected filtering behavior could not be confirmed with the available data.

Refer to `execution/test-execution-results.md` for detailed execution results.

## 5. Defect Summary

| Metric | Result |
|---|---:|
| Confirmed Defects Recorded | 0 |
| Open Defects | 0 |
| Fixed Defects | 0 |
| Retested Defects | 0 |

No confirmed defects have been recorded in the current execution results.

This does not mean that all application functionality is defect-free. Testing was limited to the documented test cases and available demo data.

Refer to `defects/README.md` for defect documentation.

## 6. Retesting and Regression Testing

Retesting and regression testing have not yet been performed as separate testing activities.

- Retesting results: Pending
- Regression testing results: Pending

Refer to:

- `retesting/retest-results.md`
- `regression/regression-results.md`

## 7. Test Evidence

The `evidence/` folder is prepared for screenshots and supporting test evidence.

Screenshots have not yet been added.

Evidence collection remains an outstanding project activity.

## 8. Risks and Limitations

- Testing was performed against the publicly available OrangeHRM demo environment.
- Demo data and application availability may change.
- Access to certain functionality may be restricted.
- Two Leave test cases could not be fully verified because matching records were unavailable.
- Only 16 detailed test cases have been executed.
- The project contains 79 high-level test scenarios, so the current execution does not represent complete coverage of all documented scenarios.
- Retesting, regression testing, and evidence collection remain outstanding.

## 9. Final Conclusion

The initial manual testing cycle covered selected functionality in the Admin, PIM, and Leave modules.

Out of 16 executed test cases, 14 passed and 2 were blocked. No failed test cases or confirmed defects were recorded during this execution.

The results demonstrate successful verification of the tested functionality within the defined scope. However, the project is not considered fully completed because additional test scenario coverage, evidence collection, retesting, and regression testing remain outstanding.

Further testing is recommended to improve coverage and verify the remaining functionality.
