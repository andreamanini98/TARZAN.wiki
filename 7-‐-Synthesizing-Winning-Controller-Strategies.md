Based on the previous Production Cell example, we show how to use TARZAN to synthesize winning controller strategies for a given TCG.
We therefore assume to have a working environment akin to that shown in the previous section.

## Strategy Graphs

Strategies are computed from a Strategy Graph (SG), i.e., a data structure that allows to derive all the necessary information to synthesize winning controller strategies.
Each node of a SG is a region; edges correspond to moves (according to the move definition of TCGs), i.e., each edge represents a delay and a discrete transition in the original Region Transition System (RTS).
Over the edges of a SG, the clock valuation prior to the corresponding move is also reported: this allows to derive information on the chosen delays (both in the case of controller or environment regions).

The SG is directly constructed when solving a given TCG.
Since a SG encodes all possible winning strategies (depending on the given winning condition, as detailed in [1]), it can then be traversed from one of its initial states (corresponding to an initial region) until a termination condition is satisfied, thus returning a single winning controller strategy.

During exploration, all possible ways in which the nondeterminism is resolved by the environment must be considered (both over actions and delays); hence, a winning controller strategy is actually: 
- A directed acyclic subgraph of the original SG in case of reachability winning conditions.
- A subgraph of the original SG in case of safety winning conditions.

SG and plays that are winning for the controller can be visualised for every winning condition supported by TARZAN (reference to the previous pages for the supported winning conditions) except for Nested Until winning conditions (as this would require the development of different strategy synthesis algorithms, which is currently under study).
A blue state (with an incoming arrow) in a SG represents an initial region, while green states (when present) represent the goal regions the controller must reach to win a game (such target regions do not appear in safety TCGs).

#### ! WARNING !
In the current version, the SG for reachability winning conditions is cycle-free. This ensures to avoid using additional memory structures when synthesizing winning controller strategies for reachability TCGs, but does not capture all possible strategies for such reachability games.
Nonetheless, an acyclic SG for reachability TCGs guarantees that the synthesizes strategies require the minimum number of moves to reach a goal state.

In the following, a clock valuation is represented a follows: `x: (integer_value, fractional_part)`, where `integer_value` is the integer value of clock $x$, while `fractional_part` denotes whether $x$ has a fractional part greater than zero (`frac > 0`) or it has no fractional part at all (`frac = 0`).

## Visualising the Strategy Graph

We illustrate how to generate a SG for the Production Cell (hereafter referred to as Cell).
The Cell has already been presented in the previous section, hence we assume to start from such development environment.

#### Reachability

We assume that `winning_condition.txt` encodes the following reachability property:
```txt
( DIAMOND ([depot],[(y, >, 0),(y, <=, 11)]) )
```

To generate and save a SG to a .dot file, the RTS must now be declared as:
```cpp
// Defining a Region Transition System representing the game.
const region::RTSArena rts(arena, phi, true);
```

The corresponding generator function must then be called as:
```cpp
// Generating a Strategy Graph.
rts.strategyGraphToDot("/Users/echo/Desktop/usingLibraryTest/g1.dot", phi); // put your correct path here
```

Notice that the above path (representing the path in which to store the result) must end with the name of the desired .dot file.
Then, the .dot file can be converted into a human readable format, for example using the following command:
```bash
dot -Tsvg g1.dot -o g1.svg
```

The above command will generate a .svg representation of the SG.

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
    region::RTSArena rts(arena, phi, true);

    // Convenient printing for debug.
    // std::cout << phi << std::endl;
    // std::cout << rts.to_string() << std::endl;

    // Generating a Strategy Graph.
    rts.strategyGraphToDot("/Users/echo/Desktop/usingLibraryTest/g1.dot", phi); // put your correct path here

    return 0;
}
```

Once executed, the structure of your project should be similar to (assuming a .svg has been generated from the .dot file):
```bash
.
├── CMakeLists.txt
├── cmake-build-debug
├── g1.dot
├── g1.svg
├── main.cpp
├── production_cell.txt
└── winning_condition.txt
```

The SG generated in this example is the following (click it to open it):
<a href="https://github.com/user-attachments/assets/52815774-6f1d-4a5a-8e09-88186f039a71" target="_blank">
  <img width="100%" alt="g1reachability" src="https://github.com/user-attachments/assets/52815774-6f1d-4a5a-8e09-88186f039a71" />
</a>

#### Safety

The SG of safety TCG contains at least one cycle among safe regions.
We assume now that `winning_condition.txt` encodes the following safety property:
```txt
( BOX ([feed, table, robot_p, press, robot_d, depot],[]) )
```

The SG generated in this example is the following (click it to open it):
<a href="https://github.com/user-attachments/assets/330f1178-7cf8-42a8-a650-7bb0339e4380" target="_blank">
  <img width="100%" alt="g1safety" src="https://github.com/user-attachments/assets/330f1178-7cf8-42a8-a650-7bb0339e4380" />
</a>

#### Conjunction of Next

When dealing with a conjunction of CLTLoc formulae, the `main.cpp` file must account for these conjunctions instead of general CLTLoc formulae. Assuming that `winning_condition.txt` now encodes the following property:

```txt
AND_NEXT 
( NEXT^0 ([feed],[(y, ==, 0)]) )                                                    && 
( NEXT^5 ([depot],[(y, >=, 10), (y, <=, 12)]) )                                     && 
( NEXT^6 ([feed],[(y, ==, 14)])) && (NEXT^11 ([depot],[(y, >=, 29), (y, <=, 31)]) ) && 
( NEXT^12 ([feed],[(y, ==, 32)])) && (NEXT^17 ([depot],[(y, ==, 43)]) )
```

The following line in `main.cpp` must be used to parse the conjunction:

```cpp
const cltloc::ast::conjunctionOfFormulae phi = TARZAN::parseConjunctionOfFormulae(formulaPath);
```

The SG generated in this example is the following (click it to open it):
<a href="https://github.com/user-attachments/assets/594a8f56-202b-4f89-bda1-d232dfb391d6" target="_blank">
  <img width="100%" alt="g1andnext" src="https://github.com/user-attachments/assets/594a8f56-202b-4f89-bda1-d232dfb391d6" />
</a>

Notice that, in this case, each location name also has an integer suffix, which represents the number of moves performed so far during the game.
This has been done to "unroll" possible cycles induced by specific 'conjunction of next' winning conditions (this does not happen in this example).
Hence, the SG is acyclic also for such winning conditions.

## Visualising Winning Controller Plays for the Production Cell Example

We now show how to visualise winning controller plays for the Cell.

#### Reachability

We assume that `winning_condition.txt` encodes the following reachability property:
```txt
( DIAMOND ([depot],[(y, >, 0),(y, <=, 11)]) )
```

To visualize a winning controller reachability play, the RTS must now be declared as:
```cpp
// Defining a Region Transition System representing the game.
const region::RTSArena rts(arena, phi, true);
```

We also must call a different function with respect to the `rts.solveTimedCLTLocGame()` function used before:
```cpp
// Printing a winning controller reachability play (results will appear on terminal).
rts.printPlay(phi);
```

The complete `main.cpp` file is the following:
```cpp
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
    region::RTSArena rts(arena, phi, true);

    // Convenient printing for debug.
    // std::cout << phi << std::endl;
    // std::cout << rts.to_string() << std::endl;

    // Printing a winning controller reachability play (results will appear on terminal).
    rts.printPlay(phi);

    return 0;
}
```

Once executed, one play will be printed on terminal as follows:
```txt
  ╔══════════════════════════════════════════╗
  ║   WINNING CONTROLLER REACHABILITY PLAY   ║
  ╚══════════════════════════════════════════╝

  ┌──────────────────────────────────────────┐
    Step 0
    ──────────
    feed [c]
    x := (0, frac = 0)
    y := (0, frac = 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (2, frac = 0)
          │  y := (2, frac = 0)
          │
          ├─ Action: toTable
          ├─ Guard: x == 2
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 1
    ──────────
    table [c]
    x := (0, frac = 0)
    y := (2, frac = 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (1, frac = 0)
          │  y := (3, frac = 0)
          │
          ├─ Action: takePlate_p
          ├─ Guard: x >= 1 && x <= 3
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 2
    ──────────
    robot_p [c]
    x := (0, frac = 0)
    y := (3, frac = 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (2, frac = 0)
          │  y := (5, frac = 0)
          │
          ├─ Action: toPress
          ├─ Guard: x <= 4
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 3
    ──────────
    press [c]
    x := (0, frac = 0)
    y := (5, frac = 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (3, frac = 0)
          │  y := (8, frac = 0)
          │
          ├─ Action: takePlate_d
          ├─ Guard: x >= 3 && x <= 5
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 4
    ──────────
    robot_d [c]
    x := (0, frac = 0)
    y := (8, frac = 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (3, frac = 0)
          │  y := (11, frac = 0)
          │
          ├─ Action: toDepot
          ├─ Guard: x >= 3 && x <= 6
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 5 ★
    ──────────
    depot [c]
    x := (0, frac = 0)
    y := (11, frac = 0)
  └──────────────────────────────────────────┘
```

The region with a star inside (the last one in the play above) represents the target region reached by the controller.

#### Safety

Winning controller plays for safety TCG are represented in a slightly different way, since in this case a cycle in the SG is required.
We assume now that `winning_condition.txt` encodes the following safety property:
```txt
( BOX ([feed, table, robot_p, press, robot_d, depot],[]) )
```

A winning controller play for such TCG is then the following:
```txt
  ╔══════════════════════════════════════════╗
  ║      WINNING CONTROLLER SAFETY PLAY      ║
  ╚══════════════════════════════════════════╝

  ┌──────────────────────────────────────────┐
    Step 0
    ──────────
    feed [c]
    x := (0, frac = 0)
    y := (0, frac = 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (2, frac = 0)
          │  y := (0, frac > 0)
          │
          ├─ Action: toTable
          ├─ Guard: x == 2
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 1
    ──────────
    table [c]
    x := (0, frac = 0)
    y := (0, frac > 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (1, frac = 0)
          │  y := (0, frac > 0)
          │
          ├─ Action: takePlate_p
          ├─ Guard: x >= 1 && x <= 3
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 2
    ──────────
    robot_p [c]
    x := (0, frac = 0)
    y := (0, frac > 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (2, frac = 0)
          │  y := (0, frac > 0)
          │
          ├─ Action: toPress
          ├─ Guard: x <= 4
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 3
    ──────────
    press [c]
    x := (0, frac = 0)
    y := (0, frac > 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (3, frac = 0)
          │  y := (0, frac > 0)
          │
          ├─ Action: takePlate_d
          ├─ Guard: x >= 3 && x <= 5
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 4
    ──────────
    robot_d [c]
    x := (0, frac = 0)
    y := (0, frac > 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (3, frac = 0)
          │  y := (0, frac > 0)
          │
          ├─ Action: toDepot
          ├─ Guard: x >= 3 && x <= 6
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 5
    ──────────
    depot [c]
    x := (0, frac = 0)
    y := (0, frac > 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (4, frac > 0)
          │  y := (0, frac > 0)
          │
          ├─ Action: newPlate
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 6
    ──────────
    feed [c]
    x := (0, frac = 0)
    y := (0, frac > 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (2, frac = 0)
          │  y := (0, frac > 0)
          │
          ├─ Action: toTable
          ├─ Guard: x == 2
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 7 ★
    ──────────
    table [c]
    x := (0, frac = 0)
    y := (0, frac > 0)
  └──────────────────────────────────────────┘
```

Notice that, in this case, the starred region represents the starting point of a cycle in the play, which is required for the safety property to always hold.
For simplicity, TARZAN only shows a safety play until the first cycle is encountered.

#### Conjunction of Next

When dealing with a conjunction of CLTLoc formulae, the `main.cpp` file must account for these conjunctions instead of general CLTLoc formulae.
Assuming that `winning_condition.txt` now encodes the following property:
```txt
AND_NEXT 
( NEXT^0 ([feed],[(y, ==, 0)]) )                                                    && 
( NEXT^5 ([depot],[(y, >=, 10), (y, <=, 12)]) )                                     && 
( NEXT^6 ([feed],[(y, ==, 14)])) && (NEXT^11 ([depot],[(y, >=, 29), (y, <=, 31)]) ) && 
( NEXT^12 ([feed],[(y, ==, 32)])) && (NEXT^17 ([depot],[(y, ==, 43)]) )
```

The following line in `main.cpp` must be used to parse the conjunction:
```cpp
const cltloc::ast::conjunctionOfFormulae phi = TARZAN::parseConjunctionOfFormulae(formulaPath);
```

Then, a winning controller and_next conjunction play for such TCG is the following:
```txt
  ╔══════════════════════════════════════════╗
  ║     WINNING CONTROLLER AND_NEXT PLAY     ║
  ╚══════════════════════════════════════════╝

  ┌──────────────────────────────────────────┐
    Step 0
    ──────────
    feed [c]
    x := (0, frac = 0)
    y := (0, frac = 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (2, frac = 0)
          │  y := (2, frac = 0)
          │
          ├─ Action: toTable
          ├─ Guard: x == 2
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 1
    ──────────
    table [c]
    x := (0, frac = 0)
    y := (2, frac = 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (2, frac = 0)
          │  y := (4, frac = 0)
          │
          ├─ Action: takePlate_p
          ├─ Guard: x >= 1 && x <= 3
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 2
    ──────────
    robot_p [c]
    x := (0, frac = 0)
    y := (4, frac = 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (2, frac = 0)
          │  y := (6, frac = 0)
          │
          ├─ Action: toPress
          ├─ Guard: x <= 4
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 3
    ──────────
    press [c]
    x := (0, frac = 0)
    y := (6, frac = 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (3, frac = 0)
          │  y := (9, frac = 0)
          │
          ├─ Action: takePlate_d
          ├─ Guard: x >= 3 && x <= 5
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 4
    ──────────
    robot_d [c]
    x := (0, frac = 0)
    y := (9, frac = 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (3, frac = 0)
          │  y := (12, frac = 0)
          │
          ├─ Action: toDepot
          ├─ Guard: x >= 3 && x <= 6
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 5
    ──────────
    depot [c]
    x := (0, frac = 0)
    y := (12, frac = 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (2, frac = 0)
          │  y := (14, frac = 0)
          │
          ├─ Action: newPlate
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 6
    ──────────
    feed [c]
    x := (0, frac = 0)
    y := (14, frac = 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (2, frac = 0)
          │  y := (16, frac = 0)
          │
          ├─ Action: toTable
          ├─ Guard: x == 2
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 7
    ──────────
    table [c]
    x := (0, frac = 0)
    y := (16, frac = 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (1, frac = 0)
          │  y := (17, frac = 0)
          │
          ├─ Action: takePlate_p
          ├─ Guard: x >= 1 && x <= 3
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 8
    ──────────
    robot_p [c]
    x := (0, frac = 0)
    y := (17, frac = 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (4, frac = 0)
          │  y := (21, frac = 0)
          │
          ├─ Action: toPress
          ├─ Guard: x <= 4
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 9
    ──────────
    press [c]
    x := (0, frac = 0)
    y := (21, frac = 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (4, frac > 0)
          │  y := (25, frac > 0)
          │
          ├─ Action: takePlate_d
          ├─ Guard: x >= 3 && x <= 5
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 10
    ──────────
    robot_d [c]
    x := (0, frac = 0)
    y := (25, frac > 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (3, frac > 0)
          │  y := (29, frac > 0)
          │
          ├─ Action: toDepot
          ├─ Guard: x >= 3 && x <= 6
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 11
    ──────────
    depot [c]
    x := (0, frac = 0)
    y := (29, frac > 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (2, frac > 0)
          │  y := (32, frac = 0)
          │
          ├─ Action: newPlate
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 12
    ──────────
    feed [c]
    x := (0, frac = 0)
    y := (32, frac = 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (2, frac = 0)
          │  y := (34, frac = 0)
          │
          ├─ Action: toTable
          ├─ Guard: x == 2
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 13
    ──────────
    table [c]
    x := (0, frac = 0)
    y := (34, frac = 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (1, frac = 0)
          │  y := (35, frac = 0)
          │
          ├─ Action: takePlate_p
          ├─ Guard: x >= 1 && x <= 3
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 14
    ──────────
    robot_p [c]
    x := (0, frac = 0)
    y := (35, frac = 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (2, frac = 0)
          │  y := (37, frac = 0)
          │
          ├─ Action: toPress
          ├─ Guard: x <= 4
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 15
    ──────────
    press [c]
    x := (0, frac = 0)
    y := (37, frac = 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (3, frac = 0)
          │  y := (40, frac = 0)
          │
          ├─ Action: takePlate_d
          ├─ Guard: x >= 3 && x <= 5
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 16
    ──────────
    robot_d [c]
    x := (0, frac = 0)
    y := (40, frac = 0)
  └──────────────────────────────────────────┘
          │
          ├─ Move clock valuation:
          │  x := (3, frac = 0)
          │  y := (43, frac = 0)
          │
          ├─ Action: toDepot
          ├─ Guard: x >= 3 && x <= 6
          ├─ Reset: x
          │
          ▼
  ┌──────────────────────────────────────────┐
    Step 17 ★
    ──────────
    depot [c]
    x := (0, frac = 0)
    y := (43, frac = 0)
  └──────────────────────────────────────────┘
```

The region with a star inside represents the target region reached by the controller.

## References

[1] A. Manini, M. Rossi, and P. San Pietro, "Timed Games Under Environmental Interference with Real-Time Objectives", arXiv:2611.06450 [cs.LO], 2026. Available: https://arxiv.org/abs/2611.06450.

---

<a href="https://github.com/andreamanini98/TARZAN/wiki/6-%E2%80%90-Solving-TCG">
← <strong>Prev</strong>
</a>
&nbsp;
&nbsp;
<a href="https://github.com/andreamanini98/TARZAN/wiki/7-%E2%80%90-Synthesizing-Winning-Controller-Strategies">
<strong>Next</strong> →
</a>