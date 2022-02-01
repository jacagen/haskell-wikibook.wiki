# foldr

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