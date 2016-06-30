# Good Sources

Category Theory by Steve Awody.

[Math is fun](http://www.mathsisfun.com)

# General Concepts

## The Meaning of `f : A -> B`
* `f` is an arrow (sometimes called a morphism).
* `A` and `B` are objects.
* The domain of `f` is `A`.
* The codomain of `f` is `B`.
* The range of `f` is a subset of `B`.
* The domain and codomain, `dom(f)` and `cod(f)`, are also objects (`A` and `B`).

## Injection, Surjection and Bijection
* Injection maps distinct domain values to distinct codomain values.
* Bijection is an injection where `range == codomain`.
* A surjection is where `range == domain`, but many distinct domain values could map to the same codomain value.
These are many (or one) to one functions. You can tell what the input was from the output.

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
fmap :: (Maybe a -> b) -> [Maybe a] -> [b]
fmap = fmap -- Different fmap selected by typeclass.
```
or
```
fmap :: (Maybe a -> b) -> [Maybe a] -> [b]
fmap f xs = f xs = f <$> (const Nothing <$> xs)
```
The general type of both of these functions is `fmap :: Functor f => (a -> b) -> f a -> f b`, which is the same as `fmap` in the `Functor` typeclass, so there's no way to say when to use these over the other instances. We'd need a new typeclass:
```
class ProperFunctor f1 f2 where
    fmap :: (f1 a -> b) -> f1 a -> f2 b
```
This would only work for proper subsets of `Hask`.
