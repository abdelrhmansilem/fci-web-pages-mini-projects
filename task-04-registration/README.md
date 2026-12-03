# L04 - Student Course Registration Form

Plain HTML form, no CSS and no JavaScript.

## Structure

Three `fieldset`/`legend` groups:

1. **Personal details** - full name, email, mobile, date of birth
2. **Academic details** - student ID, department, academic year, GPA
3. **Course selection** - six course checkboxes, an optional notes `textarea`,
   and the confirmation checkbox

## Requirements met

- every control has a `<label for="...">` matching its `id`
- the department `select` is grouped with three `optgroup`s and opens on a
  disabled, selected placeholder
- `required`, `minlength`, `pattern`, `min`, `max` and `step` enforce the rules
- each validated field carries a `small` hint linked by `aria-describedby`
- `method="post"` and `action="register.php"`
- both a submit and a reset button
- `fields.html` documents every field, its type and its rule in a table
- `VALIDATION.md` plus three screenshots (`screenshots/`) show the native
  validation messages for empty, malformed and pattern-mismatched input

The `register.php` endpoint is not part of this repository: it is the target the
form posts to, as the brief specifies.