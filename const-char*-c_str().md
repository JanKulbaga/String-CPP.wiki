# const char* c_str()
Returns a pointer to an array that contains a null-terminated sequence of characters (c-string) representing the current value of the string object.

### Example
```cpp
#include <ostream>
#include "src/String.h"

int main()
{
    String s = "Hello World";
    const char* str = s.c_str();
    std::cout << str;
    return 0;
}
```
Output:
```shell
Hello World
```

### Parameters
None

### Return value
A pointer to the c-string representation of the string object's value.
