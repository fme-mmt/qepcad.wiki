Posar els polinomis en la forma que interessa: Usar la funció `collect` del **Sympy**, especificant quina és la variable respecte de la qual volem "col·lectar". Penso que la forma en la que guardem els polinomis serà molt important a l'hora de picar còmodament i fer un codi que es pugui entendre bé. Per cert, la funció `collect` tarda una miqueta.

* `LC(f, order=None)` [source]
Returns the leading coefficient of f.

* `LT(f, order=None)` [source]
Returns the leading term of f.

* `sympy.polys.polytools.subresultants(f, g, *gens, **args)` [source]
Compute subresultant PRS of f and g.

Tot lo de *reduct* i *Reducta* és fàcil de programar. Bàsicament, és fer `F - LT(F, order = None)`

* `all_roots(f, multiple=True, radicals=True)` [source]

Return a list of real and complex roots with multiplicities.

* `all_coeffs(f)` [source]
Returns all coefficients from a univariate polynomial f.

* `coeffs(f, order=None)` [source]
Returns all non-zero coefficients from f in lex order.

*  `sympy.polys.polytools.poly(expr, *gens, **args)` [source]
Efficiently transform an expression into a polynomial.

* `sympy.polys.polytools.poly_from_expr(expr, *gens, **args)` [source]
Construct a polynomial from an expression.

* `sympy.polys.polytools.parallel_poly_from_expr(exprs, *gens, **args)` [source]
Construct polynomials from expressions.

* `sympy.polys.polytools.degree(f, *gens, **args)` [source]
Return the degree of f in the given variable.

* p = sympy.poly(x*y**2 + 2*z); p.gens
Construct a polynomial from expression and get its variables.


El sympy proporciona la classe [AlgebraicNumber](http://docs.sympy.org/dev/modules/polys/reference.html#sympy.polys.numberfields.AlgebraicNumber) per representar nombres algebraics.