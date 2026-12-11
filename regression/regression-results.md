# Regression Test Results

## 1. Purpose

The purpose of regression testing is to recheck selected previously tested functionality and verify that it continues to behave as expected.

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

## 5. Execution Notes

- Five regression tests were executed successfully.
- REG-006 was blocked because the Leave Status filter could not be reliably verified.
- The date fields initially contained previously populated values.
- Manually clearing the date fields triggered required-field validation.
- Clicking Reset restored the previously entered date values.
- No matching leave records were available to verify the selected status filter.
- No confirmed defects were identified during regression testing.

## 6. Overall Status

**Completed with 1 Blocked Test**

Regression testing was completed for the selected functionality.

Five regression tests passed, while one Leave Status filter test remained blocked because the required conditions for reliable verification were unavailable.

The blocked result does not indicate that the functionality passed or failed. Further verification is required when suitable demo data is available.
