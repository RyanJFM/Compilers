## The compiler tool chain

toolchain : *compiler* is one component in the tool chain that creates executables from the source code

![tool chain](media/compiler_toolchain.png)

**preprocessor** : code > source code
> prepares the source code, in C and C++ its collection eveything that starts with '#' 
- \#include : causes the preprocessor to open the 'named' file and insert the content of it to the source code
- \#define : causes the preprocessor to substitute a value whenever a macro name is encountered

**compiler** : source code > assemnly
> consumes the output of the preprocessor 'source code'
- scans & parses the source code
- type checking
- semantic routines
- optimizes the code 

**assembler** : assembly > object code
> object code is 'almost executable' code, raw machine langage instructions needed by the CPU

**linker** :  assembly code > executable program
> combines 'object & library files'
- selects final memory locations
- 'links' code data from addresses

[learn more on compiler](./compiler_introduction.md)
