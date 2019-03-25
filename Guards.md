# Syntax

Haskell provides a notation for defining functions based on predicate values.

Guards are indicated by pipes that follow a function’s name and its pa- rameters. Usually, they’re indented a bit to the right and lined up. A guard is basically a boolean expression. If it evaluates to True, then the corresponding function body is used. If it evaluates to False, checking drops through to the next guard and so on. 

Guards can also be written inline, although I’d advise against that because it’s less readable, even for very short functions. 
```hs
func x
  | predicate1 = expression1
  | predicate2 = expression2
  | predicate3 = expression3
  | otherwise  = expression
```

# Examples

1. Max' takes two things that can be compared and returns the larger of them.
```hs
max’ :: (Ord a) => a -> a -> a
max’ a b
|a>b =a
| otherwise = b
```

2. We’re going to make a simple function that berates you differently depending on your BMI (body mass index). 
```hs
bmiTell :: (RealFloat a) => a -> String
bmiTell bmi
  | bmi <= 18.5 = "You’re underweight, you emo, you!"
  | bmi <= 25.0 = "You’re supposedly normal. Pffft, I bet you’re ugly!"
  | bmi <= 30.0 = "You’re fat! Lose some weight, fatty!"
  | otherwise = "You’re a whale, congratulations!"
```

3. Let’s implement our own compare by using guards.
```hs
myCompare :: (Ord a) => a -> a -> Ordering
a ‘myCompare‘ b
 | a > b     = GT
 | a == b    = EQ
 | otherwise = LT
```