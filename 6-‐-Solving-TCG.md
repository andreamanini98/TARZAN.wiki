We now present a guided example illustrating how to use TARZAN to solve a given TCG.
Before proceeding, ensure that TARZAN and all its required dependencies have already been installed on your machine.
Furthermore, ensure OpenMP is available on your system if parallelization is active.

## A Production Cell

The following is an example of a TAr modeling a Production Cell (also referred to as Cell).

<p center="true">
<img alt="cell" src="https://github.com/user-attachments/files/36163031/ProductionCell.pdf" width=100% />
</p>

The Cell orchestrates the sequential automated processing of metal plates.
At the beginning, an unprocessed plate is transported from a feed belt ($\mathit{feed}$) to a rotary table ($\mathit{table}$). 
A two-armed robot then manages the subsequent transit: arm $P$ ($\mathit{robot_p}$) extracts the plate from the table to load a press ($\mathit{press}$), while arm $D$ ($\mathit{robot_d}$) transfers the pressed plate to the final deposit ($\mathit{depot}$). 
To maintain a continuous cycle, a crane finally refills the feed belt with raw material taken from the deposit.
Notably, if the robot moves too quickly or holds a plate for too long, physical instability may cause the plate to fall to the ground ($\mathit{fall_p}$ and $\mathit{fall_d}$).
Since the time required to restore fallen plates to the feed belt is not under the Cell’s control, $\mathit{fall_p}$ and $\mathit{fall_d}$ represent environment locations and are therefore depicted as squares.
The Cell also features different operational modalities,
which can be set by a human operator, including a fast loading mode, requiring that every loading of plates into the press happens within at most $\alpha$ time units from the beginning of the Cell’s execution.
Notably, these modalities are not explicitly modeled in the TAr depicted above, but can instead be directly specified in the winning condition. For instance, $\alpha$ can be used as a constant in a clock constraint of the corresponding winning condition.

## Setting Up the Project

Since TARZAN relies on OpenMP parallelization, recall to enable (or disable) it from the `CMakeLists.txt` file:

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

Then, the TAr modeling the Cell is given as follows:
```txt
create arena production_cell
{
    clocks
    {
        x, y;
    }

    actions
    {
        toTable, takePlate_p, toPress, restore_p, takePlate_d, toDepot, restore_d, newPlate;
    }

    locations
    {
        feed    <player: c, <ini: T>>,
        table   <player: c, <ini: F>>,
        robot_p <player: c, <ini: F>>,
        fall_p  <player: e, <ini: F>>,
        press   <player: c, <ini: F>>,
        robot_d <player: c, <ini: F>>,
        fall_d  <player: e, <ini: F>>,
        depot   <player: c, <ini: F>>;
    }

    transitions
    {
        (feed,    toTable,     [(x, ==, 2)],             [x], table),
        (table,   takePlate_p, [(x, >=, 1), (x, <=, 3)], [x], robot_p),
        (robot_p, toPress,     [(x, <, 2)],              [x], fall_p),
        (robot_p, toPress,     [(x, >, 4)],              [x], fall_p),
        (fall_p,  restore_p,   [(x, >, 1), (x, <, 2)],   [],  feed),
        (robot_p, toPress,     [(x, <=, 4)],             [x], press),
        (press,   takePlate_d, [(x, >=, 3), (x, <=, 5)], [x], robot_d),
        (robot_d, toDepot,     [(x, <, 3)],              [x], fall_d),
        (robot_d, toDepot,     [(x, >=, 4)],             [x], fall_d),
        (fall_d,  restore_d,   [(x, >, 1), (x, <, 2)],   [],  feed),
        (robot_d, toDepot,     [(x, >=, 3), (x, <=, 6)], [x], depot),
        (depot,   newPlate,    [],                       [x], feed);
    }
}
```

Finally, a winning condition is required to properly define a TCG.
In this example, we will check a simple reachability property, where the controller must reach location $\mathit{depot}$ within 11 time units.
Its corresponding file is given as follows:
```txt
( DIAMOND ([depot],[(y, >, 0),(y, <=, 11)]) )
```
It is easy to see that such winning condition corresponds to `F (depot && 0 < y <= 11)`.

Up to this point, the tree structure of your project should look similar to this one:
```txt
.
├── cmake-build-debug
├── CMakeLists.txt
├── production_cell.txt
├── winning_condition.txt
└── main.cpp
```

## Solving the Game

To solve the game, we first have to declare the required headers in `main.cpp`:

```cpp
#include <iostream>
#include "TARZAN/parser/ast.h"
#include "TARZAN/headers/library.h"
#include "TARZAN/regions/RTSArena.h"
```

Then, inside the `main()` function, we must parse the Cell...

```cpp
// Parsing the Timed Arena of the Cell.
const std::string arenaPath = "/Users/echo/Desktop/usingLibraryTest/production_cell.txt"; // put your correct path here
const timed_automaton::ast::timedArena arena = TARZAN::parseTimedArena(arenaPath);
```

...and the winning condition:

```cpp
// Parsing the winning condition.
const std::string formulaPath = "/Users/echo/Desktop/usingLibraryTest/winning_condition.txt"; // put your correct path here
const cltloc::ast::generalCLTLocFormula phi = TARZAN::parseGeneralCLTLocFormula(formulaPath);
```

To properly declare a TCG, we must define a Region Transition System as follows:

```cpp
// Defining a Region Transition System representing the game.
region::RTSArena rts(arena, phi, false);
```
Note that here the third constructor parameter `false` means that winning controller strategies must not be synthesized.
For additional information on how to synthesize winning controller strategies, refer to the next section.

Solving the game simply requires to call the following function:

```cpp
// Solving the game (results will appear on terminal).
std::cout << rts.solveTimedCLTLocGame(phi);
```

The complete `main.cpp` file is the following:

```cpp
#include <iostream>
#include "TARZAN/parser/ast.h"
#include "TARZAN/headers/library.h"
#include "TARZAN/regions/RTSArena.h"

int main()
{
    // Parsing the Timed Arena of the Cell.
    const std::string arenaPath = "/Users/echo/Desktop/usingLibraryTest/production_cell.txt"; // put your correct path here
    const timed_automaton::ast::timedArena arena = TARZAN::parseTimedArena(arenaPath);

    // Parsing the winning condition.
    const std::string formulaPath = "/Users/echo/Desktop/usingLibraryTest/winning_condition.txt"; // put your correct path here
    const cltloc::ast::generalCLTLocFormula phi = TARZAN::parseGeneralCLTLocFormula(formulaPath);

    // Defining a Region Transition System representing the game.
    region::RTSArena rts(arena, phi, false);

    // Convenient printing for debug.
    // std::cout << phi << std::endl;
    // std::cout << rts.to_string() << std::endl;

    // Solving the game (results will appear on terminal).
    std::cout << rts.solveTimedCLTLocGame(phi);

    return 0;
}
```

Once executed, the output should look similar to the following:
```txt
Total time:              19732 microseconds
Total iterations:        7
Total starting regions:  440
Total regions in setPhi: 0
Total stored regions:    491
VICTORY
Total time including region generation: 20705 microseconds
1
```

Time may vary depending on whether OpenMP is enabled and on your machine specifications.

## Solving Conjunction of Next Formulae TCG

The following observations also applies when dealing with a nesting of Until operators.
To solve a TCG in which the winning condition is a conjunction of next formula, such as the following:

```txt
AND_NEXT 
( NEXT^0 ([feed],[(y, ==, 0)]) )                                                    && 
( NEXT^5 ([depot],[(y, >=, 10), (y, <=, 12)]) )                                     && 
( NEXT^6 ([feed],[(y, ==, 14)])) && (NEXT^11 ([depot],[(y, >=, 29), (y, <=, 31)]) ) && 
( NEXT^12 ([feed],[(y, ==, 32)])) && (NEXT^17 ([depot],[(y, ==, 43)]) )
```

the winning condition parsing must be slightly adapted as follows:

```cpp
// Parsing the winning condition.
const std::string formulaPath = "/Users/echo/Desktop/usingLibraryTest/winning_condition.txt"; // put your correct path here
const cltloc::ast::conjunctionOfFormulae phi = TARZAN::parseConjunctionOfFormulae(formulaPath);
```

This allows TARZAN to parse a conjunction of CLTLoc formulae instead of a single CLTLoc formula.

The resulting `main.cpp` file is then:

```cpp
#include <iostream>
#include "TARZAN/parser/ast.h"
#include "TARZAN/headers/library.h"
#include "TARZAN/regions/RTSArena.h"

int main()
{
    // Parsing the Timed Arena of the Cell.
    const std::string arenaPath = "/Users/echo/Desktop/usingLibraryTest/production_cell.txt"; // put your correct path here
    const timed_automaton::ast::timedArena arena = TARZAN::parseTimedArena(arenaPath);

    // Parsing the winning condition.
    const std::string formulaPath = "/Users/echo/Desktop/usingLibraryTest/winning_condition.txt"; // put your correct path here
    const cltloc::ast::conjunctionOfFormulae phi = TARZAN::parseConjunctionOfFormulae(formulaPath);

    // Defining a Region Transition System representing the game.
    region::RTSArena rts(arena, phi, false);

    // Convenient printing for debug.
    // std::cout << phi << std::endl;
    // std::cout << rts.to_string() << std::endl;

    // Solving the game (results will appear on terminal).
    std::cout << rts.solveTimedCLTLocGame(phi);

    return 0;
}
```

## Winning Conditions Examples

In the following, we list several other winning conditions that may be used with the Cell described above (the names given to the winning conditions are not related to the names of the files in the TARZAN repo):

#### Reachability

**`reachability0.txt`**
```
( DIAMOND ([depot], [(y, >, 0), (y, <=, 9)]) )
```     

**`reachability1.txt`**
```
( DIAMOND ([depot], [(y, >, 0), (y, <=, 11)]) )
```        

#### Safety

**`safety0.txt`**
```
( BOX ([feed, table, robot_p, press, robot_d, depot], []) )                                     
```
                                                   
**`safety1.txt`**
```
( BOX ([feed, robot_p, press, robot_d, depot], []) )
```

#### Until

**`until0.txt`**                                 
```
( NEXT 
  (([feed, table, robot_p, fall_p, press, robot_d, fall_d], [(y, >, 0)])
    UNTIL
  ([depot], [(y, >, 25), (y, <, 30)])) )                                               
```
                                                   
**`until1.txt`**
```
( NEXT 
  (([feed, table, robot_p, fall_p, press, robot_d, fall_d], [(y, >, 0)])
    UNTIL
  ([depot], [(y, >=, 25), (y, <=, 30)])) )                                               
```
                                                   
**`until2.txt`**
```
( NEXT 
  (([feed, table, robot_p, fall_p, press, robot_d, fall_d], [(y, >, 0), (x, >=, 1), (x, <=, 3)])   
    UNTIL
  ([depot], [(y, >=, 25), (y, <=, 30)])) )              
```

**`until3.txt`**                                 
```
( NEXT 
  (([feed, table, robot_p, fall_p, press, robot_d, fall_d], [(y, >, 0), (x, >=, 0), (x, <=, 3)])
    UNTIL
  ([depot], [(y, >=, 25), (y, <=, 30)])) )
```                                              
                  
**`until4.txt`**
```
( NEXT 
  (([feed, table, robot_p, fall_p, press, robot_d, fall_d], [(y, >, 0)])                           
    UNTIL
  ([depot], [(y, >=, 15), (y, <=, 20)])) )              
```

**`until5.txt`**
```
( NEXT 
  (([feed, table, robot_p, fall_p, press, robot_d, fall_d], [(y, >, 1)])                           
    UNTIL
  ([depot], [(y, >=, 25), (y, <=, 30)])) )              
```

**`until6.txt`**                                 
```
( NEXT 
  (([feed, table, robot_p, fall_p, press, robot_d, fall_d], [(y, >, 0), (y, <, 15)] 
      || 
    [feed, table, robot_p, fall_p, press, robot_d, fall_d], [(y, >, 0), (x, >=, 0), (x, <=, 3)])
    UNTIL                                          
  ([depot], [(y, >=, 25), (y, <=, 30)])) )                                               
```

**`until7.txt`**                          
```
( NEXT 
  (([feed, table, robot_p, fall_p, press, robot_d, fall_d], [(y, >, 0), (x, >=, 0), (x, <=, 3)])
    UNTIL
  ([depot], [(x, ==, 0), (y, >=, 25), (y, <=, 30)])) )                                               
```

**`until7.txt`**                          
```
( NEXT
  (([press], [(y, >, 0), (y, <=, 10)]
      ||
    [feed, table, robot_p, fall_p, robot_d, fall_d], [(y, >, 0)])
      UNTIL
    ([depot], [(y, >=, 25), (y, <=, 30)])) )
```

---

<a href="https://github.com/andreamanini98/TARZAN/wiki/5-%E2%80%90-Timed-CLTLoc-Games">
← <strong>Prev</strong>
</a>
&nbsp;
&nbsp;
<a href="https://github.com/andreamanini98/TARZAN/wiki/7-%E2%80%90-Synthesizing-Winning-Controller-Strategies">
<strong>Next</strong> →
</a>