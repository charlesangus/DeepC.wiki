[[images/DeepCworld.png]]

Generates world position data from straight Deep renders and a Camera node. Useful if your 3D render doesn't come with a Deep position pass. Just pipe in the Camera, choose the channels to stick the World Position data in, and there you are! Can output premultiplied position data (like most renderers), or unpremultiplied position data (like the ScanlineRender node).

Because DeepCWorld uses the NDK, it can add channels freely to the Deep stream without using hacks (like the Constant->Shuffle->DeepToImage->DeepMerge trick), and it can easily grab the data it needs from the Camera node just by plugging it in.

----
Demo on youtube:

<a href="https://youtu.be/nL6vVeTC5zA" title="Youtube Demo">
  <p align="center">
    <img width="75%" src="https://img.youtube.com/vi/nL6vVeTC5zA/maxresdefault.jpg" alt="Youtube Demo"/>
  </p>
</a>