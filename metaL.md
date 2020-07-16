# `meta`programming `L`anguage

`metaL` provides a portable layer over Python or any other object-oriented language having the goal of high-level programming abstractions, metaprogramming in a wide with code generation, and software transformation approach (including legacy raking for obsoleted software or language stacks).

`metaL` is not a programming language in a text form, its native form in the [[object graph]], so it does not need any syntax parser, or storing programs in files. The primary storage for metaL programs is the RAM, which can be *optionally* backed by any key/value storage or RDBMS.

*Parser not needed, there is no syntax*, as you should construct and manipulate `metaL` structures using any other programming language you feel handy and friendly for your own.

On the other side, Python syntax requires a lot of additional input, for example, you must create every object obviously, including [[primitives|Primitive]] and [[operators|Operator]]. So, to make life a bit easier, `metaL` includes **optional [[parser]]** (see `parser.py`). Somebody ill will preach Lisp syntax, I myself prefer pythonic syntax which will be shown here. If you have a lot of fun with Java or C++ it's your turn to adapt the input format you want. You should be free from language syntax, and be able to create your own DSL as it will be helpful for you, or maybe adopt any existing language if you are forced to work with legacy code for example.

It is also interesting to avoid seventy years old teletype and work without source code in text files but directly with data structures in memory. All tooling fixed on teletypes, and forces use files with the `git` to store and share your projects, but it is fun to do a few side steps and see what happens.

We all have a habit to use text commands, so some DDL/DML will be usable in place of complex visual design interface, but not be deceived: syntax is not a language, **the language is its internal mechanics and programming paradigm**. The `metaL` was originally planned to be a tool for top-level software systems design, program analysis, and transformation, especially for legacy code. So, it shouldn't (and can't) to be used for some computing program design, but *must be used to generate the source code* of that program. `metaL` is not a compiler definitely, and not a general-purpose interpreter, it's more close to some knowledge database which can transform itself programmatically in an interactive dialog with a user. All these data is computable, so you can program in `metaL`, but the main goal is representing and transforming the knowledge about programming and software you want to develop or rake from the legacy codebase.

