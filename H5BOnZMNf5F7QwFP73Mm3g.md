#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Algorithms](W+3+AQO40Ib5vrxCFs2r9g 'MulticutInTrees.Algorithms')
## AlgorithmType Enum
The type of [Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm') to run in the current experiment.  
```csharp
public enum AlgorithmType

```
#### Fields
<a name='MulticutInTrees_Algorithms_AlgorithmType_BousquetKernelisation'></a>
`BousquetKernelisation` 6  
The kernelisation algorithm by Bousquet et al. that finds a kernel of size O(k^6).  
  
<a name='MulticutInTrees_Algorithms_AlgorithmType_BruteForce'></a>
`BruteForce` 3  
Brute force algorithm that checks all possible subsets of edges of a certain size.  
  
<a name='MulticutInTrees_Algorithms_AlgorithmType_ChenKernelisation'></a>
`ChenKernelisation` 7  
The kernelisation algorithm by Chen et al. that finds a kernel of size O(k^3).  
  
<a name='MulticutInTrees_Algorithms_AlgorithmType_GenerateInstances'></a>
`GenerateInstances` 1  
No algorithm, just generating instances.  
  
<a name='MulticutInTrees_Algorithms_AlgorithmType_GuoNiederMeierBranching'></a>
`GuoNiederMeierBranching` 4  
The branching algorithm by Guo and Niedermeier.  
  
<a name='MulticutInTrees_Algorithms_AlgorithmType_GuoNiedermeierKernelisation'></a>
`GuoNiedermeierKernelisation` 5  
The kernelisation algorithm by Guo and Niedermeier that finds a kernel of size O(k^{3k}).  
  
<a name='MulticutInTrees_Algorithms_AlgorithmType_GurobiMIPSolver'></a>
`GurobiMIPSolver` 2  
The MIP solver used to find the minimum possible solution size.  
  
<a name='MulticutInTrees_Algorithms_AlgorithmType_None'></a>
`None` 0  
Default value. Should not be used.  
  
