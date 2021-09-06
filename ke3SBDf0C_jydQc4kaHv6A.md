#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Utilities](cGBQAArElxQIFl2voZzO0A 'MulticutInTrees.Utilities')
## MaximumMultiCommodityFlowInTrees Class
Class that can compute the maximum multi-commodity flow in a tree. Based on a method in a paper by Garg et al.  
<br />  
Source: [https://link.springer.com/article/10.1007/BF02523685](https://link.springer.com/article/10.1007/BF02523685 'https://link.springer.com/article/10.1007/BF02523685')
```csharp
public static class MaximumMultiCommodityFlowInTrees
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; MaximumMultiCommodityFlowInTrees  
### Fields

***
[MockCounter](in8c8jvC6lMZqDK535+p8g 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.MockCounter')

The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') that can be used for operations that should not impact the performance of this algorithm.  
### Methods

***
[ChangeEndpointOfCommodity&lt;TNode&gt;(Commodity&lt;TNode&gt;, TNode, TNode)](BDa7kFLN80nFOq768a95_A 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.ChangeEndpointOfCommodity&lt;TNode&gt;(MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;, TNode, TNode)')

Change the endpoint of a strictly advantageous commodity.  

***
[DetermineTakenNodes&lt;TNode&gt;(HashSet&lt;TNode&gt;, HashSet&lt;Commodity&lt;TNode&gt;&gt;)](DQUTJZK5fdqx9ExP1KiMPQ 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.DetermineTakenNodes&lt;TNode&gt;(System.Collections.Generic.HashSet&lt;TNode&gt;, System.Collections.Generic.HashSet&lt;MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;&gt;)')

Determines all [TNode](DQUTJZK5fdqx9ExP1KiMPQ#MulticutInTrees_Utilities_MaximumMultiCommodityFlowInTrees_DetermineTakenNodes_TNode_(System_Collections_Generic_HashSet_TNode__System_Collections_Generic_HashSet_MulticutInTrees_Utilities_MaximumMultiCommodityFlowInTrees_Commodity_TNode__)_TNode 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.DetermineTakenNodes&lt;TNode&gt;(System.Collections.Generic.HashSet&lt;TNode&gt;, System.Collections.Generic.HashSet&lt;MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;&gt;).TNode')s that are already claimed after [Commodity&lt;TNode&gt;](jexw8+GaFUmrvhqNkTvF4g 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;')s of length-1 have been chosen.  

***
[DownwardPass(CountedList&lt;RootedTreeNode&gt;, CountedList&lt;Commodity&lt;RootedTreeNode&gt;&gt;, PerformanceMeasurements)](Vpr5k_QMYPKfyS4DPkTNSA 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.DownwardPass(MulticutInTrees.CountedDatastructures.CountedList&lt;MulticutInTrees.Graphs.RootedTreeNode&gt;, MulticutInTrees.CountedDatastructures.CountedList&lt;MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;MulticutInTrees.Graphs.RootedTreeNode&gt;&gt;, MulticutInTrees.MulticutProblem.PerformanceMeasurements)')

Downward pass of the algorithm. Picks all [Commodity&lt;TNode&gt;](jexw8+GaFUmrvhqNkTvF4g 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;')s per edge.  

***
[UpwardPass(CountedList&lt;RootedTreeNode&gt;, CountedList&lt;Commodity&lt;RootedTreeNode&gt;&gt;, PerformanceMeasurements)](h2+iq2XAghbfGKIP8SNBjg 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.UpwardPass(MulticutInTrees.CountedDatastructures.CountedList&lt;MulticutInTrees.Graphs.RootedTreeNode&gt;, MulticutInTrees.CountedDatastructures.CountedList&lt;MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;MulticutInTrees.Graphs.RootedTreeNode&gt;&gt;, MulticutInTrees.MulticutProblem.PerformanceMeasurements)')

Upward pass of the algorithm. Determines all strictly advantageous commodities.  
### Classes

***
[MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;](jexw8+GaFUmrvhqNkTvF4g 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;')

Representation of a single source-sink pair in the instance.  
