<h1 align="center">Tennis 4D</h1>

<p align="center"><strong>A Physics World Model for Monocular 4D Tennis Reconstruction</strong></p>

<p align="center">
  <a href="https://whynotgit2025.github.io/Tennis4DWM/"><img src="docs/links/project.svg" alt="Project page" height="29"></a>
  <a id="paper" name="paper"><img src="docs/links/paper.svg" alt="Paper · Coming soon" height="29"></a>
  <a href="https://github.com/WhynotGit2025/Tennis4DWM"><img src="docs/links/code.svg" alt="Code · GitHub" height="29"></a>
  <a href="mailto:meiyifan@stu.xmu.edu.cn"><img src="docs/links/email.svg" alt="Email meiyifan@stu.xmu.edu.cn" height="29"></a>
</p>

<p align="center">
  <a href="https://whynotgit2025.github.io/Tennis4DWM/films/tennis-4d-en.mp4?v=perspective">Watch the film</a> &nbsp;·&nbsp;
  <a href="https://whynotgit2025.github.io/Tennis4DWM/films/tennis-4d-zh.mp4?v=perspective">中文宣传片</a>
</p>

**Tennis 4D** turns a single match video into a 4D replay of the rally. Pause at racket contact, move the camera to the sideline, and follow the ball over the net to its first bounce. The players, rackets and ball share the same 3D scene and timeline.

One camera keeps capture costs low. On **a single CPU**, the model reconstructs an entire rally in about **4× the rally duration**, with **1.33 cm** bounce position accuracy.

<p align="center">
  <a href="#rally-replay">Replay</a> &nbsp;·&nbsp;
  <a href="#performance">Performance</a> &nbsp;·&nbsp;
  <a href="#training-data">Training data</a> &nbsp;·&nbsp;
  <a href="#tennis-simulator">Simulator</a> &nbsp;·&nbsp;
  <a href="#roadmap">Roadmap</a>
</p>

## Rally replay

![A single-camera grass court rally on the left and the synchronized 4D reconstruction on the right.](docs/media/grass-motion.webp)

<p align="center"><sub>Original footage on the left &nbsp;·&nbsp; Synchronized 4D replay on the right</sub></p>

<details>
<summary><strong>View a hard-court rally</strong></summary>

![A hard-court rally and its synchronized 4D replay from a moving viewpoint.](docs/media/hard-motion.webp)

</details>

## Performance

| Metric | Result |
| :--- | ---: |
| Bounce position accuracy | **1.33 cm** |
| Ball speed accuracy | **2.28 km/h** |
| Trajectory accuracy | **6.69 cm** |
| Trajectory coverage | **&gt;99.95%** |
| Points within 5 cm | **&gt;85%** |
| Reconstruction time | **≈4×** rally duration |

## Training data

We built two datasets to train our physics world model. Real matches capture variations in camera motion, lighting and occlusion. Our tennis simulation game provides the full 3D path of the ball, including the parts a single camera cannot see.

| Source | Approximate scale | What it captures |
| :--- | ---: | :--- |
| Real match footage | **100,000** samples | Player movement and ball flight across broadcast views |
| Tennis simulation game | **1 million** samples | Full 3D trajectories, racket contacts and bounces |

## Tennis simulator

The simulator lets us change the camera while keeping the shot fixed. Each pair below shows the same instant from two viewpoints.

| Court view | Racket contact |
| :---: | :---: |
| ![A night serve seen from the stands](assets/simulator/serve-court.jpg) | ![The same serve at contact, seen from behind the server](assets/simulator/serve-contact.jpg) |
| ![A daytime forehand seen from the baseline](assets/simulator/forehand-player.jpg) | ![Close-up of the ball at the strings during the same forehand](assets/simulator/forehand-contact.jpg) |

## Roadmap

- [ ] **Trial API** · Open preview access for single-camera videos (coming soon).
- [ ] **Model weights** · Release the complete trained model weights under an open license.
- [ ] **Model updates** · Publish new versions with release notes.
- [ ] **Datasets and simulator** · Make the datasets and the tennis simulation game available under their respective access agreements.

## Contact

[meiyifan@stu.xmu.edu.cn](mailto:meiyifan@stu.xmu.edu.cn)
