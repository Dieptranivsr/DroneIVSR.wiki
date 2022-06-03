## B-splines cheatsheet

> * degree k
> * `n + 1` control points
> * `m + 1` knots
> * `m = n + k + 1`

## B-splines

Downside of Bézier splines is their global nature: moving a single control point changes the whole spline. A possible solution to this issue are the **B-spline**

Give a degree *k*, control polygon d_o

When $a \ne 0$, there are two solutions to $(ax^2 + bx + c = 0)$ and they are 
$$ x = {-b \pm \sqrt{b^2-4ac} \over 2a} $$

**The Cauchy-Schwarz Inequality**

$$\left( \sum_{k=1}^n a_k b_k \right)^2 \leq \left( \sum_{k=1}^n a_k^2 \right) \left( \sum_{k=1}^n b_k^2 \right)$$

![bbasis](https://user-images.githubusercontent.com/69444682/171902608-8142e617-37a2-4f07-8694-8d736995115c.gif)