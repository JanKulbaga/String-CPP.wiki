# Relational operators
Performs the appropriate comparison operation between the string objects s1 and s2.

### Example
```cpp
#include <ostream>
#include "src/String.h"

int main()
{
    String s = "Hello";
    String s1 = "World";
    if (s == s1) std::cout << s << " and " << s1 << " are equal\n";
    if (s != s1) std::cout << s << " and " << s1 << " are not equal\n";
    if (s < s1)  std::cout << s << " is less than " << s1 << "\n";
    if (s > s1)  std::cout << s << " is greater than " << s1 << "\n";
    if (s <= s1) std::cout << s << " is less than or equal to " << s1 << "\n";
    if (s >= s1) std::cout << s << " is greater than or equal to " << s1 << "\n";  
    return 0;
}
```
Output:
```shell
Hello and World are not equal
Hello is less than World
Hello is less than or equal to World
```

### Parameters
`const String& s1`

`const String& s2`

### Return value
**true** if the condition holds, and **false** otherwise.