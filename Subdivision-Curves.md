## Subdivision Curves

![Screenshot from 2022-06-04 00-29-16](https://user-images.githubusercontent.com/69444682/171916161-385a101a-1034-463b-867b-12c9609f8c00.png)

![chaikin-animation](https://user-images.githubusercontent.com/69444682/171916121-699a3d7e-278c-4dd2-9f58-5de8b4748f26.gif)

There are two kinds of schemes: approximating schemes change the positions of old vertices, while the interpolating schemes don’t.

## Chaikin’s scheme

Introduced in 1974 by George Chaikin, this algorithm revolutionized the world of numerical geometry. Limit curve is a uniform quadratic B-spline.

![Screenshot from 2022-06-04 00-31-49](https://user-images.githubusercontent.com/69444682/171916377-8198fae3-0919-4905-8144-fd082bde4d14.png)

![chaikin-scheme](https://user-images.githubusercontent.com/69444682/171916302-333127e3-9176-47e6-a355-09a05a35c08f.gif)

## Corner-cutting

Generalization of Chaikin’s algorithm with two parameters `0 < a < b < 1`.

![Screenshot from 2022-06-04 00-31-49](https://user-images.githubusercontent.com/69444682/171916654-5d250e03-9057-451e-9335-ea1893d8c33f.png)

Setting `a = 0.25, b = 0.75` gives Chaikin. The following example uses `a = 0.1, b = 0.6`:

![corner-cutting](https://user-images.githubusercontent.com/69444682/171916558-f57ff616-c25d-4106-b7b7-eedabc9d2fb0.gif)

## Four-point

Unlike corner cutting, the four-point scheme is interpolatory.

![Screenshot from 2022-06-04 00-35-50](https://user-images.githubusercontent.com/69444682/171917023-17caa095-7421-4204-a3bf-836604ec66e1.png)

![four-point](https://user-images.githubusercontent.com/69444682/171917008-6244a7de-86bf-45f5-8f6c-7b5dc9854363.gif)

