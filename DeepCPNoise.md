[[images/DeepCPNoise.png]]

Generates a 3D or 4D noise mask from Deep position data, for use in other DeepC nodes. Much better than the builtin Nuke noise options, this is based on the FastNoise library. Critically, it offers 4D fractal noise, so your 3D noise pass can evolve across a 4th dimension over time without sliding.

Includes:

- 4D simplex noise
- 3D cellular noise (many varieties)
- 3D value noise
- 3D perlin noise
- 3D cubic noise

----
Demo on youtube:

<a href="https://youtu.be/0MBihjnxy3U" title="Youtube Demo">
  <p align="center">
    <img width="75%" src="https://img.youtube.com/vi/0MBihjnxy3U/maxresdefault.jpg" alt="Youtube Demo"/>
  </p>
</a>