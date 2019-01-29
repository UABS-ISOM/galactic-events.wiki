A point of interest (POI) is an entry from the ChronoZoom data. It is stylised as a map marker pin, which displays a title when the cursor is hovered. Activating the point displays a window where the user can learn more about it - showing pictures and text.

There are two main components POI's; the [[DynamicPOI|GalaxyExplorer.DynamicPOI]], and several pattern generators.

## DynamicPOI
The [[DynamicPOI|GalaxyExplorer.DynamicPOI]] script controls the movement and activation of the points of interest. It sends the request to the [[ChronozoomLoader|GalaxyExplorer.ChronozoomLoader]] to get the data, and then plots the points when necessary - interacting with the [[Timekeeping]] part of the software. Once items have been plotted, they are moved along 'rails' defined by the pattern generator. When they reach the end of the rail, they are removed from the screen to keep things light.

## Pattern generators
The pattern generators specify the rails that the POI's move along. For example, the [[PlotPatternSpiralPath|GalaxyExplorer.PlotPatternSpiralPath]] pattern specifies a spiral off to the side of the galaxy (implemented by [[PlotPatternGalaxy|GalaxyExplorer.PlotPatternGalaxy]]), and a [[bezier|GalaxyExplorer.BezierCurve]] path that leads into the galaxy.