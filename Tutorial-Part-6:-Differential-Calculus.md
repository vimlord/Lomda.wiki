One of the more powerful applications of Lomda is the built-in capability to differentiate programs. Using this, we can compute the derivative of a section of code, including functions. The syntax for differentiation uses the Leibniz notation. An annoying side effect of this is that 'd' is considered to be a keyword, and hence cannot be used as a variable name. The following are sample usages:

```
> d/dx 6
0
> let x = 2; d/dx x
1
> let x = 7; d/dx x*x
14
> d/dx lambda (x) x
λx.d/dx x | {}
```