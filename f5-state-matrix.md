# F5 · Form State Matrix

| State | Example on the page | Visible cue | How it was verified |
| --- | --- | --- | --- |
| Default | Vehicle condition notes | Blank textarea labeled “optional” | The blank field appeared in the Live Server preview. |
| Focus | Service ZIP code in the Focus example | Visible outline around the field | Pressing Tab moved focus to the field and displayed the outline. |
| Required | Email for estimate | The label says “required” | The Required example appeared in the preview. The saved HTML uses the native `required` attribute. |
| Valid | Email for estimate with `driver@example.com` | “Accepted: The email format is valid.” | The Valid example appeared in the preview. The saved HTML confirms the displayed value and message. |
| Invalid | Service ZIP code containing `1234` | Error styling and text asking for five digits | The specimen showed the error. A separate test of the main form confirmed that Chrome blocked the four-digit ZIP. |
| Disabled | Request estimate button in the specimen | Disabled button with nearby text explaining why it is unavailable | The button and explanation appeared in the preview. The saved HTML uses the native `disabled` attribute. |
| Simulated server-returned error | ZIP code `99501` outside the demo service area | Linked error summary, inline error, and correction instructions | Clicking the summary link reached the ZIP field. The fictional entries remained visible, and the error explained how to correct the ZIP. |