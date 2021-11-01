*How many people must be there in a room to make the probability 100% that at-least two people in the room have same birthday?*

Answer: 367 (since there are 366 possible birthdays, including February 29).

The above question was simple. Try the below question yourself.

***How many people must be there in a room to make the probability 50% that at-least two people in the room have same birthday?***

Answer: 23

The number is surprisingly very low. In fact, we need only 70 people to make the probability 99.9 %.

Let us discuss the generalized formula.

*What is the probability that two persons among n have same birthday?*

Let the probability that two people in a room with n have same birthday be P(same). P(Same) can be easily evaluated in terms of P(different) where P(different) is the probability that all of them have different birthday.

P(same) = 1 – P(different)

P(different) can be written as 1 x (364/365) x (363/365) x (362/365) x …. x (1 – (n-1)/365)

*How did we get the above expression?*

Persons from first to last can get birthdays in following order for all birthdays to be distinct:
 
The first person can have any birthday among 365

The second person should have a birthday which is not same as first person 

The third person should have a birthday which is not same as first two persons.

……………

…………… 

The n'th person should have a birthday which is not same as any of the earlier considered (n-1) persons.

**Approximation of above expression**

The above expression can be approximated using Taylor’s Series.

![This is an image](https://github.com/Dieptranivsr/DroneIVSR/blob/master/media/quicklatex.com-f48bfba199a49261b2eeac98fdd27c6f_l3.svg)