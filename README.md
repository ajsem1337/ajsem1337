<p align="center">
  <img src="assets/banner.svg" alt="ajsem — Linux, self-hosting and small useful tools" width="100%" />
</p>

<p align="center">
  IT support by day. Linux, self-hosting and side projects after hours.<br />
  Usually fixing something. Occasionally breaking it first. 🐈<br />
  Off the keyboard: games, cats and keeping an old Volvo alive.
</p>

<p align="center">
  <a href="https://www.kernel.org/"><img src="https://img.shields.io/badge/Linux-161B22?style=for-the-badge&amp;logo=linux&amp;logoColor=F2C9DC" alt="Linux" /></a>
  <a href="https://archlinux.org/"><img src="https://img.shields.io/badge/Arch_Linux-161B22?style=for-the-badge&amp;logo=archlinux&amp;logoColor=F2C9DC" alt="Arch Linux" /></a>
  <a href="https://fishshell.com/"><img src="https://img.shields.io/badge/fish-161B22?style=for-the-badge&amp;logo=fishshell&amp;logoColor=F2C9DC" alt="fish shell" /></a>
  <a href="https://www.docker.com/"><img src="https://img.shields.io/badge/Docker-161B22?style=for-the-badge&amp;logo=docker&amp;logoColor=F2C9DC" alt="Docker" /></a>
</p>

<p align="center">
  <a href="https://nakocloud.net">nakocloud.net ↗</a>
</p>

### Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ajsem1337/package-menu"><img src="assets/projects/package-menu.svg" alt="package-menu" width="100%" /></a><br />
      Browse, install, update, downgrade and remove Arch Linux packages.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ajsem1337/system-menu"><img src="assets/projects/system-menu.svg" alt="System Menu" width="100%" /></a><br />
      A Noctalia bar menu for your terminal, system monitor and package manager.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ajsem1337/launch-profiles"><img src="assets/projects/launch-profiles.svg" alt="Launch Profiles" width="100%" /></a><br />
      A Millennium plugin that lets Steam ask how to start a title.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ajsem1337/vice-mission-replay"><img src="assets/projects/vice-mission-replay.svg" alt="Mission &amp; Moments Replay" width="100%" /></a><br />
      Native PengVIn port of the mission replay mod by bwcon.
    </td>
  </tr>
</table>

Smaller ones: [Custom Cursor Installer](https://github.com/ajsem1337/CustomCursorInstaller) for Windows,
[Steam License Cleanup](https://github.com/ajsem1337/Steam-License-Cleanup), [Amuse local widget](https://github.com/ajsem1337/amuse-local-widget) for OBS
and [avatars from initials](https://github.com/ajsem1337/avatary-canon).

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
