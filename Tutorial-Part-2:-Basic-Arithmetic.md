Performing simple mathematical operations can be done exactly as one would expect.
```
> 1 + 2
3
> 3 * 5
15
> 3 * 4 - 7
5
```

One can also define and use variables in expressions. In order to use variables, one must declare them:

```
> let x = 2; x + 3 
5
```

Notice the presence of a single semicolon. In Lomda, programs do not consist of semicolon-terminated statements, but are instead built from semicolon-separated statements.

In Lomda, we can define multiple variables on different lines or on the same line. Thus, the following are identical programs:
```
> let x = 2; let y = 3; x + y 
> let x = 2, y = 3; x + y 
```