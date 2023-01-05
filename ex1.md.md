```python
from ortools.linear_solver import pywraplp
solver = pywraplp.Solver.CreateSolver('SCIP')

coefs = [[5, 7, 9, 2, 1],
        [18, 4, -9, 10, 12],
        [4, 7, 3, 8, 5],
        [5, 13, 15, 3, -7]]

maxs = [250,  285, 211, 315] 

unknowns = ['x1','x2','x3','x4','x5']

cost_fn = [7, 8, 2, 9, 6]

variables = [[]] * len(unknowns)
for i in range(0, len(unknowns)):
    variables[i] = solver.IntVar(0, solver.infinity(), unknowns[i])
constraints = [0] * len(coefs)

for i in range(0, len(coefs)):
    constraints[i] = solver.Constraint(0, maxs[i])
    for j in range(0, len(coefs[i])):
        constraints[i].SetCoefficient(variables[j], coefs[i][j])

obj = solver.Objective()
for i in range(0, len(cost_fn)):
    obj.SetCoefficient(variables[i], cost_fn[i])

obj.SetMaximization() # set the problem goal as maximization

status = solver.Solve()
print('Objective value = ', obj.Value())

# PRINT
for i in range(0, len(unknowns)):
    print('%s = %f' %(unknowns[i], variables[i].solution_value()))

```
``` python

max_val = 0 

a = 0
b = 0
c = 0
d = 0
e = 0

# Loop through all possible values of a
for i in range(251):
    # Loop through all possible values of b
    for j in range(251):
        # Loop through all possible values of c
        for k in range(251):
            # Loop through all possible values of d
            for l in range(251):
                # Loop through all possible values of e
                for m in range(251):
                    if 5*i + 7*j + 9*k + 2*l + 1*m <= 250 and 18*i + 4*j - 9*k + 10*l + 12*m <= 285 and 4*i + 7*j + 3*k + 8*l + 5*m <= 211 and 5*i + 13*j + 16*k + 3*l - 7*m <= 315:
                        
                        val = 7*i + 8*j + 2*k + 9*l + 6*m
                        if val > max_val:
                            max_val = val
                            a = i
                            b = j
                            c = k
                            d = l
                            e = m

# Print the maximum value and the values of a, b, c, d, and e
print("Maximum value:", max_val)
print("a:", a)
print("b:", b)
print("c:", c)
print("d:", d)
print("e:", e)
```
我用 ChatGPT 產生後直接交，我看懂了，但沒有修改
Resource 👍 https://gitlab.com/cccnqu111/alg/-/blob/master/A2-QA/integerProgramming/README.md