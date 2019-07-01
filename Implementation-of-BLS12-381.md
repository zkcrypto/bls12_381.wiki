## Base field F<sub>p</sub>

BLS12-381 is defined over a 381-bit base field F<sub>p</sub> with

* p = 0x1a0111ea397fe69a4b1ba7b6434bacd764774b84f38512bf6730d2a0f6b0f6241eabfffeb153ffffb9feffffffffaaab

### Saturated arithmetic

Elements of F<sub>p</sub> are expressed as 384-bit integers. We use **saturated** arithmetic meaning that all bits of each limb are used to express the element. This means that on 64-bit processors, elements of F<sub>p</sub> are stored in memory as a little-endian sequence of six 64-bit unsigned integers.

It is definitely possible to use unsaturated arithmetic, but after some experimentation we have not been able to find an approach that leads to significant gains in practice.

### Normalization and Magnitudes

We say that an element of F<sub>p</sub> is **normalized** if it is expressed as a 384-bit integer such that it is less than p. We do not always need for an element to be normalized for us to proceed to perform arithmetic over it; we can add several elements together without overflowing the size of the 384-bit integer type.

Generally speaking, an element of F<sub>p</sub> has an associated **magnitude** M which statically guarantees that it is less than or equal to p \* M - 1. Normalized field elements have magnitude M=1. The largest magnitude is M=9 as p\*9 - 1 < 2^384 but p\*10 - 1 > 2^384.

We say that the sum of two elements of magnitude M and N is M+N, since although p\*M - 1 + p\*N - 1 has maximum value p\*(M+N) - 2, this is always smaller than p\*(M+N) - 1.

### Negation

It is possible to negate an element of magnitude M by subtracting it from p*M. If the original value was zero, we can preserve it, and if it is not then we know the resulting value is still of magnitude M, so this operation has no effect on the magnitude of the element.

### Partial reduction

If we have an element of F<sub>p</sub> of magnitude M we can subtract it by `p \* N` for some magnitude N. The result will either underflow (and so the original value is of magnitude N) or it will not underflow (and so the result is of magnitude M - N). We can thus conditionally swap based on whether underflow occurred, and assume statically that the magnitude of the result is max(N, M - N).

This is a cheap method of reducing the magnitude of elements so that they can be added or multiplied together.

```
1 is already reduced
2 - 1 = 1
3 - 1 = 2
4 - 2 = 2
5 - 2 = 3
6 - 3 = 3
7 - 3 = 4
8 - 4 = 4
9 - 4 = 5
```

### Field multiplication

The prime `p` does not have any favorable structure and so we must use Montgomery reductions to implement multiplication for F<sub>p</sub>. We introduce a "wide" type that is the result of computing the product of two elements of F<sub>p</sub>, and that this wide type is a 768-bit integer. We say that the magnitude of a wide element is the product of the magnitudes of the two F<sub>p</sub> factors, or specifically that a wide element of magnitude M is guaranteed to be less than or equal to p^2 \* M.

Although in practice (p \* 9 - 1)^2 < 2^768, and so two elements of magnitude 9 can be multiplied together and fit within a wide type, the Montgomery reduction requires that the product be smaller than 2^256 \* p. This is always the case as long as the magnitude of the wide element is 9. Therefore, we require that wide elements have at most magnitude 9. (This implicitly means that, unless reductions are applied, we can only perform multiplication of two elements of F<sub>p</sub> so long as the product of their magnitudes is 9.)

The result of a Montgomery reduction is an element of F<sub>p</sub> with magnitude 2.

## Extension field F<sub>p<sup>2</sup></sub>

The quadratic field extension F<sub>p<sup>2</sup></sub> is defined as F<sub>p</sub>(u) / u^2 - β, where β = -1. This means that elements of F<sub>p<sup>2</sup></sub> are expressed as the polynomial c<sub>0</sub> + c<sub>1</sub> \* u.

We say that the magnitude of an element of F<sub>p<sup>2</sup></sub> is the magnitude of (both) constituent coefficients, for simplicity. It is ultimately simpler to fully reduce elements of F<sub>p<sup>2</sup></sub> when performing products or squarings, and to require fully reduced elements to square them or multiply them together.

### Squaring

In order to square elements of F<sub>p<sup>2</sup></sub>, we use the complex squaring technique.

(a<sub>0</sub> + a<sub>1</sub> \* u)<sup>2</sup> = ((a<sub>0</sub> + a<sub>1</sub>) \* (a<sub>0</sub> + β*a<sub>1</sub>) - a<sub>0</sub> \* a<sub>1</sub> - β \* a<sub>0</sub> \* a<sub>1</sub>) + (2 \* a<sub>0</sub> \* a<sub>1</sub>)\*u

Our extension field tower is deliberately chosen so the β = -1, so that this reduces to

(a<sub>0</sub> + a<sub>1</sub> \* u)<sup>2</sup> = ((a<sub>0</sub> + a<sub>1</sub>) \* (a<sub>0</sub> - a<sub>1</sub>)) + (2 \* a<sub>0</sub> * a<sub>1</sub>)\*u

### Multiplication

We use Karatsuba multiplication to define the product (a<sub>0</sub> + a<sub>1</sub> \* u) \* (b<sub>0</sub> + b<sub>1</sub> \* u) = c<sub>0</sub> + c<sub>1</sub> \* u

* v<sub>0</sub> = a<sub>0</sub> \* b<sub>0</sub>
* v<sub>1</sub> = a<sub>1</sub> \* b<sub>1</sub>
* c<sub>0</sub> = v<sub>0</sub> + β \* v<sub>1</sub>
* c<sub>1</sub> = (a<sub>0</sub> + a<sub>1</sub>) \* (b<sub>0</sub> + b<sub>1</sub>) - v<sub>0</sub> - v<sub>1</sub>

This again simplifies because β = -1.

* v<sub>0</sub> = a<sub>0</sub> \* b<sub>0</sub>
* v<sub>1</sub> = a<sub>1</sub> \* b<sub>1</sub>
* c<sub>0</sub> = v<sub>0</sub> - v<sub>1</sub>
* c<sub>1</sub> = (a<sub>0</sub> + a<sub>1</sub>) \* (b<sub>0</sub> + b<sub>1</sub>) - v<sub>0</sub> - v<sub>1</sub>

#### Deferred reduction

This computation requires three products: a<sub>0</sub> \* b<sub>0</sub>, a<sub>1</sub> \* b<sub>1</sub>, and (a<sub>0</sub> + a<sub>1</sub>) \* (b<sub>0</sub> + b<sub>1</sub>). However, because v<sub>0</sub> and v<sub>1</sub> are only added (or subtracted) from each other, we can perform these additions/subtractions in the wide element and then perform only two Montgomery reductions to obtain the resulting coefficients.

Because v<sub>1</sub> is always subtracted from the result, we can compute v<sub>1</sub> = -a<sub>1</sub> \* b<sub>1</sub> using a single field negation so that we can compute

* c<sub>0</sub> = v<sub>0</sub> + v<sub>1</sub>
* c<sub>1</sub> = (a<sub>0</sub> + a<sub>1</sub>) \* (b<sub>0</sub> + b<sub>1</sub>) - v<sub>0</sub> + v<sub>1</sub>

so that we perform fewer negations of wide types.