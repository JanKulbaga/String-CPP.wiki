# String trimEnd()
Removes whitespace from the end of a string and returns a new string.

### Example
```cpp
#include "src/String.h"

int main()
{
    String s = "   Hello World   ";
    String s1 = "Hello World   ";
    String s2 = "   Hello World";
    s.trimEnd(); // gives value "   Hello World"
    s1.trimEnd(); // gives value "Hello World"
    s2.trimEnd(); // gives value "   Hello World"
    return 0;
}
```

### Parameters
None

### Return value
A new string  stripped of whitespace from its end.