#### Description

##### General

* Use four spaces per indentation level (aka soft tabs). No hard tabs.

```sh
some_func ()
{
    foo
};
```

* Terminate commands with an appended `;` (aka semicolon; used as control operator), if possible. Exeptions:
    * Don't use it on the last line of a script;
    * not on the last line of the list in a group command, which can also be the body of a function;
    * not on the last line of a clause-list in a case command.

```sh
foo;

{
    foo
};
```

* Write simple commands, the conditional compound command `[[`, pipelines and array compound assignments on one line.

```sh
echo 'foobar';

echo 'foo';
echo 'bar';

echo 'foo' 'bar';

[[ -p foo || -f foo || -d foo || -S foo || -L foo || -b foo ]];

foo | bar | FOO | BAR;

array=(1 2 3 4 5 6 7 8 9 10);

assoc_array=([0]=1 [1]=2 [2]=3 [3]=4 [4]=5 [5]=6 [6]=7 [7]=8 [8]=9 [9]=10);
```

* Separate the reserved word `!` (logical negation operator) with spaces.

```sh
! foo;

if ! foo; then
    bar;
fi;
```

##### Control Operators

* Use one space before the `&` (aka. ampersand) control operator:

```sh
foo &
```

* Use one space around the following control operators in command lists (See also x y):
    * `||` (logical OR);
    * `&&` (logical AND);
    * `|` (pipe).

```sh
foo || bar;

foo && bar;
```

##### Compound Commands

* Use one space after the first and one space before the last round brace in in the compound command `(list)`.

```sh
( foo );

( foo;
bar );
```

* Write the reserved words `{` and `}` (aka curly braces) in the group command `{ list; }` not on the same line as its `list`.

```sh
{
    foo
};


{
    foo;
    bar
};
```

* Indent the normal for-loop and the select compound command in an Allman style.

```sh
for p in "$@";
do
    echo "$p";
    echo "${!p} is: ${p}";
done;

for n in 1 2 3;
do
    echo "$n";
done;

select s in 3 2 1;
do
    echo "$s";
done;
```

* Write the C-like for-loop as the normal for-loop, but omit the semicolon after the expression list on the first line.

```sh
for ((i=0; i < 9; i++))
do
    echo "$i";
done;
```

* Within a case statement, indent the pattern list and the clause terminators `;;`, `;&` and `;;&` one level lower than the reserved words `case` and `esac`. Use spaces around the pattern separator `|`. Indent `list` two levels lower than `case`; terminate the last clause with `;;`.

```sh
case foo in
    f)
        :
    ;;&
    o)
        :
    ;;
    *)
        false
    ;;
esac;

case foo in
    f | x | f)
        :
    ;&
    o)
        echo "foo"
    ;;
    *)
        false
    ;;
esac;

case foo in
    f)
        :;
        false
    ;;
    o)
        :;
        false
    ;;
    *)
        false
    ;;
esac;
```

* Use a kind of K&R indentation style in the if-statement, the while-loop and the until-loop.

```sh
if foo;
foo; then
    :;
else
    if bar; then
        :;
    else
        false;
    fi;
fi;

while read -r; do
    echo "$REPLY";
    foo;
done < FILE;

until foo;
foo;
foo; do
    bar;
done;
```

##### Functions

* Use the compound command `group command` as body for functions, even though `list` is just another group command like `[[ -f "$1" ]]`. Place the curly braces on their own lines. Nested/Collapsed functions are definied with the reserved word `function`. In any case, use the (optional) parentheses `()` and separate them with a space.

```sh
__func ()
{
    function foo ()
    {
        [[ -f "$1" ]]
    };

    function bar ()
    {
        echo "$1" >&2
    }
}
```

##### Redirection

* In all redirection operations, except here documents and the forms `[n]<&word`, `[n]>&word`, `[n]<&digit-` and `[n]>&digit-`, surround the redirection operator with one space.

```sh
cat < word;
echo > word;
echo >| word;
echo >> word;
```

##### Conditional Expressions in `[[`

* Use one space around the following conditional operators:

    * `||` (logical OR);
    * `&&` (logical AND);
    * `!` (logical negation);
    * `(` and `)` (grouping)

##### Variable assignments

* Don't use spaces before/after the round brackets in individual or compound assignments of one-dimensional indexed and associative array variables.

```sh
array=(x y z);

assoc=([x]=X [y]=Y [Z]=Z);
```

##### Syntactic sugar and salt

* Bash appends the `;` after commands/statements (for exceptions see above).

* `for i;` becomes `for i in "$@";`

* `foo |& bar;` becomes `foo 2>&1 | bar;`

* `echo >& /dev/null;` becomes `echo &> /dev/null;`

* `echo 1> /dev/null;` becomes `echo > /dev/null;`

* `cat 0<&3;` becomes `cat <&3;`

* `function func` becomes `function func ()`

* If you define a function with explicit redirection and without group command, Bash will rewrite it like this:

```sh
function foo ()
[[ -f "$1" ]] 2> /dev/null;

function foo ()
{
    [[ -f "$1" ]] 2> /dev/null
};
```

##### Things you can't describe

* How to use the ignore character `#` in comments.

* How to use empty lines for separating code blocks.

* Command and process substitutions, which are both executed in subshells, will be written as given. Of course, `command` must be written/formatted like normal code, but you can't describe, how to use their outer expression parts.

```sh
echo $(
    # comment
    if
    foo
    then
    bar
    # comment
                );

exec 5<&0 < <(
    # comment
    foo ||
    bar
    # comment);
```

* Like CS and PS, the layout of arithmetic contexts is indefinite. At least, this affects: the C-like for-loop, array indexing, the arithmetic evaluation command `((` and arithmetic expansions via `$(())`. The sole exception seems to be `expr1` in the list of the for-loop: preceding blanks (space and tab characters) in it will be removed.

```sh
echo $((
            # comment
            # comment
            1 + 1
            + 1

            # comment
    ));

array[       0]=foo;

for ((   	i=0 ; i < 10          ; i++))
do
    if (( i %           2          ==      0 )); then
        echo foo "$i";
    else
        echo fooElse "$i";
        echo bar "$i";
    fi;
done;
```

#### Discussion