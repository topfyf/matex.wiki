# Structure of a matex code

A matex code consists of lines of commands. The lines starting with character `#` are comments, which are ignored by the compiler. Each other line should be made up of a command and a parameter, with a space splitting them. For example,

```
DEF \A TO BE \mathbb{A}
```


The code above has command `DEF` and parameter `\A TO BE \mathbb{A}` (the spaces before and after command and parameter are ignored). Note that matex is not case-sensitive.

Such a line is called a **command line**. The first command line in a matex code must be a `VERSION` command, with parameter a positive integer, specifying the version of the matex code. The version should be no more than the primary version of the compiler. That is, matex2.x.x can compiler matex code with version 1 or 2, but not 3. Each update of the primary version means an enormous update of the matex code version, usually not compatible with the former version. Each update of the secondary version means adding some function to the current matex code version, which is downward compatible.

# MaTeX 1

Except the `VERSION` command, all other commands in matex1 are of 3 characters. This is the table of commands:

| command | target |
| - | - |
| `CMD %1 TO BE %2 (OF %3 (DEFAULT %4)) | `\newcommand{%1}([%3]([%4])){%2}` |
| `COM %1` | `% %1` |
| `DEF %1 TO BE %2` | `\def%1{%2}` |
| `END` | End the current loop |
| `ENV %1 PRE %2 POST %3 (OF %4 (DEFAULT %5))` | `\newenvironment{%1}([%3]([%4])){%2}{%3}` |
| `FOR %1 IN %2` | Create a variable named `%1` and let it iterate throughout characters in `%2` |
| `PAC %1 (OPTION %2)` | `\usepackage([%2]){%1}` |
| `RAW %1` | `%1` |
| `THM %1 (COUNTER %2) NAME %3 (UNDER %4) (STYLE %5)` | `(\theoremstyle{%5})\newtheorem{%1}([%2]){%3}([%4])` |

You may use a pair of `%` to enter python mode in any position of a parameter. The compiler will view the code between `%`s as a python expression and call `eval` function to calculate it. If the command is in a loop, then the iterated variable can be used in the expression. For example,

```
FOR x IN ABCDEF
DEF \%x% TO BE \mathbb{%x%}
END FOR
```

will generate the latex code

```latex
\def\A{\mathbb{A}}
\def\B{\mathbb{B}}
\def\C{\mathbb{C}}
\def\D{\mathbb{D}}
\def\E{\mathbb{E}}
\def\F{\mathbb{F}}
```