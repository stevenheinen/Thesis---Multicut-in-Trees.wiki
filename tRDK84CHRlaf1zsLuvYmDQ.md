#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Algorithms](W+3+AQO40Ib5vrxCFs2r9g 'MulticutInTrees.Algorithms')
## BruteForceAlgorithm Class
Brute force algorithm that checks all subsets of a given size to find a solution.  
<br /><b>WARNING: THIS IS AN ACTUAL O^*(2^k) ALGORITHM, DO NOT USE ON LARGE INSTANCES!!!</b>
```csharp
public class BruteForceAlgorithm
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; BruteForceAlgorithm  
### Constructors

***
[BruteForceAlgorithm(MulticutInstance)](k8TAjJCiQtPF57eU1nFNuw 'MulticutInTrees.Algorithms.BruteForceAlgorithm.BruteForceAlgorithm(MulticutInTrees.MulticutProblem.MulticutInstance)')

Constructor for a [BruteForceAlgorithm](tRDK84CHRlaf1zsLuvYmDQ 'MulticutInTrees.Algorithms.BruteForceAlgorithm').  
<br /><b>WARNING: THIS IS AN ACTUAL O^*(2^k) ALGORITHM, DO NOT USE ON LARGE INSTANCES!!!</b>
### Properties

***
[Instance](zu5CfhWumEpMv6bih+zI2g 'MulticutInTrees.Algorithms.BruteForceAlgorithm.Instance')

The [MulticutInstance](_iPgU9fOGCFN42Q5_Sx3gg 'MulticutInTrees.MulticutProblem.MulticutInstance') this [Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm') runs on.  

***
[MockCounter](LuQ9bcMbfAJ8jHHDzv2OGg 'MulticutInTrees.Algorithms.BruteForceAlgorithm.MockCounter')

[Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') that can be used for operations that should not impact performance of this [Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm').  
            
### Methods

***
[Run()](5fhHsfsGjELMs+b4LfHcIg 'MulticutInTrees.Algorithms.BruteForceAlgorithm.Run()')

Tries to find a solution with size at most K by checking all subsets of size K.  
