- [Creating New Layers](#creating-new-layers)
- [Tile Coordinates](#tile-coordinates)
- [Group Layers](#group-layers)

Once a map is loaded, you can interact with the layers within. Layers can be queried either by name, layer index, or type. Layers are parsed and indexed in the order they are read in your TMX document, so the bottom-most layer in Tiled will have an index of 0.

There are several ways to query layers from the [`SKTilemap`](Classes/SKTilemap.html) object:

```swift
// access a tile layer with a given name
if let backgoundLayer = tilemap.getLayers(named: "Background").first as? SKTileLayer {
    backgroundLayer.opacity = 1
}

// filter tile layers based on name
let allBackgroundLayers = tilemap.tileLayers().filter { $0.name == "Background" }

// return tile layers with the custom `type` property
let allWallLayers = tilemap.getLayers(ofType: "walls")
```

If you need to access a layer *before* it is rendered, implement the [`SKTilemapDelegate.didAddLayer`](Protocols/SKTilemapDelegate.html) method. See the [Setting Up Your Scenes](scenes.html#sktilemapdelegate-protocol) page for more details.


## Creating New Layers

Creating new layers for your content is simple:

```swift
// create a new tile layer
let newTileLayer = tilemap.newTileLayer(named: "Walls")
```

The resulting layer is automatically parented to the [`SKTilemap`][sktilemap-url] node, but you can also parent it to an existing [`SKGroupLayer`][skgrouplayer-url] group node:

```swift
// create a new tile layer and parent it to an existing group
let houseGroup = tilemap.groupLayer(named: "HOUSE").first!
let newTileLayer = tilemap.newTileLayer(named: "Walls", group: houseGroup)
```


## Tile Coordinates

Because all **SKTiled** objects are derived from SpriteKit's default [`SKNode`](https://developer.apple.com/reference/spritekit/sknode) type, you can technically parent any object converted from your Tiled scene to any layer type, or have own your sprite objects interacting with [`SKTile`](Classes/SKTile.html) sprites.

To aid in positioning your objects, every [`SKTiledLayerObject`][sktiledlayerobject-url] layer type contains methods for converting tile coordinates to and from the current projection.

```swift
// add a child node
playerLayer.addChild(player)

// set the player position based on coordinate x & y values
player.position = playerLayer.pointForCoordinate(4, 12)
```

It is also possible to provide an offset value in x/y for more precise positioning:

```swift
player.position = playerLayer.pointForCoordinate(4, 12, offsetX: 8.0, offsetY: 4.0)
```

All [`SKTiledLayerObject`][sktiledlayerobject-url] objects have convenience methods for adding children with coordinate values & optional offset and zPosition values:

```swift
playerLayer.addChild(player, 4, 12, zpos: 25.0)
```

See the [Coordinates](coordinates.html) page for more information.

## Group Layers

![Group Layers](https://mfessenden.github.io/SKTiled/images/group-layers.png)

[**Group layers**][group-layers-url] are a new feature in Tiled v1.0. Group layers are treated as any other layer type; adding or changing properties on a parent group will affect all child layers.


```swift
// query all of the group layers in the map
let groupLayers = tilemap.groupLayers

// access a tile layer with a given name
if let housesGroup = tilemap.getLayers(named: "Houses").first as? SKGroupLayer {
    // add custom prop objects
    for childLayer in housesGroup.getLayers() {
        let lampPost = LampPostProp()
        childLayer.addChild(lampPost)
        lampPost.position = childLayer.pointForCoordinate(lampCoord.defaultCoords)
    }
}
```

With the addition of **group layers**, [`SKTiledLayerObject`][sktiledlayerobject-url] objects now have two new properties: [`SKTiledLayerObject.path`][sktiledlayerobject-path-anchor] & [`SKTiledLayerObject.parents`][sktiledlayerobject-parents-anchor] which represent the layer's location in the Tiled scene hierarchy.

![Layers Path](https://mfessenden.github.io/SKTiled/images/layers-path.png)

```swift
// query layers based on path
let wallsLayer = tilemap.getLayers(atPath: "WALLS/INNER/inner_walls").first!

// get an array of the node & its parents
print(wallsLayer.parents)
// ["inner_walls", "INNER", "WALLS"]
```


[sktilemap-url]:Classes/SKTilemap.html
[skgrouplayer-url]:Classes/SKGroupLayer.html
[sktiledlayerobject-url]:Classes/SKTiledLayerObject.html
[sktiledlayerobject-path-anchor]:Classes/SKTiledLayerObject.html#/s:vC7SKTiled16TiledLayerObject4pathSS
[sktiledlayerobject-parents-anchor]:Classes/SKTiledLayerObject.html#/s:vC7SKTiled16TiledLayerObject7parentsGSaCSo6SKNode_

[group-layers-url]:http://doc.mapeditor.org/manual/layers/#group-layers
