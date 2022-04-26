First of all, any quadratic B-spline basis function is determined by 4 knots. Hence to have 4 control points you need 7 knots. Say they are (1,2,3,4,5,6,7). Each basis function can be represented by the subsequence of knots which are used for computing it. They are (1,2,3,4), (2,3,4,5), (3,4,5,6), (4,5,6,7) and correspond to the control points $c_1$, $c_2$, c3, c4.

```math
e^{i\pi} + 1 = 0
```