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
```haskell
class Functor f => Applicative f where
```

# Monad

```haskell
class Applicative m => Monad m where
    return :: a -> m a
    (>>=)  :: m a -> (a -> m b) -> m b  -- Bind

    (>>)   :: m a -> m b -> m b         -- Then
    fail   :: String -> m a
```

Then:
```haskell
m >> n = m >>= \_ -> n
```
