# Sphere Type <a name="SphereType"/>
Before I start generating the planet mesh. I will have to decide what kind of sphere to use. This could be an uv-sphere, normalized cube, spherified cube or an Icosahedron. Based on some examples and pros and cons, I decided to go with the spherified cube. At the bottom of the source (Cajaraville, 2019) there are multiple examples. One of the main reasons was that you can easily tweak the detail of one region of the sphere; when using a spherified cube. Why not use a normalized cube, you would think. This has to do with the size of the faces when getting close to an edge as visible in the image below.

![Visualization of the surface distance error](https://miro.medium.com/max/1024/1*9cp6RM7HroFAoHr7sBY-hQ.jpeg)

## Development <a name="TypeDevelopment"/>
The code for generating the mesh is almost the for both the normalized and spherified cube; since we are basically first generating the cube and afterwards translate the vertex. The code snippet generates a basic cube based on a resolution value. When the resolution is equal to 4, the actual number of vertices of a single face is 4x4.

```cs
axisA = new Vectori(localUp.y, localUp.z, localUp.x);
axisB = Vectori.Cross(localUp, axisA);

for (int y = 0, i = 0; y < resolution; y++)
{
    for (int x = 0; x < resolution; x++, i++)
    {
        Vector2 percent = new Vector2(x, y) / (resolution - 1);
        Vectori pointOnUnitCube = localUp + axisA * (percent.x - .5f) * 2 + axisB * (percent.y - .5f) * 2;
        vertices[i] = pointOnUnitCube;

        if (x != resolution - 1 && y != resolution - 1)
        {
            triangles[triIndex] = i;
            triangles[triIndex + 1] = i + resolution + 1;
            triangles[triIndex + 2] = i + resolution;

            triangles[triIndex + 3] = i;
            triangles[triIndex + 4] = i + 1;
            triangles[triIndex + 5] = i + resolution + 1;
            triIndex += 6;
        }

        float offsetX = ((localUp.x + localUp.z) + 1) * (1 / 3);
        float offsetY = localUp.y / 2;

        uvs[i] = new Vector2(
            (x / resolution) / 3f + offsetX,
            (y / resolution) / 2f + offsetY
        );
    }
}
```

To change the cube to a normalized sphere, we have to add one line.
```cs
// When creating a normalized sphere 
Vectori pointOnUnitSphere = pointOnUnitCube.normalized;

// For creating a spherified cube
// Based on the math/psuedo code from https://medium.com/@oscarsc/four-ways-to-create-a-mesh-for-a-sphere-d7956b825db4
Vectori pointOnUnitSphere = Vectori.zero;
pointOnUnitSphere.x = p.x * Mathf.Sqrt(1f - p2.y * .5f - p2.z * .5f + p2.y * p2.z / 3f);
pointOnUnitSphere.y = p.y * Mathf.Sqrt(1f - p2.x * .5f - p2.z * .5f + p2.z * p2.x / 3f);
pointOnUnitSphere.z = p.z * Mathf.Sqrt(1f - p2.x * .5f - p2.y * .5f + p2.x * p2.y / 3f);
```

## Result <a name="TypeResult"/>
![Sphere Meshes | Left is normalized cube & Right is spherified cube](https://cdn.discordapp.com/attachments/386282954818715658/895253787416096798/unknown.png)

# Noise <a name="Noise"/>
https://medium.com/nerd-for-tech/making-a-seamless-perlin-noise-in-c-4cfc12a90f93
https://code2d.wordpress.com/2020/07/21/perlin-noise/

## Development <a name="NoiseDevelopment"/>


## Result <a name="NoiseResult"/>
![Planets with simplex noise](https://cdn.discordapp.com/attachments/386282954818715658/895251323954528286/unknown.png)

# References
[Cajaraville, O. S. (2019, May 19), Medium - Four Ways to Create a Mesh for a Sphere](https://medium.com/@oscarsc/four-ways-to-create-a-mesh-for-a-sphere-d7956b825db4)

[Flick, J., Cat Like Coding](https://catlikecoding.com/unity/tutorials/cube-sphere/)