# char& back()
Returns a reference to the last character of the string.

### Example
```cpp
#include <ostream>
#include "src/String.h"

int main()
{
    String s = "Hello World";
    char& c = s.back();
    std::cout << c;
    return 0;
}
```
Output:
```shell
d
```

### Parameters
None

### Return value
A reference to the last character in the string.
