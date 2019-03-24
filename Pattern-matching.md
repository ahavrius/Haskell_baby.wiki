## Definition
When defining functions, you can define separate function bodies for different patterns. This leads to really neat code that’s simple and readable. You can pattern match on any data type — numbers, characters, lists, tuples, etc.

The patterns will be checked from top to bottom and when it conforms to a pattern, the corresponding function body will be used. If here's no corresponding pattern the function throws an error. So it's a good idea to leave 'otherwise' pattern (to catch everything else) at the end, just in case😉 (see example 4)


There’s also a thing called **`as` patterns**. Those are a handy way of breaking something up according to a pattern and binding it to names whilst still keeping a reference to the whole thing. For instance, the pattern **xs@(x:y:ys)**. This pattern will match exactly the same thing as `x:y:ys` but you can easily get the whole list via `xs` instead of repeating yourself (see example 7)

NOTE: We often use _ if we don’t care what the true name of a variable becouse we wanna not use it explicitly (find more info in example 5).

## Examples
1. What if we wanted a function that says the numbers from 1 to 5 and says "Not between 1 and 5" for any other number? Here it's
```hs 
sayMe :: (Integral a) => a -> String
sayMe 1 = "One!" sayMe 2 = "Two!"
sayMe 3 = "Three!" sayMe 4 = "Four!"
sayMe 5 = "Five!"
sayMe x = "Not between 1 and 5"
```
> Note that if we moved the last pattern (the catch-all one) to the top, it would always say "Not between 1 and 5", because it would catch all the numbers and they wouldn’t have a chance to fall through and be checked for any other patterns.

2. We can define a factorial function recursively. We start by saying that the factorial of 0 is 1. Then we state that the factorial of any positive integer is that integer multiplied by the factorial of its predecessor.
```hs 
factorial :: (Integral a) => a -> a
factorial 0 = 1
factorial n = n * factorial (n - 1)
```
3. Pattern matching can also be used on tuples. What if we wanted to make a function that takes two vectors in a 2D space (that are in the form of pairs) adds them together. To add together two vectors, we add their x components separately and then their y components separately.
```hs 
addVectors :: (Num a) => (a, a) -> (a, a) -> (a, a)
addVectors a b = (fst a + fst b, snd a + snd b)
```
or a bit better
```hs 
addVectors :: (Num a) => (a, a) -> (a, a) -> (a, a)
addVectors (x1, y1) (x2, y2) = (x1 + x2, y1 + y2)
```
 4. If we define a function like this and then try to call it with an input that we didn’t expect, this is what happens:
```hs 
charName :: Char -> String charName ’a’ = "Albert"
charName ’b’ = "Broseph"
charName ’c’ = "Cecil"
```
```hs 
ghci > charName ’b’
"Broseph"
ghci > charName ’h’
*** Exception: tut.hs:(53,0)-(55,21): Non-exhaustive patterns in function charName
```
5. `fst` and `snd` extract the components of pairs. But what about triples? Well, there are no provided functions that do that but we can make our own. _ means that we really don’t care what that part is, so we just write a _.
```hs 
first :: (a, b, c) -> a first (x, _, _) = x
second :: (a, b, c) -> b second (_, y, _) = y
third :: (a, b, c) -> c third (_, _, z) = z
```
6. You can also pattern match in list comprehensions.
```hs 
ghci> let xs = [(1,3), (4,3), (2,4), (5,3), (5,6), (3,1)]
ghci > [a+b | (a,b) <- xs] [4,7,6,8,11,4]
```
7. Normally we use as patterns to avoid repeating ourselves when matching against a bigger pattern when we have to use the whole thing again in the function body.
```hs 
capital :: String -> String
capital "" = "Empty string , whoops!"
capital all@(x:xs) = "The first letter of " ++ all ++ " is " ++ [x]
```

## Let's rewrite some standard functions in recursive way
1. Sum of list elements
```hs 
sum’ :: (Num a) => [a] -> a sum’ [] = 0
sum’ (x:xs) = x + sum’ xs
```
2. List length 
```hs 
length’ :: (Num b) => [a] -> b
length ’ [] = 0
length ’ (_:xs) = 1 + length ’ xs
```