#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Algorithms](W+3+AQO40Ib5vrxCFs2r9g 'MulticutInTrees.Algorithms')
## ChenKernelisation Class
Implementation of the kernelisation algorithm by Chen et al.  
<br />  
Source: [https://doi.org/10.1016/j.jcss.2012.03.001](https://doi.org/10.1016/j.jcss.2012.03.001 'https://doi.org/10.1016/j.jcss.2012.03.001')
```csharp
public class ChenKernelisation : MulticutInTrees.Algorithms.Algorithm
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm') &#129106; ChenKernelisation  
### Constructors

***
[ChenKernelisation(MulticutInstance, AlgorithmType)](Ijcef0W91c5598GKN9s9AQ 'MulticutInTrees.Algorithms.ChenKernelisation.ChenKernelisation(MulticutInTrees.MulticutProblem.MulticutInstance, MulticutInTrees.Algorithms.AlgorithmType)')

Constructor for [GuoNiedermeierKernelisation](yzlOEm8DWLtprXZQmJELgQ 'MulticutInTrees.Algorithms.GuoNiedermeierKernelisation') with an overwritten [AlgorithmType](H5BOnZMNf5F7QwFP73Mm3g 'MulticutInTrees.Algorithms.AlgorithmType') for subclasses of this algorithm.  

***
[ChenKernelisation(MulticutInstance)](YSDUUCMyBPYJAYHgIqS4AQ 'MulticutInTrees.Algorithms.ChenKernelisation.ChenKernelisation(MulticutInTrees.MulticutProblem.MulticutInstance)')

Constructor for [GuoNiedermeierKernelisation](yzlOEm8DWLtprXZQmJELgQ 'MulticutInTrees.Algorithms.GuoNiedermeierKernelisation').  
### Methods

***
[CreateReductionRules()](GVhvP3vP+tL8nZ7SJ0VhEw 'MulticutInTrees.Algorithms.ChenKernelisation.CreateReductionRules()')

Fills [ReductionRules](3xRVrI8jMxxoWjZg1dIY+A 'MulticutInTrees.Algorithms.Algorithm.ReductionRules') with the [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule')s used by this algorithm.  
