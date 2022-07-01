## About:
EnumerableHelpers is a class that facilitates extension methods and other various actions regarding Enumerables. The focus of the class is primarily extension methods of the IEnumerable\<T\> interface, adding to C#'s already-extensive list of [Language-Integrated Queries (LINQ).](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/) Alongside this, there are several functions dedicated to pre-filling arrays, including with character sets such as a `Char[]` of every letter.

## Extension Methods:
### IEnumerable\<T\>.Randomize()
The Randomize() extension method is a simpler way of writing the conventional list randomization technique. Works in-line with any other LINQ function.

#### Usage:

```csharp
//Conventional method:
myEnumerable.OrderBy(_ => myRandomInstance.Next());
//Simpler method:
myEnumerable.Randomize();
```