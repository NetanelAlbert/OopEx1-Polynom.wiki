ComplexFunction - form: Operation(function, function) when function is a Monom, Polynom or ComplexFunction.

ComplexFunction class have 3 constructor:

1.ComplexFunction(function f).

2.ComplexFunction(Operation op, function f1, function f2).

3.ComplexFunction(String s, function f1, function f2).

ComplexFunction class have some functions:

1.f(x) - Calculate specific x (double x).

2.initFromString that gets String and return function.

3.copy - Create a deep copy of this.

4.geters: left, right, getOp.

5.Operations functions that get (function f) : plus, mul, div, max, min, comp. the functions change this object shape to op(this, f).

6.equals - Check if two objects are partly equals (issue #2).

7.to string - return a string of the ComplexFunction shape: "op(left, right)".

We also have Unit test for Complex function class.