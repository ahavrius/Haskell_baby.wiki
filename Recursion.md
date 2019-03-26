# Introduction

Recursion is actually a way of defining functions in which the function is applied inside its own definition. We can split up function's conditions by basic and recursive. Basic = edge condition specifies when function gonna stop and recursive conditions declarate how it continues by calling itself.

First of all you need to define **edge condition** and is important if you want your recursive function to terminate.

# Beauty
Let's try to rewrite some standard functions recursively!

### 1. `maximum`
In essence, the maximum of a list is the max of the first element and the maximum of the tail where `max` is a function that takes two numbers and returns the bigger of them.
```hs
maximum’ :: (Ord a) => [a] -> a
maximum’ [] = error "maximum of empty list" maximum ’ [x] = x
maximum ’ (x:xs) = max x (maximum ’ xs)
```

### 2. `replicate`
We used guards here instead of patterns because we’re testing for a boolean condition. If n is less than or equal to 0, return an empty list. Otherwise return a list that has x as the first element and then x replicated n-1 times as the tail. Eventually, the (n-1) part will cause our function to reach the edge condition.

```hs
replicate’ :: (Num i, Ord i) => i -> a -> [a] replicate ’ n x
| n <= 0 = []
| otherwise = x:replicate ’ (n-1) x
```
### 3. `take`
It takes a certain number of elements from a list. If we try to take 0 or less elements from a list, we get an empty list. Also if we try to take anything from an empty list, we get an empty list. Notice that those are two edge conditions right there. So let’s write that out:
```hs
take’ :: (Num i, Ord i) => i -> [a] -> [a]
take’ n _
  | n <= 0     = [] 
take’ _ []     = []
take’ n (x:xs) = x : take’ (n-1) xs
```
Also notice that we use a guard, but without an otherwise part. That means that if n turns out to be more than 0, the matching will fall through to the next pattern.

### 4. `reverse`
```hs
reverse ’ :: [a] -> [a] reverse ’ [] = []
reverse ’ (x:xs) = reverse ’ xs ++ [x]
```

### 5. `zip`
Zip takes two lists and zips them together. zip [1,2,3] [2,3] returns [(1,2),(2,3)], because it truncates the longer list to match the length of the shorter one. How about if we zip something with an empty list? Well, we get an empty list back then. So there’s our edge condition. However, zip takes two lists as parameters, so there are actually two edge conditions.
```hs
zip’ :: [a] -> [b] -> [(a,b)] zip’ _ [] = []
zip’ [] _ = []
zip’ (x:xs) (y:ys) = (x,y):zip’ xs ys
```
### 6. `elem`
elem takes an element and a list and sees if that element is in the list.
```hs
elem’ :: (Eq a) => a -> [a] -> Bool
elem ’ a [] = False elem ’ a (x:xs)
| a == x = True
| otherwise = a ‘elem ’‘ xs
```

## Quick sort
If you're not familiar with it [here](https://en.wikipedia.org/wiki/Quicksort) is all info you need + visualization

Algo: A sorted empty list is an empty list. Now here comes the main algorithm: a sorted list is a list that has all the values smaller than (or equal to) the head of the list in front (and those values are sorted), then comes the head of the list in the middle and then come all the values that are bigger than the head (they’re also sorted).

Let's code it recursively!

```hs
quicksort :: (Ord a) => [a] -> [a] quicksort [] = []
quicksort (x:xs) =
  let smallerSorted = quicksort [a | a <- xs, a <= x]
  biggerSorted = quicksort [a | a <- xs, a > x]
  in smallerSorted ++ [x] ++ biggerSorted
```
Let’s give it a small test run to see if it appears to behave correctly:
```hs
ghci> quicksort [10,2,5,3,1,6,7,4,2,3,4,8,9]
[1,2,2,3,3,4,4,5,6,7,8,9,10]
ghci> quicksort "the quick brown fox jumps over the lazy dog"
" abcdeeefghhijklmnoooopqrrsttuuvwxyz"
```


