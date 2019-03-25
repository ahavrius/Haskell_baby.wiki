# Definition
**`List`** is a homogeneous("any one type") data storage. List length can be changed. It stores several elements of the same type. It looks like this:

```hs 
ghci > let lostNumbers = [4 ,8 ,15 ,16 ,23 ,48]
ghci > lostNumbers
[4 ,8 ,15 ,16 ,23 ,48]
ghci> let b = [[1,2,3,4],[5,3,3,3],[1,2,2,3,4],[1,2,3]]
ghci> b
[[1,2,3,4],[5,3,3,3],[1,2,2,3,4],[1,2,3]]
```
> [1,2,3] is actually just syntactic sugar for 1:2:3:[]. [] is an empty list. If we prepend 3 to it, it becomes [3]. If we prepend 2 to that, it becomes [2,3], and so on.
# Ranges
Ranges are a way of making lists that are arithmetic sequences of elements that can be enumerated. Simple example:
```hs 
ghci > [1..20]
[1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20]
ghci> [’a’..’z’]
"abcdefghijklmnopqrstuvwxyz"
ghci> [’K’..’Z’]
"KLMNOPQRSTUVWXYZ"
```
If you want to use some more complicate sequence generation rules you need to spacify three elements instead
of two. Also it works with reverse order. Watch out when using floating point numbers in ranges! Because they are not completely precise (by definition), their use in ranges can yield some pretty funky results.
```hs 
ghci > [3 ,6..20]
[3 ,6 ,9 ,12 ,15 ,18]
ghci > [5 ,4..0]
[5, 4, 3, 2, 1, 0]
ghci > [0.1 , 0.3 .. 1]
[0.1 ,0.3 ,0.5 ,0.7 ,0.8999999999999999 ,1.0999999999999999]
```
* #### **`cycle`** takes a list and cycles it into an infinite list
> If you just try to display the result, it will go on forever so you have to slice it off somewhere
```hs 
ghci> take 10 (cycle [1,2,3])
[1,2,3,1,2,3,1,2,3,1]
ghci> take 12 (cycle "LOL ")
"LOL LOL LOL "
```
* #### **`repeat`** produces an infinite list of just one element
```hs 
ghci> take 10 (repeat 5)
[5,5,5,5,5,5,5,5,5,5]
```
* #### **`replicate`** produces a list of just one element with fixed length
```hs 
ghci> replicate 10 5
[5,5,5,5,5,5,5,5,5,5]
```
# List comprehension
It's normally used for building more specific list out of general lists. It's something
similar to the List generation in Python. Let's dive into examples
1. If we want a list of double elements from [1..10] such that x ‘mod‘ 7 == 3 we can simply write:
```hs 
ghci> [ x*2 | x <- [50..100], x ‘mod‘ 7 == 3]
[104, 118, 132, 146, 160, 174, 188]
```
where:
- range: x <- [50..100] means we only take x in range of 50..100;
- filtering x: x should satisfy condition x ‘mod‘ 7 == 3
- [x*2 |...] we want to append a doubled x to the resulting list
You aren't limited in any of this 3 options to personalize output list. 
2. Multiple conditions
Here x must satisfy all the predicates to be included in the resulting list
```hs 
ghci> [ x | x <- [10..20], x /= 13, x /= 15, x /= 19]
[10 ,11 ,12 ,14 ,16 ,17 ,18 ,20]
```
3. Several lists
```hs 
ghci> [ x*y | x <- [2,5,10], y <- [8,10,11]]
[16 ,20 ,22 ,40 ,50 ,55 ,80 ,100 ,110]
ghci> [ x*y | x <- [2,5,10], y <- [8,10,11], x*y > 50]
[55 ,80 ,100 ,110]
```
### Here're some examples of list comprehension application
4. Our own version of length using list
```hs 
length’ xs = sum [1 | _ <- xs]
```
5. Function which leaves only Uppercase letters
```hs 
removeNonUppercase st = [ c | c <- st, c ‘elem‘ [’A’..’Z’]]
ghci> removeNonUppercase "Hahaha! Ahahaha!"
"HA"
```

# Basic operations
* ### **`++`** lists' concatenation
```hs 
ghci> [1,2,3,4] ++ [9,10,11,12]
[1,2,3,4,9,10,11,12]
ghci> "hello" ++ " " ++ "world"
"hello world"
```
* ### **`:`**  adds an element at the beginning of a list
 ```hs 
ghci> ’A’:" SMALL CAT"
"A SMALL CAT"
ghci > 5:[1 ,2 ,3 ,4 ,5]
[5,1,2,3,4,5]

```
* ### **`!!`**  gets an element out of a list by index
> The indices start at 0
```hs 
ghci > [9.4 ,33.2 ,96.2 ,11.2 ,23.25] !! 1
33.2
```
* ### **`<, <=, >, >=`**  lists' comparison
>Lists can be compared if the stuff they contain can be compared, they are compared in lexicographical order. First the heads are compared. If they are equal then the second elements are compared, etc.
```hs 
ghci> [3,2,1] > [2,1,0]
True
ghci> [3,2,1] < [3,10,100]
True
ghci> [3,4,2] > [3,4]
True
```
* ### **`elem`** if is an element of the list
>It takes a thing and a list of things and tells us if that thing is an element of the list. It’s usually called as an infix function because it’s easier to read that way.
```hs 
ghci> 4 ‘elem‘ [3,4,5,6]
True
ghci> 10 ‘elem‘ [3,4,5,6]
False
```
* ### **`head`**  takes a list and returns its first element
>But watch out! It's unsafe function :(
```hs 
ghci > head [5 ,4 ,3 ,2 ,1]
5
ghci > head []
*** Exception: Prelude.head: empty list
```
* ### **`tail`** takes a list and chops off a list’s head
```hs 
 ghci > tail [5 ,4 ,3 ,2 ,1]
[4,3,2,1]
```
* ### **`last`** takes a list and returns its last element
```hs 
ghci > last [5 ,4 ,3 ,2 ,1]
1
```
* ### **`init`** takes a list and returns everything except its last element
```hs 
ghci > init [5 ,4 ,3 ,2 ,1]
[5,4,3,2]
```
* ### **`length`** takes a list and returns its length
```hs 
ghci> length [5,4,3,2,1]
5
```
* ### **`null`** checks if a list is empty
>Use this function instead of xs == []
```hs 
ghci > null [1 ,2 ,3]
False
ghci > null []
True
```
* ### **`reverse`** reverses a list
```hs 
ghci> reverse [5,4,3,2,1]
[1,2,3,4,5]
```
* ### **`take`** extracts the number of elements from the beginning
> It takes number and a list and extracts that many elements from the beginning of the list. If we try to take more elements than there are in the list, it just returns the list. If we try to take 0 elements, we get an empty list.
```hs 
ghci> take 3 [5,4,3,2,1]
[5 ,4 ,3]
ghci > take 1 [3 ,9 ,3]
[3]
ghci > take 5 [1 ,2]
[1 ,2]
ghci > take 0 [6 ,6 ,6]
[]
```
* ### **`drop`** drops the number of elements from the beginning of a list
```hs 
ghci> drop 3 [8,4,2,1,5,6]
[1 ,5 ,6]
ghci> drop 0 [1,2,3,4]
[1,2,3,4]
ghci > drop 100 [1 ,2 ,3 ,4]
[]
```
* ### **`maximum, minimum`** returns the biggest / smallest element of the list
>takes a list of stuff that can be put in some kind of order
```hs 
ghci> minimum [8,4,2,1,5,6]
1
ghci> maximum [1,9,2,3,4]
9
```
* ### **`sum, product`** takes a list of numbers and returns their sum/product
```hs 
ghci> sum [5,2,1,6,3,2,5,7]
31
ghci> product [6,2,1,2]
24
ghci> product [1,2,5,6,7,9,2,0]
0
```