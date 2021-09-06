#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Experiments](RD+hxX7G0NqQKpLWA5y8Eg 'MulticutInTrees.Experiments')
## ExperimentOutputWriter Class
Class that writes a list of [ExperimentOutput](OthJ77IH08WnV3op+MtyYw 'MulticutInTrees.Experiments.ExperimentOutput') to a CSV file.  
```csharp
internal static class ExperimentOutputWriter
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ExperimentOutputWriter  
### Methods

***
[CreateHeader(CsvWriter, int)](xi586KyEXtBJZnoCZBAOkw 'MulticutInTrees.Experiments.ExperimentOutputWriter.CreateHeader(CsvHelper.CsvWriter, int)')

Create the header in the CSV file.  

***
[WriteOutput(IEnumerable&lt;ExperimentOutput&gt;, string)](cFZInzI+8i8ZtLWv88ezTQ 'MulticutInTrees.Experiments.ExperimentOutputWriter.WriteOutput(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Experiments.ExperimentOutput&gt;, string)')

Create a CSV file with all the [ExperimentOutput](OthJ77IH08WnV3op+MtyYw 'MulticutInTrees.Experiments.ExperimentOutput')s in [list](cFZInzI+8i8ZtLWv88ezTQ#MulticutInTrees_Experiments_ExperimentOutputWriter_WriteOutput(System_Collections_Generic_IEnumerable_MulticutInTrees_Experiments_ExperimentOutput__string)_list 'MulticutInTrees.Experiments.ExperimentOutputWriter.WriteOutput(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Experiments.ExperimentOutput&gt;, string).list') in the [outputDirectory](cFZInzI+8i8ZtLWv88ezTQ#MulticutInTrees_Experiments_ExperimentOutputWriter_WriteOutput(System_Collections_Generic_IEnumerable_MulticutInTrees_Experiments_ExperimentOutput__string)_outputDirectory 'MulticutInTrees.Experiments.ExperimentOutputWriter.WriteOutput(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Experiments.ExperimentOutput&gt;, string).outputDirectory') directory. The file includes the current date and time in its name.  

***
[WriteSingleOutput(CsvWriter, ExperimentOutput)](LML3StiipnEmbyCAv4vCWQ 'MulticutInTrees.Experiments.ExperimentOutputWriter.WriteSingleOutput(CsvHelper.CsvWriter, MulticutInTrees.Experiments.ExperimentOutput)')

Write the row for a single [ExperimentOutput](OthJ77IH08WnV3op+MtyYw 'MulticutInTrees.Experiments.ExperimentOutput') to the CSV file.  
