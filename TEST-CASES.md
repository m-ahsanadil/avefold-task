# Test Cases: Profile Card

## 1. Environment

| Item | Value |
|---|---|
| Browser and version | Chrome (version not recorded) |
| Operating system | Not recorded |
| Date and timezone | 20 December 2026, PKT |

## 2. Test Results

| ID | Area | Run 1 | Run 2 | Run 3 | Final |
|---|---|---|---|---|---|
| TC-01 | Content | Pass | N/A | N/A | Pass |
| TC-02 | Theme | Pass | N/A | N/A | Pass |
| TC-03 | Theme | Pass | N/A | N/A | Pass |
| TC-04 | Theme | Pass | N/A | N/A | Pass |
| TC-05 | Theme | Pass | N/A | N/A | Pass |
| TC-06 | Layout | Pass | N/A | N/A | Pass |
| TC-07 | Layout | Pass | N/A | N/A | Pass |
| TC-08 | Layout | Pass | N/A | N/A | Pass |
| TC-09 | Keyboard | Pass | N/A | N/A | Pass |
| TC-10 | Keyboard | Pass | N/A | N/A | Pass |
| TC-11 | Accessibility | Pass | N/A | N/A | Pass |
| TC-12 | Accessibility | Pass | N/A | N/A | Pass |
| TC-13 | Motion | Fail | Pass | N/A | Pass |
| TC-14 | Save Contact | Pass | N/A | N/A | Pass |
| TC-15 | Save Contact | Pass | N/A | N/A | Pass |
| TC-16 | Save Contact | Fail | Pass | N/A | Pass |
| TC-17 | Resilience | Pass | N/A | N/A | Pass |
| TC-18 | Console | Pass | N/A | N/A | Pass |

## 3. Bug Log

| Bug ID | Found In | Test Case | Description | Prompt Given to Codex | Fixed In |
|---|---|---|---|---|---|
| BUG-01 | Initial Run | TC-13 | Reduced-motion transitions were not completely disabled. | Disable all animations and transitions under reduced-motion preference. | Run 2 |
| BUG-02 | Initial Run | TC-16 | Save contact confirmation message was visually hidden. | Display a visible confirmation and reserve layout space. | Run 2 |
| BUG-03 | Code Review | N/A | An unused JavaScript variable was present. | Remove the unused preference declaration only. | Run 2 |

## 4. Not Tested

The following areas were not tested:

- Other browsers
- Physical mobile devices
- Screen reader compatibility

## 5. Final Summary

All 18 test cases are marked as **Pass**.

**Issues fixed:**

- Reduced-motion animations and transitions were disabled (BUG-01).
- Save contact confirmation message was made visible (BUG-02).
- Unused JavaScript variable was removed (BUG-03).

**Final test result:** 18 / 18 test cases passed.