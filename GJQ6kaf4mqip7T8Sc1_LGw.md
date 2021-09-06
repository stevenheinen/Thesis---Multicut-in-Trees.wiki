#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs')
## Edge&lt;TNode&gt; Class
Object to be used for edges in a graph or tree.  
```csharp
public class Edge<TNode>
    where TNode : MulticutInTrees.Graphs.AbstractNode<TNode>
```
#### Type parameters
<a name='MulticutInTrees_Graphs_Edge_TNode__TNode'></a>
`TNode`  
The type of nodes this [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;') is connected to.
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Edge&lt;TNode&gt;  
### Constructors

***
[Edge(TNode, TNode, bool)](URjAMo2_EeUnDk6mnR+zWw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;.Edge(TNode, TNode, bool)')

Constructor for an [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;').  
### Properties

***
[Directed](nKyX1yZvOBhmXM_E_d6qOw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;.Directed')

Whether this [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;') is directed.  

***
[Endpoint1](TNPMy7DjN8fhhjyiatZGHQ 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;.Endpoint1')

The first endpoint of this [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;').  

***
[Endpoint2](oAyv4BvGU047CrvXGgGACA 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;.Endpoint2')

The second endpoint of this [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;').  
### Methods

***
[BetweenInternalNodes()](8J9JQ2zNgjCOhfeNd5jxhA 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;.BetweenInternalNodes()')

Checks whether this [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;') exists between two I_x nodes.  

***
[ChangeEndpoint(TNode, TNode, Counter)](+sHQU5fKXC4taeliLjRLyQ 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;.ChangeEndpoint(TNode, TNode, MulticutInTrees.CountedDatastructures.Counter)')

Change the endpoint of this [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;').  

***
[HasEndpoint(TNode)](mah9Y1_WHz6KFFZN6Ojknw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;.HasEndpoint(TNode)')

Check whether [node](mah9Y1_WHz6KFFZN6Ojknw#MulticutInTrees_Graphs_Edge_TNode__HasEndpoint(TNode)_node 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;.HasEndpoint(TNode).node') is an endpoint of this [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;').  

***
[ToString()](tji2c7lAcmCGvjteIQTlUA 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;.ToString()')

Returns a string that represents the current object.
