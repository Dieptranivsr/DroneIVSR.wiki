## Bézier splines

Bézier curves become harder to work with as the number of control points gets bigger. The main reason is their global nature – moving a single control point influences the whole curve. Do you know why? (Hint: take a look at the De Casteljau schema in the previous TP.)

Also, more control points means higher-degree polynomial, which quickly becomes impractical. Today, we’ll be dealing with one possiblity on how to overcome this problem: the Bézier splines.

Informally, spline is a collection of curves connected with some degree of smoothness. There is more than one way to define what does it mean for two curves to be smoothly connected. The most commonly used is the Ck smoothness.

![Screenshot from 2022-06-03 23-59-14](https://user-images.githubusercontent.com/69444682/171911386-8d0dfff3-3bcc-44fe-a7a5-f17ccb3bb189.png)

![Screenshot from 2022-06-03 23-50-51](https://user-images.githubusercontent.com/69444682/171910041-9c7170ca-9939-4e7d-ab98-d88ef1116cd0.png)

![Screenshot from 2022-06-04 00-00-14](https://user-images.githubusercontent.com/69444682/171911797-28fda756-926a-49ac-8d86-c58b1b856aa2.png)

![Screenshot from 2022-06-04 00-02-13](https://user-images.githubusercontent.com/69444682/171911872-1d5a9936-3eca-4e4a-9d99-7f0abd767aa0.png)

![Screenshot from 2022-06-04 00-02-51](https://user-images.githubusercontent.com/69444682/171911973-0815a745-d8c8-4035-b695-eaf98580570d.png)

![Screenshot from 2022-06-04 00-03-02](https://user-images.githubusercontent.com/69444682/171911982-dc3d93cc-9566-49ea-ad98-6ba556ea11c1.png)

![Screenshot from 2022-06-04 00-03-47](https://user-images.githubusercontent.com/69444682/171912061-da7966c4-c816-4db9-a712-492cc658eff1.png)

![Screenshot from 2022-06-04 00-04-17](https://user-images.githubusercontent.com/69444682/171912110-aa836418-85ab-44f6-9a46-dac40c3a2ddc.png)

![Screenshot from 2022-06-04 00-05-40](https://user-images.githubusercontent.com/69444682/171912319-6b7ac2ea-7a32-4a01-807b-8f25a1b07cce.png)

![Screenshot from 2022-06-04 00-05-01](https://user-images.githubusercontent.com/69444682/171912280-30d2c312-a674-4fc7-a7e6-5bf5b72f089c.png)

![image](https://user-images.githubusercontent.com/69444682/171912370-0bef3fc9-d054-4be2-8782-518f9b1f2334.png)

![Screenshot from 2022-06-04 00-06-31](https://user-images.githubusercontent.com/69444682/171914618-305ad14d-3ed4-4634-83b8-ae9f40d4bafa.png)

![Screenshot from 2022-06-04 00-07-06](https://user-images.githubusercontent.com/69444682/171912543-254a5206-cc42-47ff-beb8-76c72ead5c93.png)

![Screenshot from 2022-06-04 00-06-56](https://user-images.githubusercontent.com/69444682/171912535-be3633fe-361f-458e-992e-e739a0796413.png)






