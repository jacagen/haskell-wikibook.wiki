```haskell
f <$> a <*> b
```

Where as a reminder:

```haskell
(<$>) :: (a -> b) -> ma -> mb
(<*>) :: m (a -> b) -> ma -> mb
```