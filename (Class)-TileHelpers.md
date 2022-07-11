## About:
TileHelpers is a class focused on extension methods for the Unity Tilemap class, specifically in the placement of large swathes of tiles in a performant manner via caching. The intention of this class is to allow for games to place tiles at runtime without a massive performance reduction, such as when a player is terraforming in a farming simulator, or when randomly generating tile-based levels using walker algorithms.

## Usage:
### SetSquareOfTiles()
There are two extension methods implemented by TileHelpers. The first is `myTilemap.SetSquareOfTiles()` which does what it says on the tin: It sets tiles in a square shape. This square can be scaled to an integer value, which defines the length of each side in tiles. The square will then be drawn from the top-right of the provided position value. 
```csharp
var myPosition = Vector3Int.zero;
// Let's draw a 10x10 square!
myTilemap.SetSquareOfTiles(myPosition, 10, myTile);
```
The advantage to this method over the built-in `myTilemap.SetTilesBlock()` is two-fold: First, the built-in method requires that you define a `BoundsInt`, which is annoying enough, but also a `TileBase[]` with precisely enough tiles to fill in those bounds. It's not hard, but it certainly isn't as simple as it should be when you're only setting one tile type. Second, using `myTilemap.SetSquareOfTiles()` actually does more than just filling in the `TileBase[]`. It also handles caching of the most recent action, so if you do the following:
```csharp
var mySecondPosition = new Vector3Int(20,0,0);
myTilemap.SetSquareOfTiles(myPosition, 10, myTile);
myTilemap.SetSquareOfTiles(mySecondPosition, 10, myTile);
```
You will only generate the `TileBase[]` once, provided the size and type of tile remain the same. This is something you could do manually with `myTilemap.SetTilesBlock()`, but certainly not as elegantly. This could be used in a game in which the user draws on a tilemap canvas, [such as my game Permanent Marker](https://hun-bun.itch.io/permanent-marker), and changing 'brush sizes' would highly benefit from the caching aspect.

### SetRectangleOfTiles()
The second extension method included in TileHelpers is `myTilemap.SetRectangleOfTiles()` which is functionally identical to it's square counterpart, with the added benefit of being able to separately define height and width. 
```csharp
var myPosition = Vector3Int.zero;
// Let's draw a 15x30 rectangle!
// NOTE: Height is defined first, then width. 
myTilemap.SetRectangleOfTiles(myPosition, 15, 30, myTile);
```
These values are also cached in the same exact manner, albeit separately. This may be the better option for long hallways, or large open caves in a randomly generated dungeon setting, where the floorplan is outlined in bulk before details are added algorithmically.

### ClearCache()
This is the only non-extension method implemented in the class. If you're using TileHelpers for one portion of your game, but then it goes widely unused, freeing-up the memory used by these cached objects may be beneficial. 
```csharp
TileHelpers.ClearCache();
```
This specifically sets every static member to null or 0, depending on the nullability of the type, which of-course also destroys cached arrays. 

## Notes:
1. There is in-fact a planned feature to add a `myTilemap.SetCircleOfTiles` as well, but it's on the back-burner as the math required for scalable pixel-circles is a bit more complex, and hard to implement in a performant way due to limitations of the tile-setting methods in Unity. (If the feature was implemented using a single `TileBase[]` for instance, it would clear the tiles in the corner to make the circle, making it impossible to 'Paint' with. It would perhaps be better to draw it using a series of rectangles.)
2. There was a choice to be made in this design to either include a clear-method, or make TileHelpers as a whole non-static, as the latter would be a bit more performant. This choice was made to improve usability in the form of an extension method, as it's a more seamless transition from the `SetTilesBlock()` workflow.