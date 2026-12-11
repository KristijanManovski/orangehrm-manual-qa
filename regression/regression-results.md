# Regression Test Results

## 1. Purpose

This document records the results of regression testing performed on selected OrangeHRM functionality.

The purpose was to verify that previously tested functionality continued to work as expected.

## 2. Regression Scope

The regression checks covered selected functionality from the Admin, PIM, and Leave modules.

A total of six regression checks were executed.

## 3. Regression Test Results

| Test ID | Related Test Case | Test Description | Status |
|---|---|---|---|
| REG-001 | TC-ADM-001 | Verify that the System Users page is displayed correctly | PASS |
| REG-002 | TC-ADM-002 | Verify that user search works correctly | PASS |
| REG-003 | TC-PIM-001 | Verify that the Employee List is displayed correctly | PASS |
| REG-004 | TC-PIM-002 | Verify that employee search works correctly | PASS |
| REG-005 | TC-LEAVE-001 | Verify that the Leave List page is displayed correctly | PASS |
| REG-006 | TC-LEAVE-003 | Verify that the Leave Status filter works correctly | BLOCKED |

## 4. Execution Summary

| Status | Count |
|---|---:|
| PASS | 5 |
| BLOCKED | 1 |
| FAIL | 0 |
| NOT RUN | 0 |
| **Total** | **6** |

## 5. Execution Notes

- Five regression checks were executed successfully.
- REG-006 remained blocked because matching records for the selected Leave status were not available to reliably verify the filter.
- The blocked result does not confirm that the filter is defective.
- No confirmed defects were identified during this regression activity.

## 6. Conclusion

Five of the six selected regression checks passed.

One check remained blocked because the required test data was unavailable.

The results represent the selected regression scope only and do not indicate complete application coverage.
