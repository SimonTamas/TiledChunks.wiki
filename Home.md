# This is still alpha so keep that in mind.


## Creating a Map

    var map = new TiledChunks.Map(this.game, new TiledChunks.MapData(mapWidth, mapHeight, viewWidth, viewHeightInTiles, chunkWidthInTiles, chunkHeight, tileWidth, tileHeight, tiledJSON, [
                new TiledChunks.LayerData("Map", -1),
                new TiledChunks.LayerData("Scenery"),
                new TiledChunks.LayerData("Collision",0,true,"Map")
            ],
            [
                new TiledChunks.Tileset("world", "world-tiles"),
                new TiledChunks.Tileset("scenery", "scenery-tiles"),
            ]));
### Example
    var map = new TiledChunks.Map(this.game, new TiledChunks.MapData(20000, 2000, 1024, 768, 8, 8, 32, 32, this.game.cache.getJSON("world"), [
                new TiledChunks.LayerData("Map", -1),
                new TiledChunks.LayerData("Scenery"),
                new TiledChunks.LayerData("Collision",0,true,"Map")
            ],
            [
                new TiledChunks.Tileset("world", "world-tiles"),
                new TiledChunks.Tileset("scenery", "scenery-tiles"),
            ]));

## Adding a sprite ( a player ) to the map

    map.AddToLayer(this.player, "Scenery", true);