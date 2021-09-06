#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Utilities](cGBQAArElxQIFl2voZzO0A 'MulticutInTrees.Utilities')
## EdmondsMatching Class
Class that uses Edmond's Blossom algorithm to find a maximum matching in a graph.  
```csharp
public static class EdmondsMatching
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; EdmondsMatching  
### Methods

***
[FindMaximumMatching&lt;TGraph,TEdge,TNode&gt;(TGraph, Counter)](qFq+TAeqQn+olxyHVfh8Wg 'MulticutInTrees.Utilities.EdmondsMatching.FindMaximumMatching&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter)')

Finds a maximum matching in [graph](qFq+TAeqQn+olxyHVfh8Wg#MulticutInTrees_Utilities_EdmondsMatching_FindMaximumMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_graph 'MulticutInTrees.Utilities.EdmondsMatching.FindMaximumMatching&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).graph').  
<br /><b>NOTE:</b> This implementation is not bug-free. It only works on acyclic graphs (and mostly on general graphs, but no guarantees!).  

***
[HasMatchingOfSize&lt;TGraph,TEdge,TNode&gt;(TGraph, int, Counter)](PYB5ZG4q0gUJyQjBY1qMGQ 'MulticutInTrees.Utilities.EdmondsMatching.HasMatchingOfSize&lt;TGraph,TEdge,TNode&gt;(TGraph, int, MulticutInTrees.CountedDatastructures.Counter)')

Finds whether a matching of size at least [requiredSize](PYB5ZG4q0gUJyQjBY1qMGQ#MulticutInTrees_Utilities_EdmondsMatching_HasMatchingOfSize_TGraph_TEdge_TNode_(TGraph_int_MulticutInTrees_CountedDatastructures_Counter)_requiredSize 'MulticutInTrees.Utilities.EdmondsMatching.HasMatchingOfSize&lt;TGraph,TEdge,TNode&gt;(TGraph, int, MulticutInTrees.CountedDatastructures.Counter).requiredSize') exists in [graph](PYB5ZG4q0gUJyQjBY1qMGQ#MulticutInTrees_Utilities_EdmondsMatching_HasMatchingOfSize_TGraph_TEdge_TNode_(TGraph_int_MulticutInTrees_CountedDatastructures_Counter)_graph 'MulticutInTrees.Utilities.EdmondsMatching.HasMatchingOfSize&lt;TGraph,TEdge,TNode&gt;(TGraph, int, MulticutInTrees.CountedDatastructures.Counter).graph').  
<br /><b>NOTE:</b> This implementation is not bug-free. It only works on acyclic graphs (and mostly on general graphs, but no guarantees!).  
