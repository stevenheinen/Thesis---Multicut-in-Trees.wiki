#### [MulticutInTrees](home 'home')
### [MulticutInTrees.CountedDatastructures](gSB9GnyCdFIYk5CFl_eQsw 'MulticutInTrees.CountedDatastructures').[CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;')
## CountedCollection&lt;T&gt;.ChangeElement(T, T, Counter) Method
Change [oldElement](bINW2EGtWTbhHYtXgcFcdA#MulticutInTrees_CountedDatastructures_CountedCollection_T__ChangeElement(T_T_MulticutInTrees_CountedDatastructures_Counter)_oldElement 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.ChangeElement(T, T, MulticutInTrees.CountedDatastructures.Counter).oldElement') to [newElement](bINW2EGtWTbhHYtXgcFcdA#MulticutInTrees_CountedDatastructures_CountedCollection_T__ChangeElement(T_T_MulticutInTrees_CountedDatastructures_Counter)_newElement 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.ChangeElement(T, T, MulticutInTrees.CountedDatastructures.Counter).newElement').  
```csharp
public void ChangeElement(T oldElement, T newElement, MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_CountedDatastructures_CountedCollection_T__ChangeElement(T_T_MulticutInTrees_CountedDatastructures_Counter)_oldElement'></a>
`oldElement` [T](gzP2EbQ6ZXrDL0Z1Ywa7xw#MulticutInTrees_CountedDatastructures_CountedCollection_T__T 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.T')  
The [T](gzP2EbQ6ZXrDL0Z1Ywa7xw#MulticutInTrees_CountedDatastructures_CountedCollection_T__T 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.T') that will be replaced.
  
<a name='MulticutInTrees_CountedDatastructures_CountedCollection_T__ChangeElement(T_T_MulticutInTrees_CountedDatastructures_Counter)_newElement'></a>
`newElement` [T](gzP2EbQ6ZXrDL0Z1Ywa7xw#MulticutInTrees_CountedDatastructures_CountedCollection_T__T 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.T')  
The [T](gzP2EbQ6ZXrDL0Z1Ywa7xw#MulticutInTrees_CountedDatastructures_CountedCollection_T__T 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.T') that [oldElement](bINW2EGtWTbhHYtXgcFcdA#MulticutInTrees_CountedDatastructures_CountedCollection_T__ChangeElement(T_T_MulticutInTrees_CountedDatastructures_Counter)_oldElement 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.ChangeElement(T, T, MulticutInTrees.CountedDatastructures.Counter).oldElement') should be replaced with.
  
<a name='MulticutInTrees_CountedDatastructures_CountedCollection_T__ChangeElement(T_T_MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') that should be used for this operation.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [oldElement](bINW2EGtWTbhHYtXgcFcdA#MulticutInTrees_CountedDatastructures_CountedCollection_T__ChangeElement(T_T_MulticutInTrees_CountedDatastructures_Counter)_oldElement 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.ChangeElement(T, T, MulticutInTrees.CountedDatastructures.Counter).oldElement'), [newElement](bINW2EGtWTbhHYtXgcFcdA#MulticutInTrees_CountedDatastructures_CountedCollection_T__ChangeElement(T_T_MulticutInTrees_CountedDatastructures_Counter)_newElement 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.ChangeElement(T, T, MulticutInTrees.CountedDatastructures.Counter).newElement') or [counter](bINW2EGtWTbhHYtXgcFcdA#MulticutInTrees_CountedDatastructures_CountedCollection_T__ChangeElement(T_T_MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.ChangeElement(T, T, MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
Thrown when [oldElement](bINW2EGtWTbhHYtXgcFcdA#MulticutInTrees_CountedDatastructures_CountedCollection_T__ChangeElement(T_T_MulticutInTrees_CountedDatastructures_Counter)_oldElement 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.ChangeElement(T, T, MulticutInTrees.CountedDatastructures.Counter).oldElement') is not part of this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;').
