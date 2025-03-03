# Setting up a workspace
You can choose to create workspaces [manually](#manual) or using 
the [init command](#using-templates).

## Using templates
>### ⚠ Warning: As of 2025 borz only has templates for C and C++.

Open a terminal and go into your projects directory then run
```bash
borz init foo
```
Just answer the questions and you will have a new folder called "foo" or what
ever you used for the name. :+1: 


## Manual 
Create your workspace folder and make an initial build script.

Your build script can be called 'build.borz' or 'borz.lua'.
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
foo = ws.new_project("foo", Language.Cpp, BinType.ConsoleApp)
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

