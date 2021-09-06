#### [MulticutInTrees](home 'home')
### [MulticutInTrees.MulticutProblem](799Lf8pdYfCX5SUBMp3Kew 'MulticutInTrees.MulticutProblem').[DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')
## DemandPair.EdgeBeforeAndAfter(Node, Counter) Method
Returns both edges connected to [node](kIy+Y5KaC_sHRJehf7BwaA#MulticutInTrees_MulticutProblem_DemandPair_EdgeBeforeAndAfter(MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.MulticutProblem.DemandPair.EdgeBeforeAndAfter(MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.Counter).node') on the path of this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').  
```csharp
public (MulticutInTrees.Graphs.Edge<MulticutInTrees.Graphs.Node>,MulticutInTrees.Graphs.Edge<MulticutInTrees.Graphs.Node>) EdgeBeforeAndAfter(MulticutInTrees.Graphs.Node node, MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_MulticutProblem_DemandPair_EdgeBeforeAndAfter(MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_Counter)_node'></a>
`node` [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')  
The node for which we want to know the edge before and after it.
  
<a name='MulticutInTrees_MulticutProblem_DemandPair_EdgeBeforeAndAfter(MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') to be used for this modification.
  
#### Returns
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[MulticutInTrees.Graphs.Edge&lt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[MulticutInTrees.Graphs.Edge&lt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')  
A tuple with the edge before and after [node](kIy+Y5KaC_sHRJehf7BwaA#MulticutInTrees_MulticutProblem_DemandPair_EdgeBeforeAndAfter(MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.MulticutProblem.DemandPair.EdgeBeforeAndAfter(MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.Counter).node'), or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null') if any of these does not exist.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [node](kIy+Y5KaC_sHRJehf7BwaA#MulticutInTrees_MulticutProblem_DemandPair_EdgeBeforeAndAfter(MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.MulticutProblem.DemandPair.EdgeBeforeAndAfter(MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.Counter).node') or [counter](kIy+Y5KaC_sHRJehf7BwaA#MulticutInTrees_MulticutProblem_DemandPair_EdgeBeforeAndAfter(MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.MulticutProblem.DemandPair.EdgeBeforeAndAfter(MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
