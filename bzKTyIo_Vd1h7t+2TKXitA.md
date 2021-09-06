#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Algorithms](W+3+AQO40Ib5vrxCFs2r9g 'MulticutInTrees.Algorithms').[GurobiMIPAlgorithm](qJMjQ784yBVgScW8992GKQ 'MulticutInTrees.Algorithms.GurobiMIPAlgorithm')
## GurobiMIPAlgorithm.Run(double, bool) Method
Find the smallest possible solution size in this instnace.  
```csharp
public int Run(double timeLimit, bool verbose=false);
```
#### Parameters
<a name='MulticutInTrees_Algorithms_GurobiMIPAlgorithm_Run(double_bool)_timeLimit'></a>
`timeLimit` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
The maximum time (in seconds) that can be spent during optimisation.
  
<a name='MulticutInTrees_Algorithms_GurobiMIPAlgorithm_Run(double_bool)_verbose'></a>
`verbose` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the output of the solver should be printed to the console.
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The smallest possible solution size in this instance.
#### Exceptions
[Gurobi.GRBException](https://docs.microsoft.com/en-us/dotnet/api/Gurobi.GRBException 'Gurobi.GRBException')  
Thrown when something goes wrong during the execution of the solver.
