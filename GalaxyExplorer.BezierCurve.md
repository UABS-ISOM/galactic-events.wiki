The bezier curve is a pattern that can be used to specify a smooth curve/arc using only three Vector3 points, rather than specifying each point yourself in code.

This pattern can be used in code as well as in the editor, as it draws visible lines and allows manipulation in the editor.

## Usage
Apply the `BezierCurve` to a parent GameObject, and then set the `point`s, specifying an array of `Vector3`s of size 3. The line will be visible in the editor, but to use it for something such as a path, you will need to get various points along the path using the `GetPoint` method.

```csharp
float res = 24; // how many points on the path

BezierCurve curve = gameObject.AddComponent<BezierCurve>();
curve.points = new Vector3[]
{
    new Vector3(1, 1, 1),
    new Vector3(2, 2, 2),
    new Vector3(3, 3, 3)
}

for (int i = 0; i < res; i++)
{
    GameObject sphere = GameObject.CreatePrimitive(PrimitiveType.Sphere);
    sphere.transform.SetParent(bez.transform);
    sphere.transform.position = curve.GetPoint(i / res);
}
```

## CTORs
_None_

## Methods
### public Vector3 GetPoint
Get a `Vector3` point from along the curve, given a 'step' or position out of one, like a percentage.

#### Parameters
* float **t**   
Where on the curve to get the point. This should be the result of dividing the desired point (e.g. `5`) out of the resolution (e.g. `24`) to give `0.2083`.

## Properties
* Vector3[] **points**   
The points of the curve. Should be exactly three array items, if there's any more they will be ignored, any less and you will get an exception.