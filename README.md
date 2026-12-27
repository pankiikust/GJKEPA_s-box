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
using System;
using System.Reflection;

namespace Sandbox;

public sealed class WallTest : GJK_EPA_BCP
{

	public float time_passed = 0f;
	public ModelRenderer model = null;

	private List<Guid> game_obj_lists = new List<Guid>();
	private List<Vector3> current_vertex = new List<Vector3>();
	private Dictionary<Guid, List<Vector3> > cached_vertex = [];

	public List<Vector3> v3_1 = new List<Vector3>();
	public List<Vector3> v3_2 = new List<Vector3>();

	protected override void OnStart()
	{
		base.OnStart();

		model = GameObject.GetComponent<ModelRenderer>();

		foreach (Vertex v in model.Model.GetVertices())
		{
			current_vertex.Add(v.Position);
		}

		foreach ( GameObject obj in Scene.GetAllObjects(true) )
		{
			var model = obj.GetComponent<ModelRenderer>();
			if (!game_obj_lists.Contains(Id) && model != null)
			{
				game_obj_lists.Add( obj.Id );
			}
		}
	}

	private void UpdateVertex()
	{
		cached_vertex.Clear();
		current_vertex.Clear();

		foreach ( Vertex v in model.Model.GetVertices() )
		{
			current_vertex.Add( v.Position );
		}

		foreach ( Guid id in game_obj_lists )
		{
			var obj_ref = Scene.Directory.FindByGuid( id );
			var model = obj_ref.GetComponent<ModelRenderer>();
			if ( id != GameObject.Id )
			{
				cached_vertex.Add( id, new List<Vector3>() );
				foreach ( Vertex v in model.Model.GetVertices() )
				{
					cached_vertex[id].Add( v.Position );
				}
			}
		}
	}

	private Vector3 Move(Vector3 move_dir)
	{
		v3_1.Clear();

		var next_pos = GameObject.WorldPosition + move_dir;

		UpdateVertex();

		if ( current_vertex.Count > 0 && cached_vertex.Count > 0 )
		{
			foreach ( Vector3 v in current_vertex )
			{
				var to_world = GameObject.WorldTransform.PointToWorld( v );
				v3_1.Add( to_world );
			}

			foreach ( KeyValuePair<Guid, List<Vector3>> src in cached_vertex )
			{
				foreach ( Vector3 v in src.Value )
				{
					var game_obj_ref = Scene.Directory.FindByGuid( src.Key );
					var to_world = game_obj_ref.WorldTransform.PointToWorld( v );
					v3_2.Add( to_world );
				}

				var intersected = GJK_EPA_BCP.CheckIntersection( v3_1.ToArray(), v3_2.ToArray(), out Vector3 point, out float depth, out Vector3 normal );

				if ( intersected )
				{
					next_pos -= normal * (depth + 0.03f);
				}


				DebugOverlay.Normal( point, normal, color: default, 1 / 60f, transform: default, true );
				v3_2.Clear();
			}

			return next_pos;
		}

		return Vector3.Zero;
	} 

	protected override void OnUpdate()
	{
		time_passed += Time.Delta;

		if ( time_passed > 1/60f )
		{
			time_passed = 0f;
			var pos = Move(Vector3.Forward * 1f);

			GameObject.WorldPosition = pos;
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
