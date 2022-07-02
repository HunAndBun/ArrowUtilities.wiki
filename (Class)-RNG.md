## About:
RNG is a static class focused on syntactically satisfying pseudo-randomization. Most of the functions would be rather straightforward to reproduce in base C#, but are presented in a way that is more readable. The `Chance()` method is both the best example of this, and the method that brought about the idea for the rest of the class. 

## Methods:
### Chance()
The idea behind `Chance()` is simple: You provide a percentage *chance* for it to return true. This is a slightly more readable way of handling balancing than the conventional method. 

#### Usage:
```csharp
//Conventional method of a 25% chance:
if (UnityEngine.Random.value <= 0.25f) DropLoot();
//Simpler method of a 25% chance:
if (RNG.Chance(0.25f)) DropLoot();
```
<sub>NOTE: These provide precisely the same functionality. The advantage of `Chance()` is the at-a-glance readability.</sub>

### FiftyFifty()
It does what it says on the tin: `FiftyFifty()` is nothing more than a preset version of `Chance()` that returns true 50% of the time without the need to specify.

#### Usage:
```csharp
//Conventional method of getting a 50% chance (There are many ways to do it. Two are shown here.)
if (UnityEngine.Random.Range(0,1) == 1) DropLoot();
//OR...
if (UnityEngine.Random.value <= 0.5f) DropLoot();
//Simpler method of a 50% chance:
if (RNG.FiftyFifty()) DropLoot();
```

### DiceRoll()
The purpose of `DiceRoll()` is to get an integer from 1 to the specified number of sides. (e.g. A fifty-sided die can return 1 to 50)

#### Usage:
```csharp
//Long way to roll a 50-sided die:
int result = Random.Range(0, 50) + 1;
//Shorter way: 
int result = RNG.DiceRoll(50);
```
#### Preset Dice:
Along with the base method, the RNG class packs in a lot of preset dice sizes. Given their usages are extremely straightforward, here's a list of them instead of a full example:
- `D4()` - 4 sides.
- `D6()` - 6 sides.
- `D10()` - 10 sides.
- `D12()` - 12 sides.
- `D20()` - 20 sides.

### Miscellaneous Randomized Returns:
Alongside the methods above that are focused on randomness as it pertains to mechanics, the RNG class also has plenty of simple methods that return extraneous data for plenty of purposes. The following is a list of each one, what it returns, and the limitations where applicable.
- `UnityColor()`
  - Returns: One of [Unity's static color options](https://docs.unity3d.com/ScriptReference/Color.html).
  - Limitations: Will ONLY return a preset color, of which their are nine. (`grey`/`gray` have the same value, so one is ignored, and `clear` is excluded.) For some reason, there is no orange... 🤔 
- `Color()`
  - Returns: A UnityEngine.Color with the `r`, `g`, and `b` values randomized.
  - Limitations: Unity's Color struct uses 0 to 1 for each value, so the precision of the color is based on [the precision of UnityEngine.Random.value](https://docs.unity3d.com/ScriptReference/Random-value.html). Alpha is ALWAYS set to 1.
- `Letter()`
  - Returns: A `Char` of a single letter, being any of the 26 letters of the alphabet. ([See also EnumerableHelpers Basic Character Arrays](https://github.com/HunAndBun/ArrowUtilities/wiki/(Class)-EnumerableHelpers#basic-character-arrays))
- `Digit()`
  - Returns: A `Char` of a single digit, being any of the 10 available. ([See also EnumerableHelpers Basic Character Arrays](https://github.com/HunAndBun/ArrowUtilities/wiki/(Class)-EnumerableHelpers#basic-character-arrays))
  - Limitations: Possibly entirely pointless...? Mostly included to complete the set.
- `Alphanumeric()`
  - Returns: A `Char` of one of the 36 alphanumeric characters present on an english keyboard. ([See also EnumerableHelpers Basic Character Arrays](https://github.com/HunAndBun/ArrowUtilities/wiki/(Class)-EnumerableHelpers#basic-character-arrays)) 