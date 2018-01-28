In some cases, it may be quite cumbersome to put all of the source code into a single
source file. Hence, Lomda grants the ability to split up code into modules. Consider
the following example:

```
square.lom
==========
lambda (x) x * x

main.lom
========
import square;
square(4)

Output
======
16
```

In the example, the program defines square to be the result of evaluating the module `square` in `square.lom`. In the example, this is simply a lambda that multiplies a given value by itself. Then, the main program uses this value to evaluate the square of 4.

```
absurdlylongnameforamodule.lom
==============================
"Hello"

main.lom
========
import absurdlylongnameforamodule as hello;
print hello + " world"

Output
======
Hello world
```

In the second example, we see how we can given different names to our modules. Although the module's name is absurdly long, one does not need to use it in the program, since they can opt to use a different name instead.

We can also define a program that propagates a module. Consider the following:

```
> let import_mod = () -> { import module }; import_mod
λ.import module; module | {import_mod := λ}
```

Based on this, we can theoretically utilize functions to conditionally import a module.