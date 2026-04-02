We now present a guided example illustrating how to use TARZAN to solve a given TCG.
Before proceeding, ensure that TARZAN and all its required dependencies have already been installed on your local machine.
Furthermore, ensure OpenMP is available on your system if parallelization is active.

## A Production Cell

The following is an example of a Timed Arena modeling a Production Cell (also referred to as Cell).
<img alt="cell" src="https://github.com/user-attachments/assets/375de2d7-155f-4317-892c-b34edab0af9b" />
The Cell orchestrates the sequential automated processing of metal plates. At the beginning, an unprocessed plate is transported from a feed belt (feed) to a rotary table (table). A two-armed robot then manages the subsequent transit: arm P (robotp) extracts the plate from the table to load a press (press), while arm D (robotd) transfers the pressed plate to the final deposit (depot). To maintain a continuous cycle, a crane finally refills the feed belt with raw material taken from the deposit. Notably, if the robot moves too quickly or holds a plate for too long, physical instability may cause the plate to fall to the ground (fallp and falld). The Cell also features different operational modalities, which can be set by a human operator, including a fast mode, requiring that the clock x at every station of the Cell never exceeds three time units (0 ≤ x ≤ 3).
