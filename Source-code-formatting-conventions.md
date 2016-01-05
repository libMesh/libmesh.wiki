## General conventions

* The [contrib/bin/reindent.sh script](https://github.com/libMesh/libmesh/blob/master/contrib/bin/reindent.sh) is provided to automatically control the amount and type of indentation used in libMesh source files.  It isn't perfect, but it's pretty good, and if you run this script on the files you've modified before submitting them, we won't have to run it on them later, artificially changing line ownership statistics.

* Tab characters are not allowed in indentation, use only spaces.  Most editors have a way of enforcing this convention, for instance in Emacs, add the following to your .emacs file:
```
(setq-default indent-tabs-mode nil)
```

* No trailing whitespace is allowed. Again, most editors have a way of removing trailing whitespace either manually (Emacs: `M-x delete-trailing-whitespace`) or automatically
```lisp
(add-hook 'c-mode-hook
  (lambda () (add-to-list 'write-file-functions 'delete-trailing-whitespace)))
```

* Every file should end with a single newline.  That is, in the output of `git diff`, you should not see:
```
\ No newline at end of file
```


## Specific conventions

* One space after commas in function parameter lists:
```C++
void foo(int bar, float baz, char bob);
```

* No space *after* the opening parenthesis in function prototypes. One or more spaces *before* the parenthesis is OK
```C++
void foo(int bar, float baz, char bob); // OK
void foo (int bar, float baz, char bob); // OK
void foo( int bar, float baz, char bob ); // NO!
```

* Indent streaming print statements (if necessary, multiple `<<` operators on a single, short line is also OK) on the stream injection (`<<`) operator:
```C++
oss << std::fixed
    << std::setprecision(4)
    << std::setw(tot_time_col_width)
    << std::left
    << summed_total_time;
```

* Leave one space on either side of the `*` or `&` character in pointer and reference declarations, respectively.  Do *not* leave a space when dereferencing or taking the address of a variable.
```C++
unsigned int x = 42;
unsigned int * px = &x;
unsigned int & rx = *px;
```

* One line per function parameter, indent to beginning of parameter on previous line.
```C++
void foo (const std::vector<unsigned int> & vec,
          const std::set<unsigned int> & set);
```