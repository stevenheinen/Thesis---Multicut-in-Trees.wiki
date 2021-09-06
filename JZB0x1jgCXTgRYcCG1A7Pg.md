#### [MulticutInTrees](home 'home')
### [MulticutInTrees.MulticutProblem](799Lf8pdYfCX5SUBMp3Kew 'MulticutInTrees.MulticutProblem')
## DemandPair Class
Class that represents a demand pair in the input.  
```csharp
public class DemandPair
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; DemandPair  
### Constructors

***
[DemandPair(uint, Node, Node, AbstractGraph&lt;Edge&lt;Node&gt;,Node&gt;)](SIb1UdxPTEub7nqJq+xyRw 'MulticutInTrees.MulticutProblem.DemandPair.DemandPair(uint, MulticutInTrees.Graphs.Node, MulticutInTrees.Graphs.Node, MulticutInTrees.Graphs.AbstractGraph&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;,MulticutInTrees.Graphs.Node&gt;)')

Constructor for a [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').  
### Properties

***
[ID](xQJrFnARs3ySG7QCErrE4Q 'MulticutInTrees.MulticutProblem.DemandPair.ID')

The unique identifier of this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').  

***
[MockCounter](ex01BcVzGylBKjU39G55Tg 'MulticutInTrees.MulticutProblem.DemandPair.MockCounter')

[Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') that can be used for modifications that should not impact the performance of an [Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm') or [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule').  
            

***
[Node1](Ks4xwK4eOi3hswP4++DjfQ 'MulticutInTrees.MulticutProblem.DemandPair.Node1')

The first endpoint of this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').  

***
[Node2](SroZFItQFlDa8zWfXooQig 'MulticutInTrees.MulticutProblem.DemandPair.Node2')

The second endpoint of this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').  

***
[Path](ZdACRyXovrlzAPSBqmYHbQ 'MulticutInTrees.MulticutProblem.DemandPair.Path')

The [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') containing the edges on the demand path of this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').  
### Methods

***
[ChangeEndpoint(Node, Node, Counter)](GckmaxbGNEXCto7QvbhJrQ 'MulticutInTrees.MulticutProblem.DemandPair.ChangeEndpoint(MulticutInTrees.Graphs.Node, MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.Counter)')

Executed when one of the endpoints of this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') changes.  
<br /><b>NOTE:</b> A demand path can only be shortened. [newEndpoint](GckmaxbGNEXCto7QvbhJrQ#MulticutInTrees_MulticutProblem_DemandPair_ChangeEndpoint(MulticutInTrees_Graphs_Node_MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_Counter)_newEndpoint 'MulticutInTrees.MulticutProblem.DemandPair.ChangeEndpoint(MulticutInTrees.Graphs.Node, MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.Counter).newEndpoint') should already be on the path between [Node1](Ks4xwK4eOi3hswP4++DjfQ 'MulticutInTrees.MulticutProblem.DemandPair.Node1') and [Node2](SroZFItQFlDa8zWfXooQig 'MulticutInTrees.MulticutProblem.DemandPair.Node2').  

***
[EdgeBeforeAndAfter(Edge&lt;Node&gt;, Counter)](3cFe4zTJAOkhVvCsEbDmng 'MulticutInTrees.MulticutProblem.DemandPair.EdgeBeforeAndAfter(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.CountedDatastructures.Counter)')

Returns the edge before and after [edge](3cFe4zTJAOkhVvCsEbDmng#MulticutInTrees_MulticutProblem_DemandPair_EdgeBeforeAndAfter(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_CountedDatastructures_Counter)_edge 'MulticutInTrees.MulticutProblem.DemandPair.EdgeBeforeAndAfter(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.CountedDatastructures.Counter).edge') on the path of this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').  

***
[EdgeBeforeAndAfter(Node, Counter)](kIy+Y5KaC_sHRJehf7BwaA 'MulticutInTrees.MulticutProblem.DemandPair.EdgeBeforeAndAfter(MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.Counter)')

Returns both edges connected to [node](kIy+Y5KaC_sHRJehf7BwaA#MulticutInTrees_MulticutProblem_DemandPair_EdgeBeforeAndAfter(MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.MulticutProblem.DemandPair.EdgeBeforeAndAfter(MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.Counter).node') on the path of this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').  

***
[EdgeIsPartOfPath(Edge&lt;Node&gt;, Counter)](bK5z56pgX0QpWZtW9NVRmA 'MulticutInTrees.MulticutProblem.DemandPair.EdgeIsPartOfPath(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.CountedDatastructures.Counter)')

Checks whether [edge](bK5z56pgX0QpWZtW9NVRmA#MulticutInTrees_MulticutProblem_DemandPair_EdgeIsPartOfPath(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_CountedDatastructures_Counter)_edge 'MulticutInTrees.MulticutProblem.DemandPair.EdgeIsPartOfPath(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.CountedDatastructures.Counter).edge') is on the path between the endpoints of this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').  

***
[EdgesOnDemandPath(Counter)](6Xjjtlr3Ua5CrVExxQOzeQ 'MulticutInTrees.MulticutProblem.DemandPair.EdgesOnDemandPath(MulticutInTrees.CountedDatastructures.Counter)')

The publically visible [CountedEnumerable&lt;T&gt;](_MC45ZAEDjFaBQfPmR_07w 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;') of [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;') that represent the edges on the path between the endpoints of this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').  

***
[LengthOfPath(Counter)](XYqFedCf596tkvllLWkAvA 'MulticutInTrees.MulticutProblem.DemandPair.LengthOfPath(MulticutInTrees.CountedDatastructures.Counter)')

Returns the number of edges on the path between the endpoints of this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').  

***
[NodeIsPartOfPath(Node, Counter)](4w5yks0gCRb+UOcd7QnAbA 'MulticutInTrees.MulticutProblem.DemandPair.NodeIsPartOfPath(MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.Counter)')

Checks whether [node](4w5yks0gCRb+UOcd7QnAbA#MulticutInTrees_MulticutProblem_DemandPair_NodeIsPartOfPath(MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.MulticutProblem.DemandPair.NodeIsPartOfPath(MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.Counter).node') is on the path between the endpoints of this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').  

***
[OnEdgeContracted(Edge&lt;Node&gt;, Node, Counter)](xUCCOL9JDATqblYKPJsKiA 'MulticutInTrees.MulticutProblem.DemandPair.OnEdgeContracted(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.Counter)')

Update this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') when an edge on it was contracted.  

***
[ToString()](S85gAlfNPkK_Fh6cc8GAoQ 'MulticutInTrees.MulticutProblem.DemandPair.ToString()')

Returns the [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String') representation of this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').  

***
[UpdateEdgesOnPathAfterEdgeContraction(Edge&lt;Node&gt;, Counter)](TOoYljYonKlmuPhHsLLV+A 'MulticutInTrees.MulticutProblem.DemandPair.UpdateEdgesOnPathAfterEdgeContraction(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.CountedDatastructures.Counter)')

Update the edges on the path of this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') after an edge was contracted.  

***
[UpdateEndpointsAfterEdgeContraction(Edge&lt;Node&gt;, Node)](KeXcxt1cjHqB75iGoHx7UA 'MulticutInTrees.MulticutProblem.DemandPair.UpdateEndpointsAfterEdgeContraction(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.Graphs.Node)')

Update [Node1](Ks4xwK4eOi3hswP4++DjfQ 'MulticutInTrees.MulticutProblem.DemandPair.Node1') and [Node2](SroZFItQFlDa8zWfXooQig 'MulticutInTrees.MulticutProblem.DemandPair.Node2') after an edge was contracted.  
