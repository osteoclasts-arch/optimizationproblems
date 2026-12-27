# 22c: a certified trefoil upper bound

Junsik Back, SWANN. AI-assisted computation and verification.

The data describe 252 cubic Bézier segments per fundamental domain. This is a numerical refinement of the V2026e trefoil, using the same symmetry and verification method. The underlying construction and both verifiers are due to Arseniy Varlamov. The new control points were obtained by adjusting the spline and optimizing under the thickness constraints. No claim of optimality.

Download the unchanged [V2026e verifiers](https://github.com/ArseniyVarlamov/ropelength-crossing-number/tree/3c9b1a831d64ce7f62dd3c64e9362d223785b99c/v2026-22c-trefoil) into this directory. Run:

```sh
for n in int128 cert; do
  clang++ -O2 -DNDEBUG -fno-fast-math -ffp-contract=off -std=c++17 verify_$n.cpp -Wno-unknown-pragmas -o v$n
  ./v$n --file trefoil_K252.txt --r 1.0000000000 --cross 123 3 123 0.045 0.075 0.045 0.075
done
```

The integer interval certificate gives 32.7429346244. The floating-point interval certificate gives the slightly weaker 32.7429346253. Both include topology checks. See the two logs alongside the data. The published numerical estimate of 32.7429345 remains smaller.
