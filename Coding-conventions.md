###  0 General:
* a) Symbolic names are preferred over coded values. Using of coded value without a comment is evil and should be refactored immediately.

`example: SUCCESS instead of 0x42` 
* b) Using of tabs is prefer to use of spaces, since tab width is adjustable
* c) Reusing of methods instead of writing down formulas is preferred
Rewriting formulas without a comment is evil and should be refactored immedia	tely
* d) C99-style comments are okay

`example: //this is a comment` 
* e) Use of comments [\[1\]](https://www.kernel.org/doc/Documentation/CodingStyle)

> Comments are good, but there is also a danger of over-commenting.  NEVER
> try to explain HOW your code works in a comment: it's much better to
> write the code so that the _working_ is obvious, and it's a waste of
> time to explain badly written code.

> Generally, you want your comments to tell WHAT your code does, not HOW.
> Also, try to avoid putting comments inside a function body: if the
> function is so complex that you need to separately comment parts of it,
> you should probably go back to chapter 6 for a while.  You can make
> small comments to note or warn about something particularly clever (or
> ugly), but try to avoid excess.  Instead, put the comments at the head
> of the function, telling people what it does, and possibly WHY it does
> it.

### 1 Packages:
* a) "Package" = organizational element to aggregate methods, types, constants.
* b) Package are camelCased, lowercase and in singular formal

`examples: securityLayer, encoder, linkedList`
* c) Pseudo-Packages can be used for consolidation reasons (e.g. enclose dozens built-in types)
Pseudo-Pagages' name should be using plural to focus on the consolidation aspect

`examples: builtinDatatypes to aggregate all the possible calculateSize functions`	

### 2 Source file organization:
* a) every file starts with a prefix UA_ followed by the package name
 
`examples UA_encoder.c, UA_securityLayer.c, UA_builtinDatatypes.c`
*b) source files are located in the /src folder
* c) source files can be further aggreagated on the file-system level
```
	examples: /src/.
                  UA_encoder.c
                  ...
                 /misc/.
                       UA_linkedList.c
                       UA_indexedList.c 
                 /net/.
                       UA_tcp.c
                  ...
```
	NOTE: file-system organization *is not* reflected in the source code

* d) builtin datatypes do not have a package name

`examples: UA_Int32, UA_Int64`

### 3 Header files
* a) Header files are stored in the /include folder and have the same name as .c files
* b) /include folder is flat /src folder e.g. it does not contain /misc and /net subdirectories
* c) for convenience UA_config.h containing all shared includes is provided that should be *always included first* from .c files
* d) for convenience UA_abbr.h is provided (c.f. Abbreviations)

### 4 Methods and instances
* a) methods and instances are prefixed with UA_packageName
* b) methods and instances are camelCased starting with *lower* case

	`example: UA_encoder_encode`
	`example: UA_Int32_calculateSize`

* c) using const in method definition is welcomed to indicate in- and out- variables
* d) In- variables should be always *in front* of the out- variables

### 5 Abbreviations
* a) In order to reduce line-length abbrevitions can be used for frequently-used functions
* b) Abbreviations are contained in /include/UA_abbr.h and open an own naming space (yes, we use pre-compiler)
* c) Abbreviations are always capitalized (c.f. 7)

	`examples: SL_SEND for UA_securityLayer_send`
	`examples: INT32_SIZE for UA_Int32_calculateSize`

### 6 Types
* a) types are prefixed with UA_packageName
* b) types are CamelCased starting with *upper* case

	`examples: UA_encoder_EncoderStruct`

* c) builtin datatypes do not have package name
	
	`example: UA_Int32, UA_Int64`

### 7 Constants, enums, defines
* a) are all CAPITAL
* b) should be defined in a matching package's .h file
* c) desired to be prefixed and clearly destinguaishable
* d) Enums are preferred when defining several related constants.
* e) List of available pre-compiler switches is available [here](Precompiler switches)

### 8 Variable naming
* a) camelCase starting with lower case
* b) local variables are not required to be descriptive e.g. "i" for loop iterator or "tmp" for a temporary value are sufficient
* c) gloabal variables (e.g. function parameter) are required to be descreptive
* d) Hints about variable type - Hungarian notation
    * Should *not* be used by default, since the notation is not common in the Linux development community

    * Can be used for *really tricky* code parts where it may help the reader to understand the code
	if doing so, please restrict Hungarian notation to the following conventions
        * pVar for a pointer

IMPORTANT: keep the notation consistent at least in the function
	
### 9 Tests
* a) tests are contained in /tests dir and start with check_ prefix followed by a package name (corresponding .c file)

	`example: check_encoder.c, check_securityLayer.c`

* b) check_main.c file is used to aggregate test cases that are executed

### Still unsure?
If in trouble, follow the Linux kernel guide [\[1\]](https://www.kernel.org/doc/Documentation/CodingStyle) or start an issue.