# bool isEmpty()
Returns whether the string is empty (i.e. whether its [length](https://github.com/JanKulbaga/String-CPP/wiki/size_t-length()) is 0).

### Example
```cpp
#include "src/String.h"

int main()
{
    String s;
    String s1 = "Hello World";
    String s2 = "Hello";
    s1.clear();
    
    s.isEmpty(); // gives value 1
    s1.isEmpty(); // gives value 1
    s2.isEmpty(); // gives value 0
    return 0;
}
```

### Parameters
None

### Return value
**true** if the string length is 0, otherwise **false**