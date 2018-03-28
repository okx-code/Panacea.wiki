When parsing a program, Panacea splits it into lines, each called a function.

The first line is executed from left to right, and other lines can be referenced with certain [tokens](https://github.com/okx-code/Panacea/wiki/Tokens).

Input is taken before a program is run. The inputs are cycled and copied into the stack if needed.

Panacea is a stack-based language.