This class serves as a pattern for [[dynamic POIs|GalaxyExplorer.DynamicPOI]], in which it initialises a set of nodes to work as a type of 'rail' for POIs to move along, between the nodes.

The main spiral shape creates as many nodes as there are events. This is deprecated and will be removed. Don't think about it too much 🤷‍♂️

![Spiralpath pattern example output screenshot](https://user-images.githubusercontent.com/12828808/51884231-46957f00-23eb-11e9-9414-83cfbced8bdc.PNG)

## Usage
This class **is** MonoBehaviour, and must be attached to a GameObject. You must then call `Setup(itemCount)` to draw the pattern. The gameobject you attach this to will be the parent for the various containers it creates.

```csharp
PlotPatternSpiralPath pattern = new PlotPatternSpiralPath(100);
```

## CTORs
_None_

## Methods
### public Transform GetSpiralNode
Returns the child node in the spiral, based on the index. If the index is out of range, it will return null.

#### Parameters
* int **index**   
The index of the child node you want to get in the spiral.

### public Transform GetPathNode
Returns the child node in the bezier path, based on the index. If the index is out of range, it will return null.

#### Parameters
* int **index**   
The index of the child node you want to get in the bezier path.

## Properties
* GameObject **spiralContainer**   
The container for both the main spiral, and the bezier path.
* Gameobject **spiralPath**  
The container for the main spiral path.
* GameObject **bezPath**   
The container for the bezier path.
* float **pathResolution**   
The number of nodes that should be created along the bezier path. Default: `24f`