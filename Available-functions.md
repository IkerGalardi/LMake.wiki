These are the available functions:

## lmake_compatibility_version(version)
#### Arguments
* version: Number describing major version
#### Description
The function checks if the functions of the script exist on the using lmake version and if those functions have the same signature. If the script cannot be executed lmake will show the error and quit.
#### Recomendation and examples
Using this function at the top of the script is recomended as a safety check.

```lua
lmake_compatibility_version(1)
```
To see the version of lmake just type `lmake --version` or `lmake -v` on the command line.

## lmake_set_compiler(compiler)
#### Arguments
* compiler: path to the compiler
#### Description
Setups the compiler.
#### Recomendation and examples
```lua
lmake_set_compiler("/bin/gcc")
```

## lmake_set_compiler_flags(flags)
#### Arguments
* flags: the flags to be passed to the compiler
#### Description
Setups the compiler flags.
#### Recomendation and examples
If multiple flags need to be passed, they need to be space separated.

The `-o` and `-c` flags should not be added, they are added automatically by lmake.

```lua
lmake_set_compiler_flags("-O3 -Isrc")
```
```lua
lmake_set_compiler_flags("-pthread")
```

## lmake_set_compiler_out(out_regex)
#### Arguments
* out_regex: regex describing the output path with the name. The _%_ character is replaced by the source file name with extension included.
#### Description
Setups the output file.
#### Recomendation and examples
```lua
lmake_set_compiler_out("bin/%.o")
```
This will compile the file into `bin/main.c.o`.
## lmake_compile(files)
#### Arguments
* files: space separated path to files.
#### Description
Compiles the files specified.
#### Recomendation and examples
```lua
lmake_compile("src/main.c src/print.c")
```

## lmake_set_linker(linker)
#### Arguments
* linker: path to the linker
#### Description
Setups the linker.
#### Recomendation and examples
```lua
lmake_set_linker("/bin/ld")
```

## lmake_set_linker_flags(flags)
#### Arguments
* flags: the flags to be passed to the linker
#### Description
Setups the linker flags.
#### Recomendation and examples
If multiple flags need to be passed, they need to be space separated.

The `-o` and `-c` flags should not be added, they are added automatically by lmake.

```lua
lmake_set_linker_flags("-lX11 -lGL")
```

## lmake_set_linker_out(out)
#### Arguments
* out: path to the final executable
#### Description
Setups the output file.
#### Recomendation and examples
```lua
lmake_set_linker_out("bin/app")
```
This will link the file into `bin/app`.
## lmake_link(files)
#### Arguments
* files: space separated path to files.
#### Description
Links the files specified.
#### Recomendation and examples
```lua
lmake_link("bin/main.c.o bin/print.c.o")
```

## lmake_chdir(path)
#### Arguments
* path: path to change the working directory.
#### Description
Changes the working directory to the specified one
#### Recomendation and examples
```lua
lmake_chdir("path/to/change")
```

## lmake_chdir_last()
#### Description
Changes the working directory to the last.
#### Recomendation and examples
```lua
lmake_chdir_last()
```

## lmake_exec(command)
#### Arguments
* command: command to be executed.
#### Description
Compiles the files specified.
#### Recomendation and examples
```lua
lmake_exec("rm bin/app")
```

## lmake_error(message)
#### Arguments
* message: message to print when erroring.
#### Description
Prints an error message and exits.
#### Recomendation and examples
```lua
lmake_error("You are stupid, why u do that!!!")
```

## lmake_find(regex)
#### Arguments
* regex: bash like syntax regex
#### Description
Finds all files in the given path including the regex. Regex function is similar to bash's one (* = all files in given directory).
#### Recomendation and examples
```lua
lmake_find("src/*.c")
```
```lua
lmake_find("src/**.c")
```