TARZAN supports the analysis of Timed CLTLoc Games (TCG), which differ from standard Timed Games formulations (e.g., the one used in Uppaal Tiga).
Briefely, TCG partition locations rather than actions, the controller is always in charge of choosing which action to perform, and the controller's objectives (hereafter referred to as winning conditions) are specified in CLTLoc.
TCG may ease the modeling of controller-environment interaction patterns and phenotypes, in which the environment resolves the non-determinism after the controller has chosen an action.

## Timed Arenas and Moves

A TCG is played by two players, the controller and the environment, over a Timed Arena, which is basically a Timed Automaton where the set of locations is partitioned into controller locations and environment locations.
Recall that TARZAN currently relies on a refined region abstraction to represent the state space; thus, this partition is also reflected on regions.

The game evolves according to the following notion of move:

<p align="center">
Let q be the current game location.
The controller always chooses an action labelling a transition exiting from q.
Then, if q is a controller location, the controller also chooses a delay after which such action is performed.
Otherwise, if q is an environment location, the environment chooses the delay.
After the pair (action, delay) has been chosen, the environment resolves the non-determinism over multiple enabled discrete transitions by choosing only one transition to fire.
</p>

Given such definition of moves, the semantics of TCG is defined over steps, i.e., application of moves, instead of simple delay and discrete transitions.

## CLTLoc Winning Conditions

In the following, we use the following notation:

| Operator | Symbol | Meaning | Example |
|----------|--------|---------|---------|
| Always | `[]` | Property holds at all times | `[] p` means p is always true |
| Eventually | `<>` | Property will hold at some point in the future | `<> p` means p will eventually be true |
| Next | `()` | Property holds at the next state | `() p` means p is true in the next state |

The goal of each player is to identify a strategy to satisfy a given property.
Since these games are zero-sum, we will only focus on the controller.
The controller winning condition can be specified using CLTLoc.
Notice that the semantics of CLTLoc is defined with respect to moves and steps derived from moves, i.e., from a region (state) q_i, the next step corresponds to the application of exactly one move, leading to region (state) q_{i+1}.

The currently supported winning conditions are listed below (we use):
- <>
