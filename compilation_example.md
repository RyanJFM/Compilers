# Example for compilation

let's convert this into Assembly 

``` C
    height = (width+56) * factor(foo);
```

1. **scanner** : reads the source code character by character identify boundaries between symbols and emit a series of **tokens** each token is a small *data structure* that describes contents of the symbol

![tokens](media/tokens.png)

at this stage *factor* and *foo* are known as identifiers even tho one if a function and the other is a variable, 
in the same sense we do not know the type of *width*
in same sense *+* can be integer additon, floating additon, string concatination or somthin esle..

2. **parser** : the parser sees wether the *tokens* matches the *grammar* of the language

*if our language uses the following grammar, each line of grammar is called a rule*

![tokens](media/grammar.png)

##### Explaining the grammar
----------------------------
- rules (1 to 3) shows expressions can be formed by joining two *expressions* wiith operators
- rule 4 describes a function call
- rule 5 describes the use of paratheses
- rule 6 and 7 shows *identifiers* & *integers* are atomic expressions

##### How the parser does it's work
----------------------------
1. the parser looks for sequences of tokens that can be replaced by the left side rule of our grammar
2. each time a rule is applied the parser creates a node in the tree 
3. connects *sub* expressions to the absrtact syntax tree (AST) 
4. AST shows the structural relationship between between each symbol
    > addition is performed on *width* and *56*
    > function call is applied to *function* and *foo*
with this AST data structre in place we are ready to analyze the meaning of the programe

3. **semantic routines** : Traverse the AST and derive *addtional* meaning

**typechecking** : type of each experssion is determined & checks for consistency with the rest of the program
**generate intermediate code** : 
    1. does *post order traversal* of the AST
    2. generates IR (Intermediate Representation) instruction for each node on the tree

#### Example of AST to IR instruction

![tokens](media/AST_to_IR.png)


**optimizer** : IR is the phase where most optimization happens

1. Dead code is removed
2. Common operations are combined
3. code is simplifed to consume fewer resources and run more quickly

**code generator** : converts the optimied IR to Assembly

![tokens](media/final_assembly.png)

[Activities](./activity1.md)






