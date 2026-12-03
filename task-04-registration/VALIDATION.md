# L04 - Validation evidence

The form uses native HTML5 validation only: no JavaScript. The three screenshots
below were captured by submitting the real form in Chromium and reading
`input.validationMessage` from the focused control.

| # | Screenshot | Field | Input | Native message |
| --- | --- | --- | --- | --- |
| 1 | `screenshots/01-name-required.png` | Full name | empty | "Please fill out this field." |
| 2 | `screenshots/02-email-invalid.png` | Email address | `abdelrhman.example.com` | "Please include an '@' in the email address. 'abdelrhman.example.com' is missing an '@'." |
| 3 | `screenshots/03-phone-pattern.png` | Mobile number | `12345` | "Please match the requested format." |

Reproduce any of them in a browser by opening `register.html`, filling the fields
above and pressing **Submit registration**. The browser blocks the POST to
`register.php` and puts the message on the first invalid control.

## Rules the browser enforces

| Field | Rule |
| --- | --- |
| Full name | `required`, `minlength="3"`, `pattern` allowing letters, spaces, apostrophes and hyphens |
| Email | `type="email"`, `required` |
| Mobile | `type="tel"`, `required`, `pattern="01[0-9]{9}"` |
| Date of birth | `type="date"`, `required`, `min="2000-01-01"`, `max="2010-12-31"` |
| Student ID | `required`, `pattern="[0-9]{8}"` |
| Department | `required` select with `optgroup` and a disabled placeholder |
| Academic year | `required` select |
| GPA | `type="number"`, `required`, `min="0"`, `max="4"`, `step="0.01"` |
| Confirmation | `required` checkbox |