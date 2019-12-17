Depending on field types, the values returned by the field identifiers `#` (or `#id`) will be like following:

# Text fields

These field types will return a string that will be by default an empty string `''`

The default validation formula is `# != ''`

### Text boxes:

[[images/field_values_textbox.png]]

### Text areas:

[[images/field_values_textarea.png]]

### Description of Ticket,...:

[[images/field_values_tinymce_text.png]]

### Date picker:

[[images/field_values_datepicker.png]]


# Dropdown lists

This field type will return a number that will be by default zero `0`.

When an item is selected, then it will be the id of the selected item.

the default validation formula is `# > 0`

[[images/field_values_dropdown.png]]


# Checkboxes

This field type will return `true` if the element is `checked` or `false` otherwise.

the default validation formula is `true`: means whatever checked state is, the field is valid.

Valid for standard style and new style

[[images/field_values_checkbox_old_style.png]]

[[images/field_values_checkbox_new_style.png]]



# Group of radio buttons

This field type will return the value of the selected element.

the default validation formula is `true`: means whatever selected element is, the field is valid.

[[images/field_values_radio_buttons.png]]


