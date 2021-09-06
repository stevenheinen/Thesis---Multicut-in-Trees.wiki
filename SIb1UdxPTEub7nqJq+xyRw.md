#### [MulticutInTrees](home 'home')
### [MulticutInTrees.MulticutProblem](799Lf8pdYfCX5SUBMp3Kew 'MulticutInTrees.MulticutProblem').[DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')
## DemandPair.DemandPair(uint, Node, Node, AbstractGraph&lt;Edge&lt;Node&gt;,Node&gt;) Constructor
Constructor for a [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').  
```csharp
public DemandPair(uint id, MulticutInTrees.Graphs.Node node1, MulticutInTrees.Graphs.Node node2, MulticutInTrees.Graphs.AbstractGraph<MulticutInTrees.Graphs.Edge<MulticutInTrees.Graphs.Node>,MulticutInTrees.Graphs.Node> tree);
```
#### Parameters
<a name='MulticutInTrees_MulticutProblem_DemandPair_DemandPair(uint_MulticutInTrees_Graphs_Node_MulticutInTrees_Graphs_Node_MulticutInTrees_Graphs_AbstractGraph_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Node_)_id'></a>
`id` [System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')  
The unique identifier of this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').
  
<a name='MulticutInTrees_MulticutProblem_DemandPair_DemandPair(uint_MulticutInTrees_Graphs_Node_MulticutInTrees_Graphs_Node_MulticutInTrees_Graphs_AbstractGraph_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Node_)_node1'></a>
`node1` [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')  
The first endpoint of this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').
  
<a name='MulticutInTrees_MulticutProblem_DemandPair_DemandPair(uint_MulticutInTrees_Graphs_Node_MulticutInTrees_Graphs_Node_MulticutInTrees_Graphs_AbstractGraph_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Node_)_node2'></a>
`node2` [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')  
The second endpoint of this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').
  
<a name='MulticutInTrees_MulticutProblem_DemandPair_DemandPair(uint_MulticutInTrees_Graphs_Node_MulticutInTrees_Graphs_Node_MulticutInTrees_Graphs_AbstractGraph_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Node_)_tree'></a>
`tree` [MulticutInTrees.Graphs.AbstractGraph&lt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;')[MulticutInTrees.Graphs.Edge&lt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[,](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;')  
The [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;') in which this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') exists.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [node1](SIb1UdxPTEub7nqJq+xyRw#MulticutInTrees_MulticutProblem_DemandPair_DemandPair(uint_MulticutInTrees_Graphs_Node_MulticutInTrees_Graphs_Node_MulticutInTrees_Graphs_AbstractGraph_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Node_)_node1 'MulticutInTrees.MulticutProblem.DemandPair.DemandPair(uint, MulticutInTrees.Graphs.Node, MulticutInTrees.Graphs.Node, MulticutInTrees.Graphs.AbstractGraph&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;,MulticutInTrees.Graphs.Node&gt;).node1') or [node2](SIb1UdxPTEub7nqJq+xyRw#MulticutInTrees_MulticutProblem_DemandPair_DemandPair(uint_MulticutInTrees_Graphs_Node_MulticutInTrees_Graphs_Node_MulticutInTrees_Graphs_AbstractGraph_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Node_)_node2 'MulticutInTrees.MulticutProblem.DemandPair.DemandPair(uint, MulticutInTrees.Graphs.Node, MulticutInTrees.Graphs.Node, MulticutInTrees.Graphs.AbstractGraph&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;,MulticutInTrees.Graphs.Node&gt;).node2') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
