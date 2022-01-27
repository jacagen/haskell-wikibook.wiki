```haskell
f <$> ma <*> mb
```

Where as a reminder:

```haskell
(<$>) :: (a -> b) -> ma -> mb
(<*>) :: m (a -> b) -> ma -> mb
```

This more or less applies the bare function `f` to the applicative functor parameters `ma` and `mb`.

Similarly:

```haskell
f <$> ma <*> mb <*> mc <*> md <*> ...
```

... applies `f` to the parameters `ma`, `mb`, `mc`, _etc._