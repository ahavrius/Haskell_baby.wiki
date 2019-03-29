# Preamble

Haskell has a static type system. The type of every expression is known at compile time, which leads to safer code. That’s good because it’s better to catch such errors at compile time instead of having your program crash. Everything in Haskell has a type, so the compiler can reason quite a lot about your program before compiling it.

 Haskell has **type inference**. If we write a number, we don’t have to tell Haskell it’s a number. It can *infer* that on its own, so we don’t have to explicitly write out the types of our functions and expressions to get things done. 

A type is a kind of label that every expression has. It tells us in which category of things that expression fits. Functions also have types. When writing our own functions, we can choose to give them an explicit type declaration.
```hs
ghci > :t (==)
(==) :: (Eq a) => a -> a -> Bool
```

# Typeclasses

![Map of Classes](https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/HaskellClasses.svg/630px-HaskellClasses.svg.png)

## General types

* `Enum` members are sequentially ordered types — they can be enumerated
```hs
ghci> [LT .. GT]
[LT,EQ,GT]
```

* `Bounded` members have an upper and a lower bound. `minBound` and `maxBound` are interesting because they have a type of(Bounded a) =>a. In a sense they are polymorphic constants.
```hs
ghci > minBound :: Int
-2147483648
ghci> maxBound :: (Bool, Int, Char)
(True,2147483647,’\1114111’)
```
* `Eq` - is used for types that support equality testing. The functions its members implement are `==` and `/=` 

* `Ord` - is for types that have an ordering. Ord covers all the standard comparing functions such as `>`, `<`, `>=` and `<=`.

* `Ordering` - is a type that can be GT, LT or EQ

>For Example: the `compare` function takes two `Ord` members of the same type and returns an `Ordering`.
```hs
ghci > 5 ‘compare ‘ 3
GT
```
* `Num` is a numeric typeclass. Its members have the property of being able to act like numbers (support algebraic operations)
```hs
ghci > :t (*)
(*) :: (Num a) => a -> a -> a
```
> It appears that whole numbers are also polymorphic constants. They can act like any type that’s a member of the `Num` typeclass.
```hs
ghci > 20 :: Int
20
ghci > 20 :: Integer
20
ghci > 20 :: Float
20.0
ghci > 20 :: Double
20.0
```
> To join `Num`, a type must already be friends with `Show` and `Eq`.

* `Integral` includes only integral (whole) numbers (doesn't support `/`, only `div`)

> A very useful function for dealing with numbers is fromIntegral. From its type signature we see that it takes an integral number and turns it into a more general number. That’s useful when you want integral and floating point types to work together nicely
```hs
fromIntegral :: (Num b, Integral a) =>a -> b
```

* `Floating` includes only floating point numbers

* `Show` members of it can be presented as strings. The most used function that deals with the `Show` typeclass is `show` (== toSting)
```hs
ghci > show 5.334
"5.334"
```
* `Read` is sort of the opposite typeclass of `Show`. The `read` function takes a string and returns a correct value of its type. (== fromString)

```hs
ghci > :t read
read :: (Read a) => String -> a
ghci > read "8.2" + 3.8
12.0
```

## Basic types
* `Int` -  is bounded integers (usually from  -2147483648 to 2147483647)

* `Integer` - is not bounded integers

* `Float` - is a real floating point with single precision

* `Double` - is a real floating point with double the precision

* `Bool` - is a  boolean type. It can have only two values: True and False

* `Char` - represents a character, denoted by single quotes