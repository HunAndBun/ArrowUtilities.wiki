## About:
EnumerableHelpers is a class that facilitates extension methods and other various actions regarding Enumerables. The focus of the class is primarily extension methods of the IEnumerable\<T\> interface, adding to C#'s already-extensive list of [Language-Integrated Queries (LINQ).](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/) Alongside this, there are several functions dedicated to pre-filling arrays, including with character sets such as a `Char[]` of every letter.

## Extension Methods:
### IEnumerable\<T\>.Randomize\<T\>()
The `Randomize()` extension method is a simpler way of writing the conventional list randomization technique. Works in-line with any other LINQ function.

#### Usage:

```csharp
//Conventional method:
myEnumerable.OrderBy(_ => myRandomInstance.Next());
//Simpler method:
myEnumerable.Randomize();
```

### IEnumerable\<T\>GetRandomEntry\<T\>()
The `GetRandomEntry()` extension method returns a single entry from the enumerable. Much like [Randomize()](#ienumerabletrandomizet), it's essentially shorthand for common convention. 

#### Usage:

```csharp
//Conventional method:
myEnumerable[Random.Range(0, myEnumerable.Count)];
//OR
myEnumerable.OrderBy(_ => myRandomInstance.Next()).First();
//Simpler method:
myEnimerable.GetRandomEntry();
```

## Miscellaneous Tools:
### GetPreFilledArray\<T\>()
This is essentially a version of [the `Array.Fill()` method](https://docs.microsoft.com/en-us/dotnet/api/system.array.fill?view=net-6.0), but done manually for compatibility purposes. In most cases, using `Array.Fill()` is the better option, but this version is compatible with .NET Framework, whereas `Array.Fill()` is a feature of .NET Core and .NET Standard only. 

The actual purpose of this method is to return an Array of a set size, with every single entry filled with a specific value. (e.g. an integer array with 50 entries all equaling 5)

#### Usage

```csharp
//Generally useful for SetTileBlock, where you need a large TileBase[] of one specific tile.
//For that reason, in this example, I'll show how to do just that.
//For simplicity, assume we're filling a 10x10 area, and thus need 100 tiles.
TileBase[] tileArray = EnumerableHelpers.GetPreFilledArray<TileBase>(100, myTile);
```

### Basic Character Arrays
The following are a number of simple methods that run .ToCharArray on a string of characters to give preset groups. These can be called directly, but the main purpose of their existence is for the [RNG class variants that will return a random character from those arrays].(https://github.com/HunAndBun/ArrowUtilities/wiki/(Class)-RNG)

#### GetAlphabet()
Returns a Char[] of `A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T, U, V, W, X, Y, and Z`.

#### GetDigits()
Returns a Char[] of `0, 1, 2, 3, 4, 5, 6, 7, 8, and 9`.

#### GetAlphanumerics()
Returns a Char[] of `A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T, U, V, W, X, Y, Z, 0, 1, 2, 3, 4, 5, 6, 7, 8, and 9`