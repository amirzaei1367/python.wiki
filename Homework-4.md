# Implementing the Euclidean Algorithm using Recursion
## Background:

The Euclidean algorithm is an efficient method for finding the greatest common divisor (GCD) of two integers. It works by repeatedly applying the following rule:

**Base Case:** If one of the numbers is 0, the GCD is the other number.<br>
**Recursive Case:** If both numbers are positive, the GCD is equal to the GCD of the smaller number and the remainder obtained by dividing the larger number by the smaller number.

## part 1  (50 points)
Implement a function (called gcd_recursion) that calculates the Greatest Common Divisor (GCD) of two non-negative integers using the Euclidean algorithm recursively
example outputs:
```
gcd_recursion(2, 6)
```
2
```
gcd_recursion(12, 18)
```
6
```
gcd_recursion(1200, 2345)
```
45

## part 2  (50 points)
Implement a function (called gcd_iterative) that calculates the Greatest Common Divisor (GCD) of two non-negative integers using the  iterative approach


