The `String` object is used to represent and manipulate a sequence of characters

### Description
Strings are useful for holding data that can be represented in text form. Some of the most-used operations on strings are to check their `length()`, to build and concatenate them using the `+` and `+=` string operators, extracting substrings with the `substring()` method.

### Creating strings
Strings can be created with `operator =` or using the `String()` constructor:
```C++
#include <iostream>
#include "String.h"

int main()
{
    String string1 = "Hello World";
    String string2 = 'H';
    String string3("Hello World");
    String string4('H');
    return 0;
}
```