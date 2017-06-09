Branch: [basic_skeleton](https://github.com/ThomasWeinert/php-extension-sample/tree/basic_skeleton)

The basic skeleton of a PHP extension consists of several files.

## Build configuration

* config.m4 - Makefile, build configuration for Unix style systems 
* config.w32 - build configuration for Windows

## Source

* php_sample.h - C header file
* sample.c - source code

PHP suggests using a header file `php_yourextension.h` and a source file `yourextension.c`. Of course, additional files for larger extensions are also possible.

