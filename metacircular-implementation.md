# `metaL` metacircular implementation

https://en.wikipedia.org/wiki/Meta-circular_evaluator

**meta-circular evaluator** (MCE) or **meta-circular interpreter** (MCI) is an interpreter which implements each feature of the interpreted language using a similar facility of the same host language and using host interpreter as a runtime system. A **self-interpreter** is a meta-circular interpreter where its language is nearly identical to the host language; the two terms are often used synonymously.

So, **metacircular implementation** means the programming language implementation written in itself.

This method often used in compiler development with compiler bootstrap procedure, where a new version of a compiler compiles by a previous version, and then on new version. Bootstrap compiling also often used in the role of a test as compiler can be treated as a complex program which able to check all features of a language its implements.