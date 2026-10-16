# Groups

## Group Definition: 
A [group](https://en.wikipedia.org/wiki/Group_(mathematics)) (G, *) is a set G paired with a binary operation * satisfying the following axioms: 
### 1) Closure: 
*: G x G -> G
### 2) Associativity: 
(a * b) * c = a (b * c)
### 3) Identity Element: 
There exists a unique element e such that for all a, a * e = e * a = a
### 4) Inverse Element: 
For all a there exists a unique element a' such that a * a' = a' * a = e

## The 2x2 as a Group
To represent a 2x2 Rubiks Cube as a group, we define the set G to consist of all possible scrambles and the binary operation * which composes 2 scrambles to yield a new one. 

### Cardinality of G (Number of Possible Scrambles)
- 8 corners to permute, hence 8!
- Each corner has 3 orientations, except we fix the last so the cube is solvable (no twisted corners) hence 3^7
- Consider only one solved orientation and ignore redundancies (6 faces, 4 edges) hence / 24

Combinations = 8! * 3^7 / 24 = 3,674,160

### Generating Set of a Group
[a generating set of a group](https://en.wikipedia.org/wiki/Generating_set_of_a_group) S is a subset of G such that any element of G can be expressed as a combination (under the group operation) of finitely many elements of the subset and their inverses. We then say G = \<S\>.

A generator of our set G is S = {R, L, U, D, F, B}

In the implementation we use the fact that {D, B, L} is a generator so we can fix the UFR corner to remove redundant states which differ only by rotations.

# Representation of the Cube in Data
We can represent the state of any scramble of the cube using 2 lists: A list keeping track of the permutations of each corner, and a list keeping track of the orientation of each corner. But recall as we fix the UFR corner, then we can omit this corner from the list, leaving us with 2 lists of length = 7. 

Define the permutation list such that the index corresponds to a corner location, so that when permutation[i] = i the corner is permuted.

Define the orientation list such that the index corresponds to a corner, and the value belongs to {0, 1, 2} where 0 is defined as oriented, 1 is defined as clockwise from oriented, 2 is defined as counter-clockwise from oriented. 

Hence the solved state is: 

[0, 1, 2, 3, 4, 5, 6]

[0, 0, 0, 0, 0, 0, 0]

# State Graph of the Cube 
You can construct a [graph](https://en.wikipedia.org/wiki/Graph_(discrete_mathematics)) containing each 3,674,160 possible scrambles of the cube by defining nodes as possible states, and edges as moves.

## Breadth First Search for Optimal Paths
It is then natural to think about the optimal (shortest) path from a node to the solved state. As the state space is relatively small (compared to the 3x3's 43 quintillion states), we can perform a [breadth first search](https://en.wikipedia.org/wiki/Breadth-first_search) to map out each scrambles distance from the solved state. 

### Distribution of Scrambles by Distance
Using the Quarter Turn Metric:

0: 1 (solved state)
 
1:  6

2:  27

3:  120

4:  534

5:  2,256

6:  8,969

7:  33,058

8:  114,149

9:  360,508

10: 930,588
 
11: 1,350,852

12: 782,536

13: 90,280

14: 276

### Goal Based on the Probability Distribution
Taking a weighted average, we result with an average distance of 10.67 turns, with a standard deviation of 1.1675, so our model should aim to find a solution around 9-11 moves on average. 