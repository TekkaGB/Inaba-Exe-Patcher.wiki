There are a number of different types of values you can use in ex patches, below is a list of them.

For integral values you can prefix them with `0x` to use hexadecimal representation or `0b` for binary representation such as `0x23A` or `0b10010110`.

- Int - any whole number with no suffix - `123`
- Unsigned Int - any whole number suffixed with u - `123u`
- Short - any whole number suffixed with s - `123s`
- Unsigned Short - any whole number suffixed with us - `123us`
- Long - any whole number suffixed with l - `123l`
- Unsigned Long - any whole number suffixed with ul - `123ul`
- Signed Byte - any whole number suffixed with sb - `123sb`
- Unsigned Byte - any whole number suffixed with ub - `123ub`
- Double - any decimal number with no suffix or any number suffixed with d - `12.3`, `12.3d`, `123d`
- Float - any number suffixed with f - `12.3f`, `123f`
- String - anything surrounded with `"`'s - `"I am a string"` (you can have unescaped `"`'s inside of strings unlike most languages)
- Array Of Bytes - `bytes(xx yy zz)` where inside the brackets is a list of bytes in hexadecimal format - `bytes(90 AE F2 B6)`