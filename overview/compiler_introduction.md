# Compiler

## Stages within a compiler

![tool chain](../media/compiler_stages.png)

*stages of the UNIX compiler*

**scanner** : source code > tokens
> Groups together individual characters to make 'Tokens'

**parser** : tokens > abstract syntax tree (AST)
> Consumes tokens and groups them together to make a AST 'much like grammar in English'
- remebers where in the source file construct appeared
- able to generate targetted error messages because of that

**semantic routines** : AST > Intermediate Representation (IR)
> Derived 'addtional meaning..'
ex:-
    we can determine x + 10 is a float by observing the type of x from a 
    eariler declaration

**optimizers** : IR format > optimized IR format
> makes the program more smaller faster & efficient

**code generator** : Optimized IR > Assembly
performs 
- register allocation : effectiely manage limited hardware registers
- instruction selection & sequencing : assembly instructions in the most efficient forms

[An example of how the compiler works](./compilation_example.md)




