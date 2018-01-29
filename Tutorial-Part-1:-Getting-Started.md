If you are new to Lomda, you should read over this guide (or at the very least skim over it). In this tutorial, I will demonstrate how to use the various features of Lomda. 
If you have not installed Lomda, see the readme for more information on how to install the interpreter. To use the interpreter, one can either provide a source file to run code from (ex: `./lomda`), or none if one wishes to directly access the interpreter (ex: `./lomdaa source.lom`). Source files should have the `.lom` extension.

Lomda has several flags available that can be specified from the command line. These are:

| Flag | Description |
| --- | --- |
| -O/--optimize | Optimization option. When enabled, this will attempt to improve the efficiency of the program. |
| -v/--verbose | Verbose mode. This is for development of the language, and will display various debug info. |
| -t | Runs the test cases for the language. Program will terminate following execution of the test cases. |
| --version | Displays the version and exists. |
| --werror | Interprets warnings as errors. For instance, a warning is thrown when a program's syntax tree is ambiguous. |

On the command line, these can be used to adjust some of the functionality of the interpreter. For instance, for a restrictive setup that forces proper usage of the grammar, one can run one of the following:

```
$ ./lomda --werror
$ ./lomda --werror source.lom
```