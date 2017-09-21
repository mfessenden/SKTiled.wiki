#### Welcome to the SKTiled wiki!

## What's New

- [General Improvements](#general-improvements)
- [OS Compatibility](#os-compatibility)
- [API Changes](#api-changes)
- [GameplayKit](#gameplaykit)
- [New Object Types](#new-object-types)
    - [Tile Objects](#tile-objects)
    - [Text Objects](#text-objects)
- [Custom Classes](#custom-classes)

## General Improvements

- better group layer support
    - child layer offsets render correctly
    - hierarchical layer search
- text object support
- tile object support
- better asynchronous map rendering
    - tilemap is now fully rendered when returned ([issue #3][issue3-url])
- better hexagonal coordinate conversion ([issue #9][issue9-url])
- better debugging visualizations
- support for custom user objects
    - users can implement custom tile, vector & [`GKGridGraphNode`][gkgridgraphnode-url] classes
- new protocol for interacting with the camera: [`SKTiledSceneCameraDelegate`][sktiledscenecameradelegate-url]
- animated tiles are now updated via the `SKTilemap.update(_:)` method
    - changing the tilemap's `speed` attribute affects tile animation speed
    - tile animations can even play *backwards* if speed is < 0
- functions to help alleviate tile seams (or "cracking")
- tile object tile data can be accessed via `SKTileObject.tileData` ([issue #15][issue15-url])

## OS Compatibility

macOS target now requires 10.12.


## API Changes

The API has gotten a significant overhaul, mainly to support [group layers][group-layers-url] in **Tiled 1.0**.

As layers & groups can share names and index values, [`SKTilemap`][sktilemap-url] and [`SKTiledLayerObject`][sktiledlayerobject-url] methods that search based on name or index will now return an array:

```swift
// old way
if let groundLayer = tilemap.getLayer(named: "Ground") as? SKTileLayer {
    groundLayer.offset.x = 4.0
}

// new way
if let groundLayer = tilemap.getLayers(named: "Ground").first as? SKTileLayer {
    groundLayer.offset.x = 4.0
}
```

New methods take an optional `recursive` argument that will search the entire layer tree. When `false`, only top-level layers will be returned:

![Group Layers](https://mfessenden.github.io/SKTiled/images/group-recursive.png)

```swift
// query top-level layers
let topLevelLayers = tilemap.getLayers(recursive: false)
print(topLevelLayers.map { $0.layerName })
// ["Skyway", "Buildings", "Terrain"]

// query all layers
let allLayers = tilemap.getLayers(recursive: true)
print(allLayers.map { $0.layerName })
// ["Skyway", "Paths", "Trees", "Buildings", "Roof", "Walls", "Foundation", "Terrain", "Ground", "Water"]
```


See the [CHANGELOG][sktiled-changelog-url] for a complete list of changes.



## GameplayKit

**SKTiled** now has support for Apple's [GameplayKit][gameplaykit-url]. Navigation graphs can easily be built for tile layers based on tile attributes:

```swift
let walkable  = tileLayer.getTiles().filter { $0.tileData.walkable == true }
let obstacles = tileLayer.getTiles().filter { $0.tileData.obstacle == true }
let graph = tileLayer.initializeGraph(walkable: walkable, obstacles: obstacles, diagonalsAllowed: false)!
```

See the [GameplayKit](gameplaykit.html) section for more details.


## New Object Types

**SKTiled** now supports [tile][tile-objects-url] and [text][text-objects-url] text object types.

See the [objects](objects.html#tile-objects) page for more info.

### Tile Objects

![Tile Objects][tile-objects-gif]

Tiled [tile objects][tile-objects-url] are now supported. Objects assigned a tile id will render the associated tile within the object bounds, including animated textures.


### Text Objects


![Text Objects][text-objects-gif]

Tiled [text objects][text-objects-url] are now supported. Objects assigned text properties will automatically render text within the shape's bounds. Changing the [`SKTileObject.text`][sktileobject-text-url] attribute (or any of the font attributes) will automatically redraw the object, allowing for easy creation of dynamic labels.


## Custom Classes

The [`SKTilemapDelegate`][sktilemapdelegate-url] protocol has new methods for users to easily use their own classes for tile and vector objects, as well as custom [`GKGridGraphNode`][gkgridgraphnode-url] objects.


See the [**extending**][extending-url] section for more info.


<!--- Tiled --->

[tiled-doc-url]:http://doc.mapeditor.org
[group-layers-url]:http://doc.mapeditor.org/manual/layers/#group-layers
[tile-objects-url]:http://doc.mapeditor.org/manual/objects/#insert-tile
[text-objects-url]:http://doc.mapeditor.org/manual/objects/#insert-text

<!--- Documentation --->

[sktiled-doc-url]:https://mfessenden.github.io/SKTiled
[sktiled-changelog-url]:https://github.com/mfessenden/SKTiled/blob/master/CHANGELOG.md
[sktilemap-url]:Classes/SKTilemap.html
[sktiledobject-url]:Protocols/SKTiledObject.html
[sktile-url]:Classes/SKTile.html
[skobjectgroup-url]:Classes/SKObjectGroup.html
[sktiledlayerobject-url]:Classes/SKTiledLayerObject.html
[sktilelayer-url]:Classes/SKTileLayer.html
[sktileobject-url]:Classes/SKTileObject.html
[sktileobject-text-url]:Classes/SKTileObject.html#/s:vC7SKTiled12SKTileObject4textGSQSS_
[sktileset-url]:Classes/SKTileset.html
[sktiledscenecameradelegate-url]:Protocols/SKTiledSceneCameraDelegate.html
[sktilemapdelegate-url]:Protocols/SKTilemapDelegate.html
[issue3-url]:https://github.com/mfessenden/SKTiled/issues/3
[issue9-url]:https://github.com/mfessenden/SKTiled/issues/9
[issue15-url]:https://github.com/mfessenden/SKTiled/issues/15
[extending-url]:extending.html
[tile-objects-gif]:https://mfessenden.github.io/SKTiled/images/tile-objects.gif
[text-objects-gif]:https://mfessenden.github.io/SKTiled/images/text-objects.gif

<!--- Apple --->

[spritekit-url]:https://developer.apple.com/documentation/spritekit
[sknode-url]:https://developer.apple.com/documentation/spritekit/sknode
[skspritenode-url]:https://developer.apple.com/documentation/spritekit/skspritenode
[skscene-url]:https://developer.apple.com/documentation/spritekit/skscene
[gameplaykit-url]:https://developer.apple.com/documentation/gameplaykit
[gkgridgraph-url]:https://developer.apple.com/documentation/gameplaykit/gkgridgraph
[gkgridgraphnode-url]:https://developer.apple.com/documentation/gameplaykit/gkgridgraphnode
