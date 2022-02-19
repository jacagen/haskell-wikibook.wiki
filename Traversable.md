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

# Laws

|Name | Law |
|--- | --- |
| identity | `traverse Identity` **=** `Identity` |
| composition | `traverse (Compose . fmap g . f)` **=** `Compose . fmap (traverse g) . traverse f` |


Also, if t is an applicative homomorphism, then the _naturality_ law applies:

`t . traverse f` **=** `traverse (t . f)`

# Applicative homomorphism

An _applicative homomorphism_ is a function which preserves the Applicative operations, so that given any choice of `f`, `g`, and `a`:

```haskell
t :: (Applicative f, Applicative g) => f a -> g a

t (pure x) = pure x
t (x <*> y) = t x <*> t y
```

# Analogies

`Traversable` : `Functor` :: `Foldable` : `Monoid`

In particular, 

- `sequenceA` is analogous to `fold`
- `traverse` is analogous to `foldMap`

``` haskell
instance Functor [] where
    fmap _ []         = []
    fmap f (x:xs)     = f x : fmap f xs

instance Foldable [] where
    foldMap _ []      = mempty
    foldMap f (x:xs)  = f x <> foldMap f xs

instance Traversable [] where
    traverse _ []     = pure []
    traverse f (x:xs) = (:) <$> f x <*> traverse f xs
```

Foldable folds things up into a summary value.  Traversable allows you to _keep the structure of the original_.