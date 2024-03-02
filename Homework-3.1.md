# Implementing the Euclidean Algorithm using Recursion
## Objective: 
Implement a function that calculates the Greatest Common Divisor (GCD) of two non-negative integers using the Euclidean algorithm recursively.

## Background:

The Euclidean algorithm is an efficient method for finding the greatest common divisor (GCD) of two integers. It works by repeatedly applying the following rule:

 **Base Case:** If one of the numbers is 0, the GCD is the other number.
 **Recursive Case:** If both numbers are positive, the GCD is equal to the GCD of the smaller number and the remainder obtained by dividing the larger number by the smaller number.