# Counter Application - Test Results

## Test Environment

- Operating System: Windows
- Browser: Google Chrome
- Application: React Counter Application
- Testing Method: Manual Testing

## Test Execution Results

| Test Case ID | Expected Result | Actual Result | Status |
|---|---|---|---|
| TC-01 | Counter displays 0 on initial load. | Counter displayed 0. | PASS |
| TC-02 | Increment changes the counter from 0 to 1. | Counter changed to 1. | PASS |
| TC-03 | Decrement changes the counter from 0 to -1. | Counter changed from 0 to 1 instead. | FAIL |
| TC-04 | Two increments, one decrement, and reset return the counter to 0. | Counter reached 2, then 3, and Reset returned it to 0. | PASS |

## Failed Test Repetition

**Test Case:** TC-03

The failed test was repeated by refreshing the application, confirming the counter displayed 0, and clicking Decrement once.

**Repeated Actual Result:** The counter displayed 1 instead of -1.

**Conclusion:** The defect was reproducible.

## Overall Test Summary

- Total test cases: 4
- Passed: 3
- Failed: 1
- Defects identified: 1

The Counter application passed the initial value, increment, and reset tests. The Decrement button did not work as expected and requires correction.