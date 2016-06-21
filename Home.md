## Creating a Map

    var map = new TiledChunks.Map(game, new TiledChunks.MapData(mapWidth, mapHeight, viewWidth, viewHeight, chunkRows, chunkColumns, tileWidth, tileHeight, tiledJSON, arrayOfLayerDatas, arrayOfTilesets));

### Example
    var map = new TiledChunks.Map(this.game, new TiledChunks.MapData(14208, 5504, 1920, 1080, 2, 2, 32, 32, this.game.cache.getJSON("world"), [
                new TiledChunks.LayerData("Map", true),
                new TiledChunks.LayerData("Collision", false, 0, true),
                new TiledChunks.LayerData("POI", false, 0, true, true),
                new TiledChunks.LayerData("Scenery", true),
                new TiledChunks.LayerData("Character"),
                new TiledChunks.LayerData("Vehicles"),
                new TiledChunks.LayerData("SceneryFront", true),
            ],
            [
                new TiledChunks.Tileset("world", "world-tiles"),
                new TiledChunks.Tileset("scenery", "scenery-tiles"),
                new TiledChunks.Tileset("vehicles"),
                new TiledChunks.Tileset("poi"),
            ]), function (_progress, _context) {


            }, this);

## Adding a sprite ( a player ) to the map

` map.AddToLayer(_sprite: Phaser.Sprite | Phaser.Group | Phaser.TileSprite, _layer: string, _isCollider: boolean, _isLazyCollider?: boolean, _isPathfindingDeadZone?: boolean)`

A lazy collider will only check collision with the 8 adjacent tiles next to it.
A pathfinding deadzone is good if you want something to avoid touching the tile.

#### Adding the player to the map
map.AddToLayer(this.player, "Scenery", true);


## Adding a listener to the map

You can add event listener to the map: At the moment there are only 3:

MAP_EVENT_ON_COLLISION = 1;
MAP_EVENT_ON_TRIGGER_ENTER = 2;
MAP_EVENT_ON_TRIGGER_LEAVE = 3;

#### Trigger Example

`this.map.AddListener(this.player, TiledChunks.Map.MAP_EVENT_ON_TRIGGER_ENTER, function (_trigger, _context) {`
               
`}, context);`

#### Collision Example

`this.map.AddListener(this.enemy, TiledChunks.Map.MAP_EVENT_ON_COLLISION, function (_other, _context) {`
         
`}, context);`


## Pathfinding

TiledChunks comes with EasyStar.js in the box

`this.map.pathfinding.findPath(startColumn, startRow, endColumn, endRow, function (_path) {`
                    
`});`
`this.map.pathfinding.calculate();`
