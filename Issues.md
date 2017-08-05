# Issues
This page will document the _many_ issues I have run into when integrating Colin2 with my heuristic, the TIL Relaxed Heuristic (TRH). Funnily enough this heuristic was also built within the Colin2 framework.

## Pulling Plans into Colin2 from the Heuristic
The primary job of the TRH is to provide a distance estimate of the current state being investigated by Colin2. Sometimes the heuristic will determine that the distance is 0, and the current state is in fact the goal state. At this point Colin2 should read the relaxed plan and replay the actions to ensure they are correct. The result should be a plan that solves the original problem. Since Colin2 and the TRH function as two separate programs, Colin2 reads the TRH output over stdin after executing it with popen. Below describes the issues encountered with adding this feature.

###