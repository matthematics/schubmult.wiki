# Welcome to the `schubmult` wiki!

This is a package for multiplying Schubert polynomials of various types, specifically ordinary, double, quantum, and quantum double. An upcoming release will create Schubert polynomial rings of these types for use in Sage as well, using the underlying original code for multiplication and other operations.

### Documentation to come!





## schubmult_yz
```
usage: schubmult_yz [-h] [-np] [--code] [--mult MULT [MULT ...]] [--coprod] [--display-positive] [--optimizer-message]
                    [--down] [-nc] [--same-var] [--expand] [--norep] [--no-flush]
                    hypthen-separated list of perms [hypthen-separated list of perms ...]

Compute coefficients of product of double Schubert polynomials in different sets of coefficient variables

positional arguments:
  hypthen-separated list of perms
                        Space-delimited permutations separated by hyphens, e. g. 3 4 1 2 - 5 1 2 4 3

options:
  -h, --help            show this help message and exit
  -np, --no-print       Compute the result but do not print it
  --code                Permutations represented by the Lehmer code
  --mult MULT [MULT ...]
                        Some additional terms in the ring to multiply by
  --coprod              Compute the coproduct (different syntax: one permutation, then a hyphen, the variable index
                        positions to split on)
  --display-positive    Attempt to display the result as a positive algebraic combination of terms of the form y_i -
                        z_j
  --optimizer-message   Display debug output during integer optimization for --display-positive
  --down                Reverse multiplication
  -nc, --no-check       Do not check if positive result matches the original
  --same-var            Even though script is yz, use y for both coefficient variables
  --expand              Expand the output rather than leaving it as originally computed (slow)
  --norep               Do not replace * and ** with space and ^
  --no-flush

Example:
        schubmult_yz 5 1 7 3 2 6 4 - 2 1 6 3 5 4 [ --display-positive]
            or equivalently
        schubmult_yz --code 4 0 4 1 0 1 - 1 0 3 0 1 [ --display-positive]
            or alternatively
        schubmult_yz --coprod --code 2 0 3 0 1 - 2 4  [ --display-positive]
```

## Example run

```bash
~/schubmult$ schubmult_yz --code 2 0 2 - 0 3 --display-positive
[2, 0, 2]  (y_1 + y_3 - z_1 - z_2)*(y_1 - z_3)*(y_1 - z_4) + (y_1 + y_3 - z_3 - z_4)*(y_3 - z_1)*(y_3 - z_2)
[2, 1, 2]  (y_3 - z_1)*(y_3 - z_2) + (y_1 - z_3)*(y_1 - z_4) + (y_2 + y_3 - z_1 - z_2)*(y_1 + y_2 - z_3 - z_4)
   [2, 3]  (y_3 - z_1)*(y_3 - z_2) + (y_1 - z_3)*(y_1 - z_4) + (y_3 + y_5 - z_1 - z_2)*(y_1 + y_5 - z_3 - z_4)
[3, 0, 2]  (y_4 - z_1)*(y_4 - z_2) + (y_3 - z_3)*(y_3 - z_4) + (y_1 + y_4 - z_1 - z_2)*(y_1 + y_3 - z_3 - z_4)
[4, 0, 1]  (y_5 - z_1)*(y_5 - z_2) + (y_3 - z_3)*(y_3 - z_4) + (y_1 + y_5 - z_1 - z_2)*(y_1 + y_3 - z_3 - z_4)
[2, 2, 2]  y_1 + y_2 + y_3 + y_4 - z_1 - z_2 - z_3 - z_4
[2, 3, 1]  y_1 + y_2 + y_3 + y_5 - z_1 - z_2 - z_3 - z_4
   [2, 4]  y_1 + y_3 + y_5 + y_6 - z_1 - z_2 - z_3 - z_4
[3, 1, 2]  y_1 + y_2 + y_3 + y_4 - z_1 - z_2 - z_3 - z_4
   [3, 3]  y_1 + y_3 + y_4 + y_5 - z_1 - z_2 - z_3 - z_4
[4, 0, 2]  y_1 + y_3 + y_4 + y_5 - z_1 - z_2 - z_3 - z_4
[4, 1, 1]  y_1 + y_2 + y_3 + y_5 - z_1 - z_2 - z_3 - z_4
[5, 0, 1]  y_1 + y_3 + y_5 + y_6 - z_1 - z_2 - z_3 - z_4
[2, 3, 2]  1
[2, 4, 1]  1
   [2, 5]  1
[3, 3, 1]  1
   [3, 4]  1
[4, 1, 2]  1
[5, 0, 2]  1
[5, 1, 1]  1
[6, 0, 1]  1
```
