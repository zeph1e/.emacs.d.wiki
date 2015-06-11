Welcome to the .emacs.d wiki!

## TODOs
  - autocomplete c headers
     - add cpp headers dynamically by using `$ gcc -xc++ -v -E`. this command doesn't return, so I need to get string from buffer & kill when I got the `End of search list` line.
     - add some package headers with `pkg-config --cflags modname`