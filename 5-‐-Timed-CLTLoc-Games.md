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
After the pair (action, delay) has been defined, the environment resolves the non-determinism over multiple enabled discrete transitions by choosing only one transition to fire.
</p>

Given such definition of moves, the semantics of TCG is defined over steps, i.e., application of moves, instead of simple delay and discrete transitions.

## CLTLoc Winning Conditions

In the following, we use the following notation:

| Operator | Symbol | Meaning | Example |
|----------|--------|---------|---------|
| Always        | `G` |   Property holds at all times | `G p` means p is always true |
| Eventually    | `F` |   Property will hold at some point in the future | `F p` means p will eventually be true |
| Next          | `X` |   Property holds at the next state | `X p` means p is true in the next state |
| Repeated Next | `X^n` | Property holds after n states | `X^3 p` means p is true after three states |
| Until         | `U` |   A property holds until another becomes true | `p U q` means p holds until q becomes true. Notice that q may also be true immediately; in such case, there are no requirements on p. |

The goal of each player is to identify a strategy to satisfy a given property.
Since these games are zero-sum, we will only focus on the controller.
The controller winning condition can be specified using CLTLoc.
Notice that the semantics of CLTLoc is defined with respect to moves and steps derived from moves, i.e., from a region (state) q_i, the next step corresponds to the application of exactly one move, leading to region (state) q_{i+1}.

We call a CLTLoc formula 'pure' if it doesn't contain temporal operators, but consists only in a Boolean combination of atomic propositions and clock constraints.

The currently supported winning conditions are listed below (phi, psi, and each phi_i are pure):
| Winning Condition | Symbol | Meaning |
|----------|--------|---------|
| Safety | `G phi` | iii |
| Reachability | `F phi` | iii |
| Reachability (until) | `phi U psi` | iii |
| Next Safety | `X ( G phi )` | iii |
| Next Reachability | `X ( F phi )` | iii |
| Next Reachability (until) | `X ( phi U psi)` | iii |
| Conjunction of Next | `phi_0 && X phi_1 && X^2 phi_2 && ... && X^n phi_n` | iii |
