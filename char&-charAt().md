# char& charAt()
Returns a reference to the character at position **index** in the string.

### Example
```cpp
#include <ostream>
#include "src/String.h"

int main()
{
    String s = "Hello World";
    char& c = s.charAt(0);
    std::cout << c;
    return 0;
}
```
Output:
```shell
H
```

### Parameters
`size_t index`

### Return value
The character at the specified position in the string.