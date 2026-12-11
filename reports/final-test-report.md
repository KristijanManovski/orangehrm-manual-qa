# Final Test Report – OrangeHRM

## 1. Project Overview

This report summarizes the manual QA testing activities performed on the OrangeHRM demo application.

The project focuses on selected functionality within three modules:

- Admin
- PIM
- Leave

The purpose was to evaluate selected application features, document test results, collect evidence, and perform regression checks.

## 2. Testing Scope

The tested functionality included:

### Admin Module
- System users page
- User search
- User role filtering
- Nationalities list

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

The project contains 79 documented high-level test scenarios. Detailed execution covered a smaller subset of these scenarios.

## 3. Test Execution Summary

A total of 16 detailed test cases were executed.

| Status | Count |
|---|---:|
| PASS | 14 |
| BLOCKED | 2 |
| FAIL | 0 |
| **Total** | **16** |

### Execution Observations

- 14 test cases passed.
- 2 Leave test cases were blocked by limitations in the available demo environment or test data.
- No confirmed defects were recorded during the documented execution.

Blocked test cases are not considered passed.

## 4. Regression Testing Summary

A separate regression activity was performed using 6 selected regression checks.

| Status | Count |
|---|---:|
| PASS | 5 |
| BLOCKED | 1 |
| FAIL | 0 |
| NOT RUN | 0 |
| **Total** | **6** |

The regression checks re-verified selected previously tested functionality.

One regression check remained blocked because matching records for the selected Leave status could not be found to reliably verify the filter behavior.

## 5. Retesting Summary

**Status: Not Performed**

No retesting was performed because no confirmed defects were available for retesting.

Retesting may be performed if a confirmed defect is identified, fixed, and made available for verification.

Regression testing was performed as a separate testing activity. It should not be confused with retesting.

## 6. Defect Summary

| Metric | Result |
|---|---:|
| Confirmed defects | 0 |
| Defects available for retesting | 0 |

No confirmed defects were recorded during the documented testing activities.

This does not establish that the application is completely free of defects. It reflects only the results within the documented testing scope.

## 7. Test Evidence

The evidence inventory documents 10 screenshots associated with selected test execution activities.

The screenshot list and descriptions are available in:

`evidence/README.md`

## 8. Test Documentation

The project includes the following documentation:

- Application overview
- Test strategy
- Test scenarios
- Detailed test cases
- Test execution results
- Regression results
- Retesting results
- Test evidence inventory
- Final test report

## 9. Testing Limitations

The following limitations affected the project:

- Testing was performed using a publicly available demo application.
- Available demo data and application behavior may change.
- Some Leave functionality could not be fully verified because the required conditions or data were unavailable.
- Only 16 of the 79 documented high-level scenarios were covered by detailed test execution.
- Full application coverage was outside the project scope.

## 10. Overall Conclusion

The documented testing activities covered selected functionality in the Admin, PIM, and Leave modules of OrangeHRM.

The execution resulted in 14 PASS and 2 BLOCKED test cases, with no confirmed defects recorded. Regression testing resulted in 5 PASS and 1 BLOCKED check.

The project demonstrates a structured manual QA workflow, including test planning, test case design, execution, regression testing, evidence documentation, and final reporting.

The results represent partial testing coverage and should not be interpreted as confirmation that the entire application is defect-free.
