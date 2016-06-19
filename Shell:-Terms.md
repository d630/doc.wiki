As words and operators are parsed, the shell builds commands, of which there are three basic types: simple-commands, compound-commands and function definitions. Sequences of them are called pipelines and lists. A pipeline is already a fully formulated shell instruction; so, a shell script must include at least one pipeline.

Generally, a list can be seen as a set of any shell commands.

## Pipelines

A pipeline is a sequence of one or more commands beeing separated by one of the control operators `|` or `|&`. That is, a pipeline is either a single command, or a sequence of two or more single commands, in which the standard output of each single command but the last is connected via an anonymous unix-pipe to the standard input of the following single command.

Note, that `pipeline` is only a grammatic term, and that a shell pipeline needs no instructions for inter-process-communication. A pipeline without pipe symbol can be called `single-staged`, and a pipeline with unix-pipe symbol `multi-staged`. You may associate the grammatic term with the [internal shell pipeline](http://aosabook.org/en/bash.html) (the way of processing data input and turning it into an executable command).

The UNIX Shell by Steve Bourne (aka Bourne shell) describes a multi-stage pipeline as `filter`, always when a command in the pipeline reads its input, transforms it some way and prints the result as output.

## Lists

Since an AND-OR list (or sublist) is a single pipeline or a sequence of two or more pipelines separated by the control operators `&&` or `||`, a list is a sequence of one or more sublists separated by one of the control operators `;` or `&`. A compound-list is equivalent to a sequence of lists, separated by `newline` characters, that can be preceded or followed by any number of `newline` characters.

In detail, you can use the following terms:

* asynchronous-list: a pipeline, that is terminated by the control operator `&`
* sequential-list: a pipeline, that is separated by `;`
* and-list: a pipeline, that is separated by `&&`
* or-list: a pipeline, that  is separated by `||`

## Commands

### Simple Commands

When a line is beeing read and the first word of the line or the first word after a control operator is not a reserved word, then the shell treats it as simple-command. A simple-command is a sequence of variable/parameter assignments or a sequence of blank-separated words with optional input/output redirections, which may be preceded by a sequence of variable/parameter assignments. Variable/Parameter assignments come before any command words. The first command word may be a shell built-in command, a user-defined function or an external command.

### Compound Commands

In order to perform control flow for simple-commands, one can create more complex commands by combining simple-commands with control operators and/or reserved words. Always when a command has a unquoted reserved word or control operator at the beginning and a corresponding reserved word or operator at the end, then the command is a compound-command. It may not be preceded by variable/parameter assignments or redirections; redirections can be put on the same line as the ending line of the compound-command.

### Function Definitions

Functions are internally stored objects with user-defined names, which are used as simple-commands to call compound-commands with new sets of positional paramters. A function is defined with the executable statement "function definition command".