# String substring()
Returns the part of the string from the start index up to and including the end index.

### Example
```cpp
#include <ostream>
#include "src/String.h"

int main()
{
    String s = "Hello World";
    std::cout << s.substring(1, 3) << "\n";
    std::cout << s.substring(3, 8) << "\n";
    return 0;
}
```
Output:
```shell
ell
lo Wor
```

### Parameters
`size_t start`

`size_t end`

### Return value
A new string containing the specified part of the given string.