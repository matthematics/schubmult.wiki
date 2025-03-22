<a id="schubmult.sage_integration"></a>

# schubmult.sage\_integration

#### FastDoubleSchubertPolynomialRing

```python
def FastDoubleSchubertPolynomialRing(R: Parent,
                                     num_vars: int,
                                     base_variable_name: str,
                                     coeff_variable_names: str | tuple[str],
                                     *,
                                     indices: tuple[int] = tuple([1]),
                                     code_display: bool = False,
                                     q_varname: str = "q",
                                     is_quantum: bool = False)
```

Wrapper function to return a double Schubert polynomial Ring

Calls the _xbasis class to return a double or quantum double Schubert
polynomial ring with the indicated base ring, number of variables,
variable names (base variable, and then one or more sets of coefficient)
variables, coproduct indices, code_display representation option, q-ring
variable name, and whether the ring is quantum.

Example call:


```python
X = FastDoubleSchubertPolynomialRing(ZZ, 100, "x", ("y", "z"))
X([2, 4, 3, 1]) + X([2, 1, 4, 3], "z")
```

**Arguments**:

- `R` _sage ring_ - The base ring
- `num_vars` _int_ - Cardinality of the sets of variables
- `base_variable_name` _str_ - Base variable name
- `coeff_variable_names` _str | tuple[str]_ - Coefficient variable name(s)
- `indices` _tuple[int], optional_ - Indicies of the variables to split on for the coproduct.
- `code_display` _bool, optional_ - Whether to display the indices as the Lehmer code. Defaults to False.
- `q_varname` _str, optional_ - Variable name of the q-ring. Defaults to "q".
- `is_quantum` _bool, optional_ - Whether or not the ring is quantum. Defaults to False.
  

**Returns**:

- `FastDoubleSchubertPolynomialRing_xbasis` - Basis element generator of the ring

<a id="schubmult.sage_integration._fast_double_schubert_polynomial_ring.FastQuantumDoubleSchubertPolynomialRing"></a>

#### FastQuantumDoubleSchubertPolynomialRing

```python
def FastQuantumDoubleSchubertPolynomialRing(R: Parent,
                                            num_vars: int,
                                            base_variable_name: str,
                                            coeff_variable_names: str
                                            | tuple[str],
                                            *,
                                            code_display=False,
                                            q_varname="q")
```

Quantum double Schubert ring generator

Wraps FastDoubleSchubertPolynomialRing(), omitting indices and setting
is_quantum to True.

**Arguments**:

- `R` _sage ring_ - The base ring
- `num_vars` _int_ - Cardinality of the sets of variables
- `base_variable_name` _str_ - Base variable name
- `coeff_variable_names` _str | tuple[str]_ - Coefficient variable name(s)
- `code_display` _bool, optional_ - Whether to display the indices as the Lehmer code. Defaults to False.
- `q_varname` _str, optional_ - Variable name of the q-ring. Defaults to "q".
  

**Returns**:

- `FastDoubleSchubertPolynomialRing_xbasis` - Basis element generator of the quantum ring

<a id="schubmult.sage_integration._fast_schubert_polynomial_ring"></a>

# schubmult.sage\_integration.\_fast\_schubert\_polynomial\_ring

<a id="schubmult.sage_integration._fast_schubert_polynomial_ring.FastSchubertPolynomialRing"></a>

#### FastSchubertPolynomialRing

```python
def FastSchubertPolynomialRing(R: Parent,
                               num_vars: int,
                               base_variable_name: str,
                               *,
                               code_display: bool = False,
                               q_varname: str = "q",
                               is_quantum: bool = False,
                               indices: tuple[int] = tuple([1]))
```

Wrapper function to return a double Schubert polynomial Ring

Calls the _xbasis class to return a (quantum) Schubert
polynomial ring with the indicated base ring, number of variables,
variable name, coproduct indices, code_display representation option,
q-ring variable name, and whether the ring is quantum.

Example call:

This produces a sum of Schubert polynomials in the "x" variables. These will coerce
to any polynomial ring with variables with the same names as Schubert polynomials.

```python
X = FastSchubertPolynomialRing(ZZ, 100, "x")
X([2, 4, 3, 1]) + X([2, 1, 4, 3])
```

**Arguments**:

- `R` _Parent_ - The base ring
- `num_vars` _int_ - Cardinality of the sets of variables
- `base_variable_name` _str_ - Base variable name
- `code_display` _bool, optional_ - Whether to display the indices as the Lehmer code. Defaults to False.
- `q_varname` _str, optional_ - Variable name of the q-ring. Defaults to "q".
- `is_quantum` _bool, optional_ - Whether or not the ring is quantum. Defaults to False.
- `indices` _tuple[int], optional_ - Indicies of the variables to split on for the coproduct.
  

**Returns**:

- `FastSchubertPolynomialRing_xbasis` - Element constructor of the ring

<a id="schubmult.sage_integration._fast_schubert_polynomial_ring.FastQuantumSchubertPolynomialRing"></a>

#### FastQuantumSchubertPolynomialRing

```python
def FastQuantumSchubertPolynomialRing(R: Parent,
                                      num_vars: int,
                                      base_variable_name: str,
                                      q_varname: str = "q",
                                      code_display: bool = False)
```

Quantum Schubert ring generator

Wraps FastSchubertPolynomialRing(), omitting indices and setting
is_quantum to True.

**Arguments**:

- `R` _Parent_ - The base ring
- `num_vars` _int_ - Cardinality of the sets of variables
- `base_variable_name` _str_ - Base variable name
- `q_varname` _str, optional_ - Variable name of the q-ring. Defaults to "q".
- `code_display` _bool, optional_ - Whether to display the indices as the Lehmer code. Defaults to False.
  
  

**Returns**:

- `FastSchubertPolynomialRing_xbasis` - Element constructor of the ring

