#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Utilities](cGBQAArElxQIFl2voZzO0A 'MulticutInTrees.Utilities')
## Utils Class
Static class containing utility functions used throughout the entire program.  
```csharp
public static class Utils
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Utils  
### Methods

***
[AllSubsetsOfSize&lt;T&gt;(IEnumerable&lt;T&gt;, int)](QAytGfi2pxadXN8GTawzOA 'MulticutInTrees.Utilities.Utils.AllSubsetsOfSize&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, int)')

Find all subsets of size [subsetSize](QAytGfi2pxadXN8GTawzOA#MulticutInTrees_Utilities_Utils_AllSubsetsOfSize_T_(System_Collections_Generic_IEnumerable_T__int)_subsetSize 'MulticutInTrees.Utilities.Utils.AllSubsetsOfSize&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, int).subsetSize') in [list](QAytGfi2pxadXN8GTawzOA#MulticutInTrees_Utilities_Utils_AllSubsetsOfSize_T_(System_Collections_Generic_IEnumerable_T__int)_list 'MulticutInTrees.Utilities.Utils.AllSubsetsOfSize&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, int).list').  
<br />  
Source: [https://stackoverflow.com/questions/23974569/how-to-generate-all-subsets-of-a-given-size](https://stackoverflow.com/questions/23974569/how-to-generate-all-subsets-of-a-given-size 'https://stackoverflow.com/questions/23974569/how-to-generate-all-subsets-of-a-given-size')

***
[BinarySearchGetFirstTrue(int, int, Func&lt;int,bool&gt;)](6i1_5VzQBdIc4fckPDfynw 'MulticutInTrees.Utilities.Utils.BinarySearchGetFirstTrue(int, int, System.Func&lt;int,bool&gt;)')

Finds the smallest [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32') for which [function](6i1_5VzQBdIc4fckPDfynw#MulticutInTrees_Utilities_Utils_BinarySearchGetFirstTrue(int_int_System_Func_int_bool_)_function 'MulticutInTrees.Utilities.Utils.BinarySearchGetFirstTrue(int, int, System.Func&lt;int,bool&gt;).function') returns [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool').  

***
[BinarySearchGetLastTrue(int, int, Func&lt;int,bool&gt;)](3qxHecE4eX17IfhNlWq6bg 'MulticutInTrees.Utilities.Utils.BinarySearchGetLastTrue(int, int, System.Func&lt;int,bool&gt;)')

Finds the largest [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32') for which [function](3qxHecE4eX17IfhNlWq6bg#MulticutInTrees_Utilities_Utils_BinarySearchGetLastTrue(int_int_System_Func_int_bool_)_function 'MulticutInTrees.Utilities.Utils.BinarySearchGetLastTrue(int, int, System.Func&lt;int,bool&gt;).function') returns [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool').  

***
[CreateLengthHistogramTextFile(string, string, string)](_CQmISeAifVGH0cy09al_w 'MulticutInTrees.Utilities.Utils.CreateLengthHistogramTextFile(string, string, string)')

Create a number of text files with all path length distributions for each graph in [pathToInputDirectory](_CQmISeAifVGH0cy09al_w#MulticutInTrees_Utilities_Utils_CreateLengthHistogramTextFile(string_string_string)_pathToInputDirectory 'MulticutInTrees.Utilities.Utils.CreateLengthHistogramTextFile(string, string, string).pathToInputDirectory').  

***
[CreateRootedTreeFromGraph&lt;TGraph,TEdge,TNode&gt;(TGraph)](FA6P9WbbEZ0UxJRBVnouBw 'MulticutInTrees.Utilities.Utils.CreateRootedTreeFromGraph&lt;TGraph,TEdge,TNode&gt;(TGraph)')

Create a [RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree') from [graph](FA6P9WbbEZ0UxJRBVnouBw#MulticutInTrees_Utilities_Utils_CreateRootedTreeFromGraph_TGraph_TEdge_TNode_(TGraph)_graph 'MulticutInTrees.Utilities.Utils.CreateRootedTreeFromGraph&lt;TGraph,TEdge,TNode&gt;(TGraph).graph').  

***
[IsSubsetOf&lt;T&gt;(IEnumerable&lt;T&gt;, IEnumerable&lt;T&gt;)](6wGFFaz_XAsX9dx1BPWDBA 'MulticutInTrees.Utilities.Utils.IsSubsetOf&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Collections.Generic.IEnumerable&lt;T&gt;)')

Checks whether this [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1') is a subset of another [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1').  

***
[NodePathToEdgePath&lt;TNode&gt;(IEnumerable&lt;TNode&gt;)](7m6qcej4RYEJYAyEZ6KnUA 'MulticutInTrees.Utilities.Utils.NodePathToEdgePath&lt;TNode&gt;(System.Collections.Generic.IEnumerable&lt;TNode&gt;)')

Transforms an [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') with [TNode](7m6qcej4RYEJYAyEZ6KnUA#MulticutInTrees_Utilities_Utils_NodePathToEdgePath_TNode_(System_Collections_Generic_IEnumerable_TNode_)_TNode 'MulticutInTrees.Utilities.Utils.NodePathToEdgePath&lt;TNode&gt;(System.Collections.Generic.IEnumerable&lt;TNode&gt;).TNode')s representing a path to a [System.Collections.Generic.List&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1') with tuples of two [TNode](7m6qcej4RYEJYAyEZ6KnUA#MulticutInTrees_Utilities_Utils_NodePathToEdgePath_TNode_(System_Collections_Generic_IEnumerable_TNode_)_TNode 'MulticutInTrees.Utilities.Utils.NodePathToEdgePath&lt;TNode&gt;(System.Collections.Generic.IEnumerable&lt;TNode&gt;).TNode')s representing the edges on the path.  

***
[NullCheck&lt;T&gt;(T, string, string)](gI8Y1IANB6pQmjprEp+Wbg 'MulticutInTrees.Utilities.Utils.NullCheck&lt;T&gt;(T, string, string)')

Method that checks whether [parameter](gI8Y1IANB6pQmjprEp+Wbg#MulticutInTrees_Utilities_Utils_NullCheck_T_(T_string_string)_parameter 'MulticutInTrees.Utilities.Utils.NullCheck&lt;T&gt;(T, string, string).parameter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null'). Throws an [System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException') if it is.  

***
[OrderEdgeSmallToLarge&lt;TEdge,TNode&gt;(TEdge)](YKdpUzaKod1HmTZBELHeHw 'MulticutInTrees.Utilities.Utils.OrderEdgeSmallToLarge&lt;TEdge,TNode&gt;(TEdge)')

Orders a [TEdge](YKdpUzaKod1HmTZBELHeHw#MulticutInTrees_Utilities_Utils_OrderEdgeSmallToLarge_TEdge_TNode_(TEdge)_TEdge 'MulticutInTrees.Utilities.Utils.OrderEdgeSmallToLarge&lt;TEdge,TNode&gt;(TEdge).TEdge') in such a way that the [TNode](YKdpUzaKod1HmTZBELHeHw#MulticutInTrees_Utilities_Utils_OrderEdgeSmallToLarge_TEdge_TNode_(TEdge)_TNode 'MulticutInTrees.Utilities.Utils.OrderEdgeSmallToLarge&lt;TEdge,TNode&gt;(TEdge).TNode') with the smallest [MulticutInTrees.Graphs.AbstractNode&lt;&gt;.ID](https://docs.microsoft.com/en-us/dotnet/api/MulticutInTrees.Graphs.AbstractNode-1.ID 'MulticutInTrees.Graphs.AbstractNode`1.ID') is the first element of the resulting tuple.  

***
[PickRandom&lt;T&gt;(IEnumerable&lt;T&gt;, Random)](f16kpNftX7bUWOcGrJ_X4w 'MulticutInTrees.Utilities.Utils.PickRandom&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Random)')

Picks a random element from an [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')

***
[PickRandomWhere&lt;T&gt;(IEnumerable&lt;T&gt;, Func&lt;T,bool&gt;, Random)](IXfrM7gUzqSHykzEKcm+Xg 'MulticutInTrees.Utilities.Utils.PickRandomWhere&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Func&lt;T,bool&gt;, System.Random)')

Picks a random element from an [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') that fits a given condition.  

***
[Print&lt;T&gt;(IEnumerable&lt;T&gt;)](BO1ITjwD7ZvzW3CIWr2+nw 'MulticutInTrees.Utilities.Utils.Print&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;)')

Creates a [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String') from an [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') like Python does.  
<br />  
Looks like: "IEnumerable with {n} elements: [elem1, elem2, ..., elemn]" where n is a number, and elemi are elements of [list](BO1ITjwD7ZvzW3CIWr2+nw#MulticutInTrees_Utilities_Utils_Print_T_(System_Collections_Generic_IEnumerable_T_)_list 'MulticutInTrees.Utilities.Utils.Print&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;).list').  
