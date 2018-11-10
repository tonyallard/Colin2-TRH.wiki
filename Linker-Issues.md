This page will document issues encountered when linking the {colin,popf}-trh executable.

## yyFlexLexer

`../VALfiles/parsing/libParsePDDL.a(pddl+.o):(.rodata._ZTV11yyFlexLexer[vtable for yyFlexLexer]+0x50): undefined reference to 'yyFlexLexer::yywrap()'`

There is a utility in the src/VALFiles/parsing directory called fixyywrap. Run it twice giving 2 arguments, each that point to the directory just mentioned.

i.e. `./fixyywrap . .`

Don't forget to clean before you build.

If this does not work. Open the file pddl+.lex. find the line that reads `%option case-insensitive` and underneath that line put `%option noyywrap`. Again, don't forget to clean before you build.

## Linking OSI COIN-OR Libraries

On some systems (e.g. Ubuntu 14.04), cmake can have trouble finding all of the libraries associated with COIN-OR. Typically you will see something like this:
```
 user@ubuntu:~/path/to/popf-trh$ ./build
 -- Could NOT find Doxygen (missing:  DOXYGEN_EXECUTABLE) 
 -- Could NOT find Cgl (missing:  CGL_INCLUDES CGL_LIBRARIES) 
 -- Could NOT find OSI (missing:  OSI_INCLUDES) 
 CMake Error: The following variables are used in this project, but they are set to NOTFOUND.
 Please set them or make sure they are set and tested correctly in the CMake files:
 CGL_LIBRARIES (ADVANCED)
     linked by target "popf2-clp" in directory /home/user/path/to/popf-trh/src/popf2
     linked by target "popf2-clp-stochastic" in directory /home/user/path/to/popf-trh/src/popf2
     linked by target "popf3-clp" in directory /home/user/path/to/popf-trh/src/popf2

 -- Configuring incomplete, errors occurred!
 See also "/home/user/path/to/popf-trh/compile/CMakeFiles/CMakeOutput.log".
 make: *** No rule to make target 'popf3-clp'.  Stop.
```

Here we are missing two libraries; CGL_LIBRARIES, and OSI_INCLUDES. The fix for each is separate. 

For CGL_LIBRARIES, make sure you have the coinor-libcgl-dev package installed. For OSI_Includes at the terminal run the following:

`user@ubuntu$ locate -i *osi*.h | grep coin`

From there you should find the OSI Config header file. In my case it was called OsiConfig.h. Head to:
/home/user/path/to/popf-trh/src/cmake/modules/FindOSI.cmake
and ensure it references this file instead of the default; which in my case was osi_config.h.
