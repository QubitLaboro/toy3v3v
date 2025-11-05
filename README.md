# toy3v3c-DQM-BQM

V1.0, Nov 2025

>A simple 3 variable / 3 category resources assigment problem stated as
>- 27 combinations DQM problem
>- 512 combinations BQM problem
>
> Solved as DQM w/ hybrid solver,  and as QUBO with brute force and QPU


We have:

- 3 tasks (t1, t2,t3)

- 3 machines (A, B, C)

- Each machine has a different cost depending on the task.
- We want to assign each task to a machine while minimizing the total cost, but penalizing the case where both tasks use the same machine (to simulate a conflict or single-machine capacity).

It’s modeling this discrete optimization:

$$
\min_{t1,t2,t3 \in {A,B,C}}
\Big(
c_{t1} + c_{t2} + c_{t3}+\text{pairwase penalty if two tasks use same machine}
  \Big)
$$

#
- **Variables**   : One per task (`t1`, `t2`, `t3`)
- **Categories per variable**: Each task can take one of 3 possible machine assignments (`A`, `B`, `C`)->(`1`,`2`,`3`)
- **Total discrete states**  : 3^3 = 27 ) possible full assignments
- **Quadratic couplings**  : Between every pair of tasks (`t1-t2`, `t1-t3`, `t2-t3`)      

In `dimod.DiscreteQuadraticModel`, they are two separate methods:

- `set_linear(v, values)` → sets unary costs (for one variable).

- `set_quadratic(u, v, values)` → sets pairwise interaction costs (between two variables).