Emulates an _if else_ block. This stage is _abstract_, and therefore, you must provide an implementation for the required methods. More specifically in this case, you must provide an implementation for the following method:

```C#
protected abstract bool Condition();
```

The result of _Condition()_ determines whether the stages defined on the _if_ or the _else_ block are executed. 