
# walkDir
The `walkDir` function is a recursive function that generates a directory tree for a specified directory and outputs it in text format. It takes four arguments: `path`, `level`, `prefix`, and `w`.

- `path` is the path of the directory for which to generate the directory tree.
- `level` is the current level of recursion (used for indentation).
- `prefix` is the prefix to use when printing the directory tree (used for indentation).
- `w` is an `io.Writer` to which the directory tree will be written.

The function works by first reading the contents of the specified directory using the `ioutil.ReadDir` function. It then iterates over the files and directories in the directory and prints their names to the specified `io.Writer` using the `fmt.Fprintf` function. If a file is a directory, the function calls itself recursively with the path of the subdirectory, an incremented level, and an updated prefix to generate the directory tree for the subdirectory.

The function uses Unicode box-drawing characters to create a visual representation of the directory tree. The level and prefix arguments are used to properly indent the output and create a hierarchical structure.