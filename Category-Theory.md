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
A morphism are also know as homomorphism. It's a map between algebraic structures that preserves some selected elements of that structure.
### Example
An algebraic structure could be '+' over 'Int'. A morphism that preserves addition would have the property `f x + f y == f (x + y). One such morphism would be `f = (*3)` because `3 * x + 3 * y == 3 * (x + y)`.
