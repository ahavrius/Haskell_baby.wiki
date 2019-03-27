# Syntax

`where` bindings are a syntactic construct that let you bind to variables at the end of a function and the whole function can see them, including all the guards. `let` bindings let you bind to variables anywhere and are expressions themselves, but are very local, so they don’t span across guards.

> The names we define in the `where` / `let` section of a function are only visible to that function, so we don’t have to worry about them polluting the namespace of other functions. Notice that all the names are aligned at a single column. If we don’t align them nice and proper, Haskell gets confused because then it doesn’t know they’re all part of the same block.

* ### `where`

```hs
f :: s -> (a,s)
f x = y
   where y = ... x ...
```
* ### `let`
```hs
f :: s -> (a,s)
f x =
   let y = ... x ...
   in  y
```

* ### `case`
```hs
func’ xs = case expression xs of pattern -> result
                                 pattern -> result
                                 pattern -> result
                                 ...
```

## Advantages of let
It is important to know that `let ... in ...` is an expression, that is, it can be written wherever expressions are allowed. In contrast, `where` is bound to a surrounding syntactic construct, like the pattern matching line of a function definition. That means you can put `let` literally everywhere:
- 1. inside list comprehensions.
```hs
calcBmis :: (RealFloat a) => [(a, a)] -> [a]
calcBmis xs = [bmi | (w, h) <- xs, let bmi = w / h ^ 2]
```
- 2. inside any line
```hs
ghci> (let (a,b,c) = (1,2,3) in a+b+c) * 100
600
```
- 3. used to introduce function in a local scope
```hs
ghci> [let square x = x * x in (square 5, square 3, square 2)]
[(25 ,9 ,4)]
```
- 4. can be written in one line, separated with semicolons.
```hs
ghci> (let a = 100; b = 200; c = 300 in a*b*c, let foo="Hey "; bar = "there!" in foo ++ bar)
(6000000,"Hey there!")
```
## Advantages of where
Because "where" blocks are bound to a syntactic construct, they can be used to share bindings between parts of a function that are not syntactically expressions. For example:
```hs
f x
  | cond1 x   = a
  | cond2 x   = g a
  | otherwise = f (h x a)
  where
    a = w x
```
instead of:
```hs
f x =
    let a = w x
    in case () of
          | cond1 x   -> a
          | cond2 x   -> g a
          | otherwise -> f (h x a)
```

## Problems with where

🛑 It's much better to define **local function with pattern matching** using `let`, because it's easy to predict its behavior.  Here's an example

If you run both, you will notice that the second one runs considerably slower than the first.  In the second case, `fib'` is redefined for every argument x. The compiler cannot know whether you intended this -- while it increases time complexity it may reduce space complexity. Thus it will not float the definition out from under the binding of x.
```hs
fib = (map fib' [0 ..] !!)
    where
      fib' 0 = 0
      fib' 1 = 1
      fib' n = fib (n - 1) + fib (n - 2)
```
```hs
fib x = map fib' [0 ..] !! x
    where
      fib' 0 = 0
      fib' 1 = 1
      fib' n = fib (n - 1) + fib (n - 2)
```


> info was taken from [wiki](https://wiki.haskell.org/Let_vs._Where)