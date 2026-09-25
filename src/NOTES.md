Did the planner need to change when you swapped problem files? Why or why not?

I swapped the restoration problem for the toy problem, the planner did not need to change.
Planner.py only recieves a start state, goal state, and a function that lists available actions. Since
BFS can solve either problem without knowing what the actions means.

Lab P2: What did test_no_solution_returns_none catch that I didn't expect?

I expected the unreachable goal might cause BFS to hang, but it correclty exhausted
the reachable states and returned None.
