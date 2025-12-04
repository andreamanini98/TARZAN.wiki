We now present a guided example that details how to perform reachability analysis with TARZAN on a single TA.
Before proceeding, ensure that TARZAN and all its required dependencies have already been installed on your local machine.

## The Flower TA

In the following, we perform reachability analysis on the flower TA, adapted from [1].

<p align="center">
<img width="40%" alt="flower" src="https://github.com/user-attachments/assets/24423a11-574c-4914-8a54-62270ac70124"/>
</p>

The flower TA (see figure above) has two locations: q0 (initial) and Goal, and it includes n+1 clocks, denoted by x1, ..., xn, y. Over q0 there are n self loops, one for each clock xi. 
In each self-loop, xi is compared to the constant i (the guard is xi = i) and reset along such transition. 
To reach Goal, all clocks xi must simultaneously be exactly zero (with no fractional part), while y must satisfy y >= 1.
Consequently, the integer value of y when transitioning to Goal is equal to the least common multiple of 1, 2, ..., n.
In the following, we focus on a variant of flower with five clocks, denoted by x1, x2, x3, x4, y.


## Integrating TARZAN in a new C++ Project

We assume the created C++ project is based on CMake.
We start by creating the `CMakelists.txt` file as follows:
```cmake
cmake_minimum_required(VERSION 3.31)
project(newTARZANProject)
set(CMAKE_CXX_STANDARD 20)

add_executable(newTARZANProject main.cpp)

# If you do not have Abseil conflicts, you can remove those lines.
set(ANACONDA_PATH "/opt/anaconda3" CACHE PATH "Path to Anaconda installation to ignore.")
if(ANACONDA_PATH)
    set(CMAKE_IGNORE_PATH "${ANACONDA_PATH}")
    message(STATUS "Ignoring Anaconda path: ${ANACONDA_PATH}")
endif()

find_package(TARZAN REQUIRED)
target_link_libraries(newTARZANProject PRIVATE TARZAN::TARZAN)
```
Notice that we have added a workaround in the above `CMakeLists.txt` file excluding the Python Anaconda3 path when building the project.
This was done since the latest version of the Abseil libraries, installed via Homebrew, threw building errors due to conflicting Abseil versions.
It may be the case that you do not need those lines; in such a case, you can safely remove them

Then, we create a `main.cpp` file, which we will use to perform a simple reachability analysis on the flower TA.
Finally, we save the flower TA as `flower.txt` in the root directory of the project.
For completeness, we now report the Liana description of the flower variant with five clocks:
```txt
create automaton Flower
{
    clocks { x1, x2, x3, x4, y; }
    actions { a; }
    locations {
        Start <ini: T>,
        Goal  <ini: F>;
    }
    transitions {
        (Start, a, [(x4, ==, 4)], [x4], Start),
        (Start, a, [(x3, ==, 3)], [x3], Start),
        (Start, a, [(x2, ==, 2)], [x2], Start),
        (Start, a, [(x1, ==, 1)], [x1], Start),
        (Start, a, [(x1, ==, 0), (x2, ==, 0), (x3, ==, 0), (x4, ==, 0), (y, >=, 1)], [], Goal);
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




## References

[1] Kenneth Yrke Jørgensen, Kim G. Larsen, and Jirí Srba. Time-Darts: A Data Structure for Verification of Closed Timed Automata. In Proceedings of the Seventh Conference on Systems Software Verification (SSV 2012), Sydney, Australia, 28–30 November 2012. Edited by Franck Cassez, Ralf Huuck, Gerwin Klein, and Bastian Schlich. EPTCS, volume 102, pages 141–155, 2012. DOI: 10.4204/EPTCS.102.13.