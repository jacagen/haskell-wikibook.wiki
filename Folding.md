# foldr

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

# foldl

Left-associative fold

```haskell
foldl :: Foldable t => (b -> a -> b) -> b -> t a -> b
```

Or more colloquially:

```haskell
foldl :: (a -> b -> a) -> a -> [b] -> a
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

# Variations

## Data.List.foldl'

```haskell
foldl' :: (b -> a -> b) -> b -> [a] -> b
```

Strict: forces the evaluation after each step (_i.e._ avoids holding the whole unevaluated expression in memory)

## foldr1 & foldl1

```haskell
foldr1 :: Foldable t => (a -> a -> a) -> t a -> a
foldl1 :: Foldable t => (a -> a -> a) -> t a -> a
```

There is also a strict version of `foldl1`:

```haskell
foldl1' :: (a -> a -> a) -> [a] -> a
```
