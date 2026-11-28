# Counter Application - Test Cases

## TC-01: Verify Initial Counter Value

- **Starting State:** Application has just loaded.
- **Actions:** Open the Counter application.
- **Expected Result:** The counter displays `Count: 0`.

## TC-02: Verify Increment Button

- **Starting State:** Counter displays 0.
- **Actions:** Click the Increment button once.
- **Expected Result:** The counter displays `Count: 1`.

## TC-03: Verify Decrement Button

- **Starting State:** Counter displays 0.
- **Actions:** Click the Decrement button once.
- **Expected Result:** The counter displays `Count: -1`.

## TC-04: Verify Multiple Actions and Reset

- **Starting State:** Counter displays 0.
- **Actions:**
  1. Click Increment twice.
  2. Click Decrement once.
  3. Click Reset once.
- **Expected Result:** The counter displays `Count: 0` after the Reset button is clicked.