#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs')
## NodeType Enum
The type of a [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node').  
```csharp
public enum NodeType

```
#### Fields
<a name='MulticutInTrees_Graphs_NodeType_I1'></a>
`I1` 0  
Internal node that has exactly one other internal node as neighbour, and at least one leaf.  
  
<a name='MulticutInTrees_Graphs_NodeType_I2'></a>
`I2` 1  
Internal node that has exactly two other internal nodes as neighbours, and any number of leaves.  
  
<a name='MulticutInTrees_Graphs_NodeType_I3'></a>
`I3` 2  
Internal node that has at least three other internal nodes as neighbours, and any number of leaves.  
  
<a name='MulticutInTrees_Graphs_NodeType_L1'></a>
`L1` 3  
Leaf with an [I1](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_I1 'MulticutInTrees.Graphs.NodeType.I1')-node as parent.  
  
<a name='MulticutInTrees_Graphs_NodeType_L2'></a>
`L2` 4  
Leaf with an [I2](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_I2 'MulticutInTrees.Graphs.NodeType.I2')-node as parent.  
  
<a name='MulticutInTrees_Graphs_NodeType_L3'></a>
`L3` 5  
Leaf with an [I3](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_I3 'MulticutInTrees.Graphs.NodeType.I3')-node as parent.  
  
<a name='MulticutInTrees_Graphs_NodeType_Other'></a>
`Other` 6  
The [NodeType](GoBQncyQ7ImkibcW4Ml4AQ 'MulticutInTrees.Graphs.NodeType') of this [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node') is not yet defined. This should not occur in non-trivial graphs.  
  
