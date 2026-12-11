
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
- Perform retesting and regression testing.
- Collect supporting test evidence.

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

## 4. Initial Test Execution Summary

A total of 16 detailed test cases were executed.

| Metric | Result |
|---|---:|
| Total Test Cases | 16 |
| Passed | 14 |
| Failed | 0 |
| Blocked | 2 |
| Not Run | 0 |

**Execution Status:** Initial Execution Completed with Blocked Tests

### Results by Module

| Module | Total | Passed | Failed | Blocked |
|---|---:|---:|---:|---:|
| Admin | 4 | 4 | 0 | 0 |
| PIM | 6 | 6 | 0 | 0 |
| Leave | 6 | 4 | 0 | 2 |
| **Total** | **16** | **14** | **0** | **2** |

### Blocked Test Cases

- **TC-LEAVE-002 – Verify Leave List Date Filters**
- **TC-LEAVE-003 – Verify Leave Status Filter**

Both tests were blocked because the expected filtering behavior could not be fully verified with the available demo data and date field validation.

## 5. Defect Summary

| Metric | Result |
|---|---:|
| Confirmed Defects Recorded | 0 |
| Open Defects | 0 |
| Fixed Defects | 0 |
| Retested Defects | 0 |

No confirmed defects have been recorded in the current testing results.

This does not mean that all application functionality is defect-free. Testing was limited to the documented test cases and available demo data.

Refer to `defects/README.md` for defect documentation.

## 6. Retesting and Regression Testing

Retesting and regression testing were performed as separate testing activities.

### Regression Test Summary

| Metric | Result |
|---|---:|
| Total Regression Tests | 6 |
| Passed | 5 |
| Failed | 0 |
| Blocked | 1 |
| Not Run | 0 |

**Regression Status:** Completed with 1 Blocked Test

REG-006 was blocked because the date fields displayed required validation when cleared, while Reset restored previously entered dates. The Leave Status filter could not be reliably verified.

Refer to `regression/regression-results.md` for detailed results.

Retesting results are documented in `retesting/retest-results.md`.

## 7. Test Evidence

A total of 10 screenshots were collected and added to the `evidence/` folder.

The evidence covers selected test cases from:

- Admin
- PIM
- Leave

Screenshots are named according to their related test case IDs.

Refer to `evidence/README.md` for the evidence index.

## 8. Risks and Limitations

- Testing was performed against the publicly available OrangeHRM demo environment.
- Demo data and application availability may change.
- Access to certain functionality may be restricted.
- Two initial Leave test cases could not be fully verified.
- One regression test remains blocked due to date field validation behavior.
- Only 16 detailed test cases have been executed.
- The project contains 79 high-level test scenarios, so current execution does not represent complete coverage of all documented scenarios.

## 9. Final Conclusion

The manual QA project covered selected functionality in the Admin, PIM, and Leave modules.

During initial execution, 14 of 16 test cases passed, while 2 were blocked. No failed test cases or confirmed defects were recorded.

Regression testing was also performed, with 5 tests passed and 1 blocked.

A total of 10 screenshots were collected as supporting test evidence.

The project demonstrates practical experience in test planning, test case design, manual execution, regression testing, evidence collection, and test reporting.

The results reflect the tested scope and available demo environment. They do not represent complete verification of the entire OrangeHRM application.
