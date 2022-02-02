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

For example, `length` is a function from the Monoid of (`[]`, `++`) to the Monoid of (`Int`, `+`) because:

```haskell
length []         = 0
length (xs ++ ys) = length xs + length ys
```