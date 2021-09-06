#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Utilities](cGBQAArElxQIFl2voZzO0A 'MulticutInTrees.Utilities').[DFS](0WKtN8tfrQA21GgdWdH6Nw 'MulticutInTrees.Utilities.DFS')
## DFS.DetermineCaterpillarComponents&lt;TNode&gt;(IEnumerable&lt;TNode&gt;, Counter) Method
Computes the different caterpillar components in a set of nodes.  
```csharp
public static System.Collections.Generic.Dictionary<TNode,int> DetermineCaterpillarComponents<TNode>(System.Collections.Generic.IEnumerable<TNode> nodes, MulticutInTrees.CountedDatastructures.Counter treeCounter)
    where TNode : MulticutInTrees.Graphs.AbstractNode<TNode>;
```
#### Type parameters
<a name='MulticutInTrees_Utilities_DFS_DetermineCaterpillarComponents_TNode_(System_Collections_Generic_IEnumerable_TNode__MulticutInTrees_CountedDatastructures_Counter)_TNode'></a>
`TNode`  
The type of nodes used.
  
#### Parameters
<a name='MulticutInTrees_Utilities_DFS_DetermineCaterpillarComponents_TNode_(System_Collections_Generic_IEnumerable_TNode__MulticutInTrees_CountedDatastructures_Counter)_nodes'></a>
`nodes` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[TNode](9ODqODIK5mYZ_WsTqg8L8w#MulticutInTrees_Utilities_DFS_DetermineCaterpillarComponents_TNode_(System_Collections_Generic_IEnumerable_TNode__MulticutInTrees_CountedDatastructures_Counter)_TNode 'MulticutInTrees.Utilities.DFS.DetermineCaterpillarComponents&lt;TNode&gt;(System.Collections.Generic.IEnumerable&lt;TNode&gt;, MulticutInTrees.CountedDatastructures.Counter).TNode')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') of nodes for which we want to compute the caterpillar components.
  
<a name='MulticutInTrees_Utilities_DFS_DetermineCaterpillarComponents_TNode_(System_Collections_Generic_IEnumerable_TNode__MulticutInTrees_CountedDatastructures_Counter)_treeCounter'></a>
`treeCounter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') for tree operations.
  
#### Returns
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[TNode](9ODqODIK5mYZ_WsTqg8L8w#MulticutInTrees_Utilities_DFS_DetermineCaterpillarComponents_TNode_(System_Collections_Generic_IEnumerable_TNode__MulticutInTrees_CountedDatastructures_Counter)_TNode 'MulticutInTrees.Utilities.DFS.DetermineCaterpillarComponents&lt;TNode&gt;(System.Collections.Generic.IEnumerable&lt;TNode&gt;, MulticutInTrees.CountedDatastructures.Counter).TNode')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')  
A [System.Collections.Generic.Dictionary&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2') from [TNode](9ODqODIK5mYZ_WsTqg8L8w#MulticutInTrees_Utilities_DFS_DetermineCaterpillarComponents_TNode_(System_Collections_Generic_IEnumerable_TNode__MulticutInTrees_CountedDatastructures_Counter)_TNode 'MulticutInTrees.Utilities.DFS.DetermineCaterpillarComponents&lt;TNode&gt;(System.Collections.Generic.IEnumerable&lt;TNode&gt;, MulticutInTrees.CountedDatastructures.Counter).TNode') to an identifier of the caterpillar component this [TNode](9ODqODIK5mYZ_WsTqg8L8w#MulticutInTrees_Utilities_DFS_DetermineCaterpillarComponents_TNode_(System_Collections_Generic_IEnumerable_TNode__MulticutInTrees_CountedDatastructures_Counter)_TNode 'MulticutInTrees.Utilities.DFS.DetermineCaterpillarComponents&lt;TNode&gt;(System.Collections.Generic.IEnumerable&lt;TNode&gt;, MulticutInTrees.CountedDatastructures.Counter).TNode') is in, or -1 if it is not part of a caterpillar component.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [nodes](9ODqODIK5mYZ_WsTqg8L8w#MulticutInTrees_Utilities_DFS_DetermineCaterpillarComponents_TNode_(System_Collections_Generic_IEnumerable_TNode__MulticutInTrees_CountedDatastructures_Counter)_nodes 'MulticutInTrees.Utilities.DFS.DetermineCaterpillarComponents&lt;TNode&gt;(System.Collections.Generic.IEnumerable&lt;TNode&gt;, MulticutInTrees.CountedDatastructures.Counter).nodes') or [treeCounter](9ODqODIK5mYZ_WsTqg8L8w#MulticutInTrees_Utilities_DFS_DetermineCaterpillarComponents_TNode_(System_Collections_Generic_IEnumerable_TNode__MulticutInTrees_CountedDatastructures_Counter)_treeCounter 'MulticutInTrees.Utilities.DFS.DetermineCaterpillarComponents&lt;TNode&gt;(System.Collections.Generic.IEnumerable&lt;TNode&gt;, MulticutInTrees.CountedDatastructures.Counter).treeCounter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
