## About:
BetterDebug is a class that facilitates "clumping" of Debug.Log messages into a more user-friendly group. 
<br/>![FWYF8hTXEAAUvOy](https://user-images.githubusercontent.com/26573464/176371281-da0b71a0-caaa-4a27-bf37-4021d7ee34db.png)
<br/>This serves no purpose in a finalized project, but may help keep related debugging information grouped, especially in business-logic that needs to be thoroughly tested, or in particularly large Unit Tests where you want to visualize the results.

## BDBlock class:
Nested within BetterDebug is the BDBlock, or Better Debug Block. This is the basis for BetterDebug's entire functionality. 
<br/>It has three main components: 
- <b>Color:</b> the color used to link the block together. 
- <b>Title:</b> the title that appears at the top of the block. (May be left blank `""` for no title to appear)
- <b>Messages:</b> the internal list of messages that will be written when `Log()` is called.

## Using BetterDebug
To utilize Better Debug, there are three steps. Consider the following code snippet.
```csharp
var myInteger = 5;
var block = new BetterDebug.BDBlock(Color.red, "Time for some debugs");
block.Add("Here is my integer!");
block.Add(myInteger.ToString());
block.Log();
```   
This will result in the following console output: 
<br/>![image](https://user-images.githubusercontent.com/26573464/176374670-997efe03-642f-4f9a-bd79-4b1d3ed8fd52.png)
<br/><sub><i>For clean debug messages like this, you will need to set Console `Log Entry -> 1 Line`, and or `Stack Trace Logging -> Log -> None`. This can be achieved by right-clicking the tab for the Console window.</i></sub>

For every Better Debug, you need to:
- Create a BDBlock object 
  - `var block = new BetterDebug.BDBlock(Color.red, "Time for some debugs");`
- Add some messages
  - `block.Add("Here is my integer!");`
  - `block.Add(myInteger.ToString());`
- Call Log() to print it.
  - `block.Log();`

## Notes
1. BDBlock objects are NOT automatically disposed-of when logged. This was a deliberate choice to allow blocks to be expanded-upon and reprinted without losing their added comments. That being said, it gives an additional reason to remove Debug messages on build, as these will remain in memory if not explicitly destroyed / out of scope.
2. The Color property is using UnityEngine.Color specifically. It can use any Color of that type, not just the presets. It will not take alpha into consideration. 
3. As mentioned above, you may leave the Title property blank using a blank string `""`. This is checked during the `Log()` function, and will not print that line at all.
4. The `[|]` string is meant to be a chain link. Hopefully that is obvious.
