<p align="center">
  <img src="assets/banner.svg" alt="ajsem — Linux, self-hosting and small useful tools" width="100%" />
</p>

<p align="center">
  IT support by day. Linux, self-hosting and side projects after hours.<br />
  Usually fixing something. Occasionally breaking it first. 🐈
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Linux-161B22?style=for-the-badge&amp;logo=linux&amp;logoColor=F2C9DC" alt="Linux" />
  <img src="https://img.shields.io/badge/Arch_Linux-161B22?style=for-the-badge&amp;logo=archlinux&amp;logoColor=F2C9DC" alt="Arch Linux" />
  <img src="https://img.shields.io/badge/fish-161B22?style=for-the-badge&amp;logo=fishshell&amp;logoColor=F2C9DC" alt="fish shell" />
</p>

<p align="center">
  <a href="https://nakocloud.net">nakocloud.net ↗</a>
</p>

### Things I work on

- **Linux & self-hosting** — my desktop, services and whatever needs fixing next.
- **Useful little tools** — diagnostics, scripts and automating repetitive chores.
- **Web experiments** — building and tinkering with [nakocloud.net](https://nakocloud.net).
- **Off the keyboard** — games, cats and keeping an old Volvo alive.

### Projects

<p>
  <a href="https://github.com/ajsem1337/package-menu"><img src="assets/icons/package-menu.svg" alt="" width="48" height="48" align="left" hspace="12" /></a>
  <a href="https://github.com/ajsem1337/package-menu"><b>package-menu</b></a><br />
  Browse, install, update and remove Arch Linux packages from the terminal.
</p>

<p>
  <a href="https://github.com/ajsem1337/system-menu"><img src="assets/icons/system-menu.svg" alt="" width="48" height="48" align="left" hspace="12" /></a>
  <a href="https://github.com/ajsem1337/system-menu"><b>System Menu</b></a><br />
  A Noctalia bar menu for your package manager, system monitor and terminal.
</p>

<p>
  <a href="https://github.com/ajsem1337/vice-mission-replay"><img src="assets/icons/vice-mission-replay.svg" alt="" width="48" height="48" align="left" hspace="12" /></a>
  <a href="https://github.com/ajsem1337/vice-mission-replay"><b>Mission &amp; Moments Replay</b></a><br />
  Replay finished GTA VI story missions in PengVIn on Linux. A port of the mod by bwcon.
</p>

<p>
  <a href="https://github.com/ajsem1337/launch-profiles"><img src="assets/icons/launch-profiles.svg" alt="" width="48" height="48" align="left" hspace="12" /></a>
  <a href="https://github.com/ajsem1337/launch-profiles"><b>Launch Profiles</b></a><br />
  Several launch options for one Steam title, with Millennium.
</p>

### Found and reported

| Project | What was wrong |
| :--- | :--- |
| [Wine](https://bugs.winehq.org/show_bug.cgi?id=60868) | Mapping memory got slower with every view a program kept open. Found while chasing low FPS in GTA VI on Linux, [fixed](https://gitlab.winehq.org/wine/wine/-/commit/3217449b1f719c8f7a73a6de768df536495ddcbf) in Wine 11.23. |
| [Wine](https://bugs.winehq.org/show_bug.cgi?id=60892) | A guard page right above a thread's stack was treated as part of the stack, so programs never got its exception. A regression, [fixed](https://gitlab.winehq.org/wine/wine/-/commit/45d4eab6918b221e639767c68928ae9141435e62) in Wine 12.0-rc3. |
| [dxil-spirv](https://github.com/HansKristian-Work/dxil-spirv/issues/388) | Some shaders could crash the converter with a stack overflow. Fixed. |

### Feeding the snake

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/github-snake.svg" />
  <img alt="An animated snake eating my GitHub contribution graph" src="assets/github-snake.svg" width="100%" />
</picture>

<p align="center"><sub>Powered by curiosity, Linux and cats.</sub></p>
