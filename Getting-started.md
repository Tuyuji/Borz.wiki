# Setting up a workspace

Create your workspace folder and make an initial build script.
```bash
mkdir foo
cd foo
mkdir src
touch build.borz
mkdir src
touch src/main.cpp
```

build.borz:
```lua
foo = project("foo", Language.Cpp, BinType.ConsoleApp)
foo.AddSourceGlob("src/**.cpp")
```

src/main.cpp:
```cpp
#include <iostream>

int main() {
    std::cout << "Hello World!" << std::endl;
    return 0;
}
```


Now run 
```bash
borz compile
#You can even do
borz c
```

