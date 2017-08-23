A set of adaptable JavaScript recipes for the most common code outcomes.

### Axioms
Each code recipe is motivative by the one or more of the following self-evident truths: 
1. **Robustness** - The less number of ways a piece of code could break, the less number of automated verification test are required.
2. **Test** - Integration Test that validates correct behaviour, provide greater value than those written verify correct implementation.
3. **Declarative** Declaring the desired behaviour of code is a better description of intent than describing the how the code should achieve a particular outcome.    
4. **Algebraic** - Code that can be described by _"For a given value this code always returns a given result."_ is easiest to understand, it also happens to be the most robust.
5. **Higher-Order** - Sophisticated complex results without related complication can be achieved when we combine simple algebraic like functions.
6. **Model** - Manipulating a code base requires an understanding of its execution pathways and structural patterns. The quickest and easiest option to met this requirement is a consistent compact mental model that allows for the inference and extrapolation of the complete code base.
7. **Identity** - Logical elements of a model need Identity to represent concrete concepts. The state is the temporal intersection of an Identity at a given point in a life cycle with a Value that permanently exists.  
8. **Data** - Data structure and values are eternal and directly contribute to code size and associated complications. It is also the place where there is the greatest control.
8. **Refactor** - There is no way to improve a piece code unless it is studied and revised, not to accept this is to assert the first draft will always be the best and human doesn't make mistakes.
9. **Frugal** - Better and cheaper to compose existing robust code, prefer native language features over common libraries, small common libraries over frameworks when there are no other options than lightweight custom implementations.
 
### Annotation & Nomenclature

Annotating type signatures provides an easy abstract way to think about and work with the behaviour of a function.  Our idioms are described using these annotations and code examples. Unfortunately, there isn't a particularly well-accepted JavaScript favoured type system annotation. 

The description below of the annotations has deliberately been done with least amount of code examples as possible so that strong understanding of the principals can be achieved before corner cases and JavaScript specifics are dealt with. The foundation of this annotation is [Hindly-Milner](https://en.wikipedia.org/wiki/Hindley%E2%80%93Milner_type_system). 

As JavaScript is dynamically typed, there is no simple and clean way to enforce types, hence our annotations exist only as descriptions and way for us to reason about our code. Bring this type of discipline to our thinking will later allow up to leverage the power of dynamic typing in a safe manner.   

#### Input & Output Argument Types
The annotation for expressing a simple function that accepts a word and returns the number of characters in that word.

> ```length :: String -> Number```

_Where by position:_

- ```length``` is the function name.

- ```String``` is the input of type String.

- ```Number``` is the result of type number.

_Where by symbol:_

- ```::``` is a separator _(aka is a member of)_, to the left of which is the function name, to the right is the input type that defines the function.

- ```->``` is a output _(aka Infix)_, to the right of which is the type of the output, to the left is the input.

Notice the annotation does not concern itself with parameter names, just their types. So in talking about the above function, we would say _"The function **length** accepts a **String** and Returns a **Number**"_.

> ```charAt :: (Number, String) -> String```

- The function **charAt** accepts a **Number** and a **String** in that order and returns a **String**. 

It does not take too much to imagine what the charAt function does.

> ```foundAtPos :: (Number, String, String) -> Boolean```

- The function **foundAtPos** accepts a **Number** and a **String** and another **String** in that order and returns a **Boolean**.

#### List Inputs & Outputs
Often we would pass a homogenous list into a function.

> ```addAll :: [Number] -> Number```

- The function **addAll** accepts a list of **Number** and returns a **Number**. 

> ```addLines :: [[Number]] -> [Number]```

- The function **addLines** accepts a list of list of **Number** and returns a list of **Number**.

> ```addToList :: (Number, [Number]) -> [Number]```

- The function **addToList** accepts a **Number** and a list of **Number** and returns a list of **Number**.

#### Functions Inputs & Outputs
One of the most common arguments passing into functions and returned from functions are other functions. If we were to represent this type just using ```Function``` this starts to become opaque quick, we can no longer see what is the type signature or the passed or returned function. Therefore when we want visibility into passed in function or return function we can inline the function signature.

> ```rangeCheck :: (Number, Number) -> (Number -> Boolean)```

- The function **rangeCheck** accepts a **Number** and another **Number** and returns a **Function** that accepts a **Number** and returns a **Boolean**.

You guessed it, the above is a type signature for a simple closure that accepts a min and max and returns a function that can be called to check if a given number is within the range.

> ```applyCalculation :: ((Number -> Number), [Number]) -> [Number]```

- The function **applyCalculation** accepts a **Function**, that _when called_ accepts a **Number** and returns a **Number** and a list of **Number** in that order and returns a list of **Number**.

---

:microscope: _We have finished with the simple and now are going to move an area that will require some background knowledge of [partial application](http://randycoulman.com/blog/2016/06/07/thinking-in-ramda-partial-application/) and [currying](https://en.wikipedia.org/wiki/Currying), it is worth taking a closer look at these core concepts if you not completely comfortable._  


:round_pushpin: For context, the behaviour of currying as it discussed for the purposes of this guide is best explained as: 

> ```g = curry(f :: (A, B, C) -> D)``` 

then the following calling sequence is equivalent:

> ```g(a)(b)(c) == g(a)(b,c) == g(a,b)(c) == g(a,b,c) == f(a,b,c)```

The ambiguity and combinations arise from JavaScripts flexibility to accept multiple parameters, hence ```->``` can not just be right binding.

---

> ```calculateTax :: Number -> Number -> Number```

- The function **calculateTax** accepts **Number** and returns a **Function**, that _when called_ accepts a **Number** and returns a number.

As **all** functions can be curryed the following can also be stated:

- The function **calculateTax** accepts **Number** and another **Number** in that order and returns a **Number**. 

From an implementation perspective this would look like:

_calling calculateTax with one number_

```javascript
const tax = calculateTax(15.0);
assert(isFunction(tax)); //=> true
//
// later
//
tax(238.23) => 35.73
```

_calling calculateTax with two numbers_

```javascript
const tax = calculateTax(15.0, 238.23);
assert(isNumber(tax)); //=> true (35.73);
```
#### Variable Types

You can probably see that when it comes to `maps` the above could open the door to combinational explosions.

For example, javaScript map that handles generic types:

```javascript
// map :: (String -> String) -> [String] -> [String]
map(word => word.toUpperCase(), ['foo', 'bar', 'baz']); //=> ["FOO", "BAR", "BAZ"]

// map :: (String -> Number) -> [String] -> [Number]
map(word => word.length, ['Four', 'score', 'and', 'seven']); //=> [4, 5, 3, 5]

// map :: (Number -> Number) -> [Number] -> [Number]
map(n => n * n, [1, 2, 3, 4, 5]); //=> [1, 4, 9, 16, 25]

// map :: (Number -> Boolean) -> [Number] -> [Boolean]
map(n => n % 2 === 0, [8, 6, 7, 5, 3, 0, 9]); //=> [true, true, false, false, false, true, false]
```

The arbitrary types can be handled with an algebraic variable standing for the type.

If we look at [spec](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Array/map) for `Array.prototype.map()` we can see the first parameter is a function that a single element of type and returns an element of a second. We already have the Nomenclature for this, it is ```( -> )```, the actual type to the left of ```->``` could be anything. To represent this we use the algebraic variable ```a```, the resulting type to the right could be the same or different primitive type which we will represent with algebraic ```b```. ```(a -> b)```

The second parameter is a list of inputs of the same type which the first parameter function accepts, so a list of ```a``` written as ```[a]``` and finally ```map``` returns a list of the first parameter function returns.

_Therefore:_ ```map :: (a -> b) -> [a] -> [b]``` is the signiture for map. _Remember to read this with currying in mind_

```javascript
const isEven = map(n => n % 2 === 0);
//
// later
//
const evenTest = isEven([8, 6, 7, 5, 3, 0, 9]); //=> [true, true, false, false, false, true, false]
```   

> ```map :: (a -> b) -> [a] -> [b]```

- The function **map** accepts **Function** that _when called_ accepts an arbitrary type **a** and returns an arbitrary type **b**, when called with no other arguments returns **Function** that _when called_ accepts a list of **a** and returns a list of **b**.

_* All the usual mathematical algebraic variable rules apply to ```a```, ```b``` ..._

---

:hocho: _We are about to move onto using the annotation to express constraints, which builds on the above. It is worth investing time in gaining a solid understanding of the above before we attempt to use some of the power of the annotations._

---
#### Constraints

Previously we defined a function ```rangeCheck :: (Number, Number) -> (Number -> Boolean)``` and we guessed from its signature it checks that a **Number** parameter is within the range of the of two previously supplied **Number**(s). 

It also does not require much insight to understand that ```rangeCheck``` could be used with **Date** and for that matter **String** comparing the length of two **String**. 

> ```rangeCheck :: a -> a -> a -> b```

- The function **rangeCheck** accepts three parameters **a** of the same type and returns **b**

In essence what we are saying that this function could work with anything we could a comparison on. How do we express this in the annotation?

Enter ```=>``` fat arrow, which can be read as _must satisfy some given typeclass_. 

##### Typeclass

There exist a [common set](https://github.com/fantasyland/fantasy-land/) of algebraic structures which can be used to constrain the parameters a function. Each of these types, for example, [Functor](https://github.com/fantasyland/fantasy-land/#functor), [Monad](https://github.com/fantasyland/fantasy-land#monad), [Maybe](https://github.com/ramda/ramda-fantasy/blob/master/docs/Maybe.md), [Ord](https://github.com/fantasyland/fantasy-land/#ord) etc are explored in the idioms.

For now, let's accept there is type [Ord](https://github.com/fantasyland/fantasy-land/#ord) that defines an ordered type, where ``a < b`` returns a meaningful result. This allows us to write.

> ```rangeCheck :: Ord a => a -> a -> -> a -> b```

We can do the same for the map function that we described above, as ```map :: (a -> b) -> [a] -> [b]```. This time we use the [Functor](https://github.com/fantasyland/fantasy-land/#functor) type, which itself implements map.

> ```map :: Functor f => (a -> b) -> f a -> f b```

Again we will drill into this in detail in the idioms.