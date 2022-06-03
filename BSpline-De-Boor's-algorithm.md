## B-splines cheatsheet

> * degree k
> * `n + 1` control points
> * `m + 1` knots
> * `m = n + k + 1`

## B-splines

Downside of Bézier splines is their global nature: moving a single control point changes the whole spline. A possible solution to this issue are the **B-spline**

Give a degree *k*, control polygon d_o