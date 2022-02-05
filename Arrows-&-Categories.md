> Just as we think of a monadic type m a as representing a 'computation delivering an a'; so we think of an arrow type a b c, (that is, the application of the parameterised type a to the two parameters b and c) as representing 'a computation with input of type b delivering a c'; arrows make the dependence on input explicit.
> —John Hughes, Generalising Monads to Arrows [1]

# Category

The class for things that can be composed like functions

```haskell
class Category y where
    id    :: y a a                    -- identity for composition.
    (.)   :: y b c -> y a b -> y a c  -- associative composition.

    -- Also:
    (<<<) :: y b c -> y a b -> y a c  -- Same as (.)
    (>>>) :: y a b -> y b c -> y a c  -- Same as flip (.)
```

# Arrow

```haskell
class Category y => Arrow y where
    -- Minimal implementation: arr and first
    arr     :: (a -> b) -> y a b                 -- converts function to arrow
    first   :: y a b -> y (a, c) (b, c)          -- maps over first component

    second  :: y a b -> y (c, a) (c, b)          -- maps over second component
    (***)   :: y a c -> y b d -> y (a, b) (c, d) -- first and second combined
    (&&&)   :: y a b -> y a c -> y a (b, c)      -- (***) on a duplicated value
    (&&&)   :: y b c -> y b c' -> y b (c, c')
    returnA :: y b b                             -- Do-nothing arrow
```

![Arrow operations](https://github.com/jacagen/haskell-wikibook/blob/main/doc/Screen%20Shot%202022-02-05%20at%207.43.28%20AM.png)

# ArrowChoice

```haskell
class Arrow y => ArrowChoice y where
    -- Minimal implementation: left
    left  :: y a b -> y (Either a c) (Either b c)          -- maps over left choice

    right :: y a b -> y (Either c a) (Either c b)          -- maps over right choice
    (+++) :: y a c -> y b d -> y (Either a b) (Either c d) -- left and right combined
    (|||) :: y a c -> y b c -> y (Either a b) c            -- (+++), then merge results
```

# ArrowApply

```haskell
class Arrow y => ArrowApply y where
    app :: y (y a b, a) b -- applies first component to second
```