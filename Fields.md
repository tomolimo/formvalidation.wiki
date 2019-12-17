A Field is defined by:

1. A freely defined name. Is automatically set at creation, but can be edited.
1. Its activity or inactivity: Yes means that this field will be validated at form submission
1. Its 'Value CSS selector': CSS selector to get its value: is automatically set at creation, but can be edited.
1. Its 'Alternative value CSS selector': CSS selector to define which HTML element that will be used to get a value for field if the 'Value CSS selector' doesn't get a valid HTML element. See [[Alternative value CSS Selector]].
1. Its 'Error sign CSS selector': CSS selector to define an HTML element that will be used to show an error if the field is not validated at form submission. Is automatically set at creation, but can be edited.
1. A flag to 'Force mandatory sign': to define if 'Mandatory sign' is shown or not when form is displayed. Is automatically set at creation, but can be edited.
1. Its 'Mandatory sign formula': a formula (see: [[Mandatory Formulas]]) to define visibility of 'Mandatory sign'. If formula evaluates to true then the 'Mandatory sign' is shown, otherwise if formula evaluates to false the sign is hidden. If 'Force mandatory sign' flag is set to 'Yes' then the formula is not evaluated.
1. Its 'Mandatory sign CSS selector': CSS selector to define which HTML element will show the Mandatory sign. Is automatically set at creation, but can be edited.
1. Its validation formula, see [[Formulas]]
1. Some free comments

[[images/formvalidation-GLPI - Form Validation - Field - Title for Ticket Creation - Simplied Interface.png]]