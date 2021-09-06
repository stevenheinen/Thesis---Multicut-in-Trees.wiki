#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs')
## RootedTreeNode Class
Implementation of a node in a tree.  
```csharp
public class RootedTreeNode : MulticutInTrees.Graphs.AbstractNode<MulticutInTrees.Graphs.RootedTreeNode>
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MulticutInTrees.Graphs.AbstractNode&lt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;')[RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode')[&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;') &#129106; RootedTreeNode  
### Constructors

***
[RootedTreeNode(uint)](yme_IubuPhx6XxPHQdZA1w 'MulticutInTrees.Graphs.RootedTreeNode.RootedTreeNode(uint)')

Constructor for a [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode').  


<b>Note:</b> Use this constructor when using this [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode') in combination with an [RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree').  
### Properties

***
[InternalChildren](Z2MISLw3wm5WwVlKDlg2rQ 'MulticutInTrees.Graphs.RootedTreeNode.InternalChildren')

The [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') with children of this [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode').  

***
[Parent](F4ZffY0GLWFzaPz+evuWqQ 'MulticutInTrees.Graphs.RootedTreeNode.Parent')

The internal representation for the parent of this [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode').  
### Methods

***
[AddNeighbour(RootedTreeNode, Counter, bool)](MHG5BEwQpw_lmuxP0im2Cw 'MulticutInTrees.Graphs.RootedTreeNode.AddNeighbour(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter, bool)')

Adds [neighbour](MHG5BEwQpw_lmuxP0im2Cw#MulticutInTrees_Graphs_RootedTreeNode_AddNeighbour(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter_bool)_neighbour 'MulticutInTrees.Graphs.RootedTreeNode.AddNeighbour(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter, bool).neighbour') as neighbour to this [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode').  

***
[Children(Counter)](y4dpo+fo36B29wGZEy15Lw 'MulticutInTrees.Graphs.RootedTreeNode.Children(MulticutInTrees.CountedDatastructures.Counter)')

The [CountedEnumerable&lt;T&gt;](_MC45ZAEDjFaBQfPmR_07w 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;') with children of this [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode').  

***
[FindAllAncestors()](EuTayHTTB_qd8r_e5ZB6yg 'MulticutInTrees.Graphs.RootedTreeNode.FindAllAncestors()')

Finds all ancestors for this [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode'). Includes this [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode') itself.  

***
[IsRoot(Counter)](A4T5LeHzjutGMKoJvhZTIg 'MulticutInTrees.Graphs.RootedTreeNode.IsRoot(MulticutInTrees.CountedDatastructures.Counter)')

Checks whether this [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode') is the root of the [RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree') it is in.  
<br />  
It checks whether the parent of this [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').  

***
[NumberOfChildren(Counter)](7vn1zsgDigXrgwg6QhkYcw 'MulticutInTrees.Graphs.RootedTreeNode.NumberOfChildren(MulticutInTrees.CountedDatastructures.Counter)')

The number of children this [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode') has.  

***
[RemoveNeighbour(RootedTreeNode, Counter, bool)](dS1G8teP8pQ43eEYiZNttw 'MulticutInTrees.Graphs.RootedTreeNode.RemoveNeighbour(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter, bool)')

Remove a [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode') from the neighbours of this [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode').  

***
[SetParent(RootedTreeNode, Counter)](wpoV++S7UQNKOkBBTW++Ig 'MulticutInTrees.Graphs.RootedTreeNode.SetParent(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter)')

Set the parent of this [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode') to [newParent](wpoV++S7UQNKOkBBTW++Ig#MulticutInTrees_Graphs_RootedTreeNode_SetParent(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter)_newParent 'MulticutInTrees.Graphs.RootedTreeNode.SetParent(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter).newParent').  

***
[ToString()](6S0fvuRtDsrSLE3Z2K+esg 'MulticutInTrees.Graphs.RootedTreeNode.ToString()')

Returns a [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String') representation of this [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode').  
<br />  
Looks like: "RootedTreeNode [ID]", where "[ID]" is the [MulticutInTrees.Graphs.AbstractNode&lt;&gt;.ID](https://docs.microsoft.com/en-us/dotnet/api/MulticutInTrees.Graphs.AbstractNode-1.ID 'MulticutInTrees.Graphs.AbstractNode`1.ID') of this [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode').  
