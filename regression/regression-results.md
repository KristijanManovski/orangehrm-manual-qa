
# Regression Test Results

## 1. Purpose

The purpose of regression testing is to verify that existing functionality continues to work correctly after application changes, updates, or defect fixes.

## 2. Regression Testing Scope

Regression testing covers selected functionality from:

- Admin
- PIM
- Leave

Testing focused on previously tested features and their expected behavior.

## 3. Regression Test Results

| Test ID | Related Test Case | Test Description | Status |
|---|---|---|---|
| REG-001 | TC-ADM-001 | Verify that the System Users page loads correctly | PASS |
| REG-002 | TC-ADM-002 | Verify that user search works correctly | PASS |
| REG-003 | TC-PIM-001 | Verify that the Employee List page loads correctly | PASS |
| REG-004 | TC-PIM-002 | Verify that employee search works correctly | PASS |
| REG-005 | TC-LEAVE-001 | Verify that the Leave List page loads correctly | PASS |
| REG-006 | TC-LEAVE-003 | Verify that the Leave Status filter works correctly | BLOCKED |

## 4. Test Execution Summary

| Metric | Result |
|---|---:|
| Total Regression Tests | 6 |
| Passed | 5 |
| Failed | 0 |
| Blocked | 1 |
| Not Run | 0 |

## 5. Notes

- Five regression tests were executed successfully.
- REG-006 was blocked because the date fields displayed required validation when cleared.
- Clicking Reset restored previously entered dates.
- The Leave Status filter could not be reliably verified.
- No confirmed defects were identified during regression testing.

## 6. Overall Status

**Completed with 1 Blocked Test**

Regression testing was completed for the selected functionality. One test remains blocked due to the date field validation behavior.
