In the upstream version of this software, POIs (points of interest) are plotted by hand in the respective view. This isn't good for us, since we need to pull in a lot of data from a remote source.

Because of this, a component was created called `GalaxyExplorer.DynamicPOI`. This namespace exposes a simple function that can be called to gather-up all the info points that need to be plotted, and plot them dynamically by itself.

## Usage
You would typically access the component through the ViewLoader GameObject, which is found in the MainScene.

Here's an example from `GalaxyExplorer.TransitionManager`, where this is primarily used:

```csharp
GameObject.Find("/ViewLoader").GetComponent<DynamicPOI>().PlotItems(viewName);
```

## CTORs
_None_

## Methods
### public void PlotItems
The main method, loads items to plot, and plots them into the scene based on a pattern method.

#### Parameters
* string **context**   
A simple string that tells the collector to get the respective items to plot. Should be the name of the view you want to get the items for. Examples: _"GalaxyView"_.

### private void PlotPOI
Takes various inputs and plots a single point of interest.

#### Parameters
* int **index**   
The index of this POI based on the exhibit list.
* string **name**   
The name of the GameObject. Can be anything, but should be unique in the context.
* string **cardText**   
The title displayed on cursor hover. This can again be anything, even if non-unique. Best to keep it relatively short, however.
* string **transitionScene**   
The view to switch to on activation. This can be null if not needed. Examples: _"ChronozoomMenuView"_.
* Vector3 **position**   
Where the item should be plotted. The position is used in the Instantiate method, with the parent set in PlotItems relative to the context / view name.
* Transform **parent**   
The transform object of the parent GameObject (e.g. `GalaxyViewContent/SceneLoadHider/HeroView/POIRotation`), which is used as the parent object for the POI being set. Relative to the ViewLoader object in the MainScene.

## Properties
* float **poiSpeed**   
The base speed of the POI's as they move along the rails. Default: `0.1f`
* float **now**   
The current year relative to the big bang. Default: `13800000000`