## Project

```lua
prj.ProjectDirectory = ""
--Absolute directory to where the project is

prj.Name = ""
--A friendly name, this is from the 1st argument in project

prj.Type = BinType.ConsoleApp
prj.Language = Language.C

prj.OutputDirectory = ""
--Absolute directory to where this projects final binaries should go

prj.IntermediateDirectory = ""
--Absolute directory to the intermediate files for this project.

prj.FinishedCompiled = function() then end
--A callback when the builder finished compiling your project.
--Currently unknown what happens for uncompiled languages.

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
prj.StdVersion = "99"
--The number for the version of C you want to use.
--If it is no longer a number like using "gnu++17" 
--then that will just be passed to the compiler.

prj.UsePIC = false
--Sets the use of PIC(position-independent code)
--Only works if your a library.

prj.Symbols = false
--If debug symbols should be included or not.

prj.PchSource = ""
prj.PchHeader = ""
--Locations to your projects PCH files.
--By setting these the builder will compile using them.

prj.AddSourceGlob(match)
--Example matches: 
--  src/**.c  --Any c file in src, recursive
--  src/**    --Any file in src, recursive
--  src/*.c   --Any file in src.

prj.AddSourceFile(path)
prj.AddSourceFiles(paths)

prj.AddIncludePath(path, isPublic = true)
--Look at AddDep for info about isPublic

prj.AddIncludePaths(pathsArray, isPublic)
--Look at AddDep for info about isPublic

prj.AddDefine(name, value = nil)
--value isn't required.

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