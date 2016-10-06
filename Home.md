## References

* [CAD: the basic algorithm](http://epubs.siam.org/doi/abs/10.1137/0213054)

* [QE by partial CAD](https://www.usna.edu/CS/qepcadweb/B/QEPCAD.html)

* [ISSAC 2004 Tutorial: Cylindrical Algebraic Decomposition](https://www.usna.edu/Users/cs/wcbrown/research/ISSAC04/Tutorial.html)


## Next session (19/10)

* Have a working minimal prototype (`lifting`, `projection`)



## Past goals

* Convert a multivariate polynomial into a univariate with polynomial coefficients;

* Skeleton for `stack` and `cell` classes; 
   - For `cell`: `.dimension`,  `.contains` (a point), `.sample` (give a sample point inside the cell)

   - For `stack`: `.dimension` (max of cell dimensions), `len` (how many cells), `get_cell(i)`
(with `i` the index)


* Write tests (use *doctest*);


* Have a detailed understanding of the CAD steps:
    1. Projection (Enric, Aina)
    2. Extension (Ferran, Raquel)

* Have *Python* (and maybe *ipython*) with `sympy` installed on your own computer. It must be *python 3*!