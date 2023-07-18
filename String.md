The `String` object is used to represent and manipulate a sequence of characters

### Description
Strings are useful for holding data that can be represented in text form. Some of the most-used operations on strings are to check their `length()`, to build and concatenate them using the `+` or `+=` string operators, extracting substrings with the `substring()` method.

### Creating strings
Strings can be created with `operator =` or using the `String()` constructor:
```C++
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

### Character access
There are two ways to access an individual character in a string. The first is the `charAt()` method and second method is to use an `operator []`:
```C++
#include "String.h"

int main()
{
    String string1 = "Hello World";
    char& c = string1.charAt(1); // gives value 'e'
    char& c1 = string[1]; // gives value 'e'
    return 0;
}
```



