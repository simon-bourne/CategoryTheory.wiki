# Good Sources

Category Theory by Steve Awody.

[Math is fun](http://www.mathsisfun.com)

[Category Theory for Computer Scientists](http://www.math.mcgill.ca/triples/Barr-Wells-ctcs.pdf)

# General Concepts

## The Meaning of `f : A -> B`
* `f` is an arrow (sometimes called a morphism).
* `A` and `B` are objects.
* The domain of `f` is `A`.
* The codomain of `f` is `B`.
* The range of `f` is a subset of `B`.
* The domain and codomain, `dom(f)` and `cod(f)`, are also objects (`A` and `B`).

## Types of Function
* If S is a subset of T, the inclusion function for S -> T is forall x in S, f(x) = x.
* Injection maps distinct domain values to distinct codomain values.
* A surjection is where `range == codomain`, but many distinct domain values could map to the same codomain value.
These are many (or one) to one functions. You can tell what the input was from the output.
* Bijection is an injection and a surjection. It's a one to one mapping between every value in the domain to every value in the codomain.

## Partial and Total Orders
### Partial Order
Not every pair of values has an ordering. For example, sorting numbers based on how many digits they have.
### Total Order
Order is completely defined.
* For example ordering numbers by their value.

## Category Definition
### Data
* Objects `A`, `B`, `C`, ...
* Arrows `f`, `g`, `h`, ...
* Composition `. : (a -> b) -> (b -> c)-> (a -> c)`
* Identity `id : a -> a`

### Laws
* `f . (g . h) == (f . g) . h`
* `f . id == f == id . f`

## Semigroup
A semigroup is a monoid without identity.

## Morphisms
Morphisms are also called homomorphisms. It's a map between algebraic structures that preserves some selected elements of that structure.

### Example
An algebraic structure could be `+` over `Integer`. It has the property `f x + f y == f (x + y)`. A morphism that preserves that property is `f = (*3)` because `3 * x + 3 * y == 3 * (x + y)`.

## Functors
A functor is a morphism between categories. I.e. a mapping between categories is a mapping from arrows to arrows and objects to objects.
## Endofunctors
An endofunctor is a mapping from a category to the same category. An endofunctor doesn't have to be the identity functor. It seems that when people say "the same category" they mean the same shape/type or something.
### Functors in Haskell
One category in Haskell is `Hask`, made of objects which are Haskell types and arrows which are functions. The `Functor` typeclass maps from `Hask` to some subset of `Hask`. A functor could also be a mapping between subsets of `Hask`, like `Maybe a` to `[a]`. For example:

```
class Functor' cat1 cat2 where
    fmap' :: (cat1 a -> cat1 b) -> cat2 a -> cat2 b

instance Functor' Maybe [] where
    fmap' :: (Maybe a -> Maybe b) -> [a] -> [b]
    fmap' f xs = catMaybes $ fmap (f . Just) xs
```
The type of `fmap'` fits with the more general type of `fmap`, but we'd need a new typeclass to be able to say we're mapping from the `Maybe` subset of `Hask` to the `List` subset of `Hask`. This would only work for proper subsets of `Hask`.

## Sum and Product Types
Sum and product types are so called because product types distribute over sum types. E.g. `x (a + b) == xa + xb` basic algebra. If we enumerate the things a type could contain, we get `x, a` or `x, b` on both sides. Whereas `x + ab != (x + a) (x + b)` gives us an `x` or an `a, b` on the left, and on the right, either `(x, x)`, `(x, b)`, `(a, x)` or `(a, b)`.