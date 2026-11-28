# Counter Application - Test Plan

## 1. Test Objectives

- Verify that the counter displays the correct initial value.
- Verify that Increment increases the counter by one.
- Verify that Decrement decreases the counter by one.
- Verify that Reset returns the counter to zero.
- Identify and document any defects.

## 2. Scope

### In Scope
- Initial counter value.
- Increment button functionality.
- Decrement button functionality.
- Reset button functionality.
- Counter updates after multiple actions.

### Out of Scope
- User authentication.
- Database functionality.
- Network connectivity.
- Performance and security testing.

## 3. Testing Approach

- **Functional Testing:** Verify that each button performs its intended action.
- **Manual Testing:** Click the buttons and compare actual results with expected results.
- **Sequence Testing:** Perform multiple button actions in order to verify that the counter updates correctly.

## 4. Test Environment and Tools

- Operating System: Windows
- Browser: Google Chrome
- Application: React Counter Application
- Code Editor: Visual Studio Code
- Testing Method: Manual testing

## 5. Product Risks

- The Decrement button may increase the counter instead of decreasing it.
- Incorrect counter updates could cause users to receive inaccurate results.

## 6. Entry Criteria

- The application is installed and starts successfully.
- The application loads in the browser.
- All three buttons are visible and accessible.
- The test cases have been prepared.

## 7. Exit Criteria

- All planned test cases have been executed.
- Actual results have been documented.
- Failed tests have been repeated to check reproducibility.
- Identified defects have been documented.
- Test results have been recorded.