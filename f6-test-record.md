# F6 · Test record

Tested December 1, 2026 against design commit 68a39d2 using Chrome and VS Code Live Server. All entries were fictional. The form uses POST to an inert browser destination. No query-string test was run.

## Submission and boundaries

| Browser | Input or setup | Expected | Observed | Screenshot |
| --- | --- | --- | --- | --- |
| Chrome | Submit all fields empty (F3/F4 check) | Block at the first required field | Blocked. Chrome displayed “Please select an item in the list” at Vehicle type. | — |
| Chrome | Car, Interior detail, ZIP 1234, driver@example.com (F3/F4 check) | Reject four digits | Blocked. Chrome displayed “Please match the requested format” at the ZIP field. | [Invalid ZIP](evidence/invalid-zip.png) |
| Chrome | Car, Interior detail, ZIP 01234, driver.example.com | Reject the malformed email | Blocked. Chrome reported the missing @ in the email field. | — |
| Chrome | Car, Interior detail, ZIP 012345, driver@example.com | Reject six digits | Blocked. Chrome displayed “Please match the requested format” at the ZIP field. | — |
| Chrome | Paste 200 characters into notes, then type one more | Accept 200 and prevent character 201 | The field contained 200 characters after the paste and still contained 200 after the extra keystroke. | — |
| Chrome | Keyboard retest with Car, Interior detail, ZIP 01234, driver@example.com, optional fields blank | Preserve the leading zero, pass native validation, and open the inert destination | The ZIP retained 01234. Activating Request estimate opened a new about:blank tab. This resolves the earlier unverified submission outcome. | — |

## Keyboard and accessibility

| Browser | Input or setup | Expected | Observed | Screenshot |
| --- | --- | --- | --- | --- |
| Chrome | Tab through the primary form, use Down to select Car, Space to select Interior detail, then Enter on Request estimate | Complete and submit using only the keyboard | Completed the valid case above and observed the new blank tab. | — |
| Chrome | Inspect the accessibility tree for the primary form | Text, radio, checkbox, select, and textarea have names, and radios have a group name | Names were Service ZIP code (required), Interior detail, Pet hair removal (optional), Vehicle type (required), and Vehicle condition notes (optional). The radio group was Requested service (required). | — |
| Chrome | F5 preview, Tab to the focus example and click the error-summary link (carried forward from 8f80a56) | All seven states render, the outline appears, and the link targets the ZIP specimen | All seven states appeared. Tab showed the outline. Clicking the link reached the specimen ZIP field, which retained 99501 and showed its correction instructions. | [Keyboard focus](evidence/keyboard-focus.png) |

## Layout and pointer

| Browser | Input or setup | Expected | Observed | Screenshot |
| --- | --- | --- | --- | --- |
| Chrome | DevTools responsive viewport at 320 CSS px (design check) | Inspected labels and controls fit, and keyboard focus is visible | The labels and controls inspected fit. The focus outline was visible. | [320px layout](evidence/320px-layout.png) |
| Chrome | DevTools responsive viewport at 768 CSS px | Inspected content reflows without clipping | The inspected form labels, notes instructions and textarea fit in the responsive viewport. | [127.0.0.1_5500_index.html.png](127.0.0.1_5500_index.html.png) |
| Chrome | DevTools responsive viewport at 1280 CSS px (design check) | Inspected labels and controls fit, and keyboard focus is visible | The labels and controls inspected fit. The focus outline was visible. | — |
| Chrome | Browser zoom at 200% | Inspected text reflows and controls remain usable | The inspected vehicle and service labels wrapped where needed. The select, radio, checkbox and notes controls fit within the visible width. | — |
| Chrome | Click Exterior detail and Pet hair removal label text | Activates the associated controls, with enough separation to target each label | Exterior detail became selected, and Pet hair removal became checked. The inspected label rows were visually separated. | — |

## Code validation

| Browser and checker | Input or setup | Expected | Observed | Screenshot |
| --- | --- | --- | --- | --- |
| Chrome · Nu HTML Checker 26.11.28 | index.html, direct input | No HTML errors or warnings | No errors or warnings. The URL-based attempt did not return results, so the exact source was checked by direct input. | — |
| Chrome · Nu HTML Checker 26.11.28 | field-inventory-template.html, direct input | No HTML errors or warnings | No errors or warnings. Direct input replaced the URL-based attempt. | — |
| Chrome · W3C CSS Validation Service | styles.css, direct input | No CSS errors | No errors. The URL-based attempt rejected the raw file MIME type. Direct input checked the stylesheet successfully. | — |

An em dash indicates that no screenshot file was saved for that check. No project source fix was needed for the outcomes above.
