# String trimStart()
Removes whitespace from the beginning of a string and returns a new string.

### Example
```cpp
#include "src/String.h"

int main()
{
    String s = "   Hello World   ";
    String s1 = "Hello World   ";
    String s2 = "   Hello World";
    s.trimStart(); // gives value "Hello World   "
    s1.trimStart(); // gives value "Hello World   "
    s2.trimStart(); // gives value "Hello World"
    return 0;
}
```

### Parameters
None

### Return value
A new string stripped of whitespace from its beginning.