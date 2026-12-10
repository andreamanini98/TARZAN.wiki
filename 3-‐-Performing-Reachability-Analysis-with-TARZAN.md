We now present a guided example that details how to perform reachability analysis with TARZAN on a single TA.
Before proceeding, ensure that TARZAN and all its required dependencies have already been installed on your local machine.

## The Flower TA

In the following, we perform reachability analysis on the flower TA, adapted from [1].

<p align="center">
<img width="40%" alt="flower" src="https://github.com/user-attachments/assets/24423a11-574c-4914-8a54-62270ac70124"/>
</p>

The flower TA (see figure above) has two locations: $q_0$ (initial) and $\mathit{Goal}$, and it includes $n+1$ clocks, denoted by $x_1, \dots, x_n, y$. Over $q_0$ there are $n$ self loops, one for each clock $x_i$. 
In each self-loop, $x_i$ is compared with the constant $i$ (the guard is $x_i = i$) and reset along such transition. 
To reach $\mathit{Goal}$, all clocks $x_i$ must simultaneously be exactly zero (with no fractional part), while $y$ must satisfy $y \ge 1$.
Consequently, the integer value of $y$ when transitioning to $\mathit{Goal}$ is equal to the least common multiple of $1, 2, \dots, n$.
In the following, we focus on a variant of flower with five clocks, denoted by $x_1, x_2, x_3, x_4, y$.

**Warning:** the following examples have been tested on macOS; they are expected to work also on Linux.


## Integrating TARZAN in a new C++ Project

We assume the created C++ project is based on CMake.
We start by creating the `CMakeLists.txt` file as follows:
```cmake
cmake_minimum_required(VERSION 3.22)
project(newTARZANProject)
set(CMAKE_CXX_STANDARD 20)

add_executable(newTARZANProject main.cpp)

# If you do not have Abseil conflicts, you can remove those lines.
set(ANACONDA_PATH "/opt/anaconda3" CACHE PATH "Path to Anaconda installation to ignore.")
if(ANACONDA_PATH)
    set(CMAKE_IGNORE_PATH "${ANACONDA_PATH}")
    message(STATUS "Ignoring Anaconda path: ${ANACONDA_PATH}")
endif()

# If you already have a version of Abseil installed (e.g., through Homebrew or Anaconda), uncomment the following line.
# This allows to use the Abseil installed together with TARZAN with FetchContent, since libTARZAN.a is built against that version.
# set(absl_DIR "/usr/local/lib/cmake/absl")

# Toggles to enable or disable optimizations.
option(ENABLE_OPTIMIZATION "Enable O3 optimization level." ON)
option(ENABLE_OPENMP "Enable OpenMP parallelization." ON)

if (ENABLE_OPTIMIZATION)
    if (CMAKE_CXX_COMPILER_ID MATCHES "Clang" OR CMAKE_CXX_COMPILER_ID MATCHES "AppleClang" OR CMAKE_CXX_COMPILER_ID MATCHES "GNU")
        set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -O3")
        message(STATUS "O3 Optimization enabled.")
    endif ()
endif ()

# Recall that testing was performed on macOS. Linux paths for omp may differ or be unnecessary.
if (ENABLE_OPENMP)
    if (CMAKE_CXX_COMPILER_ID MATCHES "Clang" OR CMAKE_CXX_COMPILER_ID MATCHES "AppleClang" OR CMAKE_CXX_COMPILER_ID MATCHES "GNU")
        # Homebrew libomp paths.
        set(LIBOMP_INCLUDE_DIR /opt/homebrew/opt/libomp/include)
        set(LIBOMP_LIB_DIR /opt/homebrew/opt/libomp/lib)
        set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Xpreprocessor -fopenmp")
        # Add include path.
        include_directories(${LIBOMP_INCLUDE_DIR})
        target_link_directories(newTARZANProject PRIVATE ${LIBOMP_LIB_DIR})
        message(STATUS "OpenMP enabled.")
    endif ()
endif ()

find_package(TARZAN REQUIRED)
target_link_libraries(newTARZANProject PRIVATE TARZAN::TARZAN)
```
Notice that we have added a workaround in the above `CMakeLists.txt` file excluding the Python Anaconda3 path when building the project.
This was done since the latest version of the Abseil libraries, installed via Homebrew, threw building errors due to conflicting Abseil versions.
If you do not experience such conflicts, you can safely remove those lines.

**Update:** even after the introduction of FetchContent for Abseil, the above workaround for Anaconda3 is still required. 

Then, we create a `main.cpp` file, which we will use to perform a simple reachability analysis on the flower TA.
Finally, we save the flower TA as `flower.txt` in the root directory of the project.
For completeness, we now report the Liana description of the flower variant with five clocks:
```txt
create automaton flower
{
    clocks 
    { 
        x1, x2, x3, x4, y; 
    }
    
    actions 
    { 
        a; 
    }
    
    locations 
    {
        q0   <ini: T>,
        Goal <ini: F>;
    }
    
    transitions 
    {
        (q0, a, [(x4, ==, 4)], [x4], q0),
        (q0, a, [(x3, ==, 3)], [x3], q0),
        (q0, a, [(x2, ==, 2)], [x2], q0),
        (q0, a, [(x1, ==, 1)], [x1], q0),
        (q0, a, [(x1, ==, 0), (x2, ==, 0), (x3, ==, 0), (x4, ==, 0), (y, >=, 1)], [], Goal);
    }
}
```
Up to this point, the tree structure of your project should be similar to this one:
```bash
.
├── cmake-build-debug
├── CMakeLists.txt
├── flower.txt
└── main.cpp
```


## Forward Reachability Analysis

We now detail step-by-step how to perform forward reachability analysis with TARZAN.

First, we include the necessary headers:
```cpp
#include "TARZAN/headers/library.h"
#include "TARZAN/parser/ast.h"
#include "TARZAN/regions/RTS.h"
```

Then, we need to parse the `flower.txt` file to have a suitable C++ representation of such a TA to work with.
We can parse it by specifying the path and the name of the file and then calling the suitable TARZAN parsing function as follows:
```cpp
const std::string automatonFileName = "flower.txt";
const std::string path = "/Users/echo/Desktop/usingLibraryTest/"; // put your correct path here
const TARZAN::timed_automaton::ast::timedAutomaton automaton = TARZAN::parseTimedAutomaton(path + automatonFileName);
```
Remember to set the path according to your local machine.

Then, we need to create a Region Transition System (RTS) object that will be used to perform forward region-based reachability analysis:
```cpp
const TARZAN::region::RTS regionTransitionSystem(automaton);
```

At this point, we must specify the reachability query.
For the flower TA, we start by declaring that we want to reach location $\mathit{Goal}$.
To do so, we will use a map to retrieve the correct identifier for that location:
```cpp
const auto &locToIntMap = regionTransitionSystem.getLocationsToInt();
const int goal = locToIntMap.at("Goal");
```

Although not necessary for this example, we show how it is also possible to specify target clock constraints:
```cpp
std::vector<TARZAN::timed_automaton::ast::clockConstraint> intVarOrClockConstr{};
intVarOrClockConstr.emplace_back("x1", EQ, 0);
intVarOrClockConstr.emplace_back("x2", EQ, 0);
intVarOrClockConstr.emplace_back("x3", EQ, 0);
intVarOrClockConstr.emplace_back("x4", EQ, 0);
intVarOrClockConstr.emplace_back("y", GE, 1);
```

Finally, we perform the actual forward reachability analysis:
```cpp
const std::vector<TARZAN::region::Region> rts = regionTransitionSystem.forwardReachability(intVarOrClockConstr, goal, DFS, false);
```
Here, the state space is explored in DFS mode.
The execution of the program automatically terminates after a forward reachability function is called.
To avoid this behavior, it is possible to comment the `#define EARLY_EXIT` preprocessor directive contained in the `RTS.cpp` file **before** installing TARZAN.

The full `main.cpp` file is reported for completeness:
```cpp
#include "TARZAN/headers/library.h"
#include "TARZAN/parser/ast.h"
#include "TARZAN/regions/RTS.h"

int main()
{
    // Parsing a TA from a textual Liana representation.
    const std::string automatonFileName = "flower.txt";
    const std::string path = "/Users/echo/Desktop/usingLibraryTest/"; // put your correct path here
    const TARZAN::timed_automaton::ast::timedAutomaton automaton = TARZAN::parseTimedAutomaton(path + automatonFileName);

    // Building an RTS object used for reachability analysis.
    const TARZAN::region::RTS regionTransitionSystem(automaton);

    // Defining the target locations.
    const auto &locToIntMap = regionTransitionSystem.getLocationsToInt();
    const int goal = locToIntMap.at("Goal");

    // Defining target clock constraints.
    std::vector<TARZAN::timed_automaton::ast::clockConstraint> intVarOrClockConstr{};
    intVarOrClockConstr.emplace_back("x1", EQ, 0);
    intVarOrClockConstr.emplace_back("x2", EQ, 0);
    intVarOrClockConstr.emplace_back("x3", EQ, 0);
    intVarOrClockConstr.emplace_back("x4", EQ, 0);
    intVarOrClockConstr.emplace_back("y", GE, 1);

    // Performing forward reachability analysis.
    const std::vector<TARZAN::region::Region> rts = regionTransitionSystem.forwardReachability(intVarOrClockConstr, goal, DFS, false);

    return 0;
}
```

Once executed, the results should be:
```txt
Goal is reachable
Number of regions: 95
Total time       : 115 microseconds.
```
The number of regions must match, while timing may differ.


## Backward Reachability Analysis

We now perform a backward reachability analysis starting from the target region defined in the previous section.
The only changes we will perform are restricted to the `main.cpp` file.

For convenience, we declare the total number of clocks at the top of the `main.cpp` file:
```cpp
constexpr int n = 5;
```

Next, we need to change the target locations.
Since we are going backwards, we must reach an initial location (which in this case is $q_0$):
```cpp
const auto &locToIntMap = regionTransitionSystem.getLocationsToInt();
const int initialLocationIdx = locToIntMap.at("q0");
```

Next, we must specify the set of regions from which backward reachability must start.
In the following, we replicate the target region reached in the above example.

First, we define the integer values of clocks:
```cpp
const std::vector h = { 0, 0, 0, 0, 1 };
```

Then, specify the unbounded clocks (in this case, only $y$):
```cpp
boost::dynamic_bitset<> unbounded(n);
unbounded[cIdx(n, 4)] = true;
std::deque<boost::dynamic_bitset<>> unboundedVec{};
unboundedVec.push_front(unbounded);
```
Note that clocks are numbered from index $0$ up to $n-1$.
In the flower example, the indices are as follows: $x_1-0$, $x_2-1$, $x_3-2$, $x_4-3$, and $y-4$.
The `cIdx()` function is a TARZAN utility that allows easy indexing when dealing with clocks.

Then, we declare the bounded clocks with nonzero fractional part (none in this example):
```cpp
std::deque<boost::dynamic_bitset<>> boundedVec{};
```

We also need to specify the bounded clocks with a zero fractional part:
```cpp
boost::dynamic_bitset<> x0(n);
x0[cIdx(n, 0)] = true;
x0[cIdx(n, 1)] = true;
x0[cIdx(n, 2)] = true;
x0[cIdx(n, 3)] = true;
```

Finally, we declare the set of regions from which backward reachability starts:
```cpp
TARZAN::region::Region reg(initialLocationIdx, h, unboundedVec, x0, boundedVec, {});
std::vector startingRegions = { reg };
```

The region from which we start is the following:
```txt
q: 1
h: [  0  0  0  0  1  ]
unbounded: [  00001  ]
x0:        [  11110  ]
bounded:   [  ]
variables: []
```

Finally, we can perform backward reachability analysis:
```cpp
const std::vector<TARZAN::region::Region> rts = regionTransitionSystem.backwardReachability(startingRegions, DFS);
```

Once executed, the results should be:
```txt
An initial region is reachable
Number of regions: 166
Total time       : 263 microseconds.
```
Again, the number of regions must match, while timing may differ.

Notice that the execution does not automatically terminate after a backward reachability function is called (this has been done to allow an easy extension of TARZAN to, e.g., Timed Games).
This behavior can be changed by uncommenting the `#define BACKWARD_EARLY_EXIT` preprocessor directive inside the `RTS.cpp` file **before** building TARZAN.

The full modified `main.cpp` file is reported below for completeness:
```cpp
#include "TARZAN/headers/library.h"
#include "TARZAN/parser/ast.h"
#include "TARZAN/regions/RTS.h"

int main()
{
    // Declaring the total number of clocks.
    constexpr int n = 5;

    // Parsing a TA from a textual Liana representation.
    const std::string automatonFileName = "flower.txt";
    const std::string path = "/Users/echo/Desktop/usingLibraryTest/"; // put your correct path here
    const TARZAN::timed_automaton::ast::timedAutomaton automaton = TARZAN::parseTimedAutomaton(path + automatonFileName);

    // Building an RTS object used for reachability analysis.
    const TARZAN::region::RTS regionTransitionSystem(automaton);

    // Defining the initial location index.
    const auto &locToIntMap = regionTransitionSystem.getLocationsToInt();
    const int initialLocationIdx = locToIntMap.at("q0");

    // Declaring the integer values of clocks.
    const std::vector h = { 0, 0, 0, 0, 1 };

    // Declaring the unbounded clocks.
    boost::dynamic_bitset<> unbounded(n);
    unbounded[cIdx(n, 4)] = true;
    std::deque<boost::dynamic_bitset<>> unboundedVec{};
    unboundedVec.push_front(unbounded);

    // Declaring bounded clocks with nonzero fractional part.
    std::deque<boost::dynamic_bitset<>> boundedVec{};

    // Declaring bounded clocks with zero fractional part.
    boost::dynamic_bitset<> x0(n);
    x0[cIdx(n, 0)] = true;
    x0[cIdx(n, 1)] = true;
    x0[cIdx(n, 2)] = true;
    x0[cIdx(n, 3)] = true;

    // Declaring the starting regions for backward analysis.
    TARZAN::region::Region reg(initialLocationIdx, h, unboundedVec, x0, boundedVec, {});
    std::vector startingRegions = { reg };
    std::cout << "Starting from region:\n" << reg.toString() << std::endl;

    // Performing backward reachability analysis.
    const std::vector<TARZAN::region::Region> rts = regionTransitionSystem.backwardReachability(startingRegions, DFS);

    return 0;
}
```

## References

[1] Kenneth Yrke Jørgensen, Kim G. Larsen, and Jirí Srba. Time-Darts: A Data Structure for Verification of Closed Timed Automata. In Proceedings of the Seventh Conference on Systems Software Verification (SSV 2012), Sydney, Australia, 28–30 November 2012. Edited by Franck Cassez, Ralf Huuck, Gerwin Klein, and Bastian Schlich. EPTCS, volume 102, pages 141–155, 2012. DOI: 10.4204/EPTCS.102.13.

---

<a href="https://github.com/andreamanini98/TARZAN/wiki/2-%E2%80%90-Running-pre%E2%80%90built-Benchmarks">
← <strong>Prev</strong>
</a>
&nbsp;
&nbsp;
<a href="https://github.com/andreamanini98/TARZAN/wiki/4-%E2%80%90-Performing-Network-Reachability-Analysis-with-TARZAN">
<strong>Next</strong> →
</a>