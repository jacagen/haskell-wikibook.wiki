```haskell
class (Functor t, Foldable t) => Traversable t where
    -- Need to define one of the two below. It is better to implement `traverse`, as its default definition requires two runs.
    traverse  :: Applicative f => (a -> f b) -> t a -> f (t b)
    sequenceA :: Applicative f => t (f a) -> f (t a)

    -- These methods have default definitions.
    -- They are merely specialised versions of the other two.
    mapM      :: Monad m => (a -> m b) -> t a -> m (t b)
    sequence  :: Monad m => t (m a) -> m (t a)
```

`Traversable` : `Functor` :: `Foldable` : `Monoid`

In particular, 

- `sequenceA` is analogous to `fold`
- `traverse` is analogous to `foldMap`