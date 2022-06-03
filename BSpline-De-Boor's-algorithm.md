## B-splines cheatsheet

> * degree k
> * `n + 1` control points
> * `m + 1` knots
> * `m = n + k + 1`

## B-splines

![Screenshot from 2022-06-03 23-04-33](https://user-images.githubusercontent.com/69444682/171903275-89c5c0ce-f702-4b40-a635-e529221e0341.png)

![bbasis](https://user-images.githubusercontent.com/69444682/171902608-8142e617-37a2-4f07-8694-8d736995115c.gif)

![Screenshot from 2022-06-03 23-04-50](https://user-images.githubusercontent.com/69444682/171903298-c12833ea-0a02-4b54-a8b5-3c442f607e8f.png)

## De Boor's algorithm

![Screenshot from 2022-06-03 23-06-16](https://user-images.githubusercontent.com/69444682/171903488-604b71a7-d647-4d0f-8fe1-b4ceff0446c6.png)

![Screenshot from 2022-06-03 23-07-03](https://user-images.githubusercontent.com/69444682/171903562-985ca34b-131f-4a1a-900e-96fdcdbcdec2.png)

![Screenshot from 2022-06-03 23-07-39](https://user-images.githubusercontent.com/69444682/171903799-d97c2d9c-f8d9-47b9-8da0-2dbfdb3affcf.png)


<img src="https://user-images.githubusercontent.com/69444682/171904709-64affaf2-1e0b-424a-8ddc-3cdaa6a55c2f.png" width="350"> <img src="https://user-images.githubusercontent.com/69444682/171903758-ef7db78e-30d8-481a-b7b4-bacdffc88cc8.png" width="3500"> 

A cubic B-spline with 16 segments and endpoint interpolation.

## ToDo

1. Implement the De Boor’s algorithm.
2. Evaluate B-spline for the `simple` dataset. Modify the knot vector and recompute. What changed?
3. Evaluate B-spline for the `spiral` dataset. Modify the knot vector to `0 0 0 0 1 1 1 1 2 2 2 2 3 3 3 3 4 4 4 4 5 5 5 5`. What changed?
4. Evaluate B-spline for the `camel` dataset. Move the front leg by changing the x-coordinate of the last control point to `-1.5`. Which segments of the curve have changed? Why?

## NURBS

![Screenshot from 2022-06-03 23-10-13](https://user-images.githubusercontent.com/69444682/171904106-cd831d60-4c45-462a-8ecb-2a1e66d19cb0.png)

```python
matrix[:,0] *= matrix[:,2]
matrix[:,0] /= matrix[:,2]
```

## Resources
* [B-spline](https://en.wikipedia.org/wiki/B-spline) and [De Boor’s algorithm](https://en.wikipedia.org/wiki/De_Boor's_algorithm)
* [1.4.2 B-spline curve](http://web.mit.edu/hyperbook/Patrikalakis-Maekawa-Cho/node17.html) and [1.4.3 Algorithms for B-spline curves](http://web.mit.edu/hyperbook/Patrikalakis-Maekawa-Cho/node18.html), online chapters from the book Shape Interrogation for Computer Aided Design and Manufacturing by N. Patrikalakis, T. Maekawa & W. Cho
* [NURBS](https://en.wikipedia.org/wiki/Non-uniform_rational_B-spline) on wikipedia (includes the circle example)
* [homepage of Prof. de Boor](http://pages.cs.wisc.edu/~deboor/)