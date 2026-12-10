We now present a guided example that details how to perform reachability analysis with TARZAN on a network of TA. Before proceeding, ensure that TARZAN and all its required dependencies have already been installed on your machine.

## Defining a Network of TA

In the following example, we perform forward reachability on a train-gate-controller network.
Notice that every synchronization is point-to-point.
If you want to enable broadcast synchronization, you simply have to use `!!` and `??` instead of `!` and `?`, respectively.

As in the previous example, the `CMakeLists.txt` file is defined as follows:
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

The network consists of a controller, a gate, and four trains:
```txt
create automaton controller
{
    clocks 
    { 
        z; 
    }

    actions 
    { 
        approach, lower, raise, texit; 
    }

    integers 
    { 
        cnt; 
    }

    locations 
    {
        controller0 <ini: T                   >,
        controller1 <ini: F, inv: [(z, <=, 1)]>,
        controller2 <ini: F                   >,
        controller3 <ini: F, inv: [(z, <=, 1)]>;
    }

    transitions 
    {
        (controller0, approach!, [], [z], [cnt = 1], controller1),
        (controller1, approach!, [], [], [cnt = cnt + 1], controller1),
        (controller1, texit!, [], [], [cnt = cnt - 1], controller1),
        (controller2, approach!, [], [], [cnt = cnt + 1], controller2),
        (controller2, texit!, [], cnt > 1, [], [cnt = cnt - 1], controller2),
        (controller2, texit!, [], cnt == 1, [z], [cnt = 0], controller3),
        (controller3, raise!, [(z, <=, 1)], [], controller0),
        (controller3, approach!, [(z, <=, 1)], [], [cnt = cnt + 1], controller2),
        (controller1, lower!, [(z, ==, 1)], [], controller2);
    }
}
```
```txt
create automaton gate
{
    clocks 
    { 
        y; 
    }
    
    actions 
    { 
        a, lower, raise; 
    }

    integers 
    { 
        cnt; 
    }

    locations 
    {
        gate0 <ini: T                   >,
        gate1 <ini: F, inv: [(y, <=, 1)]>,
        gate2 <ini: F                   >,
        gate3 <ini: F, inv: [(y, <=, 2)]>;
    }

    transitions 
    {
        (gate1, a, [(y, <=, 1)], [], gate2),
        (gate2, raise?, [], [y], gate3),
        (gate0, lower?, [], [y], gate1),
        (gate3, a, [(y, >=, 1), (y, <=, 2)], [], gate0);
    }
}
```
```txt
create automaton train01 :: symm<1>
{
    clocks 
    { 
        x; 
    }

    actions 
    { 
        a, approach, texit; 
    }

    integers 
    { 
        cnt; 
    }

    locations 
    {
        train0 <ini: T                   >,
        train1 <ini: F, inv: [(x, <=, 5)]>,
        train2 <ini: F, inv: [(x, <=, 5)]>,
        train3 <ini: F, inv: [(x, <=, 5)]>;
    }

    transitions 
    {
        (train2, a, [], [], train3),
        (train3, texit?, [(x, <=, 5)], [], train0),
        (train1, a, [(x, >, 2)], [], train2),
        (train0, approach?, [], [x], train1);
    }
}
```
```txt
create automaton train02 :: symm<1>
{
    clocks 
    { 
        x; 
    }

    actions 
    { 
        a, approach, texit; 
    }

    integers 
    { 
        cnt; 
    }

    locations 
    {
        train0 <ini: T                   >,
        train1 <ini: F, inv: [(x, <=, 5)]>,
        train2 <ini: F, inv: [(x, <=, 5)]>,
        train3 <ini: F, inv: [(x, <=, 5)]>;
    }

    transitions 
    {
        (train2, a, [], [], train3),
        (train3, texit?, [(x, <=, 5)], [], train0),
        (train1, a, [(x, >, 2)], [], train2),
        (train0, approach?, [], [x], train1);
    }
}
```
```txt
create automaton train03 :: symm<1>
{
    clocks 
    { 
        x; 
    }

    actions 
    { 
        a, approach, texit; 
    }

    integers 
    { 
        cnt; 
    }

    locations 
    {
        train0 <ini: T                   >,
        train1 <ini: F, inv: [(x, <=, 5)]>,
        train2 <ini: F, inv: [(x, <=, 5)]>,
        train3 <ini: F, inv: [(x, <=, 5)]>;
    }

    transitions 
    {
        (train2, a, [], [], train3),
        (train3, texit?, [(x, <=, 5)], [], train0),
        (train1, a, [(x, >, 2)], [], train2),
        (train0, approach?, [], [x], train1);
    }
}
```
```txt
create automaton train04 :: symm<1>
{
    clocks 
    { 
        x; 
    }

    actions 
    { 
        a, approach, texit; 
    }

    integers 
    { 
        cnt; 
    }

    locations 
    {
        train0 <ini: T                   >,
        train1 <ini: F, inv: [(x, <=, 5)]>,
        train2 <ini: F, inv: [(x, <=, 5)]>,
        train3 <ini: F, inv: [(x, <=, 5)]>;
    }

    transitions 
    {
        (train2, a, [], [], train3),
        (train3, texit?, [(x, <=, 5)], [], train0),
        (train1, a, [(x, >, 2)], [], train2),
        (train0, approach?, [], [x], train1);
    }
}
```
Since trains are equal, we put them in the same symmetry group using the `symm<1>` construct (the id of the symmetry group is 1 in this case).

It is suggested to group the above files inside a directory to ease the parsing of the network.
In this example, we save them inside a directory called `trainAHV93`.
Once the .txt files have been created, the resulting project structure should look similar to the following:
```bash
.
├── CMakeLists.txt
├── cmake-build-debug
├── main.cpp
└── trainAHV93
    ├── controller.txt
    ├── gate.txt
    ├── train01.txt
    ├── train02.txt
    ├── train03.txt
    └── train04.txt
```

## Forward Reachability

We now detail step-by-step how to perform forward reachability analysis with TARZAN in a network of TA.

We start by including the necessary headers:
```cpp
#include "TARZAN/headers/library.h"
#include "TARZAN/parser/ast.h"
#include "TARZAN/regions/networkOfTA/RTSNetwork.h"
```

For convenience, we declare the size of the network (i.e., how many TA there are in the network) at the beginning of the `main.cpp` file:
```cpp
constexpr int networkSize = 6;
```

Next, we parse the entire network:
```cpp
const std::string path = "/Users/echo/Desktop/usingLibraryTest/trainAHV93/"; // put your correct path here
const std::vector<TARZAN::timed_automaton::ast::timedAutomaton> automata = TARZAN::parseTimedAutomataFromFolder(path);
```

We crete a Network Region Transition System (RTSNetwork) object that will be used to perform forward reachability:
```cpp
TARZAN::networkOfTA::RTSNetwork net(automata);
```

Since the model has four trains that are exactly equivalent, we can use **symmetry reduction** to optimize state space exploration.
We can enable it as follows:
```cpp
net.enableSymmetryReduction();
```
You can then try to run the same program without symmetry reduction to see how the total number of regions and timing changes between different runs.

As in the single TA case, we must define the reachability query:
```cpp
const auto &locationsToInt = net.getLocationsToInt();
auto goal = std::vector<std::optional<int>>(networkSize, std::nullopt);
goal[0] = locationsToInt[0].at("controller3");
```
Since we are now working with a network of TA, a vector of goal locations must be specified, one for each TA (if it must be ignored, you can put `std::nullopt`).
Since we want to reach location controller3 in the controller, we set the corresponding location in the `goal` vector.
In this case, the controller index is 0; indeed, single TA in the network are parsed in **alphabetical order**.
Recall that in broadcast synchronization, the updates are executed in the order in which TA were parsed.
In this example, their indices will be: `controller.txt`$-0$, `gate.txt`$-1$, `train01.txt`$-2$, `train02.txt`$-3$, `train03.txt`$-4$, `train04.txt`$-5$.

Finally, we perform forward reachability:
```cpp
const auto res = net.forwardReachability(goal, BFS);
```

The full `main.cpp` file is reported for completeness:

```cpp
#include "TARZAN/headers/library.h"
#include "TARZAN/parser/ast.h"
#include "TARZAN/regions/networkOfTA/RTSNetwork.h"

int main()
{
    // We define the size of the network.
    constexpr int networkSize = 6;

    // We parse the network from a given directory.
    const std::string path = "/Users/echo/Desktop/usingLibraryTest/trainAHV93/"; // put your correct path here
    const std::vector<TARZAN::timed_automaton::ast::timedAutomaton> automata = TARZAN::parseTimedAutomataFromFolder(path);

    // Building an RTSNetwork object used for reachability analysis.
    TARZAN::networkOfTA::RTSNetwork net(automata);

    // Enable symmetry reduction to enhance performance (all trains are equal).
    net.enableSymmetryReduction();

    // Defining the target locations.
    const auto &locationsToInt = net.getLocationsToInt();
    auto goal = std::vector<std::optional<int>>(networkSize, std::nullopt);
    // Controller is at index 0.
    goal[0] = locationsToInt[0].at("controller3");

    // Performing forward reachability analysis.
    const auto res = net.forwardReachability(goal, BFS);

    return 0;
}
```

---

<a href="https://github.com/andreamanini98/TARZAN/wiki/3-%E2%80%90-Performing-Reachability-Analysis-with-TARZAN">
← <strong>Prev</strong>
</a>
&nbsp;
&nbsp;
<a href="https://github.com/andreamanini98/TARZAN/wiki/5-%E2%80%90-Timed-CLTLoc-Games">
<strong>Next</strong> →
</a>