# Issues
This page will document the _many_ issues I have run into when integrating Colin2 with my heuristic, the TIL Relaxed Heuristic (TRH). Funnily enough this heuristic was also built within the Colin2 framework.

## Compilation Issues

### yyFlexLexer

`../VALfiles/parsing/libParsePDDL.a(pddl+.o):(.rodata._ZTV11yyFlexLexer[vtable for yyFlexLexer]+0x50): undefined reference to ``yyFlexLexer::yywrap()'`

There is a utility in the src/VALFiles/parsing directory called fixyywrap. Run it twice giving 2 arguments, each that point to the directory just mentioned.

i.e. `./fixyywrap . .`

Don't forget to clear the build directory and build clean

## Pulling Plans into Colin2 from the Heuristic
The primary job of the TRH is to provide a distance estimate of the current state being investigated by Colin2. Sometimes the heuristic will determine that the distance is 0, and the current state is in fact the goal state. At this point Colin2 should read the relaxed plan and replay the actions to ensure they are correct. The result should be a plan that solves the original problem. Since Colin2 and the TRH function as two separate programs, Colin2 reads the TRH output over stdin after executing it with popen. Below describes the issues encountered with adding this feature.

### Reading the plan from stdin
The main driver for this problem was my desire to use regex to read the plan in from stdin. This should be straightforward enough. However, full regex support began in GCC-4.9. The Colin2 code base has currently been functioning fine on GCC-4.6. So I upgraded and made the necessary changes to be conformant with the new standard. Unfortunately despite building fine, Colin2 experiences a run-time segmentation fault - it appears to read some part of invalid memory. After a few hours tracking the fault down, I determined that it was within the COIN-OR CLP library. Since I had no desire to wait for a code fix, or update the library and refactor _all_ of the code, I reverted to GCC-4.6 and used simple string compares and substrings to extract the plan. It isn't elegant but gets the job done.

### Replaying the actions from the relaxed plan in Colin2
Matching up the actions from the relaxed plan with those in Colin2 was easy enough. However replaying them was not. While there are functions within Colin2 for reprocessing a plan, it uses the heuristic as it updates the plan (although I am not sure why, possibly because it was too difficult to remove it). This results in an infinite loop if I make the heuristic call the reprocess function when it finds a plan. Therefore I have had to write one myself, taking large chunks from this code.
This has not been as straight forward as it would seem. I get many errors from the LP saying that is thinks the application of an action is inconsistent. It took me a while to realise that the TILs were not being replayed and I would need to account for them myself (Hunting down what predicates are missing for an action to be valid is time consuming). This must be being done in the main search function of Colin2 and not in the evaluateStateAndUpdatePlan function. 

I have also learned that since the evaluateStateAndUpdatePlan() function does the heuristic evaluation of a state post application of the action, prior to adding the action to the action list, I would need to add the action to the list myself to ensure timings were calculated correctly.
 
While troubleshooting errors with the replaying of actions I also discovered that the TRH does not yet handle cases where the problem is constrained by numeric fluents. This is because the deordering algorithm used is only concerned with predicates and not fluents (this is a feature to come later).

### Memory Errors in the LPScheduler
I have used VALGrind to tack down what appears to be invalid (freed) memory being read/written during the method to evaluate a state and update the plan with the actions taken to arrive at that state (evaluateStateandUpdatePlan()). The invalid memory is being operated on within in an object called ChildData that is part of the LPScheduler. Pointers to plan actions are added to a vector within ChildData. The vector holds plan actions at indexes in the vector that represent gaps in the plansequence at which the action occurs. This happens in a call to spawnChildData() within the LPSchedulers construction. As far as I can tell thus far, it would appear ChildData holds the temporal network of the plan.

Upon destruction of the LPScheduler the ChildData object is also destroyed. It is within the destructor of ChildData that the values of the temporal network are copied to to the plan actions for persistence. Typically all this happens within a call to the calculateHeuristicAndSchedule(). However since this method is called as part of the heuristic, I have removed this call so as to avoid an infinite loop and moved the LPScheduler parts to the calling method, evaluateStateandUpdatePlan(). This means that the LPScheduler object persists much longer than it would have originally, and its destructor, and hence ChildData's destructor is only called at the end. The method evaluateStateandUpdatePlan(), creates new actions, intended to be added to the plan. These new actions are added to temporary lists for evaluation, before being poped out and added to the actual plan. The adding and removing of new actions from various lists means that there objects are copied, with the originals discarded. One of the temporary lists is used in the LPScheduler. Since this is now not destroyed until the end, once the ChildData destructor is called the actions within the temporary list are gone. Further, even if they were still there, updating them with information from the STN is no longer useful as the actual actions added to the plan reside at differing memory addresses. This results in memory errors in VALGrind, and erroneous times in the plan that eventually lead to failure.

To remedy this situation it is necessary to delete LPScheduler as soon as it completes, so as to initiate the destructor of ChildData sooner and copy over the timestamps for actions. To achieve this I have converted LPScheduler dynamically allocated memory, which is freed soon after the LP computations are complete. This appears to have fixed the problem and VALGrind is no longer showing errors. Further the plan is now progressing much farther than previously.