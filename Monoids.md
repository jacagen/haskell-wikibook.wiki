```haskell
class Monoid m where 
  mempty  :: m
  mappend :: m -> m -> m  -- Synonym: (<>)

  -- Other
  mconcat :: [a] -> a
```

# Laws

|Name | Law |
|--- | --- |
| associativity | `(x <> y) <> z` **=** `x <> (y <> z)` |
| left identity | `mempty <> x` **=** `x` |
| right identity | `x <> mempty` **=** `x` |

# Monoid homomorphism 

Given any two monoids `A` and `B`, a function `f :: A -> B` is a _monoid homomorphism_ if it preserves the monoid structure, so that:

```haskell
f mempty          = mempty
f (x `mappend` y) = f x `mappend` f y
```