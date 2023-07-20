# String upper()
Returns a string where all characters are upper case.

### Example
```cpp
#include <ostream>
#include "src/String.h"

int main()
{
    String s = "HeLlO WoRlD";
    String s1 = "hello world";
    std::cout << s.upper() << "\n";
    std::cout << s1.upper() << "\n";
    return 0;
}
```
Output:
```shell
HELLO WORLD
HELLO WORLD
```

### Parameters
None

### Return value
Returns the uppercase string from the given string.