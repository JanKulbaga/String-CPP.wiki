# String lower()
Returns a string where all characters are lower case.

### Example
```cpp
#include <ostream>
#include "src/String.h"

int main()
{
    String s = "HeLlO WoRlD";
    String s1 = "hello world";
    std::cout << s.lower() << "\n";
    std::cout << s1.lower() << "\n";
    return 0;
}
```
Output:
```shell
hello world
hello world
```

### Parameters
None

### Return value
Returns the lowercase string from the given string.