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

Note that:

`f <$> ma` is equivalent to `liftA f ma`

`f <$> ma <*> mb` is equivalent to `liftA2 f ma mb`

`f <$> ma <*> mb <*> mc` is equivalent to `liftA3 f ma mb mc`


