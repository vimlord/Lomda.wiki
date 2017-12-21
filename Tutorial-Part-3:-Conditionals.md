Lomda allows for boolean conditionals and branching using any of the C-style operators (==, !=, >, etc.), as well as some pythonic operators (is, equals, not, etc.). Some examples include:

```
> 6 >= 2
true
> true and not false
true
> true is not true
false
> 6 is 6
true
```

We can also perform branching operations using if statements:

```
> if 6 is 7 then 1 else 0
0
> if true is not false and 7 < 13 then 17 else 3
17
```

Furthermore, we can create while loops that continue to evaluate until the loop condition evaluates to false:

```
source.lom
==========
let x = 2,
    y = 0;
while x > 0 {
    y = x + y;
    x = x - 1
};
y

Output
======
3
```
