This class serves as a pattern for [[dynamic POIs|GalaxyExplorer.DynamicPOI]], in which it returns a new Vector3 every time it is called. These co-ordinates will make a spiral, based on several input variables.

![Spiral pattern example output screenshot](https://user-images.githubusercontent.com/12828808/49772894-c5f3c400-fd53-11e8-81df-1125e0e0ffd7.PNG)

## Usage
This class is not a MonoBehaviour, and thus can be used like any normal C# class.

```csharp
PlotPatternGalaxy pattern = new PlotPatternGalaxy();
Debug.Log(pattern.GetPoint());
```

## CTORs
### PlotPatternGalaxy()
Constructs with the default values for variables. Note that individual properties are public, more details under `Properties`.

### PlotPatternGalaxy(float x, float y, float z, float gap, float distance, float distance_var)
Constructs with specified values for variables. Note that individual properties are public, more details under `Properties`.

## Methods
### public Vector3 GetPoint
Returns a Vector3 with the next coordinates for a point in the pattern. Automatically increments the state as well.

#### Parameters
_None_

## Properties
* public float **x**
* public float **y**
* public float **z**
* public float **i**   
Incremented item number or iteration. Managed automatically, no need to change this yourself.
* public float **gap**   
Size of the gap between items. This increases with size.
* public float **distance**   
An additional distance variable that allows us to specify some additional space from the centre of the spiral.
* public float **distance_var**   
Variation of distance per increment. Distance is multiplied by this value.