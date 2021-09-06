#### [MulticutInTrees](home 'home')
### [MulticutInTrees.CommandLineArguments](8FnJi1CXQW8K+j80BnIqbg 'MulticutInTrees.CommandLineArguments').[CommandLineParser](gK1LZBkCZHCDTeuNa79Nqw 'MulticutInTrees.CommandLineArguments.CommandLineParser')
## CommandLineParser.HandleParseError(ParserResult&lt;CommandLineOptions&gt;) Method
Writes the errors that occurred during the parsing of the command line arguments to the console and stops the execution of the program.  
```csharp
private static void HandleParseError(CommandLine.ParserResult<MulticutInTrees.CommandLineArguments.CommandLineOptions> parserResult);
```
#### Parameters
<a name='MulticutInTrees_CommandLineArguments_CommandLineParser_HandleParseError(CommandLine_ParserResult_MulticutInTrees_CommandLineArguments_CommandLineOptions_)_parserResult'></a>
`parserResult` [CommandLine.ParserResult&lt;](https://docs.microsoft.com/en-us/dotnet/api/CommandLine.ParserResult-1 'CommandLine.ParserResult`1')[CommandLineOptions](ir+sWF4uWydRVWtRbFD00w 'MulticutInTrees.CommandLineArguments.CommandLineOptions')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/CommandLine.ParserResult-1 'CommandLine.ParserResult`1')  
The result of the parsing of the command line arguments.
  
#### Exceptions
[System.ApplicationException](https://docs.microsoft.com/en-us/dotnet/api/System.ApplicationException 'System.ApplicationException')  
Thrown to stop the program.
