![Modelular banner image](../../images/Modelular/ModelularBanner.png)

<center><iframe width="720" height="415"
src="https://www.youtube.com/embed/Gwh0HKWGdIw">
</iframe></center>

!["Made with Unity" logo](../../images/Modelular/MadeWithUnity.png)

## What is Modelular ?

**Modelular is a procedural modeling tool for Unity, based on modifiers.**

It focuses mainly on :
- **Extending** the default set of **3D primitives** provided by Unity
- Making sure that these primitives can fit different purposes by being **configurable**
- Allowing complex assembly of said primitives to make **blockout assets**
- Allowing the user to **save meshes** as reusable assets

## How does it work on the user side ?

### Adding meshes

In it's current form, users can **define Modelular meshes inside Unity's inspector**.
The Modelular mesh component features over 20 modifiers helping the user configure their mesh how they like.

![A quick preview at the mesh setup in Unity's inspector window](../../images/Modelular/SetupExample.gif)

### Configuring meshes

Each modifier has a set of parameters that can be modified from the inspector.
Here's a look at the torus's parameters :
![GIF showing how the user can configure a primitive inside the inspector](../../images/Modelular/ConfigurationExample.gif)

### Adding modifiers

A modelular mesh can consist of several modifiers.
Let's add a material modifier, and a UV tiling modifier :

![GIF showing how modifiers can be added to modify the mesh](../../images/Modelular/ModifiersExample.gif)

**Watch how different primitives can be configured to suit specific needs**
<center><iframe width="720" height="415"
src="https://www.youtube.com/embed/ObpXGyotW0Q">
</iframe></center>

### Exploring possibilities

Although the set of modifiers is limited for now, there still is the possibility to generate interesting and/or useful shapes.

![GIF showing how modifiers can be used to generate a circular fence](../../images/Modelular/CircularFence.gif)

## How does it work under the hood ?

Modelular generates an empty mesh, and passes it through a list of modifiers.
Each modifier takes the mesh modified by the previous modifier as input, and applies modifications to it.
Modifiers can add, delete or modify geometry, alter UVs, vertex colors, normals etc.

**They are designed to operate efficiently at runtime.**

### Optimizing the Modelular mesh

Modifying meshes multiple times per regeneration can be costly, especially when Modelular has to run over thousands, or hundreds of thousands of vertices.
To accomodate for this, meshes are defined using a **data-oriented pattern : The Structure of Arrays (SoA)**

Each mesh can consist of several submeshes defined like so :

```cs
public struct SubmeshData
{
    public Vector3[] positions;
    public Vector3[] normals;
    public Color[] colors;
    public Vector2[] UV0;
    public Vector2[] UV1;
    public Vector2[] UV2;
    public Vector2[] UV3;
    public int[] triangles;
    public short ID;
}
```

### Applying modifications

Modifiers "bake" their effect onto the stack's previous result.

Here is how the "Flip normal" modifier is defined :

```cs
[ModelularInterface("Normals/Flip", 20)]
public class Flip : Modifier, IModifier
{
    #region Parameters
    public string TargetSelectionGroup { get; set; }
    [ModelularDefaultValue("true")]
    public bool FlipFaces { get; set; } = true;
    [ModelularDefaultValue("true")]
    public bool FlipNormals { get; set; } = true;

    #endregion
    public override StackElement Bake(StackElement previousResult)
    {
        if (FlipFaces) previousResult.ReplacePolygons((p) => FlipFace(p), TargetSelectionGroup);
        if (FlipNormals) previousResult.ReplaceVertices((vert) => vert.Flipped(), TargetSelectionGroup);
        return previousResult;
    }

    private Polygon FlipFace(Polygon polygon)
    {
        var result = new Polygon(polygon);
        for (int i = 0; i < polygon.triangles.Count / 3; i++)
        {
            int temp = polygon.triangles[i * 3 + 1];
            result.triangles[i * 3 + 1] = polygon.triangles[i * 3 + 2];
            result.triangles[i * 3 + 2] = temp;
        }
        return result;
    }
}
```

Note the ```ModelularInterface``` and ```ModelularDefaultValue``` help specifying how the modifier will be sorted in the _Add modifier_ menu, and which default value each property will take. This way, modifiers work out of the box and do not require any cumbersome setup before showing results, leading to faset iteration times.

The ```StackElement``` object has several utility methods, like ```StackElement.ReplacePolygons(Func<Polygon, Polygon> operation)``` or ```StackElement.ReplaceVertices(Func<Vertex, Vertex> operation)``` to help applying modifications easily from the modifier scripts.

### Possible improvements

Both Modelular's front and back end could be improved in many ways. I hope to find time to improve this tool in the future, but for now time has not been on my side.

**User frontend** could be heavily improved to facilitate ease of use :
- Adding **handles in the scene view** for more visual edition
- Making the modifier stack a bit more visual to quickly grasp it's content
- Even further, turning the inspector edition window into it's **own separate window** for better legibility
- And even more than that, **turning Modelular meshes into assets** rather than components, to make them easily reusable, exportable, and editable

But the **back-end** is what I wish to improve most :
- **Adding modifiers**
- Improving selection sets to **localize effects** rather than having them affect the whole mesh
- **Detecting modifiers** that are adjacent to each other in the stack, and that have similar effects **to combine them together** before iterating over all the data and effectively applying them

And finally, if I could, and if I really had the time, I'd do the following
- **Rewrite Modelular** from scratch, **in C++** rather than C# **for finer memory management**
- Making it portable to any engine or software by embedding it in a **Dynamic Link Library (DLL)** with it's own Application Programming Interface (API)
- Make better use of **data-oriented programming**, and taking advantage of **SIMD architecture** for improved performance.


## Find it on Artstation

<center> 
	<a href="https://www.artstation.com/artwork/6L9ZLr">
	<img src="../../images/Modelular/Miniature.png" alt="Modelular's artstation post's cover image" height="400">
	</a>
</center>