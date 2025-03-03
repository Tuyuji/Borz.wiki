## Project

```lua
prj.Name = ""
--A friendly name, this is from the 1st argument in project

prj.Type = BinType.ConsoleApp

prj.Directory = ""
--Absolute directory to where the project is

prj.Language = Language.C

prj.OutputDirectory = ""
--Absolute directory to where this projects final binaries should go

prj.Tags = {"Plugin", "Editor"}
--An array of strings, for your own purposes.

prj.License = "MIT"
--The license for this project.

prj.AddDep(otherProject)
--Makes prj dependent on otherProject, how this is used is up to builds and or compilers.
--Usually works how you would expect.
--If otherProject was already added then it will just return.

prj.HasTag(tag)
--Checks if the project has the given tag.
end 
```

***

## CProject : Project
```
prj.UsePIC = false
--Sets the use of PIC(position-independent code)
--Only works if your a library.

prj.Symbols = false
--If debug symbols should be included or not.

prj.PchSource = ""
prj.PchHeader = ""
--Locations to your projects PCH files.
--By setting these the builder will compile using them.

prj.StaticStdLib = false
--If the standard library should be staticly linked.

prj.GenerateRPaths = true
--If rpaths should be used when linking the project.
--If disabled then any rpaths from the dependencies will be ignored.

prj.StdVersion = "c11"
--The number for the version of C you want to use.
--If it is no longer a number like using "gnu++17" 
--then that will just be passed to the compiler.

prj.pubInclude(path)
--Adds a public include path to the project.
--Calls AddIncludePath

prj.privInclude(path)
--Adds a private include path to the project.
--Calls AddIncludePath

prj.source(path)
--Path can be either a string or an array of strings.
--Adds a source file(s) to the project.
--Calls AddSourceFile

prj.sourceGlob(match)
--match can be either a string or an array of strings.
--Example matches: 
--  src/**.c  --Any c file in src, recursive
--  src/**    --Any file in src, recursive
--  src/*.c   --Any file in src.
--Calls AddSourceGlob

prj.dep(depTable)
--Example: prj.dep {{sdl, true}, {vulkan, false}}
--First is the dependency, second is if it should be public or not.
--Calls AddDep

prj.pubDep(dep)
--dep can be either a string or an array of strings.
--Calls AddDep(dep, true)

prj.privDep(dep)
--Look at pubDep for info, its the same but with isPublic set to false.

prj.define(def)
--def can be either a string or an array of strings.
--Calls AddDefine
--Example: prj.define("DEBUG")
--         prj.define("IS_DEBUG=YES")
--         prj.define({"DEBUG", "IS_DEBUG=YES"})

prj.libPath(path)
--path can be either a string or an array of strings.
--Adds a library path to the project.
--Calls AddLibraryPath

prj.links(libs)
--libs can be either a string or an array of strings.
--Calls AddLink

prj.AddDep(pkgDep, isPublic)
--Makes prj dependent on pkgDep.
--if isPublic is set then the includes will propagate to packages that depend on prj.

prj.AddLibraryPath(path)
--Adding library search paths like -L for normal unixy compilers.

prj.AddLink(name)
--Make sure your library paths contain the library your trying to link with.
--Kinda like -l for unixy compilers.

prj.AddLinks(names)
```

***

## CppProject : CProject
```lua
prj.StdVersion = "17"
--The number for the version of C++ you want to use.
```