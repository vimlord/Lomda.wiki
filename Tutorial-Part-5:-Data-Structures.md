For the purpose of storage, Lomda allows for the creation of lists. Creation and access operate very similarly to in Python:

```
> [1,2,3]
[1, 2, 3]
> let x = [1,2,3,4,5]; x[3]
4
> [0,1,2,3,4][1:3]
[1, 2]
```

To insert into a list, one can use the insert or removal syntax:

```
> let x = [0,2,3]; insert 1 into x at 1; x
[0, 1, 2, 3]
> let x = [0,1,1,2]; remove 2 from x; x
[0, 1, 2]
```

Finally, we can iterate over a list using a for loop. We can do this like so:
```
source.lom
==========
let sum = lambda(x) {
    let s = 0;
    for i in x
        s = s + i;
    s
};
sum([1,2,3])

Output
======
6
```

Lists can also be utilized as linear algebraic structures such as vectors and matrices. Some examples:

```
> [1, 2] + [3, 4]
[4, 6]
> [[1, 2], [-1, 3]] * [[1], [2]]
[[5], [5]]
```

Lomda also supports the ability to construct dictionaries. These serve as a mapping from strings to values. We can define dictionaries like so:

```
> let D = {x : 1, y : 2}; D
{x : 1, y : 2}
> let A = {x : 123, y : "abc"}; A["x"]
123
> let X = {t : true, f : false}; X.t
true
```

They can be given any number of initial values (including zero), and can be given new values dynamically:

```
> let A = {}; A["x"] = 42; A
{x : 42}
```

We can also define tuples in the language, which store exactly two values. We can define a tuple like so:

```
> let T = (1, 2); T
(1, 2)
> (1, 2)[0]
1
> (false, true)[1]
true
>let T = (1, 2); T[1] = 7; T
(1, 7)
```
