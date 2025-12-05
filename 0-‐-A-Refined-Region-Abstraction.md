We briefly introduce the region abstraction used in the algorithms implemented in TARZAN.
This is a refinement of the classical region abstraction that tracks the order in which clocks become unbounded.
While this new representation may induce a finer partitioning of the state space, it guarantees at most three immediate delay predecessors for any region.

## Representing Regions with Ordered Clock Partitions

We introduce a new representation of the region abstraction that captures the order in which clocks become unbounded, i.e., their value exceeds the maximum constant appearing in a TA, which we assume to be equal for all clocks and denoted by cm. 
For bounded clocks, i.e., those with value up to cm, only the ordering of their fractional parts is preserved.

Let A = (Act, Q, Q0, XA, T) be a TA, q in Q, and l,r in N be two integers such that l+r <= size(XA). 
We denote by Xi subset of XA a subset of clocks of A, for -l <= i <= r. 
We require that these subsets induce a partition of XA, i.e., XA = union(Xi) and, for all indices -l <= i,j <= r such that i != j, Xi intersect Xj = empty. 
Finally, we introduce a function h : XA -> {0, ..., cm} that assigns an integer value to each clock in XA. 
A region of A can be represented as follows:

<p align="center">
R := { q, h, X_-l, X_-(l-1), ..., X_-1, X_0, X_1, ..., X_(r-1), X_r } &nbsp;&nbsp;&nbsp; (1)
</p>

In particular, the set X_0 is always present even if empty, while the other sets are omitted when empty. 
The sets X_-l, ..., X_-1 represent unbounded clocks, capturing the ordering in which the clocks become unbounded (e.g., all clocks in X_-1 become unbounded simultaneously and before all clocks in X_-2). 
Conversely, the sets X_1, ..., X_r represent bounded clocks, capturing the ordering of their fractional parts (e.g., the fractional parts of all clocks in X_1 are equal and less than the fractional parts of all clocks in X_2). 
X_0 contains bounded clocks that have no fractional part (we also say these clocks are in the unit). 
The integers l and r denote the number of sets containing unbounded and bounded clocks, respectively (r does not consider bounded clocks in X_0). 
Their values are automatically updated whenever a set is inserted into or removed from R.

## Region Implementation in TARZAN

Regions are defined in the `Region.h` header and implemented in the corresponding `Region.cpp` file.
The main attributes of regions are the following:
```cpp
int q{};
std::vector<int> h{};
std::deque<boost::dynamic_bitset<>> unbounded{};
boost::dynamic_bitset<> x0{};
std::deque<boost::dynamic_bitset<>> bounded{};
absl::btree_map<std::string, int> variables{};
```
In particular:
- `q` is the region location.
- `h` is a vector containing the integer value for each clock.
- `unbounded` corresponds to sets X_-l, X_-(l-1), ..., X_-1 of Equation (1).
- `x0` corresponds to the set X_0 of Equation (1).
- `bounded` corresponds to sets X_1, ..., X_(r-1), X_r of Equation (1).
- `variables` contains integer variables.

**Warning:** be careful when dealing with clock indices.
Suppose we have three clocks, denoted by x, y, and z; it is possible to get the index of clocks from a TA by using the `getClocksIndices()` function from the `ast.h` header.
Their indices, as returned by `getClocksIndices()`, are assumed to be x-0, y-1, and z-2.
These indices must be used as-is when dealing with the `h` vector.
However, `boost::dynamic_bitset` requires a different convention if we want those clocks to be represented in that order in bitsets.
For this reason, TARZAN has an auxiliary function called `cIdx()` which returns the correct index of clocks when dealing with `boost::dynamic_bitset` indexing.
In a `boost::dynamic_bitset`, a value 1 means an element (a clock) is contained in that bitset, a 0 means an element is not contained in that bitset.

An example of region with clocks x, y, and z is reported as follows:
```txt
q: 5
h: [  3  4  1  ]
unbounded: [  001  ]
x0:        [  000  ]
bounded:   [  110  ]
variables: []
```

To better understand the indices, we show the clocks over the elements of the above example:
```txt
      x  y  z
h: [  3  4  1  ]

              xyz
unbounded: [  001  ]

              xyz
x0:        [  000  ]

              xyz
bounded:   [  110  ]
```

Without using the `cIdx()` function, we would obtain the opposite order in `boost::dynamic_bitset`.
For example, the above `bounded` set would become:
```txt
              zyx
bounded:   [  110  ]
```

## Network Regions

TARZAN also supports networks of TA.
Network regions are defined in the `NetworkRegion.h` header and implemented in the corresponding `NetworkRegion.cpp` file.
The main attributes of network regions are the following:
```cpp
std::vector<region::Region> regions{};
absl::btree_set<int> isAorC{};
std::deque<absl::btree_map<int, boost::dynamic_bitset<>>> clockOrdering{};
absl::btree_map<std::string, int> networkVariables{};
std::vector<std::optional<int>> targetLocations{};
std::vector<std::vector<timed_automaton::ast::clockConstraint>> goalClockConstraints{};
```
In particular:
- `regions`: a vector of regions, where regions are defined as above.
- `isAorC`: an additional data structure aimed to help in the computation of successor network regions.
- `clockOrdering`: an additional data structure aimed at maintaining correct clock ordering between clocks in different regions inside the network.
- `networkVariables`: shared integer variables (each region in the network sees the same value).
- `targetLocations`: the target locations as specified in the reachability query.
- `goalClockConstraints`: the target clock constraints as specified in the reachability query.

Note that `targetLocations` and `goalClockConstraints` have been directly inserted inside a network region only to ease the implementation of symmetry reduction.
Future optimizations may enhance this computation by removing them from the network region class.

---

<a href="https://github.com/andreamanini98/TARZAN/wiki">
← <strong>Prev</strong>
</a>
&nbsp;
&nbsp;
<a href="https://github.com/andreamanini98/TARZAN/wiki/1-%E2%80%90-Installation">
<strong>Next</strong> →
</a>
