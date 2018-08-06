## Week 2

Covered in this week:
- Analyse simple algorithms to work out an estimate of running time;
- Identify some techniques that can drastically reduce the running time of an algorithm;
- Use a mathematical framework that more rigorously describes the running time of an algorithm; and
- Understand efficient search algorithms.
- [ ] Code examples implemented

## Summary of this week:

### Algorithm analysis

Algorithm analysis assists us in determining the number of resources, such as time and space, that an algorithm will require
Helps deliver efficient and reliable software.

An algorithms running time is quite dependent on the amount of input. 
eg. 10 000 > 10 number input

### Examples of running time

**Problem 1: Minimum element in an array**
* Given an array of N items, find the smallest item.
* Algorithm: As we do not know whether the array is sorted, finding the smallest item would require sequential scanning of the array comparing each item with the minimum-so-far item.
* Running time of this algorithm will be a function of N.
* In fact, this linear algorithm is as good as we can hope for

**Problem 2: Closest points in the plane**
* Given N points in a plane (i.e., with xy-coordinate system), find the pair of points that are closest together.
* Algorithm: As we have exactly N(N – 1)/2 pairs of points, we can scan all these pairs to find the solution.
* Running time of this algorithm will be a function of N2. 
* This quadratic algorithm is however far from optimal but we are not interested to unfold this debate here.

**Problem 3: Colinear points in the plane.**
* Given N points in a plane (i.e., with xy-coordinate system), find whether any three points are perfectly aligned on a straight line.
* Algorithm: As we have exactly N(N – 1)(N – 2)/6 triplets of points, we can scan all these triplets to find the solution.
* Running time of this algorithm will be a function of N3. 
* This cubic algorithm is however far from optimal but again we are not interested to unfold this debate here.

**Growth Rate of Running time**

<a href="https://drive.google.com/uc?export=view&id=1gIzwiiwcnsJxKyybPsCarlh3-duzzJ50"><img alt="Growth Rate of running time" src="https://drive.google.com/uc?export=view&id=1gIzwiiwcnsJxKyybPsCarlh3-duzzJ50" width=380px height=300px title="Click for a larger version."></a>

**Function in order of increasing growth rate**

<a href="https://drive.google.com/uc?export=view&id=1fKWbZ23yv7kNiE5Q8EjLvtYvG5u_wydB"><img alt="Function in Order of increasing growth rate" src="https://drive.google.com/uc?export=view&id=1fKWbZ23yv7kNiE5Q8EjLvtYvG5u_wydB" width=280px height=300px title="Click for the larger version."></a>

### Big-Oh notation

Big-Oh notation expresses the running time of an algorithm, formally termed as the computational complexity, using the function form O() with the dominant term as the parameter
eg. cubic function is thus: O(N^3)

**Remember that in the Big-Oh notation**
* Only the most dominant term is mentioned.
    * N^2 + N is O(N^2).
* Constants are ignored.
    * 5N and 2N are both O(N).
* The analysis only holds for sufficiently large input size.
    * For small amounts of input the complexity analysis is meaningless, and it is usually better to select an algorithm that is simple to implement.## 


***

- Big-Oh
  - T(N) is O(F(N)) if there are positive constants c and N0 such that T(N) ≤ cF(N) when N >= N0.
- Big-Omega
  - T(N) is omega(F(N)) if there are positive constants c and N0 such that T(N) >= cF(N) when N >= N0.
- Big-Theta
  - T(N) is theta(F(N)) if and only if T(N) is O(F(N)) and T(N) is omega(F(N)).
- Little-Oh
  - T(N) is o(F(N)) if and only if T(N) is O(F(N)) and T(N) is not theta(F(N)).

<a href="https://drive.google.com/uc?export=view&id=1mqijHnkUZWEJLMug94zmeEYkZx765iKZ"><img src="https://drive.google.com/uc?export=view&id=1mqijHnkUZWEJLMug94zmeEYkZx765iKZ" width=400px height=380px title="Click for the larger version."/></a>

***
