#### [MulticutInTrees](home 'home')
## MulticutInTrees.Algorithms Namespace
This part of the project contains all used algorithms to solve Multicut in Trees.  
### Classes

***
[Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm')

Abstract class for an algorithm that solves the Multicut in Trees problem.  

***
[BousquetKernelisation](TNr+oO5YA0y5hgRjp9fKLQ 'MulticutInTrees.Algorithms.BousquetKernelisation')

Implementation of the FPT algorithm by Bousquet et al.  
<br />  
Source: [https://arxiv.org/abs/0902.1047](https://arxiv.org/abs/0902.1047 'https://arxiv.org/abs/0902.1047')

***
[BruteForceAlgorithm](tRDK84CHRlaf1zsLuvYmDQ 'MulticutInTrees.Algorithms.BruteForceAlgorithm')

Brute force algorithm that checks all subsets of a given size to find a solution.  
<br /><b>WARNING: THIS IS AN ACTUAL O^*(2^k) ALGORITHM, DO NOT USE ON LARGE INSTANCES!!!</b>

***
[ChenKernelisation](DvmmHWnFCkR4UMzyp2NyjA 'MulticutInTrees.Algorithms.ChenKernelisation')

Implementation of the kernelisation algorithm by Chen et al.  
<br />  
Source: [https://doi.org/10.1016/j.jcss.2012.03.001](https://doi.org/10.1016/j.jcss.2012.03.001 'https://doi.org/10.1016/j.jcss.2012.03.001')

***
[GuoNiedermeierBranching](dTuxIeMs_0PJA5Kqa9syqw 'MulticutInTrees.Algorithms.GuoNiedermeierBranching')

Implementation of the branching algorithm by Guo and Niedermeier to solve Multicut in Trees.  
<br />  
Source: [https://doi.org/10.1002/net.20081](https://doi.org/10.1002/net.20081 'https://doi.org/10.1002/net.20081')

***
[GuoNiedermeierKernelisation](yzlOEm8DWLtprXZQmJELgQ 'MulticutInTrees.Algorithms.GuoNiedermeierKernelisation')

Implementation of the kernelisation algorithm by Guo and Niedermeier.  
<br />  
Source: [https://doi.org/10.1002/net.20081](https://doi.org/10.1002/net.20081 'https://doi.org/10.1002/net.20081')

***
[GurobiMIPAlgorithm](qJMjQ784yBVgScW8992GKQ 'MulticutInTrees.Algorithms.GurobiMIPAlgorithm')

Algorithm that uses the Gurobi MIP solver to find the minimum possible solution size for an instance.  
### Enums

***
[AlgorithmType](H5BOnZMNf5F7QwFP73Mm3g 'MulticutInTrees.Algorithms.AlgorithmType')

The type of [Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm') to run in the current experiment.  
