# String& operator*=
It extends the string by num times the value of the string.

### Example
```cpp
#include <ostream>
#include "src/String.h"

int main()
{
    String s = "Hello";
    s *= 3;
    std::cout << s;
    return 0;
}
```
Output:
```shell
HelloHelloHello
```

### Parameters
`size_t num`

### Return type
A new string whose value is num times the value of string.
