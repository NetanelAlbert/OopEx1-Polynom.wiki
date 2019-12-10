The class have 1 field:

Polynom - form: list of monoms. ([Monom class](https://github.com/NetanelAlbert/OopEx1-Polynom/wiki/Monom-class))

Full definition of Polynom - [Wikipedia page](https://de.wikipedia.org/wiki/Polynom) .

TreeMap map - we used this data stracture for 2 reasons:

1.to add/get Monoms easely and quick by the Key-Value Method. we did it by use the power of the Monom as the key.

2.to keep the Monoms sorted (by the power value).

The class have 3 constructor:

1.Defult constractor.

2.String constractor- get string of polynom and make it to new polynom.

3.Copy constractor.

Polynom class have some functions:

1.Add monom to our polynom.

2.Add polynom to our polynom.

3.Substract monom from our polynom.

4.Multiply our polynom with other polynom.

5.Multiply our polynom with monom.

6.equals - Check if two objects are equals.

7.isZero - Check if the polynom is the zero monom.

8.Root - finds a root value of a polynom while given 2 values that 1 is positive and the other negative and eps which will make sure that we are eps close to the 0.

9.copy - Create a deep copy of this Polynum.

10.Derivative of the polynom.

11.Area - Compute Riemann's Integral over this Polynom starting from x0, till x1 using eps size steps.

12.Iterator (of Monoms) over this Polynom.

13.f(x) - Calculate specific x to the polynom (double x).

14.to string - return a string of the Polynom.

15.initFromString that get String and return polynom.

We also have Unit test for Polynom class.