# String() constructor
The `String()` constructor creates and instance of String class.

### Example
```cpp
#include "src/String.h"

int main()
{
    String s("Hello World");
    String s1('H');
    String s2(s);
    return 0;
}
```

### Parameters
`const char* const str`

`char c`

`const String& other`

### Return value
Returns an instance of String class.