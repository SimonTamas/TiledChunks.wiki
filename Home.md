# This is still alpha so keep that in mind.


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

