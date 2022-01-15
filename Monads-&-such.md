# Functor

```haskell
class Functor f where
    fmap :: (a -> b) -> f a -> f b
```

Laws:

```
fmap id = id
fmap (g . f) = fmap g . fmap f
```

# Applicative functor

# Monad

```
class Applicative m => Monad m where
    return :: a -> m a
    (>>=)  :: m a -> (a -> m b) -> m b  -- Bind

    (>>)   :: m a -> m b -> m b         -- Then
    fail   :: String -> m a
```

Then:
```
m >> n = m >>= \_ -> n
```
