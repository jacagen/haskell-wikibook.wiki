# foldr

Right-associative fold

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

## Notes
This is tail-recursive, but since it's lazy, it holds the whole unevaluated expression in memory.

## Variations

### Data.List.foldl'

```haskell
foldl' :: (b -> a -> b) -> b -> [a] -> b
```

Strict: forces the evaluation after each step (_i.e._ avoids holding the whole unevaluated expression in memory)
