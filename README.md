# GJKEPA s&box
Pure C# 3D implementation of GJK and EPA algoritms. forked from exatb 

The GJK_EPA_BСP class implements the Gilbert-Johnson-Keerthi (GJK) algorithm and the Expanding Polytope Algorithm (EPA) for collision detection between convex polyhedra.
It provides methods to check for intersection between two polyhedra and to compute the contact point, penetration depth, and contact normal if an intersection occurs.
The class also includes support for debugging and visualization of the algorithms' processes.
The implementation of GJK was taken and adapted from the article https://winter.dev/articles/gjk-algorithm.
The implementation of EPA was taken and adapted from the article https://winter.dev/articles/epa-algorithm.
To determine the contact point, the barycentric coordinates of the projection of the origin were used.

You can use it very simply! Just call the `CheckIntersection` function. It returns true if the polyhedra intersect, otherwise false. If true, the contactPoint, penetrationDepth, and contactNormal out parameters are set.

# Use Cases
most of the time EPA is used for physics-related problem, The difference between this with raycast/shapecasting is how excellent it does at checking intersections, raycast/shapecasting does not work at velocity of 0 but EPA does because it runs continuously but may suffer a slow performance, it is also useful for solving character controller when built-in source failed to check what collided, This is used in PSC named as "Contact-based Collide and Slide" (CCaS) 

# Usage
```csharp
using System.Reflection;

namespace Sandbox;

public sealed class WallTest : GJK_EPA_BCP
{
	protected override void OnUpdate()
	{

		var model = GameObject.GetComponent<ModelRenderer>();


		foreach ( ModelRenderer obj in Scene.GetAllComponents<ModelRenderer>() )
		{
			var deb_sphere = new Sphere( Vector3.Zero, 5 );
			var vert = model.Model.GetVertices();
			var vert2 = obj.Model.GetVertices();

			var v3_1 = new List<Vector3>();
			var v3_2 = new List<Vector3>();

			foreach ( Vertex v in vert )
			{
				var to_world = GameObject.WorldTransform.PointToWorld( v.Position );
				v3_1.Add( to_world );
			}

			foreach ( Vertex v in vert2 )
			{
				var to_world = obj.WorldTransform.PointToWorld( v.Position );
				v3_2.Add( to_world );
			}

			Gizmo.Draw.IgnoreDepth = true;
			GJK_EPA_BCP.CheckIntersection( v3_1.ToArray(), v3_2.ToArray(), out Vector3 point, out float depth, out Vector3 normal );
			DebugOverlay.Sphere( deb_sphere, Color.Red, 0f, new Transform( point ), true );
			Gizmo.Draw.Arrow( point, point + normal, 50f, 3f );
		}
	}
}
```

Parameters:
```
polyhedron1 - An array of Vector3 representing the vertices of the first polyhedron (origin object)

polyhedron2 - An array of Vector3 representing the vertices of the second polyhedron (others)

contactPoint - The point of contact between the two polyhedra if an intersection occurs

penetrationDepth - The depth of penetration between the two polyhedra if an intersection occurs

contactNormal - The normal of the contact point between the two polyhedra if an intersection occurs
```
![Ground and wall handling](https://github.com/pankiikust/GJKEPA_s-box/blob/main/Screenshot%202026-12-26%20014042.png)
![More than 2 objects](https://github.com/pankiikust/GJKEPA_s-box/blob/main/Screenshot%202026-12-26%20014223.png)
![Example of using](https://github.com/exatb/GJKEPA/blob/main/screen.jpg)
