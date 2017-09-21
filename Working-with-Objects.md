- [Object Types](#object-types)
- [Tile Objects](#tile-objects)
- [Text Objects](#text-objects)
    - [Text Object Attributes](#text-object-attributes)
- [Dynamics](#dynamics)

By default, objects are not shown when rendered in **SKTiled**. To enable them, set the [`SKTilemap.showObjects`][sktilemap-showobjects-url] global attribute. This override has the advantage of allowing you to work in your Tiled scene with objects visible, but not see them in your game view. Note that the [`SKTilemap.showObjects`][sktilemap-showobjects-url] property **does not change the visibility of object groups**, but rather affects the objects themselves. Text and tile objects are exempt from this function.

The [`SKTileObject`](Classes/SKTileObject.html) class represents a vector object in a object group layer. **SKTiled** renders all Tiled object types:

- Rectangle
- Ellipse
- Polygon
- Polyline

[`SKTileObject`](Classes/SKTileObject.html) objects are subclasses of [`SKShapeNode`][skshapenode-url]. Each object's path is drawn from the `SKTileObject.points` property.

## Object Type Property

Objects assigned a type in Tiled will retain that property in **SKTiled**, accessed with the optional `SKTileObject.type` property:

![Tiled object types](https://mfessenden.github.io/SKTiled/images/object_types.png)

Objects assigned a type property can be queried from the parent [`SKObjectGroup`](Classes/SKObjectGroup.html), or the [`SKTilemap`](Classes/SKTilemap.html) node:

```swift
// query objects from the layer
let emitterObjects = objectsGroup.getObjects(ofType: "Emitter")

// query objects from the map node
let allEmitterObjects = tilemap.getObjects(ofType: "Emitter", recursive: true)
```

The `recursive` argument is optional in both instances, and enabling it will search all object layers in the map, including nested layers.


## Tile Objects

![Tile Objects](https://mfessenden.github.io/SKTiled/images/tile-objects-selected.gif)

Tile objects are objects with an optional id value. The corresponding tile texture is rendered within the object's bounding shape.


Objects added via the [**Insert Tile**][insert-tile-url] tool in Tiled will render as [`SKTileObject`](Classes/SKTileObject.html) objects. You can also create a tile object manually via the [`SKObjectGroup.newTileObject(data:)`][skobjectgroup-newtileobject-url] method:

```swift
// add a tile object for global id 23
if let tileData = tilemap.getTileData(globalID: 23) {
    if let tileObject = objectGroup.newTileObject(data: tileData) {
        tileObject.position = objectGroup.pointForCoordinate(10, 5)
    }
}
```

If the tile data contains animated frames, the resulting object will also render as animated.


## Text Objects

![Text Objects](https://mfessenden.github.io/SKTiled/images/text-objects.png)

Text objects are objects that render text within the bounding shape. Basic formatting properties are supported via the [`TextObjectAttributes`][textobj-attrs-url] property. To change the text on the fly, all you need to do is change the object's `text` property. The object will redraw automatically.

There are several ways to query text objects:

```swift
if let scoreObject = objectGroup.getObjects(withText: "SCORE").first {
    // update the rendered text
    scoreObject.text = "2000"
}
```

If you intend to update the text object dynamically, be mindful to draw the object in Tiled to the appropriate size to avoid text clipping.


### Text Object Attributes

By default, text object attributes are translated from **Tiled**\*. It is possible to change the text attributes via the [`SKTileObject.textAttributes`][sktileobject-attrs-url] property.

```swift
textObject.textAttributes.fontName = "Courier"
textObject.textAttributes.fontSize = 16
textObject.textAttributes.fontColor = SKColor.white
textObject.textAttributes.alignment.horizontal = .center
```

*\* text wrap attribute not currently supported.*



## Dynamics

You also have the option of enabling physics for each object, allowing them to react as dynamics bodies in your scene. Passing properties from **Tiled** allows you to easily create dynamic objects in your scenes. Here, a simple scene with one object group and five objects is loaded:

- shape objects are assigned a property of `isDynamic = true`
- floor objects are assigned a property of `isCollider = true`
- map properties contain a `yGravity` value of `-9.8`


![Object Dynamics](https://mfessenden.github.io/SKTiled/images/dynamic-objects.gif)


[sktiled-doc-url]:https://mfessenden.github.io/SKTiled
[sktilemap-url]:Classes/SKTilemap.html
[sktiledobject-url]:Protocols/SKTiledObject.html
[sktile-url]:Classes/SKTile.html
[skobjectgroup-url]:https://mfessenden.github.io/SKTiled/Classes/SKObjectGroup.html
[sktiledlayerobject-url]:Classes/SKTiledLayerObject.html
[sktilelayer-url]:Classes/SKTileLayer.html
[sktileobject-url]:Classes/SKTileObject.html
[sktileset-url]:Classes/SKTileset.html
[textobj-attrs-url]:Structs/TextObjectAttributes.html
[sktilemap-showobjects-url]:Classes/SKTilemap.html#/s:vC7SKTiled9SKTilemap11showObjectsSb
[sktileobject-attrs-url]:Classes/SKTileObject.html#/s:vC7SKTiled12SKTileObject14textAttributesGSQVS_20TextObjectAttributes_
[skobjectgroup-newtileobject-url]:Classes/SKObjectGroup.html#/s:FC7SKTiled13SKObjectGroup13newTileObjectFT4dataCS_13SKTilesetData_CS_12SKTileObject
<!--- Apple --->
[skshapenode-url]:https://developer.apple.com/documentation/spritekit/skshapenode
<!--- Tiled --->
[insert-tile-url]:http://doc.mapeditor.org/de/latest/manual/objects/?highlight=insert%20tile#insert-tile
