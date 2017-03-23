## Description

### General

* Use four spaces per indentation level (aka soft tabs). No hard tabs.

```sh
some_func ()
{
    foo
};
```

* Terminate `pipelines` with the control operator `;` (no spaces) and treat them as `sequential-lists`, if possible. Exeptions:
    * Don't use it on the last line of a script;
    * not in the last `pipeline` of group commands (subshell; brace command), which can also be function bodies;
    * not in the last `pipeline` of a case item.

```sh
foo;

{
    foo
};
```

* Start all `lists` on their own lines. Continue commands in multi-stage `pipelines` on the same line as the preceding pipe symbol `|`.

```sh
echo 'foobar';

echo 'foo';
echo 'bar';

echo 'foo' 'bar';

foo | bar | FOO | BAR;

foo | {
    bar
} | FOO | BAR;

foo | ( bar;
bar ) | FOO | BAR;
```

* Separate the reserved word `!` (logical negation operator; aka Bang) in `pipelines` with spaces.

```sh
! foo;

if ! foo; then
    bar;
fi;
```

* Use one space before the `&` control operator.

```sh
foo &
```

* Use one space around the following control operators in command `lists` and `pipelines`, respectively:
    * `||` (logical OR);
    * `&&` (logical AND);
    * `|` (anonymous pipe).

```sh
foo || bar;

foo && bar;

foo | bar;
```

### Compound commands

* Separate the `compound-list` in the subshell compound command with spaces from its outer round brackets.

```sh
# ( compound-list );

( foo );

( foo;
bar );
```

* Write the reserved words Lbrace and Rbrace in the brace group command not on the same line as its `compound-list`.

```sh
# {
#     compound-list
# };

{
    foo
};


{
    foo;
    bar
};
```

* Indent the normal for-clause and the select compound command in an Allman style.

```sh
# [ for | select ] in wordlist;
# do_group;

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

* Write the C-like for-clause as the normal for-clause, but omit the semicolon after the expression list on the first line.

```sh
# for exprlist
# do_group;

for ((i=0; i < 9; i++))
do
    echo "$i";
done;
```

* In a case-clause, indent the pattern list and the clause terminators `;;`, `;&` and `;;&`. Use spaces around the pattern separator `|`. Indent the `compound-list` two levels lower than `case`; terminate the last clause-item with `;;`.

```sh
# case WORD in
#    pattern[ | pattern ... ])
#        compound-list
#    DSEMI
# esac;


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

* Use a kind of K&R indentation style in the if-clause, the while-clause and the until-clause.

```sh
# if compound-list; then
#     compound-list
# else
#     compound-list
# fi;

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

# [ while | until ]; compound-list; do_group;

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

* Write the test compound command on one line. Use one space around the following conditional operators in its conditional expression-list:

    * `||` (logical OR);
    * `&&` (logical AND);
    * `!` (logical negation);
    * `(` and `)` (grouping)

```sh
# [[ expr-list ]];

[[ -p foo || -f foo || -d foo || -S foo || -L foo || -b foo ]];
```

### Functions

* Use the brace group command as function body, even though the `compound-list` is just another compound command like `[[ -f "$1" ]]`. Place the curly braces on their own lines. Nested/Collapsed functions are definied with the reserved word `function`. In any case, use the (optional) parentheses `()` and separate them with a space.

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

### Redirections

* In all redirection operations, except here documents and the forms `[n]<&word`, `[n]>&word`, `[n]<&digit-` and `[n]>&digit-`, surround the redirection operator with one space.

```sh
cat < word;
echo > word;
echo >| word;
echo >> word;
```

### Variable assignments

* Don't use spaces before/after the round brackets in individual or compound assignments of one-dimensional indexed and associative array variables.

```sh
array=(1 2 3 4 5 6 7 8 9 10);

assoc_array=([0]=1 [1]=2 [2]=3 [3]=4 [4]=5 [5]=6 [6]=7 [7]=8 [8]=9 [9]=10);
```

### Syntactic sugar and salt

* Bash appends the `;` after `lists` (for exceptions see above).

* `for i;` becomes `for i in "$@";`

* `foo |& bar;` becomes `foo 2>&1 | bar;`

* Redirections will be put at the end: `>/dev/null 2>&1 echo;` becomes `echo
  >/dev/null 2>&1;`

* `echo >& /dev/null;` becomes `echo &> /dev/null;`

* `echo 1>& /dev/null;` becomes `echo &> /dev/null;`

* `echo 1> /dev/null;` becomes `echo > /dev/null;`

* `echo 1>> /dev/null;` becomes `echo >> /dev/null;`

* `echo >&3;` becomes `echo 1>&3;`

* `echo 1<> /dev/null;` becomes `echo <> /dev/null;`

* `echo 0< /dev/null;` becomes `echo < /dev/null;`

* `cat <&3;` becomes `cat 0<&3;`

* `exec 3<&-;` becomes `exec 3>&-;`

* `exec <&-;` becomes `exec 0>&-;`

* `exec >&-;` becomes `exec 1>&-;`

* `cat << IN` becomes `cat <<IN`

* `cat <<- IN` becomes `cat <<-IN`

* `elif` is translated into `if-else`

* `[[ foo ]]` becomes `[[ -n foo ]]`

* `[[ ! foo ]]` becomes `[[ ! -n foo ]]`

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

* for and cfor clauses with alternate body will be rewritten:

```sh
# cfor

for ((1; 1; 1)) {
    echo $i
}


for ((1 ; 1; 1))
do
    echo $i;
done

# for

for i in "$@"; {
    echo $i
}

for i in "$@";
do
    echo $i;
done
```

* `for ((;;))` becomes `for ((1; 1; 1))`

* case clauses are rewritten:

```sh
case foo in
('') :;;
(*) :;
esac

case foo in
    '')
        :
    ;;
    *)
        :
    ;;
esac
```

### Things you can't describe

* How to use the ignore character `#` in comments.

* How to use empty lines for separating code blocks.

* Command and process substitutions, which are both executed in subshells, will be written as given (no recursive parsing). Of course, `compound-list` must be written/formatted like normal code, but you can't describe, how to use their outer expression parts/symbols.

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
    # comment
    );
```

* Like CS and PS, the layout of arithmetic contexts is indefinite. At least, this affects: the C-like for-clause, array indexing, the arithmetic evaluation command `((` and arithmetic expansions via `$(())`. The sole exception seems to be `expr1` in the list of the for-clause: preceding blanks (space and tab characters) in it will be removed.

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

## Discussion
