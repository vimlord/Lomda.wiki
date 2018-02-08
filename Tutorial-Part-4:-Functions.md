Functions in Lomda are designed with the ability to be recursive depending on the definition context. One can define a function as an inline lambda or as a function in a let expression. The difference between the two is that a function is given recursive properties on definition. Consider the following:

```
> lambda (x) x
λx.x | {}
```

The notation that is outputted is designed to reflect the connection between the language and the lambda calculus. We can see that the lambda has a set of arguments (only 'x'), a body (compute 'x'), and a set of variables that can be accessed from the lambda's scope (its "environment"). However, we can also define lambdas that take multiple arguments:

```
> lambda (x, y) x + y 
λx,y.x + y | {}
```

We can also define a lambda with a multiple line body:
```
> lambda (x) { let y = x + 1; x * y }
λx.let y = x + 1; x * y | {}
```

If one does not wish to write out the 'lambda' keyword, we can also use an abbreviated syntax. Consider the following identical lambdas:

```
> lambda (x, y) x + y
> (x, y) -> x + y
```

While the second version is clearly smaller, one may wish to use the keyword syntax to make it clear that a lambda is in use. Hence, the keyword syntax will be used throughout the wiki.

Should we wish to define a function, we can make use of a let to do this:

```
> let f = lambda (x) x; f
λx.x | {}
> let inc = lambda (x) x+1; inc(2)
3
```

Notice that we can call the lambda by the given name instead of by the raw lambda. This allows us to define repeated values more quickly and pass them around.

It it very useful to have a notion of recursion available. The syntax for defining recursive functions is as follows:

```
> let fib(x) = if x < 2 then x else fib(x-1) + fib(x-2); fib(5)
5
> let f(x) = x, g = lambda (x) 2*x; f
λx.x | {g := λ, f := λ}
```

Notice that in this example, there exist a larger number of variables that are visible to the lambdas. Hence, we can define a recursive function such as the Fibonacci function. Furthermore, we could define mutually recursive functions that call one another if we so wish.

If one wishes to do so (for some horrible reason), one can also use the lambda symbol in place of "lambda". This would be for the purpose of brevity or notation, but otherwise serves little purpose. Hence, the following are equivalent:

```
> lambda (x) x
> λ(x) x
```