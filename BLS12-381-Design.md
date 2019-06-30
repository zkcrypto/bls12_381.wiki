In 2002, Barreto, Lynn and Scott introduced new techniques for building pairing-friendly curves in ["Constructing Elliptic Curves with Prescribed
Embedding Degrees" (2002)](https://eprint.iacr.org/2002/088.pdf). Two practical families of curves resulted from their techniques, referred to as BLS12 and BLS24 curves, which have embedding degrees k=12 and k=24, respectively.

In follow up work, Barreto and Naehrig presented in ["Pairing-Friendly Elliptic Curves of Prime Order" (2006)](https://eprint.iacr.org/2005/133.pdf) a new family of prime order curves with k=12 that had attractive parameters for 128-bit security. This family received the most attention for practical deployments of pairing-based protocols and a specially chosen curve from this family was deployed in the Zcash protocol. Later, the same curve was deployed in Ethereum.

In the mean time, several papers exploring 192-bit (and better) security focused on BLS12 and BLS24 curves. These included:

1. ["Attractive Subfamilies of BLS Curves for
Implementing High-Security Pairings" (2011)](https://eprint.iacr.org/2011/465.pdf) which focuses on BLS curves with embedding degree k=24, but makes several observations that can be seen to trivially apply also to BLS curves with k=12.
2. ["Implementing Pairings at the 192-bit Security Level" (2012)](https://eprint.iacr.org/2012/232.pdf).

These papers were published prior to the discovery of NFS optimizations by [Kim and Barbulescu](https://eprint.iacr.org/2015/1027) which substantially reduced the estimated security level of BN curves. As a result, attention turned toward BLS curves for achieving (approximate) 128-bit security.

## BLS Curves

BLS curves with k=12 are parameterized by an integer `z` (that is divisible by 3) as follows:

* p(z) = (z - 1)<sup>2</sup>(z<sup>4</sup> - z<sup>2</sup> + 1)/3 + z
* r(z) = z<sup>4</sup> - z<sup>2</sup> + 1

where p(z) is the prime base field characteristic, and r(z) is the prime order of G<sub>1</sub> and G<sub>2</sub>.

There are several crucial observations:

1. As mentioned in several papers, choosing `z` with small Hamming weight improves the performance of the pairing function in various ways.
2. Ideally, we would choose `z` such that `z = 7, 16, 31, 64 (mod 72)`. This leads to immediately determined curve parameters and ideal extension field towers by applying the same reasoning from the results for BLS24 curves described in ["Attractive Subfamilies of BLS Curves for
Implementing High-Security Pairings" (2011)](https://eprint.iacr.org/2011/465.pdf).
3. In many zk-SNARK protocols, which are common applications for pairings, arithmetic over large degree polynomials in the scalar field is necessary. If the field is equipped with a large 2^n root of unity, fast radix-2 FFTs can be used for multi-point evaluation and interpolation. Thus, by choosing `z` such that `r(z) - 1` is divisible by large `2^n`, we find curves of this form. (This restricts us to `u = 16, 64 (mod 72)`.)
4. Ideally `r(z)` would be a 256-bit prime, which happens to lead to large enough `p(z)` that we come close to the 128-bit security level with a modest loss in security. (See https://eprint.iacr.org/2017/334.pdf for a more detailed exploration of conservative choices of pairing-friendly curves in light of recent NFS optimizations.)
5. We would also prefer for there to be a "spare bit" in a 256-bit representation of the scalars and the 384-bit representation of the base field so that reductions are efficient using saturated arithmetic. So, we restrict ourselves to 255-bit (or smaller) scalars and 384-bit (or smaller) base field characteristic.

If we perform an exhaustive search of curves with these properties, the construction with the smallest Hamming weight and largest base field characteristic is `z = -0xd201000000010000`. This is the parameter of the BLS12-381 construction.

## BLS12-381

Given `z = -0xd201000000010000`, we have

* `p = 0x1a0111ea397fe69a4b1ba7b6434bacd764774b84f38512bf6730d2a0f6b0f6241eabfffeb153ffffb9feffffffffaaab` is the prime base field characteristic of F<sub>p</sub>.
* `r = 0x73eda753299d7d483339d80809a1d80553bda402fffe5bfeffffffff00000001` is the prime order of of G<sub>1</sub> and G<sub>2</sub>.
* Given that `z = 16 (mod 72)`, we have that
    * E(F<sub>p</sub>) : y<sup>2</sup> = x<sup>3</sup> + 4 is immediately determined. G<sub>1</sub> is the r-order subgroup of E.
    * F<sub>p<sup>2</sup></sub> can be constructed as F<sub>p</sub>(u) / u^2 + 1 as z = 3 (mod 4), and so -1 is quadratic non-residue in F<sub>p</sub>.
    * E'(F<sub>p<sup>2</sup></sub>) : y<sup>2</sup> = x<sup>3</sup> + 4(u + 1) is the immediately determined sextic twist of E. G<sub>2</sub> is the r-order subgroup of E'.
    * F<sub>p<sup>6</sup></sub> can be constructed as F<sub>p<sup>2</sup></sub>(v) / v^3 - u - 1, as u + 1 is cubic non-residue in F<sub>p<sup>2</sup></sub>.
    * F<sub>p<sup>12</sup></sub> can be constructed as F<sub>p<sup>6</sup></sub>(w) / w^2 - v. (We know that v is quadratic non-residue because it is the cube root of a quadratic/cubic non-residue.)
* BLS12-381's twist E' is referred to as an "M-type" twist because the curve equation contains the quadratic/cubic non-residue in the numerator, rather than "D-type" twists that contain it in the denominator.
    * From this, it follows that the twisting isomorphism from E to E' is the desired approach for the purposes of the pairing function. This is defined as (x, y) -> (xv, yvw), since by rescaling y^2 = x^3 + 4 by (u+1) we get y^2 (u+1) = x^3 (u+1) + 4(u+1) or alternatively (y')^2 = (x')^3 + 4(u+1) for solution (x', y') on the twist E' where
        * (x')^3 = x^3 (u+1) and so x' = x(u+1)^(1/3) = xv
        * (y')^2 = y^2 (u+1) and so y' = y(u+1)^(1/2) = y v^(3/2) = y v v^(1/2) = y v w

## Alternatives to BLS12-381

* If you want a curve that is conservatively 128-bit secure, https://eprint.iacr.org/2017/334.pdf provides a BLS12 curve that is 128-bit secure under the most conservative estimates. There are also 192-bit secure BLS24 etc. curves provided in that paper as well. In exchange, you will pay more in pairing performance / group arithmetic performance.
* KSS16 curves also offer some interesting security/performance tradeoffs, but lead to expensive G2 arithmetic and key sizes.
* If you want a cycle of elliptic curves, MNT4/MNT6 cycles are the only known option for pairing-friendly curves. If you just want a nested pairing-friendly curve inside of another pairing-friendly curve, check out the BLS12 and Cocks-Pinch curves from the ZEXE implementation.