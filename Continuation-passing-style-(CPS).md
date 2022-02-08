```haskell
(a -> r) -> r
```

`(a -> r) -> r` is the _suspended computation_.  It takes a function as an argument, and returns a result.

`(a -> r)` is the _continuation_.  It specifies how the computation will be brought to a conclusion.

For example, the function call expression `($ 2) (4 *)`:

```haskell
($ 2)                       (4 *)

-- suspended computation    continuation
-- (a -> r) -> r            a -> r
```

`flip ($)` converts any value into a suspended computation. Passing `id` into it as its continuation gives the original value.