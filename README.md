<h1 align="center">Tennis4DWM</h1>
<h3 align="center">A World Model for Monocular 4D Tennis Reconstruction</h3>

<p align="center">
  <a href="https://huggingface.co/spaces/sosppxo/Tennis4D-Demo"><strong>Try the interactive demo on Hugging Face ↗</strong></a>
</p>

Tennis4DWM turns a single match video into a 3D rally you can replay from any angle. The ball, players, and rackets move together on the same timeline as the original footage.

<p align="center">
  <strong>≈ 2 cm</strong> median 3D error in ball bounce location
</p>

[![The broadcast and a synchronized 3D replay showing the ball’s path, bounce, and estimated speed](assets/follow.png)](https://huggingface.co/spaces/sosppxo/Tennis4D-Demo)

## One rally, three perspectives

At **2.72 seconds**, the ball has just bounced and the near player is preparing to return it. The follow view above traces the ball’s flight. Pause at the same instant and move the camera to see how the shot sets up the return.

| Free view | Player close-up |
| :--- | :--- |
| ![An elevated view of the ball’s path across the net and toward the near baseline](assets/orbit.png) | ![A close-up of the near player preparing the racket for the return](assets/player.png) |
| Rotate the court to see where the ball landed relative to the lines. | Move behind the receiver to inspect the stance and racket position before contact. |

## Explore a point

1. Open the [demo](https://huggingface.co/spaces/sosppxo/Tennis4D-Demo), upload an MP4 rally clip, and select **重建回合** (Reconstruct rally).
2. Scrub the shared timeline or step through the bounce frame by frame.
3. Switch to **自由** (Free view) to orbit the court, then move in for a closer look at the receiver’s swing.
