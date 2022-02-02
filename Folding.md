# Catamorphisms

A _catamorphism_ is a general way to collapse a data structure into a single value.

## foldr

Right-associative fold

```haskell
foldr :: Foldable t => (a -> b -> b) -> b -> t a -> b
```

Or more colloquially:

```haskell
foldr :: (a -> b -> b) -> b -> [a] -> b
```

```
  :                         f
 / \                       / \
a   :       foldr f acc   a   f
   / \    ------------->     / \
  b   :                     b   f
     / \                       / \
    c  []                     c   acc
```


```haskell
foldr f acc (a:b:c:[]) = f a (f b (f c acc))
```

## foldl

Left-associative fold

```haskell
foldl :: Foldable t => (b -> a -> b) -> b -> t a -> b
```

Or more colloquially:

```haskell
foldl :: (b -> a -> b) -> b -> [a] -> b
```

```
  :                            f
 / \                          / \
a   :       foldl f acc      f   c
   / \    ------------->    / \
  b   :                    f   b 
     / \                  / \
    c  []                acc a
```

```haskell
foldl f acc (a:b:c:[]) = f (f (f acc a) b) c
```

* This is tail-recursive, but since it's lazy, it holds the whole unevaluated expression in memory.

Note:

```haskell
foldl f a es = foldr (flip (.)) id (map (flip f) es) a
```

## Guidelines 

* use `foldr` on lists that might be infinite or where the fold is building up a data structure 
* use `foldl'` (see [below](https://github.com/jacagen/haskell-wikibook/wiki/Folding#datalistfoldl) if the list is known to be finite and comes down to a single value
* there is almost never a good reason to use `foldl`, though it might just work if the lists fed to it are not too long

## Variations

### Data.List.foldl'

```haskell
foldl' :: (b -> a -> b) -> b -> [a] -> b
```

Strict: forces the evaluation after each step (_i.e._ avoids holding the whole unevaluated expression in memory)

### foldr1 & foldl1

```haskell
foldr1 :: Foldable t => (a -> a -> a) -> t a -> a
foldl1 :: Foldable t => (a -> a -> a) -> t a -> a
```

There is also a strict version of `foldl1`:

```haskell
foldl1' :: (a -> a -> a) -> [a] -> a
```

# With Monoids

See [Traversable](Traversable) for parallels between `Foldable` and `Traversable`.

## Data.Foldable.Foldable

```haskell
class Foldable t where -- Must define *either* foldMap or foldr
    foldMap   :: Monoid m => (a -> m) -> t a -> m
    foldr     :: (a -> b -> b) -> b -> t a -> b

    -- All of the following have default implementations:
    fold      :: Monoid m => t m -> m -- generalised mconcat
    foldr'    :: (a -> b -> b) -> b -> t a -> b
    foldl     :: (b -> a -> b) -> b -> t a -> b
    foldl'    :: (b -> a -> b) -> b -> t a -> b
    foldr1    :: (a -> a -> a) -> t a -> a
    foldl1    :: (a -> a -> a) -> t a -> a
    toList    :: t a -> [a]
    null      :: t a -> Bool
    length    :: t a -> Int
    elem      :: Eq a => a -> t a -> Bool
    maximum   :: Ord a => t a -> a
    minimum   :: Ord a => t a -> a
    sum       :: Num a => t a -> a
    product   :: Num a => t a -> a

    -- From Data.Foldable
    mapM_     :: Monad m => (a -> m b) -> t a -> m ()
    traverse_ :: Applicative f => (a -> f b) -> t a -> f ()

```

`Foldable` folds are less general than the catamorphisms described above--they are "lossy," in that you cannot always reconstruct the original structure from its folded form.

Lists are the _free monoid_ for Haskell types, meaning that any value can be promoted to the monoid in a way which neither adds nor erases any information.  This implies that folding any more-complicated structure will be lossy.

### Properties
1) For any [monoid homomorphism](Monoids#monoid-homomorphism) `g`:

```haskell
foldMap (g . f) = g . foldMap f
```

2) If the `Foldable` structure is a `Functor`, then:

```haskell
foldMap f = fold . fmap f
```

And therefore:

```haskell
foldMap g . fmap f = foldMap (g . f) = g . foldMap f
```


## Data.Monad.Endo

```haskell
newtype Endo b = Endo { appEndo :: b -> b }

instance Monoid Endo
```

This could be used to define a `foldComposing`, _e.g._:

```haskell
foldComposing :: (a -> (b -> b)) -> [a] -> Endo b
foldComposing f = foldMap (Endo . f)

Endo (f a) <> (Endo (f b) <> (Endo (f c) <> (Endo id))) -- foldComposing f [a,b,c]
Endo (f a . (f b . (f c . id))) 
-- (<>) and (.) are associative, so we don't actually need the parentheses.

-- As an example, here is a step-by-step evaluation:
foldComposing (+)          [1, 2, 3]
foldMap (Endo . (+))       [1, 2, 3]
mconcat (fmap (Endo . (+)) [1, 2, 3]) 
mconcat (fmap Endo [(+1), (+2), (+3)])
mconcat [Endo (+1), Endo (+2), Endo (+3)]
Endo ((+1) . (+2) . (+3))
Endo (+6)
```


# References

* https://en.wikipedia.org/wiki/Fold_(higher-order_function)