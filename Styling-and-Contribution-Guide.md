# Code Styling

## Python

Code contributions to Python files must use [Black](https://github.com/psf/black) for proper formatting.

## C

Code contributions to C source or header files must use [Clang-format](https://clang.llvm.org/docs/ClangFormat.html) for proper formatting.

## Documentation

Python files will use [Sphinx](https://www.sphinx-doc.org/) for documentation. All methods, classes, and functions (public or private) should be documented to explain their intended use, types of input values, and type of returned value(s).

C files will use a multiline comment before a function to serve as the docstring. The function's intended purpose, parameter inputs, and return values should be listed. If a function permanently modifies a `PyObject` refcount in any manner (other than temporary increments of `list` members), it should be clearly noted.