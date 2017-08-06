# Issues
This page will document the _many_ issues I have run into when integrating Colin2 with my heuristic, the TIL Relaxed Heuristic (TRH). Funnily enough this heuristic was also built within the Colin2 framework.

## Pulling Plans into Colin2 from the Heuristic
The primary job of the TRH is to provide a distance estimate of the current state being investigated by Colin2. Sometimes the heuristic will determine that the distance is 0, and the current state is in fact the goal state. At this point Colin2 should read the relaxed plan and replay the actions to ensure they are correct. The result should be a plan that solves the original problem. Since Colin2 and the TRH function as two separate programs, Colin2 reads the TRH output over stdin after executing it with popen. Below describes the issues encountered with adding this feature.

### Reading the plan from stdin
The main driver for this problem was my desire to use regex to read the plan in from stdin. This should be straightforward enough. However, full regex support began in GCC-4.9. The Colin2 code base has currently been functioning fine on GCC-4.6. So I upgraded and made the necessary changes to be conformant with the new standard. Unfortunately despite building fine, Colin2 experiences a run-time segmentation fault - it appears to read some part of invalid memory. After a few hours tracking the fault down, I determined that it was within the COIN-OR CLP library. Since I had no desire to wait for a code fix, or update the library and refactor _all_ of the code, I reverted to GCC-4.6 and used simple string compares and substrings to extract the plan. It isn't elegant but gets the job done.

### Replaying the actions from the relaxed plan in Colin2
Matching up the actions from the relaxed plan with those in Colin2 was easy enough. However replaying them was not. While there are functions within Colin2 for reprocessing a plan, it uses the heuristic as it updates the plan (although I am not sure why, possibly because it was too difficult to remove it). This results in an infinite loop if I make the heuristic call the reprocess function when it finds a plan. Therefore I have had to write one myself, taking large chunks from this code.
This has not been as straight forward as it would seem. I get many errors from the LP saying that is thinks the application of an action is inconsistent. It took me a while to realise that the TILs were not being replayed and I would need to account for them myself (Hunting down what predicates are missing for an action to be valid is time consuming). This must be being done in the main search function of Colin2 and not in the evaluateStateAndUpdatePlan function. 

I have also learned that since the evaluateStateAndUpdatePlan() function does the heuristic evaluation of a state post application of the action, prior to adding the action to the action list, I would need to add the action to the list myself to ensure timings were calculated correctly.
 
While troubleshooting errors with the replaying of actions I also discovered that the TRH does not yet handle cases where the problem is constrained by numeric fluents. This is because the deordering algorithm used is only concerned with predicates and not fluents (this is a feature to come later).

###