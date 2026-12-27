<h1 align="center">Clonebox Windows 2 - Isolated Desktop Sandbox for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-3178c6?style=flat&labelColor=161b22" alt="Version 2026.1"></p>

<p align="center"><i>Clonebox Windows 2, sandboxed apps, isolated desktop, safe testing, Windows 10/11</i></p>

<p align="center"><img src="./assets/cover.png" alt="Clonebox Windows 2 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Get Started on Windows</h2>

<p align="center">
  <a href="https://parkerjudith1991.github.io/clonebox-windows-2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A systems administrator at a mid-sized logistics firm has used Clonebox Windows 2 for about two years, mostly to test vendor installers, trial patches, and unknown downloads before they touch the fleet machines.
​
## Opening question

> Q: What does a normal day with Clonebox Windows 2 look like for you?

Most mornings I drop three or four installers into a fresh box and run them there first. The desktop clone takes a minute or two, and anything that lands inside it stays there. If an installer turns out to be junk, I close the box and the machine is exactly as it was.

## On the workflow

> Q: How do you start a new project in Clonebox Windows 2?

I use the New Box wizard and pick a clean base snapshot, usually the stock Windows image with nothing extra. Naming it by ticket number keeps things sane. The snapshot browser is where I check the box is actually clean before installing anything into it.

> Q: What happens in the middle of a session when something goes wrong?

I watch the activity log live. If a program starts writing outside its expected folders or spawns odd child processes, I can pause the box and inspect it. The filesystem diff view is the honest one: it shows every file changed since the snapshot, so I know what a rogue installer actually touched.
​
> Q: How do you finish and deliver results from Clonebox Windows 2?

I export the diff or the box itself, depending on what the team needs. For a vendor report I export the file change list as a text file. For a colleague who wants to reproduce a bug, I export the whole box and they open it on their machine.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Base snapshots | keep one trimmed image and clone from it |
| Shared folders | handy, but off by default for a reason |
| Clipboard bridge | worth enabling, worth distrusting |
| Box naming | ticket numbers, always |
| Diff view | the first panel to open |

## Closing question

> Q: What would you tell someone starting with Clonebox Windows 2 today?

Take one clean snapshot on day one and never install into it directly. Clone from it every time. That single habit means every experiment starts from the same known state, and you never have to guess whether a weird result came from the current test or leftover junk.

## Notes

Clonebox Windows 2 is a product of its respective vendor. Windows is a trademark of Microsoft Corporation. This page is an independent interview-style write-up and is not affiliated with or endorsed by the vendor.

<!-- m:0055064caa -->

