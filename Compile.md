PHP includes tools to make the compiling process easier. Let's focus on Linux for a moment you can read about build PHP and extension on the [PHP QA page](https://wiki.php.net/internals/windows/stepbystepbuild).

## phpize

`phpize` is a command line tool that makes it a lot easier to compile extensions. Switch into you extension directory and call `phpize`. It will initialize the needed files including a test runner.

## ./configure

The standard configure command. The exact call depends on your makefile.

## make

`make` compiles the configured build. The library file will be stored in the `modules` subdirectory.

## make test

`make test` compiles the configured build if needed and [[runs the tests|tests]].

## sudo make install

`make install` will copy the extension into the extension directory of you PHP installation. Typically your user account will not have write access to this directory.

## phpize --clean

`phpize --clean` Removes build artifacts, cached data, ... from the extension directory. 