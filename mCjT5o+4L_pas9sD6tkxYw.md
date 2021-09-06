#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs').[RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree')
## RootedTree.FindRoot(Counter) Method
Get the root with information from [Nodes(Counter)](5Ttx+oIUnUK9JQT_ooLxRg 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.Nodes(MulticutInTrees.CountedDatastructures.Counter)').  
```csharp
protected MulticutInTrees.Graphs.RootedTreeNode FindRoot(MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_Graphs_RootedTree_FindRoot(MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') to be used for this operation.
  
#### Returns
[RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode')  
The first occurance of an [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode') in [Nodes(Counter)](5Ttx+oIUnUK9JQT_ooLxRg 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.Nodes(MulticutInTrees.CountedDatastructures.Counter)') that is a root.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [counter](mCjT5o+4L_pas9sD6tkxYw#MulticutInTrees_Graphs_RootedTree_FindRoot(MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.Graphs.RootedTree.FindRoot(MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[NoRootException](B8ztgBJEv1tJld6f_vcLmQ 'MulticutInTrees.Exceptions.NoRootException')  
Thrown when there is no root in [Nodes(Counter)](5Ttx+oIUnUK9JQT_ooLxRg 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.Nodes(MulticutInTrees.CountedDatastructures.Counter)').
[MultipleRootsException](uA4_qducZXqN2c2gQxvpHA 'MulticutInTrees.Exceptions.MultipleRootsException')  
Thrown when there are multiple roots in [Nodes(Counter)](5Ttx+oIUnUK9JQT_ooLxRg 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.Nodes(MulticutInTrees.CountedDatastructures.Counter)').
