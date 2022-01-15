Welcome to the haskell-wikibook wiki!

# Functor

```
class Functor f where
    fmap :: (a -> b) -> f a -> f b
```

Laws:

```
fmap id = id
fmap (g . f) = fmap g . fmap f
```

