#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs')
## AbstractNode&lt;TNode&gt; Class
Abstract class for a node.  
```csharp
public abstract class AbstractNode<TNode>
    where TNode : MulticutInTrees.Graphs.AbstractNode<TNode>
```
#### Type parameters
<a name='MulticutInTrees_Graphs_AbstractNode_TNode__TNode'></a>
`TNode`  
THe type of neighbours of this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;').
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; AbstractNode&lt;TNode&gt;  

Derived  
&#8627; [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')  
&#8627; [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode')  
### Constructors

***
[AbstractNode(uint)](4EHMQ_4wCqwc2YpL65LreQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.AbstractNode(uint)')

Constructor for a [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;').  
### Properties

***
[InternalNeighbours](bHB5dlKeXad_IDR6_DMpWw 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.InternalNeighbours')

The internal [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') of [TNode](t8Z6Al1tuqJHeuK_KT0TBQ#MulticutInTrees_Graphs_AbstractNode_TNode__TNode 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.TNode')s that are neighbours of this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;').  

***
[MockCounter](VzyQDMi1ZaXHfEcQ7Q_4Vw 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.MockCounter')

[Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') that can be used for operations that should not impact performance.  
            

***
[Type](zcWo0sw7Tga8U3ff82k0UA 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.Type')

The [NodeType](GoBQncyQ7ImkibcW4Ml4AQ 'MulticutInTrees.Graphs.NodeType') of this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;').  
### Methods

***
[AddNeighbour(TNode, Counter, bool)](c2_LuwiUPE91vqLISjR6Gw 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.AddNeighbour(TNode, MulticutInTrees.CountedDatastructures.Counter, bool)')

Add another [TNode](t8Z6Al1tuqJHeuK_KT0TBQ#MulticutInTrees_Graphs_AbstractNode_TNode__TNode 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.TNode') as neighbour to this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;').  


<b>NOTE:</b> If this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;') is part of a graph, the graph does not see this new neighbour. Please use [MulticutInTrees.Graphs.AbstractGraph&lt;&gt;.AddEdge(&lt;&gt;.CountedDatastructures.Counter)](https://docs.microsoft.com/en-us/dotnet/api/MulticutInTrees.Graphs.AbstractGraph-2.AddEdge#MulticutInTrees_Graphs_AbstractGraph_2_AddEdge__0,MulticutInTrees_CountedDatastructures_Counter_ 'MulticutInTrees.Graphs.AbstractGraph`2.AddEdge(`0,MulticutInTrees.CountedDatastructures.Counter)') instead.  

***
[AddNeighbours(IEnumerable&lt;TNode&gt;, Counter, bool)](4rEZ7PlxYumytnmgObJiag 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.AddNeighbours(System.Collections.Generic.IEnumerable&lt;TNode&gt;, MulticutInTrees.CountedDatastructures.Counter, bool)')

Add multiple [TNode](t8Z6Al1tuqJHeuK_KT0TBQ#MulticutInTrees_Graphs_AbstractNode_TNode__TNode 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.TNode')s as neighbours to this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;'). Uses [AddNeighbour(TNode, Counter, bool)](c2_LuwiUPE91vqLISjR6Gw 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.AddNeighbour(TNode, MulticutInTrees.CountedDatastructures.Counter, bool)') internally to add each neighbour individually.  

***
[Degree(Counter)](xCLxcZGVUtZvZQ0LYbtHTQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.Degree(MulticutInTrees.CountedDatastructures.Counter)')

Returns the number of neighbours of this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;').  

***
[HasNeighbour(TNode, Counter)](aKN+dMQZrBoZS8LSFChM9A 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.HasNeighbour(TNode, MulticutInTrees.CountedDatastructures.Counter)')

Checks whether the parameter [node](aKN+dMQZrBoZS8LSFChM9A#MulticutInTrees_Graphs_AbstractNode_TNode__HasNeighbour(TNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.HasNeighbour(TNode, MulticutInTrees.CountedDatastructures.Counter).node') is a neighbour of this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;').  

***
[Neighbours(Counter)](RWDZ6dGzuKHujs4gR50sTA 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.Neighbours(MulticutInTrees.CountedDatastructures.Counter)')

Returns the neighbours of this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;').  

***
[RemoveAllNeighbours(Counter, bool)](2UG00Au9jpq1DF27hgFGBg 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.RemoveAllNeighbours(MulticutInTrees.CountedDatastructures.Counter, bool)')

Removes all neighbours from this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;').  


<b>NOTE:</b> If this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;') is part of a graph, the graph does not see this new neighbour. Please use [MulticutInTrees.Graphs.AbstractGraph&lt;&gt;.RemoveAllEdgesOfNode(&lt;&gt;.CountedDatastructures.Counter)](https://docs.microsoft.com/en-us/dotnet/api/MulticutInTrees.Graphs.AbstractGraph-2.RemoveAllEdgesOfNode#MulticutInTrees_Graphs_AbstractGraph_2_RemoveAllEdgesOfNode__1,MulticutInTrees_CountedDatastructures_Counter_ 'MulticutInTrees.Graphs.AbstractGraph`2.RemoveAllEdgesOfNode(`1,MulticutInTrees.CountedDatastructures.Counter)') instead.  

***
[RemoveNeighbour(TNode, Counter, bool)](lVGmNVzL43BE0+mKEwnonw 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.RemoveNeighbour(TNode, MulticutInTrees.CountedDatastructures.Counter, bool)')

Removes a neighbour from this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;').  

***
[RemoveNeighbours(IEnumerable&lt;TNode&gt;, Counter, bool)](50UIEJ9e3FKpQt5PPHrpXA 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.RemoveNeighbours(System.Collections.Generic.IEnumerable&lt;TNode&gt;, MulticutInTrees.CountedDatastructures.Counter, bool)')

Removes multiple neighbours from this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;'). Uses [RemoveNeighbour(TNode, Counter, bool)](lVGmNVzL43BE0+mKEwnonw 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.RemoveNeighbour(TNode, MulticutInTrees.CountedDatastructures.Counter, bool)') internally to remove each neighbour individually.  

***
[ToString()](IrDvbZiH0e_Iigx1siupew 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.ToString()')

Returns a [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String') representation of this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;').  
<br />  
Looks like: "AbstractNode [ID]", where "[ID]" is the [MulticutInTrees.Graphs.AbstractNode&lt;&gt;.ID](https://docs.microsoft.com/en-us/dotnet/api/MulticutInTrees.Graphs.AbstractNode-1.ID 'MulticutInTrees.Graphs.AbstractNode`1.ID') of this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;').  
