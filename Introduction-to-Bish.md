## Introduction

(Note: under construction).

This document introduces **bish**, a new lightweight language designed to bring shell scripting into the 21st century. Bish aims to offer familiar and lightweight syntax to allow programmers to quickly get their shell scripts up and running. For portability, bish compiles to bash, which is available on most modern Linux based systems. Additional targets (such as sh, available on even more systems than bash) are planned for the future.

Many people who have written moderate to complex bash scripts will tell you how frustrating it can be to deal with the many idiosyncrasies of bash. As a concrete example, bash functions do not allow for named arguments, which can discourage programmers from encapsulating common pieces of code into separate functions. Simple tasks such as evaluating expressions in bash are made more complicated by necessitating remembering whether to use `[[ ... ]]` or `(( ... ))` or `[ ... ]` or `-eq` versus `==`. The list goes on. Bish offers a familiar and comfortable syntax to express these operations, allowing programmers to rely on the bish compiler to deal with the specifics.

The rest of this document will introduce new users to the bish syntax and lay out a roadmap for future development of bish. The specifics of the language are detailed in the (forthcoming) [language reference](LanguageRef).

## Diving In

First, grab the bish code and build with `make`. There are no dependencies other than the C++ standard library, so bish should compile on a very wide variety of systems. If you run into build problems, please let me know!

To run a bish program, simply use the bish binary:

`$ ./bish -r script.bish`

This will compile `script.bish` into bash, and run the resulting bash script directly. To compile and run separately, omit the `-r` flag:

`$ ./bish script.bish > script.bash`

This will allow you to deploy and execute `script.bash` as a normal bash script.