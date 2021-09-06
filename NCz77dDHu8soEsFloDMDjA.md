#### [MulticutInTrees](home 'home')
## MulticutInTrees.Exceptions Namespace
This namespace contains custom exceptions used throughout the project.  
### Classes

***
[AddNeighbourToSelfException](K58f6Sh6Sm7uqKMN_Jn92w 'MulticutInTrees.Exceptions.AddNeighbourToSelfException')

Represents an error for when a node tries to add itself as neighbour. Subclass of [System.Exception](https://docs.microsoft.com/en-us/dotnet/api/System.Exception 'System.Exception').  

***
[AddParentAsChildException](tVEabbyYR+vrYJKGVgTjjw 'MulticutInTrees.Exceptions.AddParentAsChildException')

Represents an error for when a node tries to add its parent as child. Subclass of [System.Exception](https://docs.microsoft.com/en-us/dotnet/api/System.Exception 'System.Exception').  

***
[AlreadyANeighbourException](yHvsdEaZ30lrncO1VI7qUg 'MulticutInTrees.Exceptions.AlreadyANeighbourException')

Represents an error for when a node tries to add a node that is already one of its neighbours. Subclass of [System.Exception](https://docs.microsoft.com/en-us/dotnet/api/System.Exception 'System.Exception').  

***
[AlreadyInGraphException](+xbSgcXSxhpNfPSj7m0y0w 'MulticutInTrees.Exceptions.AlreadyInGraphException')

Represents an error for when a node or edge that is in a graph is added to the same graph again. Subclass of [System.Exception](https://docs.microsoft.com/en-us/dotnet/api/System.Exception 'System.Exception').  

***
[AlreadyPresentException](MF7ElYc74GQXKn_TF4CdYA 'MulticutInTrees.Exceptions.AlreadyPresentException')

[System.Exception](https://docs.microsoft.com/en-us/dotnet/api/System.Exception 'System.Exception') for when an element is present in a data structure that does not allow duplicates, and it is added again.  
            

***
[BadFileFormatException](bjZznvFRgXZW7etcLv3t5Q 'MulticutInTrees.Exceptions.BadFileFormatException')

[System.Exception](https://docs.microsoft.com/en-us/dotnet/api/System.Exception 'System.Exception') that gets thrown when a line in a file that is being read is not in the expected format.  
            

***
[IncompatibleTypesException](FrIp3xfN_jzdB+RopBKuLg 'MulticutInTrees.Exceptions.IncompatibleTypesException')

Represents an error for when two objects of different types are compared. Subclass of [System.Exception](https://docs.microsoft.com/en-us/dotnet/api/System.Exception 'System.Exception').  

***
[InvalidEdgeException](LALBHzaCnkGAc1gbU0RU0A 'MulticutInTrees.Exceptions.InvalidEdgeException')

Represents an error for when an invalid edge is detected. Subclass of [System.Exception](https://docs.microsoft.com/en-us/dotnet/api/System.Exception 'System.Exception').  

***
[MultipleRootsException](uA4_qducZXqN2c2gQxvpHA 'MulticutInTrees.Exceptions.MultipleRootsException')

Represents an error for when there are or will be multiple roots in a tree. Subclass of [System.Exception](https://docs.microsoft.com/en-us/dotnet/api/System.Exception 'System.Exception').  

***
[NoRootException](B8ztgBJEv1tJld6f_vcLmQ 'MulticutInTrees.Exceptions.NoRootException')

Represents an error for when a tree does not have a root. Subclass of [System.Exception](https://docs.microsoft.com/en-us/dotnet/api/System.Exception 'System.Exception').  

***
[NotANeighbourException](XeC4CcS4+8AsvXRkDhbIMA 'MulticutInTrees.Exceptions.NotANeighbourException')

Represents an error for when a node tries to remove a node that is not its neighbour. Subclass of [System.Exception](https://docs.microsoft.com/en-us/dotnet/api/System.Exception 'System.Exception').  

***
[NotInGraphException](4T83sH6GHFBrF7I61xGrBA 'MulticutInTrees.Exceptions.NotInGraphException')

Represents an error for when a node or edge is used as though it were in a graph while it is not in that graph. Subclass of [System.Exception](https://docs.microsoft.com/en-us/dotnet/api/System.Exception 'System.Exception').  

***
[NotOnDemandPathException](KoDq7Ia5ZMNVRZk3tHVKdg 'MulticutInTrees.Exceptions.NotOnDemandPathException')

Exception that occurs when a node or edge is used as if it were on the path of a [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') while it is not on that path.  

***
[ZeroLengthDemandPathException](68pQfEHfKRVMLdaT+nYsuA 'MulticutInTrees.Exceptions.ZeroLengthDemandPathException')

Exception that occurs when a [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') has length 0.  
