# Funktionen
## Reine Funktionen
```haskell
f :: Integer -> Integer
f x = 3 * x
```
## Mehrstellige Funktionen
```haskell
(a1 ,.., an) -> b

max1 :: (Int , Int) -> Int
max1 (x, y) = if x > y then x else y

max2 :: Int -> Int -> Int
max2 x y = if x > y then x else y
```
### Currying and Uncurrying
```haskell
curry f a1 .. an = f (a1,..,an)
myCurry :: ((a,b) -> c) -> a -> b -> c
myCurry f x y = f (x ,y)

uncurry f (a1,..,an) = f a1 .. an
```
Partielle Anwendung bedeutet eine curried Funktion nicht erschöpfend
mit Argumenten zu versehen:
```haskell
plus4 :: Num a => a -> a
plus4 = (+) 4
```
## Optionale/Partielle Rückgabewerte
```haskell
data Maybe a = Just a | Nothing

f :: Fractional a => a -> a -> Maybe a
f x y = case y of
    0 -> Nothing
    _ -> Just (x / y)

data Either a b
    = Left a - - F e h l e r m i t I n f o r m a t i o n a
    | Right b - - D a s g u t e R e s u l t a t

data Result a b c =
    = Success a
    | XError b
    | YError c
```


