Lomda provides the ability to utilize certain higher order functions. One of these is maps, which can be used to convert lists. Consider the following example:

```
source.lom
==========
let L = [1, 2, 3];
let square = lambda (x) x*x;
map square over L

Output
======
[1, 4, 9]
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

Although they are not technically a higher-order function, thunks are special expressions that do not evaluate until they are needed. Thunking is the basis of so-called "lazy evaluation", in which unnecessary values are not computed until they become necessary. This is ordinarily implicitly handled, but in Lomda, it is done explicitly. Consider the following example:

```
> let f(x) = f(x); let x = f(2); true
...
```

In this case, the program will infinitely loop until it inevitably encounters a stack overflow. It is also clear that this infinite calculation serves no purpose in the final evaluation of the expression. Hence, we do not need to compute it. If we are not sure of whether or not an expression is necessary, we can choose to thunk it:

```
> let f(x) = f(x); let x = thunk { f(2) }; true
true
```

Now, x will be defined as a thunk, which will never be evaluated. In this specific example, the true answer would be to eliminate the definition of x. However, it may be the case in practice that the infinite call is a necessary component. Furthermore, it could have intentional side effects that are vital to the program. Hence, 'thunk' should be used with care.

One potential appication of 'thunk' would be in deep recursive functions. Consider Ackermann's function:

```
> let A(x, y) = {if x is 0 then y+1 else if y is 0 then A(x-1, 1) else A(x-1, A(x, y-1))}; A(5, 5)
stack overflow
```

If a thunk is used in place, the stack depth is limited to no more than a few frames:

```
> let A(x, y) = thunk {if x is 0 then y+1 else if y is 0 then A(x-1, 1) else A(x-1, A(x, y-1))}; A(5, 5)
...
```
