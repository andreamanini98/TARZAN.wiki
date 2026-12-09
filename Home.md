# Welcome to the TARZAN wiki!

This wiki contains additional details on TARZAN and examples on how to use the library.

## Overview

TARZAN is a C++20 library for performing forward and backward reachability analysis of Timed Automata (TA) and networks of TA, using either breadth-first (BFS) or depth-first (DFS) state space exploration.
TARZAN also allows to solve and synthesize winning controller strategies for Timed CLTLoc Games (TCGs).
Although TARZAN is still a prototype, it supports shared integer variables (specified using general arithmetic expressions), urgent and committed locations, invariants, and broadcast synchronization. 
The semantics of both invariants and networks (when considering point-to-point synchronization) in TARZAN follows those of
<a href="https://link.springer.com/chapter/10.1007/978-3-540-27755-2_3" target="_blank" rel="noopener noreferrer">Uppaal</a>.
Broadcast synchronization differs from Uppaal since it uses transitions rather than channels.
Updates of synchronized TA in a network follows the alphabetical order of their declaration in a directory.

TARZAN accepts .txt input files containing a TA description written in a Domain-Specific Language (DSL) called Liana. 
Each file represents a single TA; a network of TA can be defined by placing multiple files in a directory. 
TARZAN uses the 
<a href="https://www.boost.org/doc/libs/latest/libs/spirit/doc/x3/html/index.html" target="_blank" rel="noopener noreferrer">Boost Spirit X3</a>
parser to generate a C++ representation of the TA defined in Liana. 
Once parsing is successfully completed, the user can specify whether to perform a forward or backward reachability analysis (or to handle TCGs). 
Currently, TARZAN allows reachability queries on locations, clock values, and shared integer variables. 
Queries are directly specified by passing the appropriate parameters to the functions of the TARZAN API.

---

<a href="https://github.com/andreamanini98/TARZAN/wiki/0-%E2%80%90-A-Refined-Region-Abstraction">
<strong>Next</strong> →
</a>