1. A formula is a pure JavaScript boolean expression which evaluates to true or false.
1. If a field formula evaluates to true then the field is valid and if all the fields are valid and if the form formula is valid, then the form is submitted.
1. If at least one field formula is evaluated to false, then an alert is shown and the form is not submitted.
1. The alert message contains the labels of all the fields which evaluated to false.
Or alert message contains a dedicated error message per field. This dedicated error message can be added into the /plugins/formvalidation/locales/ folder.
1. In a formula, a field value is referred to by a # (to refer value of current field) or #xx (to refer value of field with id is xx).
1. An empty formula will be auto-validated as `# > 0` if field is a dropdown or as `# != ''` for any other field type
1. `isValidDate(#)` or `isValidDate(#xx)` can be used to validate a Date picker field.
1. Field formula example: `(#=='' && #57==0) || (#!='' && isValidDate(#) && #57==1 )` means current field is valid if (<i>value of current field is an empty string</i> AND <i>value of field 57 equals 0</i>) OR (<i>value of current field is not empty string</i> AND <i>value of current field is a valid date</i> AND <i>value of field 57 equals 1</i>)
