TARZAN supports the analysis of Timed CLTLoc Games (TCGs), which differ from standard Timed Games formulations (e.g., the one used in Uppaal Tiga).
Briefely, TCGs partition locations rather than actions, the controller is always in charge of choosing which action to perform (and which clocks to reset at every move), and the controller's objectives (hereafter referred to as winning conditions) are specified in CLTLoc.
TCGs may ease the modeling of controller-environment interaction patterns and phenotypes (e.g., Human-Robot Interaction), in which the environment resolves the non-determinism after the controller has chosen an action.

## Timed Arenas and Moves

A TCG involves exactly two players, the controller and the environment, over a Timed Arena (TAr), which is basically a TA where the set of locations is partitioned into controller locations and environment locations.
Recall that TARZAN currently relies on a refined region abstraction to represent the state space; thus, this partition is also reflected on refined regions.

The following is an example of a TAr:

<p align="center">
<img alt="timedarena" src="https://github.com/user-attachments/files/36158469/Example1.pdf" width="100%"/>
</p>

Locations represented as circles belong to the controller; locations represented as squares belong to the environment.


The game evolves according to the following notion of move:

<p align="center">
Let $q$ be the current game location.
The controller always chooses an action labelling a transition exiting from $q$.
Then, if $q$ is a controller location, the controller also chooses a delay after which such an action is performed.
Otherwise, if $q$ is an environment location, the environment chooses the delay.
After the pair (action, delay) has been defined, the environment resolves the non-determinism over multiple enabled discrete transitions by choosing only one transition to fire.
</p>

Given such a definition of moves, the semantics of TCGs is defined over steps, i.e., application of moves, instead of simple delay and discrete transitions.

## CLTLoc Winning Conditions

We use the following notation:

| Operator | Symbol | Meaning | Example |
|----------|--------|---------|---------|
| Always        | `G` |   Property holds at all times. | `G p` means $p$ is always true. |
| Eventually    | `F` |   Property will hold at some point in the future. | `F p` means $p$ will eventually be true. |
| Next          | `X` |   Property holds at the next state. | `X p` means $p$ is true in the next state. |
| Repeated Next | `X^n` | Property holds after n moves. | `X^3 p` means $p$ is true after three moves have been performed. |
| Until         | `U` |   A property holds until another becomes true. | `p U q` means $p$ holds until $q$ becomes true. Notice that $q$ may also be true immediately; in such a case, there are no requirements on $p$. |

The goal of each player is to identify a strategy to satisfy a winning condition.
Since these games are zero-sum, we will only focus on the controller.
The controller winning condition can be specified using CLTLoc.
Notice that the semantics of CLTLoc is defined with respect to moves and steps derived from moves, i.e., from a region (state) $q_i$, the next step corresponds to the application of exactly one move, leading to region (state) $q_{i+1}$.
We will use the terms states and regions interchangeably.

We call a CLTLoc formula 'pure' if it doesn't contain temporal operators, but consists only in a Boolean combination of atomic propositions and clock constraints.

The currently supported winning conditions are listed below (phi ($\varphi$), psi ($\psi$), and each phi_i ($\varphi_i$) are pure CLTLoc formulae):
| Winning Condition | Symbol | Meaning |
|-------------------|--------|---------|
| Safety | `G phi` | The controller can always stay within states in which $\varphi$ holds true. |
| Reachability | `F phi` | The controller can reach a state in which $\varphi$ holds true. |
| Reachability (until) | `phi U psi` | The controller can reach a state in which $\psi$ holds true and, until such state is reached, every other state must be such that $\varphi$ holds true. |
| Next Reachability (until) | `X ( phi U psi )` | The reachability (until) winning condition must hold from the next state. |
| Conjunction of Next | `phi_0 && X phi_1 && ... && X^n phi_n` | The controller can reach a state in which $\varphi_n$ holds true. In doing so, it must traverse states such that $\varphi_i$ holds true in the $i$-th state. |
| Nested Until | `phi_0 U ( phi_1 U ( ... U phi_n ))` | Every $\varphi_i$ must hold until the next one starts to hold. Since the Until operator is used, each $\varphi_i$ may be true immediately. Still experimental; hence, not much detailed in this guide. |

The Next operator can be used, for instance, to skip undesired initial configurations of the game.

## TCGs Implementation in TARZAN

Timed Arenas are implemented in the `RTSArena.h` and `RTSArena.cpp` files.
In particular, the class RTSArena inherits from the class RTS and adds the following fields:
```cpp
absl::flat_hash_map<int, players_sym> locationsToPlayers{};
bool computeStrategyGraph;
std::unique_ptr<StrategyGraph> strategyGraph{};
```
In particular:
- `locationsToPlayers` is a map between locations and symbols determining whether such locations belong to the controller or the environment.
- `computeStrategyGraph` is a Boolean set to true if the Strategy Graph must be computed, false otherwise.
- `strategyGraph` represents the computed Strategy Graph. Additional details about Strategy Graphs are given in the next sections. For now, it is sufficient to know that they encode multiple winning controller strategies.

The functions available in `RTSArena.h` allow to easily solve a given TCG.

---

<a href="https://github.com/andreamanini98/TARZAN/wiki/4-%E2%80%90-Performing-Network-Reachability-Analysis-with-TARZAN">
← <strong>Prev</strong>
</a>
&nbsp;
&nbsp;
<a href="https://github.com/andreamanini98/TARZAN/wiki/6-%E2%80%90-Solving-TCG">
<strong>Next</strong> →
</a>
