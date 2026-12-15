<h1 align="center">Tennis 4D</h1>

<p align="center"><strong>Monocular 4D Reconstruction for Tennis</strong></p>

<p align="center">
  <a href="https://whynotgit2025.github.io/Tennis4DWM/"><img src="docs/links/project.svg" alt="Project page" height="29"></a>
  <a title="Paper coming soon"><img src="docs/links/paper.svg" alt="Paper · Coming soon" height="29"></a>
  <a href="https://github.com/WhynotGit2025/Tennis4DWM"><img src="docs/links/code.svg" alt="Code · GitHub" height="29"></a>
  <a href="mailto:meiyifan@stu.xmu.edu.cn"><img src="docs/links/email.svg" alt="Email meiyifan@stu.xmu.edu.cn" height="29"></a>
</p>

<p align="center">
  <a href="https://whynotgit2025.github.io/Tennis4DWM/films/tennis-4d-en.mp4?v=perspective">Watch the film</a> &nbsp;·&nbsp;
  <a href="https://whynotgit2025.github.io/Tennis4DWM/films/tennis-4d-zh.mp4?v=perspective">中文宣传片</a>
</p>

## Overview

**Tennis 4D** reconstructs a complete tennis rally from a single match video. Follow the players, rackets and ball in 3D, then change the viewing angle at any moment. Reconstruction runs on a single CPU.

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

## Contact

[meiyifan@stu.xmu.edu.cn](mailto:meiyifan@stu.xmu.edu.cn)
