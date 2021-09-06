#### [MulticutInTrees](home 'home')
### [MulticutInTrees.CommandLineArguments](8FnJi1CXQW8K+j80BnIqbg 'MulticutInTrees.CommandLineArguments')
## CommandLineParser Class
Class that can parse the command line arguments.  
```csharp
internal static class CommandLineParser
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; CommandLineParser  
### Methods

***
[HandleParseError(ParserResult&lt;CommandLineOptions&gt;)](BZHqDa1UfX6zSsVTJ6+yig 'MulticutInTrees.CommandLineArguments.CommandLineParser.HandleParseError(CommandLine.ParserResult&lt;MulticutInTrees.CommandLineArguments.CommandLineOptions&gt;)')

Writes the errors that occurred during the parsing of the command line arguments to the console and stops the execution of the program.  

***
[ParseAndExecute(IEnumerable&lt;string&gt;)](gA7VjS3Cfszgm3mDaajrOg 'MulticutInTrees.CommandLineArguments.CommandLineParser.ParseAndExecute(System.Collections.Generic.IEnumerable&lt;string&gt;)')

Parses the given arguments to an [CommandLineOptions](ir+sWF4uWydRVWtRbFD00w 'MulticutInTrees.CommandLineArguments.CommandLineOptions') instance, and runs the experiments corresponding to these options.  
