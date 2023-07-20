# String
The `String` object is used to represent and manipulate a sequence of characters

### Description
Strings are useful for holding data that can be represented in text form. Some of the most-used operations on strings are to check their [length()](https://github.com/JanKulbaga/String-CPP/wiki/size_t-length()), to build and concatenate them using the [+](https://github.com/JanKulbaga/String-CPP/wiki/String-operator-plus) or [+=](https://github.com/JanKulbaga/String-CPP/wiki/String&-operator-plusEquals) string operators, checking for the existence of a specific substring with the [find()](https://github.com/JanKulbaga/String-CPP/wiki/int64_t-find()) method, extracting substrings with the [substring()](https://github.com/JanKulbaga/String-CPP/wiki/String-substring()) method or can be transformed into lowercase or uppercase letters using the methods [lower()](https://github.com/JanKulbaga/String-CPP/wiki/String-lower()) and [upper()](https://github.com/JanKulbaga/String-CPP/wiki/String-upper()). 

### Creating strings
Strings can be created with [operator=](https://github.com/JanKulbaga/String-CPP/wiki/String&-operator=) or using the [String()](https://github.com/JanKulbaga/String-CPP/wiki/String()-constructor) constructor:
```cpp
#include "src/String.h"

int main()
{
    String s1 = "Hello World";
    String s2 = 'H';
    String s3("Hello World");
    String s4('H');
    return 0;
}
```

### Character access
There are two ways to access an individual character in a string. The first is the [charAt()](https://github.com/JanKulbaga/String-CPP/wiki/char&-charAt()) method and second method is to use an [operator []](https://github.com/JanKulbaga/String-CPP/wiki/char&-operator%5B%5D):
```cpp
#include "src/String.h"

int main()
{
    String s1 = "Hello World";
    char& c = s1.charAt(1); // gives value 'e'
    char& c1 = s[1]; // gives value 'e'
    return 0;
}
```

### Comparing strings
Use [relational operators](https://github.com/JanKulbaga/String-CPP/wiki/Relational-operators) to compare strings:
```cpp
#include <ostream>
#include "src/String.h"

int main()
{
    String s1 = "a";
    String s2 = "b";
    if (s1 < s2)
        std::cout << s1 << " is less than " << s2 << "\n";
    if (s2 > s1)
        std::cout << s2 << " is greater than " << s1 << "\n";
    s1 = "a";
    s2 = "a";
    if (s1 == s2)
        std::cout << s1 << " and " << s2 << " are equal\n";
    return 0;
}
```
Output:
```shell
a is less than b
b is greater than a
a and a are equal
```

