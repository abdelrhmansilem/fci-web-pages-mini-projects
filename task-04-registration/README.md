# Student Course Registration Form

`register.html` only. No CSS, no CSS framework, no JavaScript: the browser does the checking.

## Every field, its type and its validation rule

| Field | Control | Type | Validation rule |
| --- | --- | --- | --- |
| Full name | `#full-name` | `text` | `required`, `minlength="3"`, `maxlength="60"`, `pattern` letters, spaces, dots and apostrophes |
| Student ID | `#student-id` | `text` (numeric keypad) | `required`, `pattern="20[0-9]{8}"` ten digits starting with 20 |
| Mobile number | `#mobile` | `tel` | `required`, `pattern="01[0-9]{9}"` eleven digits starting with 01 |
| University e-mail | `#email` | `email` | `required`, the `email` type checks the address shape |
| Level | `#level` | `select` | `required`, the empty "Choose your level" option is refused |
| CGPA | `#cgpa` | `number` | `required`, `min="0"`, `max="4"`, `step="0.01"` |
| Academic advisor | `#advisor` | `text` + `datalist` | `required`, the `datalist` offers the four advisors |
| Courses | six checkboxes, `name="courses"` | `checkbox` | the legend says the maximum is six courses |
| Elective | `#elective` | `select` + `optgroup` | optional, grouped by department |
| Buttons | `reset` and `submit` | `button` | `method="post"` to `register.php` |

## Notes

- Every control has a `<label for="…">` that matches its `id`, and every `id` is unique on the page.
- The `title` attribute carries the help text the browser shows with each error.
- The three screenshots of the browser refusing to send invalid input are in `docs/`.
