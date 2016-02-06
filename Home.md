# Equality Checker


#### Useful code snippets that may or may not prove useful:

Possibly test equations for 'equality'?
```python
def equation_equality(test_lhs, test_rhs, target_lhs, target_rhs):
    """Compare two equations for equality.

       In this context, two equations are considered equal if
       ((LHS1==LHS2) and (RHS1==RHS2)) or ((LHS1==RHS2) and (RHS1==LHS2))
       i.e. ignoring which side is actually which, both equations must have sides
       which are equal to the other equation's sides.
       This may throw the same exceptions as equality(), and the equality_type returned
       will be the weakest of the matches for the left and right sides.
        - 'test_lhs' should be one side of the untrusted sympy expression to check.
        - 'test_rhs' should be the other side of the untrusted sympy expression to check.
        - 'target_lhs' should be one side of the trusted sympy expression to match against.
        - 'target_rhs' should be the other side of the trusted sympy expression to match against.
    """
    # Implement the equality_type precedence: e.g. if one side matches exactly but the other
    # side matches numerically, this precedence means the match is considered "numeric".
    eq_precedence = ["numeric", "symbolic", "exact"]

    # Compare left side to left side of both expressions and then work out overall
    # equality and equality_type given the precedence.
    ll, ll_type = equality(test_lhs, target_lhs)
    rr, rr_type = equality(test_rhs, target_rhs)
    equal = ll and rr
    equality_type = eq_precedence[min(eq_precedence.index(ll_type), eq_precedence.index(rr_type))]

    # If that wasn't equal, try the left to right comparison:
    if not equal:
        lr, lr_type = equality(test_lhs, target_rhs)
        rl, rl_type = equality(test_rhs, target_lhs)
        equal = lr and rl
        equality_type = eq_precedence[min(eq_precedence.index(lr_type), eq_precedence.index(rl_type))]

    return equal, equality_type
```

Add support for answers in terms of derivatives and integrals?
```python
global_dict = {"diff": sympy.Derivative, "integrate": sympy.Integral}
# To actual perform symbolic differentiation/integration:
expr.doit()
```

Add in assumptions about variables?
```python
from sympy.assumptions.refine import refine, Q

for x in expr.free_symbols:
    expr = refine(expr, Q.positive(x))
```