# Sphere Type <a name="SphereType"/>
Before I start generating the planet mesh. I will have to decide what kind of sphere to use. This could be an uv-sphere, normalized cube, spherified cube or an Icosahedron. Based on some examples and pros and cons, I decided to go with the spherified cube. At the bottom of the source (Cajaraville, 2019) there are multiple examples. One of the main reasons was that you can easily tweak the detail of one region of the sphere; when using a spherified cube. Why not use a normalized cube, you would think. This has to do with the size of the faces when getting close to an edge as visible in the image below.

![Visualization of the surface distance error](https://miro.medium.com/max/1024/1*9cp6RM7HroFAoHr7sBY-hQ.jpeg)

# Noise <a name="Noise"/>
https://medium.com/nerd-for-tech/making-a-seamless-perlin-noise-in-c-4cfc12a90f93
https://code2d.wordpress.com/2020/07/21/perlin-noise/

# References
[Cajaraville, O. S. (2019, May 19), Medium - Four Ways to Create a Mesh for a Sphere](https://medium.com/@oscarsc/four-ways-to-create-a-mesh-for-a-sphere-d7956b825db4)

[Flick, J., Cat Like Coding](https://catlikecoding.com/unity/tutorials/cube-sphere/)