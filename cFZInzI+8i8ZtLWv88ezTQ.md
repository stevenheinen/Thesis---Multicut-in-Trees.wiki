#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Experiments](RD+hxX7G0NqQKpLWA5y8Eg 'MulticutInTrees.Experiments').[ExperimentOutputWriter](8FRcAVko3fJJr2bYjeqhEQ 'MulticutInTrees.Experiments.ExperimentOutputWriter')
## ExperimentOutputWriter.WriteOutput(IEnumerable&lt;ExperimentOutput&gt;, string) Method
Create a CSV file with all the [ExperimentOutput](OthJ77IH08WnV3op+MtyYw 'MulticutInTrees.Experiments.ExperimentOutput')s in [list](cFZInzI+8i8ZtLWv88ezTQ#MulticutInTrees_Experiments_ExperimentOutputWriter_WriteOutput(System_Collections_Generic_IEnumerable_MulticutInTrees_Experiments_ExperimentOutput__string)_list 'MulticutInTrees.Experiments.ExperimentOutputWriter.WriteOutput(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Experiments.ExperimentOutput&gt;, string).list') in the [outputDirectory](cFZInzI+8i8ZtLWv88ezTQ#MulticutInTrees_Experiments_ExperimentOutputWriter_WriteOutput(System_Collections_Generic_IEnumerable_MulticutInTrees_Experiments_ExperimentOutput__string)_outputDirectory 'MulticutInTrees.Experiments.ExperimentOutputWriter.WriteOutput(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Experiments.ExperimentOutput&gt;, string).outputDirectory') directory. The file includes the current date and time in its name.  
```csharp
internal static void WriteOutput(this System.Collections.Generic.IEnumerable<MulticutInTrees.Experiments.ExperimentOutput> list, string outputDirectory);
```
#### Parameters
<a name='MulticutInTrees_Experiments_ExperimentOutputWriter_WriteOutput(System_Collections_Generic_IEnumerable_MulticutInTrees_Experiments_ExperimentOutput__string)_list'></a>
`list` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[ExperimentOutput](OthJ77IH08WnV3op+MtyYw 'MulticutInTrees.Experiments.ExperimentOutput')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') of [ExperimentOutput](OthJ77IH08WnV3op+MtyYw 'MulticutInTrees.Experiments.ExperimentOutput')s to write to the CSV file.
  
<a name='MulticutInTrees_Experiments_ExperimentOutputWriter_WriteOutput(System_Collections_Generic_IEnumerable_MulticutInTrees_Experiments_ExperimentOutput__string)_outputDirectory'></a>
`outputDirectory` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The filepath to the directory to place the CSV file in.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [list](cFZInzI+8i8ZtLWv88ezTQ#MulticutInTrees_Experiments_ExperimentOutputWriter_WriteOutput(System_Collections_Generic_IEnumerable_MulticutInTrees_Experiments_ExperimentOutput__string)_list 'MulticutInTrees.Experiments.ExperimentOutputWriter.WriteOutput(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Experiments.ExperimentOutput&gt;, string).list') or [outputDirectory](cFZInzI+8i8ZtLWv88ezTQ#MulticutInTrees_Experiments_ExperimentOutputWriter_WriteOutput(System_Collections_Generic_IEnumerable_MulticutInTrees_Experiments_ExperimentOutput__string)_outputDirectory 'MulticutInTrees.Experiments.ExperimentOutputWriter.WriteOutput(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Experiments.ExperimentOutput&gt;, string).outputDirectory') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException')  
Thrown when [list](cFZInzI+8i8ZtLWv88ezTQ#MulticutInTrees_Experiments_ExperimentOutputWriter_WriteOutput(System_Collections_Generic_IEnumerable_MulticutInTrees_Experiments_ExperimentOutput__string)_list 'MulticutInTrees.Experiments.ExperimentOutputWriter.WriteOutput(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Experiments.ExperimentOutput&gt;, string).list') contains no elements.
[System.UnauthorizedAccessException](https://docs.microsoft.com/en-us/dotnet/api/System.UnauthorizedAccessException 'System.UnauthorizedAccessException')  
Thrown when the file to write to cannot be opened.
