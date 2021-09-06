#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Algorithms](W+3+AQO40Ib5vrxCFs2r9g 'MulticutInTrees.Algorithms')
## GurobiMIPAlgorithm Class
Algorithm that uses the Gurobi MIP solver to find the minimum possible solution size for an instance.  
```csharp
public class GurobiMIPAlgorithm
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GurobiMIPAlgorithm  
### Constructors

***
[GurobiMIPAlgorithm(Graph, IEnumerable&lt;DemandPair&gt;)](pjq_LX+7Jgk3XTkfpRyzhA 'MulticutInTrees.Algorithms.GurobiMIPAlgorithm.GurobiMIPAlgorithm(MulticutInTrees.Graphs.Graph, System.Collections.Generic.IEnumerable&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;)')

Constructor for the [GurobiMIPAlgorithm](qJMjQ784yBVgScW8992GKQ 'MulticutInTrees.Algorithms.GurobiMIPAlgorithm') directly from a [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;') and [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s instead of a [MulticutInstance](_iPgU9fOGCFN42Q5_Sx3gg 'MulticutInTrees.MulticutProblem.MulticutInstance').  

***
[GurobiMIPAlgorithm(MulticutInstance)](PVwnzIHBczx0hKs0PdceCA 'MulticutInTrees.Algorithms.GurobiMIPAlgorithm.GurobiMIPAlgorithm(MulticutInTrees.MulticutProblem.MulticutInstance)')

Constructor for the [GurobiMIPAlgorithm](qJMjQ784yBVgScW8992GKQ 'MulticutInTrees.Algorithms.GurobiMIPAlgorithm').  
### Properties

***
[DemandPairs](UcjWqCSLIL05EC3IZrrWYw 'MulticutInTrees.Algorithms.GurobiMIPAlgorithm.DemandPairs')

The [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the instance.  

***
[MockCounter](YNa7a07SNnlsgoomFIPwUA 'MulticutInTrees.Algorithms.GurobiMIPAlgorithm.MockCounter')

Counter that can be used for operations that should not impact the performance.  

***
[Tree](Ak0uUS7I92wMNBtTCt5hqw 'MulticutInTrees.Algorithms.GurobiMIPAlgorithm.Tree')

The [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph') in the instance.  
### Methods

***
[Run(double, bool)](bzKTyIo_Vd1h7t+2TKXitA 'MulticutInTrees.Algorithms.GurobiMIPAlgorithm.Run(double, bool)')

Find the smallest possible solution size in this instnace.  
