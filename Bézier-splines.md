## Bézier splines

Bézier curves become harder to work with as the number of control points gets bigger. The main reason is their global nature – moving a single control point influences the whole curve. Do you know why? (Hint: take a look at the De Casteljau schema in the previous TP.)

Also, more control points means higher-degree polynomial, which quickly becomes impractical. Today, we’ll be dealing with one possiblity on how to overcome this problem: the Bézier splines.

Informally, spline is a collection of curves connected with some degree of smoothness. There is more than one way to define what does it mean for two curves to be smoothly connected. The most commonly used is the Ck smoothness.

![Screenshot from 2022-06-03 23-59-14](https://user-images.githubusercontent.com/69444682/171911386-8d0dfff3-3bcc-44fe-a7a5-f17ccb3bb189.png)

![Screenshot from 2022-06-03 23-50-51](https://user-images.githubusercontent.com/69444682/171910041-9c7170ca-9939-4e7d-ab98-d88ef1116cd0.png)

![Screenshot from 2022-06-04 00-00-14](https://user-images.githubusercontent.com/69444682/171911797-28fda756-926a-49ac-8d86-c58b1b856aa2.png)

![Screenshot from 2022-06-04 00-02-13](https://user-images.githubusercontent.com/69444682/171911872-1d5a9936-3eca-4e4a-9d99-7f0abd767aa0.png)

