#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration').[InstanceReaderWriter](ZQvoJkpJjJ9b0kOXD81uxg 'MulticutInTrees.InstanceGeneration.InstanceReaderWriter')
## InstanceReaderWriter.ReadDemandPairs(string, StreamReader, int) Method
Read the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s from the instance file.  
```csharp
private static System.Collections.Generic.List<(int,int)> ReadDemandPairs(ref string line, System.IO.StreamReader sr, int numberOfDPs);
```
#### Parameters
<a name='MulticutInTrees_InstanceGeneration_InstanceReaderWriter_ReadDemandPairs(string_System_IO_StreamReader_int)_line'></a>
`line` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
A single line in the file.
  
<a name='MulticutInTrees_InstanceGeneration_InstanceReaderWriter_ReadDemandPairs(string_System_IO_StreamReader_int)_sr'></a>
`sr` [System.IO.StreamReader](https://docs.microsoft.com/en-us/dotnet/api/System.IO.StreamReader 'System.IO.StreamReader')  
The [System.IO.StreamReader](https://docs.microsoft.com/en-us/dotnet/api/System.IO.StreamReader 'System.IO.StreamReader') we use.
  
<a name='MulticutInTrees_InstanceGeneration_InstanceReaderWriter_ReadDemandPairs(string_System_IO_StreamReader_int)_numberOfDPs'></a>
`numberOfDPs` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The number of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the instance.
  
#### Returns
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
A [System.Collections.Generic.List&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1') with tuples of two [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')s that are the IDs of the endpoints of a [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').
