Based on the previous Production Cell example, we show how to use TARZAN to synthesize winning controller strategies for a given TCG.
We therefore assume to have a working environment akin to that shown in the previous page.

## Strategy Graph

Strategies are computed from a Strategy Graph (SG), i.e., a data structure that allows to derive all the necessary information to synthesize winning controller strategies.
Each node of a SG is a region; edges correspond to moves (according to the move definition of TCG), i.e., each edge represents a delay and a discrete transition in the original Region Transition System.
Over the edges of a SG, the clock valuation prior to the move is also reported: this allows to derive information on the chosen delays (both in the case of controller or environment regions).

The SG is directly constructed when solving a given TCG.
Since a SG encodes all possible winning strategies, it is then traversed from one of its initial states (corresponding to an initial region) until a termination condition is satisfied, thus returning a single winning controller strategy.

Strategies can be synthesized for every winning condition supported by TARZAN (reference to the previous pages for the supported winning conditions).

#### ! WARNING !
In the current version, the SG for reachability winning conditions is cycle-free. This ensures to avoid using additional memory structures when synthesizing winning controller strategies for reachability TCG, but does not capture all possible strategies for such reachability games.