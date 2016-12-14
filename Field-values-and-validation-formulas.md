Depending on field types, the values returned by the field identifiers `#` (or `#id`) will be like following:

### Text fields

like textboxes, textareas, datepickers

[[images/field_values_textbox.png]]

[[images/field_values_textarea.png]]

[[images/field_values_tinymcek_text.png]]

[[images/field_values_datepicker.png]]

will return a string that will be by default an empty string `''`

the default validation formula is `# != ''`

### Dropdown lists

[[images/field_values_dropdown.png]]

will return a number that will be by default zero  `0`.

When an item is selected, then it will be the id of the selected item.

the default validation formula is `# > 0`

### Checkboxes

Standard style and new style

[[images/field_values_checkbox_old_style.png]]

[[images/field_values_checkbox_new_style.png]]

will return `true` if the element is `checked` or `false` otherwise.

the default validation formula is `true`: means whatever checked state is, the field is valid.

### Group of radio buttons

[[images/field_values_radio_buttons.png]]


