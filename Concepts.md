# Workspace
A workspace is a collection of projects with additional information.
By default, when you invoke the Borz CLI, you will get a `ws` object that you can use to add or create projects.

# Generators
Generators take your workspace and convert it to another format, such as CMake or sln.

# Builders
Builders take your project and turn it into the end product.
For C/C++, they compile your source files into objects and then link them together.