|Do syntax | Actual | Notes |
|--- | --- | --- |
| `let x = foo in (x + 3)` | `foo  &  (\x -> id (x + 3))` | `v & f = f v` |
| `x <- foo; return (x + 3)` | `foo >>= (\x -> return (x + 3))` | | 
| Line breaks between actions | `(>>)` or `(*>)` | |