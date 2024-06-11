# BBScript 2

BBScript 2 is a more powerful version of BBScript with major changes to the syntax that it is not compatible. Variables between the two versions are shared, but syntax are separate and the usage of BBScript 2 requires a version declaration in the bbcode.

## Usage

To use BBScript 2, make sure you follow the standard [syntax](#syntax). The site will attempt to determine which version the script is based on the syntax. Or you can explicitly declare the version number `version=2` in the script tag options.

```bbcode
[script class=className on=event version=2]
(print "hello world")
[script]
```

## Syntax

Similar to BBScript 1, BBScript 2 follows an operator first syntax, more often called Polish Notation. This means the operator/function name comes first before the arguments. BBScript 2 **requires** that all commands be wrapped in parentheses `()`.

For example, adding together the numbers 1, 2, and 3 would be:

```bbscript
(+ 1 2 3)
```

Unlike BBScript 1, BBScript 2 does not require each command to be on a new line, and does not require exact whitespaces. As such, users are able to organize their scripts however they wish.

```bbscript
(print "hello world")
(setTimeout 5 (group
        (print "another print")
        (print "yet another!")
    ))
```

## Functions

BBScript 2 has a much more expanded set of operations and functions available as compared to BBScript 1. They are broadly categorized as:

- [Variables & Logic](./BBScript:-BBScript-1:-Variables-&-Logic.md)
- [Strings](./BBScript:-BBScript-1:-Strings.md)
- [DOM Manipulation](./BBScript:-BBScript-1:-DOM-Manipulation.md)
- [Arrays](./BBScript:-BBScript-1:-Arrays.md)
- [Math](./BBScript:-BBScript-1:-Math.md)
