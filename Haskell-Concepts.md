# Currying and Uncurrying
```haskell
curry f a1 .. an = f (a1,..,an)
uncurry f (a1,..,an) = f a1 .. an
```

# Reine Funktionen
```haskell
f :: Integer -> Integer
f x = 3 * x
```
