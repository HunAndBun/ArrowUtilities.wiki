### What is Arrow Utilities?
Arrow Utilities is an open-source, kitchen-sink style class library for C# as it pertains to Unity game development. It encompasses classes that assist with everything from RNG mechanics, to JSON Serialization. There's also tools for debugging, optimization, and tilemaps, with more to come as updates roll out. 

### Who made Arrow Utilities?
As I write this, Arrow Utilities has only been worked on by two people: Myself, (Andrew Arrow / "Hun") with help and support from my wonderful partner (Rutrine / "Bun"). As stated before, Arrow Utilities is being made with the intention of being open source, so if you want a more complete look at who has been involved, [check out the contributors section](https://github.com/HunAndBun/ArrowUtilities/graphs/contributors).

### When was Arrow Utilities made?
Arrow Utilities as a project started in late June of 2022, with it's initial commit happening on the 21st. The code for the initial release took a bit under two weeks, (alongside full-time employment) with the rest of the time since being dedicated to thorough documentation such as this Wiki, detailed XML summaries, and the contributor's documents.

### Why was Arrow Utilities made?
The project began due to my annoyance with the way Unity's Vector structs interacted with serialization utilities like the built-in serializer or Newtonsoft's JSON.NET, as by default, these structs cause a self-referencing loop to occur. This is bad in the context of game development, as Vector3 is used for the position, rotation, and scale of every GameObject, thus being VERY important for save files. *This isn't a problem that lacks an existing solution, I'm well aware of that.* However, what if you could just type...
```csharp
var muchBetter = myVec3.ToSerializable();
```
...and have it just work within all of the existing tools? 

That became the philosophy for most of the project. Take something that's at least *slightly* annoying, and wrap the solution in a nice extension method, making code more self-documenting, and by extension, (haha) more enjoyable to write. Once I had the serializable form of every single Vector type programmed, I moved on to RNG, adding in a ton of syntactically sugary ways to get random outcomes. Then to Tilemaps, adding in a few helpful tools for placing large swaths of tiles at runtime [from my game Permanent Marker](https://hun-bun.itch.io/permanent-marker). 

Eventually, I had a large group of tools assembled, and had decided somewhere along the way that it may be useful to other people too! So I made the repo public, and began work documenting to ensure it would be extremely easy to adopt into projects everywhere. As of writing this, I have high-hopes for the project in the Open Source environment, and as a regular Unity user myself, I know for a fact that we will never run out of slight annoyances to solve in a creative way.

### Where was Arrow Utilities made?
To round out our 'W' words, Arrow Utilities was made in Rider, 50% on a laptop, 50% on a desktop, somewhere in the USA. 😁






