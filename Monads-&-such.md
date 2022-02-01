```
Functor
  |
  +-- Applicative
        |
        +-- Alternative
        |
        +-- Monad
              |
              +-- MonadPlus
```

In brief:

```haskell
(<$>) :: Functor t     =>   (a ->   b) -> (t a -> t b)
(<*>) :: Applicative t => t (a ->   b) -> (t a -> t b)
(=<<) :: Monad t       =>   (a -> t b) -> (t a -> t b)
```

# Monoid

```haskell
class Monoid m where 
  mempty  :: m
  mappend :: m -> m -> m  -- Synonym: (<>)

  -- Other
  mconcat :: [a] -> a
```

## Laws

|Name | Law |
|--- | --- |
| associativity | `(x <> y) <> z` **=** `x <> (y <> z)` |
| left identity | `mempty <> x` **=** `x` |
| right identity | `x <> mempty` **=** `x` |



# Functor

```haskell
class Functor f where
    fmap :: (a -> b) -> f a -> f b  -- Infix synonym: <$>
```

## Laws

|Name | Law |
|--- | --- |
| 1st functor law | `fmap id` **=** `id` |
| 2nd functor law | `fmap (g . f)` **=** `fmap g . fmap f` |

# Applicative functor
```haskell
class Functor f => Applicative f where
    pure      :: a -> f a
    (<*>)     :: f (a -> b) -> f a -> f b             -- The f (a -> b) can be roughly called a "morphism"

    -- Other
    (*>)      :: f a -> f b -> f b
    (<*)      :: f a -> f b -> f a
    liftA     :: (a -> b) -> f a -> f b               -- Equivalent to fmap
    liftA2    :: (a -> b -> c) -> f a -> f b -> f c   -- Similarly with liftA3
    traverse  :: (a -> fb) -> [a] -> f [b]
    sequenceA :: [f a] -> f [a]
    for_      :: [a] -> (a -> f b) -> f ()
    (<**>)    :: f a -> f (a -> b) -> f b
```

A _commutative_ applicative functor is one where there is no difference in sequencing of effects; _i.e._

`f <$> u <*> v` **=** `flip f <$> v <*> u`

## Laws
|Name | Law |
|--- | --- |
| Identity | `pure id <*> v` **=** `v` |
| Homomorphism | `pure f <*> pure x` **=** `pure (f x)` |
| Interchange | `u <*> pure y` **=** `pure ($ y) <*> u` |
| Composition | `pure (.) <*> u <*> v <*> w` **=** `u <*> (v <*> w)`

As a result of these:

`fmap f x` *=* `pure f <*> x`

## Alternate presentation

The alternate presentation of applicative functors: 

```haskell
class Functor f => Monoidal f where
    unit  :: f ()
    (*&*) :: f a -> f b -> f (a,b)
```

And the laws:

```haskell
fmap snd $ unit *&* v = v                    -- Left identity
fmap fst $ u *&* unit = u                    -- Right identity
fmap asl $ u *&* (v *&* w) = (u *&* v) *&* w -- Associativity
-- asl (x, (y, z)) = ((x, y), z)

fmap (g *** h) (u *&* v) = fmap g u *&* fmap h v -- Bonus law: Naturality
-- g *** h = \(x, y) -> (g x, h y)
```
# Alternative
```haskell
class Applicative f => Alternative f where
  empty :: f a
  (<|>) :: f a -> f a -> f a

  -- Other
  asum  :: (Foldable t) => t (f a) -> f a
  guard :: Bool -> m ()
```

## Laws
|Name | Law |
|--- | --- |
| empty is a neutral element | `empty <\|> u` **=** `u` |
| empty is a neutral element | `u <\|> empty` **=** `u` |
| `(<\|>)` is associative | `u <\|> (v <\|> w)` **=** `(u <\|> v) <\|> w` |


# Monad

```haskell
class Applicative m => Monad m where
    return   :: a -> m a                                -- equivalent to pure
    (>>=)    :: m a -> (a -> m b) -> m b                -- Bind

    -- Other
    (>>)     :: m a -> m b -> m b                       -- "Then," equivalent to (*>)
    fail     :: String -> m a
    (>=>)    :: (a -> m b) -> (b -> m c) -> a -> m c    -- Monad composition
    (<=<)    :: (b -> m c) -> (a -> m b) -> a -> m c
    join     :: m (m a) -> m a
    liftM    :: (a1 -> r) -> m a1 -> m r                -- equivalent to fmap, liftA
    liftM2   :: (a1 -> a2 -> r) -> m a1 -> m a2 -> m r  -- equivalent to liftA2; there is also liftM3, liftM4, liftM5
    ap       :: Monad m => m (a -> b) -> m a -> m b     -- equivalent to <*>
    mapM     :: (a -> m b) -> [a] -> m [b]              -- equivalent to traverse
    sequence :: [m a] -> m [a]                          -- equivalent to sequenceA
    forM_    :: [a] -> (a -> m b) -> n ()               -- equivalent to for_
    (=<<)    :: (a -> t b) -> t a -> t b
```

A _commutative monad_ is equivalent to a _commutative applicative functor_.

## Laws

|Name | Law |
|--- | --- |
|Right unit    | `m >>= return` **=**  `m` |
|Left unit     | `return x >>= f` **=**  `f x` |
|Associativity | `(m >>= f) >>= g` **=** `m >>= (\x -> f x >>= g)` |

## Alternate presentation

The alternate definition of a Monad uses `fmap` (from `Functor`), `return`, and `join`.

# MonadPlus
```haskell
class Monad m => MonadPlus m where
  mzero :: m a                                         -- Equivalent to empty
  mplus :: m a -> m a -> m a                           -- Equivalent to (<|>)

  -- Other
  msum :: (Foldable t) => t (m a) -> m a  -- Equivalent to asum
```

## Laws
|Name | Law |
|--- | --- |
| empty is a neutral element | ``mzero `mplus` m`` **=**  `m` |
| empty is a neutral element | ``m `mplus` mzero`` **=** `m` |
| `mplus` is associative | ``m `mplus` (n `mplus` o)`` **=** ``(m `mplus` n) `mplus` o`` |
| left zero | `mzero >>= f` **=** `mzero` |
| right zero | `m >> mzero` **=** `mzero` |



