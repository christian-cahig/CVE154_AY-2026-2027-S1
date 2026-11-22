# Lessons

*Last updated 22 November 2026*

## Module 1. Univariate root-finding

1. Bracketing methods for algebraic and transcendental equations
   - Bisection
     - NME8i, Section 5.2
     - NMPy3, Section 4.3
   - False-position (regula falsi)
     - NME8i, Section 5.3
     - NMPy3, Section 4.4
2. Open methods for algebraic and transcendental equations
   - Fixed-point iteration
     - NME8i, Section 6.1
     - AEM11, Section 19.2, pp. 808 - 811
   - Newton-Raphson
     - NME8i, Section 6.2
     - AEM11, Section 19.2, pp. 811 - 815
     - NMPy3, Section 4.5
   - Secant
     - NME8i, Section 6.3
     - AEM11, Section 19.2, pp. 815 - 816
     - NMPy3, Section 4.4
3. Methods for polynomials
   - Müller's
     - NME8i, Section 7.4
   - Bairstow's
     - NME8i, Section 7.5
   - Laguerre's
     - NMPy3, Section 4.7
   - Jenkins-Traub
     - NMPy3, Section 4.7

### Readings

1. Errors and propagation thereof
   - AEM11, Section 19.1
2. Graphical methods
   - NME8i, Section 5.1
3. Incremental search and initial guesses
   - NME8i, Section 5.4
   - NMPy3, Section 4.2
4. Multiplicity of roots
   - NME8i, Section 6.5
5. Polynomial evaluation and differentiation
   - NME8i, Section 7.2
   - NMPy3, Section 4.7
6. Polynomial deflation
   - NME8i, Section 7.2
   - NMPy3, Section 4.7

### Software tools

1. [`scipy.optimize.bisect`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.bisect.html)
2. [`scipy.optimize.newton`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.newton.html)
3. [`scipy.optimize.toms748`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.toms748.html)
4. [`scipy.optimize.elementwise.bracket_root`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.elementwise.bracket_root.html)
5. [`numpy.polynomial.polynomial.Polynomial`](https://numpy.org/doc/stable/reference/generated/numpy.polynomial.polynomial.Polynomial.html)
6. [`numpy.polynomial.polynomial.polyval`](https://numpy.org/doc/stable/reference/generated/numpy.polynomial.polynomial.polyval.html)
7. [`numpy.polynomial.polynomial.polyder`](https://numpy.org/doc/stable/reference/generated/numpy.polynomial.polynomial.polyder.html)
8. [`numpy.polynomial.polynomial.polydiv`](https://numpy.org/doc/stable/reference/generated/numpy.polynomial.polynomial.polydiv.html)
9. [`numpy.polynomial.polynomial.polyroots`](https://numpy.org/doc/stable/reference/generated/numpy.polynomial.polynomial.polyroots.html)

## Module 2. Curve-fitting and interpolation

Stay tuned.

## Module 3. Matrix arithmetic and operations

1. Addition, subtraction, multiplication
2. Identity, zeros, and ones matrix

## Module 4. Systems of linear algebraic equations

1. Matrix-vector notation
   - Coefficient matrix
   - RHS vector
   - Unknowns vector
   - Augmented matrix
2. Properties
   - Existence of solutions
   - Coefficient matrix (nonsingularity, determinant, conditioning)
   - Scaling and superposition
   - Effects of algebraic manipulations on and rearrangement of equations
   - Diagonal dominance
3. Triangular (lower, upper) systems
   - Forward substitution
   - Backward substitution
4. Gauss elimination and variants
   - Reduced row echelon form
   - Partial pivoting
   - Gauss-Jordan
5. LU decomposition and variants
   - Crout
   - Doolitle

## Module 5. Multivariate root-finding

Stay tuned.
