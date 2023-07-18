# String& operator=
Assignment operator assigns a new value to the string.

### Example
```cpp
#include "src/String.h"
int main()
{
    String s, s1, s2;
    s = "Hello World";
    s1 = 'H';
    s2 = s;
    return 0;
}
```

### Parameters
`const char* const str`

`char c`

`const String& other`

### Exception
```cpp
str == nullptr -> std::invalid_argument();
other.m_Data == nullptr -> std::invalid_argument();
```

### Return value
`*this`

