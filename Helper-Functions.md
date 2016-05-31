Some helper functions can be used in [[Formulas]] to ease field validations:

1. `isValidDate(d)`: returns true if `d` is a valid date, false otherwise. To be used with datepicker fields for example. Beware that if d is empty it will return true: empty string must be tested by a `#!=''` for example.
1. `isValidTime(str)`: returns true if `str` is a valid time, false otherwise.
1. `countWords(str)`: returns the quantity of words in `str`. There is no condition on the size of each words.
1. `isValidIPv4(ipaddress)`: returns true if `ipaddress`is a valid IP V4 address, false otherwise
1. `isValidIPv6(ipaddress)`: returns true if `ipaddress`is a valid IP V6 address, false otherwise
1. `isValidMacAddress(str)`: returns true if `str` is a valid MAC address, false otherwise
1. `isValidEmail(value)`: returns true if `value` is a valid email address, false otherwise. Will use the `input type=email` if it exists (HTML5), otherwise will use a basic verification. Anyway, will verify that email address exists, the check is only about format.

If you need more helper functions, please post an issue explaining your needs: https://github.com/tomolimo/formvalidation/issues