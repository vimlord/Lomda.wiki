Lomda provides the ability to utilize certain higher order functions. One of these is maps, which can be used to convert lists. Consider the following example:

```
source.lom
==========
let L = [1, 2, 3];
let square = lambda (x) x*x;
map L into square

Output
======
[1, 4, 9
```

Here, we can see the use of a map to convert a list of integers into the squares of the original list.

Folds are another higher order function that can be used. A fold is a function that is used to calculate over the set of lists. Consider the following example:

```
> fold [1, 2, 3] into lambda (x,y) x+y from 0
6
```

As we can see, this use of a fold computed the sum of the given list of numbers; 1 + 2 + 3 = 6. It is important to note that the current value is stored in y, while the accumulated value is given as x. The use of the variables is illustrated as follows:

```
> fold [1, 2, 3] into lambda (x, y) x from 0
0
> fold [1, 2, 3] into lambda (x, y) y from 0
3
```

In the first line, passing x simply carries the original accumulator value through the expression, resulting in zero. On the second line, the use of y passes the last seen value in the list, resulting in the last element of the list being returned.
