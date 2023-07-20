# bool isSpace()
Characters that are used for spacing.

### Example
```cpp
#include "src/String.h"

int main()
{
    String s = "Hello ";
    String s1 = " ";
    s.isSpace(); // gives value 0
    s1.isSpace(); // gives value 1
    return 0;
}
```

### Parameters
None

### Return value
Returns **true** if all the characters are whitespace characters, otherwise **false**
