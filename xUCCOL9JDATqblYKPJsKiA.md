#### [MulticutInTrees](home 'home')
### [MulticutInTrees.MulticutProblem](799Lf8pdYfCX5SUBMp3Kew 'MulticutInTrees.MulticutProblem').[DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')
## DemandPair.OnEdgeContracted(Edge&lt;Node&gt;, Node, Counter) Method
Update this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') when an edge on it was contracted.  
```csharp
internal void OnEdgeContracted(MulticutInTrees.Graphs.Edge<MulticutInTrees.Graphs.Node> contractedEdge, MulticutInTrees.Graphs.Node newNode, MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_MulticutProblem_DemandPair_OnEdgeContracted(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_Counter)_contractedEdge'></a>
`contractedEdge` [MulticutInTrees.Graphs.Edge&lt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')  
The [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;') that was contracted.
  
<a name='MulticutInTrees_MulticutProblem_DemandPair_OnEdgeContracted(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_Counter)_newNode'></a>
`newNode` [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')  
The [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node') that is the result of the contraction of [contractedEdge](xUCCOL9JDATqblYKPJsKiA#MulticutInTrees_MulticutProblem_DemandPair_OnEdgeContracted(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_Counter)_contractedEdge 'MulticutInTrees.MulticutProblem.DemandPair.OnEdgeContracted(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.Counter).contractedEdge').
  
<a name='MulticutInTrees_MulticutProblem_DemandPair_OnEdgeContracted(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') to be used for this modification.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [contractedEdge](xUCCOL9JDATqblYKPJsKiA#MulticutInTrees_MulticutProblem_DemandPair_OnEdgeContracted(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_Counter)_contractedEdge 'MulticutInTrees.MulticutProblem.DemandPair.OnEdgeContracted(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.Counter).contractedEdge'), [newNode](xUCCOL9JDATqblYKPJsKiA#MulticutInTrees_MulticutProblem_DemandPair_OnEdgeContracted(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_Counter)_newNode 'MulticutInTrees.MulticutProblem.DemandPair.OnEdgeContracted(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.Counter).newNode') or [counter](xUCCOL9JDATqblYKPJsKiA#MulticutInTrees_MulticutProblem_DemandPair_OnEdgeContracted(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.MulticutProblem.DemandPair.OnEdgeContracted(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[ZeroLengthDemandPathException](68pQfEHfKRVMLdaT+nYsuA 'MulticutInTrees.Exceptions.ZeroLengthDemandPathException')  
Thrown when the contraction of [contractedEdge](xUCCOL9JDATqblYKPJsKiA#MulticutInTrees_MulticutProblem_DemandPair_OnEdgeContracted(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_Counter)_contractedEdge 'MulticutInTrees.MulticutProblem.DemandPair.OnEdgeContracted(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.Counter).contractedEdge') means this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') now consists between the same nodes.
