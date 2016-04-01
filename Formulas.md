1. A formula is a pure JavaScript boolean expression which evaluates to true or false.
1. If a field formula evaluates to true then the field is valid and if all the fields are valid and if the form formula is valid, then the form is submitted.
1. If at least one field formula is evaluated to false, then an alert is shown and the form is not submitted.
1. The alert message contains the labels of all the fields which evaluated to false.
Or alert message contains a dedicated error message per field. This dedicated error message can be added into the /plugins/formvalidation/locales/ folder.
1. A formula is composed of one or more boolean expressions like XXX == YYY || XXX == ZZZ.
1. In a formula, a field value is referred to by a # (to refer value of current field) or #xx (to refer value of field with id is xx).
1. An empty formula will be auto-validated as <b><i>#>0</i></b> if field is a dropdown or as <b><i>#!=''</i></b> for any other field type
1. isValidDate(#) or isValidDate(#xx) can be used to validate a Date picker field.
