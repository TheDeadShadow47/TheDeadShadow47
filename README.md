<div align="center">

![banner](./assets/banner.svg)

<br>

![C](https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=000000&style=for-the-badge)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?logo=c%2B%2B&logoColor=white&style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white&style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=000000&style=for-the-badge)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB&style=for-the-badge)
![React Native](https://img.shields.io/badge/React_Native-20232A?logo=react&logoColor=61DAFB&style=for-the-badge)
![Expo](https://img.shields.io/badge/Expo-000020?logo=expo&logoColor=white&style=for-the-badge)
![SQL](https://img.shields.io/badge/SQL-4479A1?logo=mysql&logoColor=white&style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white&style=for-the-badge)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white&style=for-the-badge)

<br>

<p align="center">
  <a href="mailto:aymenhakkaoui41@gmail.com">
    <img alt="Email" src="https://img.shields.io/badge/EMAIL-0a0a0f?style=for-the-badge&logo=gmail&logoColor=white&labelColor=1a0a12&color=E0115F">
  </a>
  <a href="https://github.com/TheDeadShadow47">
    <img alt="GitHub" src="https://img.shields.io/badge/GITHUB-0a0a0f?style=for-the-badge&logo=github&logoColor=white&labelColor=1a0a12&color=E0115F">
  </a>
  <a href="https://aymenos.netlify.app/">
    <img alt="Portfolio" src="https://img.shields.io/badge/PORTFOLIO-0a0a0f?style=for-the-badge&logo=firefox&logoColor=white&labelColor=1a0a12&color=00fff7">
  </a>
</p>

![](https://komarev.com/ghpvc/?color=E0115F&style=flat-square&username=TheDeadShadow47&label=PROFILE+VIEWS)

</div>

<img src="./assets/divider.svg" width="100%"/>

```
> IDENTITY   :: Aymen HAKKAOUI
> LOCATION   :: Casablanca, Morocco
> INSTITUTE  :: Faculté des Sciences Aïn Chock — B.Sc. Dev. Informatique (2024–2027)
> FOCUS      :: React / React Native · Offline-First Mobile Apps · Systems Programming (C)
> STATUS     :: [ BUILDING ]
```

<img src="./assets/divider.svg" width="100%"/>

## `// ACTIVE BUILDS`

> **Honya** `[React Native · Expo]`
> A plugin-based, offline-first novel reader for Android. LNReader-compatible extension engine, WAL-mode SQLite storage, background download queue, and a 5-language UI with Arabic RTL. Solo project, actively maintained through versioned releases (currently 1.4.0).

> **AymenOS** `[Web]`
> My portfolio, rebuilt as an interactive cyberpunk desktop instead of a scrolling page — boot sequence, a project registry, a working terminal, and a music player, all as separate "apps" inside one interface.

> **Fishy Gains** `[React Native · Expo]`
> Co-developed offline-first workout tracker for lifters. Working alongside a teammate on the local data layer, exercise/routine logic, and progress tracking so the app stays fast and fully usable with zero connectivity.

> **Mini OS Kernel (MiniOS-64)** `[C · x86_64 Assembly]`
> A bare-metal kernel built from scratch — custom bootloader, Real Mode → Long Mode transition, IDT/GDT setup, a bitmap physical memory manager, and hardware drivers (VGA, keyboard, RTC, CPU), all wired into an interactive shell.

<img src="./assets/divider.svg" width="100%"/>

## `// FLAGSHIP PROJECT`

<div align="center">

### 📖 Honya

**Plugin-based, offline-first novel reader · React Native (Expo)**

*Sole Developer & Maintainer*

</div>

Honya is a mobile novel reader that ships with **zero built-in sources**. Every extension comes from a plugin repository you add yourself, is downloaded on demand, and runs inside a sandboxed `new Function` runtime with shadowed globals (`process`, `window`, `document`, etc.) so plugin code can't reach outside its sandbox — it can only call a fixed set of shimmed helpers (`cheerio`, `htmlparser2`, `dayjs`, fetch/storage shims). The plugin format is compatible with the existing [LNReader](https://github.com/LNReader/lnreader) extension ecosystem, so community-maintained sources work in Honya without modification.

**What it does:**
- 🧩 **Plugin repository system** — add any number of extension repositories by URL, install extensions on demand
- 📶 **Offline-first architecture** — chapters download for offline reading, with a persistent, sequential background download queue that keeps working when the app isn't in the foreground
- 📥 **Download Manager** — track, pause, and cancel queued chapter downloads, synced with in-app notifications
- 💾 **WAL-mode SQLite storage** — `expo-sqlite` with a serialized I/O queue for novels, chapters, plugins, and per-chapter reading progress
- 🔄 **Library updates** — manual and automatic update checks, grouped update feed, reading history
- 📚 **Chapter management** — bulk select, filter/sort/display options, continuous-scroll reader
- 🎨 **15 built-in themes** and a hand-rolled Material Design 3 token system
- 🌍 **5 languages** (English, Français, العربية, Deutsch, Italiano) with full Arabic RTL support
- 🆕 **In-app update checking** — checks for new releases and walks through the Android install flow
- 🚀 Built on **Expo SDK 57 / React Native 0.86 / React 19**, with Zustand for state and Expo Router for file-based navigation

Why it's interesting: most reading apps hardcode their sources. Honya inverts that — the app itself knows nothing about where content comes from, so the hard engineering problem is the sandbox (letting untrusted plugin code run safely on-device) and the offline data layer (keeping downloads, read state, and library sync correct without a backend). That's a meaningfully different problem than shipping a UI against a fixed API, and it's the same offline-first, local-data discipline that shows up across my other React Native work.

<img src="./assets/divider.svg" width="100%"/>

## `// AYMENOS`

<div align="center">

**Interactive, OS-inspired developer portfolio**

[Live: aymenos.netlify.app](https://aymenos.netlify.app/)

</div>

AymenOS replaces the usual scrolling portfolio layout with a small desktop environment: a BIOS-style boot sequence on load, then a "desktop" with dedicated sections/apps — **About**, **Projects** (a registry currently mounting 9 project volumes), **Terminal**, **Music**, **Browser**, **Interests**, **Resume**, and **System** — plus a live session/status readout (location, network state, system time). It's deployed on Netlify as a single-page web app.

<img src="./assets/divider.svg" width="100%"/>

## `// PROJECTS`

[![Honya](https://img.shields.io/badge/%E2%96%B6_Honya-React_Native·Expo-00fff7?style=for-the-badge&labelColor=0a0a0f)](https://github.com/TheDeadShadow47/Honya)
[![AymenOS](https://img.shields.io/badge/%E2%96%B6_AymenOS-Live_Site-00fff7?style=for-the-badge&labelColor=0a0a0f)](https://aymenos.netlify.app/)
[![Fishy-Gains](https://img.shields.io/badge/%E2%96%B6_Fishy--Gains-React_Native·Expo-E0115F?style=for-the-badge&labelColor=0a0a0f)](https://github.com/Fish-DeveloperAi/Fishy-Gains)
[![SafarByAriba](https://img.shields.io/badge/%E2%96%B6_SafarByAriba-Live_Site-E0115F?style=for-the-badge&labelColor=0a0a0f)](https://safarbyariba.com/)
[![Mini-OS-Kernel](https://img.shields.io/badge/%E2%96%B6_Mini--OS--Kernel-C-E0115F?style=for-the-badge&labelColor=0a0a0f)](https://github.com/TheDeadShadow47/Mini_os_kernel)
[![Universal-Lead-Dashboard](https://img.shields.io/badge/%E2%96%B6_Lead--Dashboard-JS·Supabase-00fff7?style=for-the-badge&labelColor=0a0a0f)](https://github.com/TheDeadShadow47/Universal-Lead-Dashboard)
[![React-Quiz](https://img.shields.io/badge/%E2%96%B6_React--Quiz-React·Vite-00fff7?style=for-the-badge&labelColor=0a0a0f)](https://github.com/TheDeadShadow47/Quiz-for-learning-js-react-dom-npm)
[![Snakegame-SFML](https://img.shields.io/badge/%E2%96%B6_Snake--SFML-C++-E0115F?style=for-the-badge&labelColor=0a0a0f)](https://github.com/TheDeadShadow47/Snakegame-with-sfml)
[![Student-Grades-System](https://img.shields.io/badge/%E2%96%B6_Grades--System-Python-E0115F?style=for-the-badge&labelColor=0a0a0f)](https://github.com/TheDeadShadow47/Student-Grades-Management-System)

<table>
<tr>
<td>

**[Honya](https://github.com/TheDeadShadow47/Honya)**
<br>
![stars](https://img.shields.io/github/stars/TheDeadShadow47/Honya?style=flat-square&color=E0115F&labelColor=0a0a0f)
![lang](https://img.shields.io/github/languages/top/TheDeadShadow47/Honya?style=flat-square&color=00fff7&labelColor=0a0a0f)

</td>
<td>

**[Fishy-Gains](https://github.com/Fish-DeveloperAi/Fishy-Gains)**
<br>
![stars](https://img.shields.io/github/stars/Fish-DeveloperAi/Fishy-Gains?style=flat-square&color=E0115F&labelColor=0a0a0f)
![lang](https://img.shields.io/github/languages/top/Fish-DeveloperAi/Fishy-Gains?style=flat-square&color=00fff7&labelColor=0a0a0f)

</td>
<td>

**[Mini-OS-Kernel](https://github.com/TheDeadShadow47/Mini_os_kernel)**
<br>
![stars](https://img.shields.io/github/stars/TheDeadShadow47/Mini_os_kernel?style=flat-square&color=E0115F&labelColor=0a0a0f)
![lang](https://img.shields.io/github/languages/top/TheDeadShadow47/Mini_os_kernel?style=flat-square&color=00fff7&labelColor=0a0a0f)

</td>
</tr>
<tr>
<td>

**[Lead-Dashboard](https://github.com/TheDeadShadow47/Universal-Lead-Dashboard)**
<br>
![stars](https://img.shields.io/github/stars/TheDeadShadow47/Universal-Lead-Dashboard?style=flat-square&color=E0115F&labelColor=0a0a0f)
![lang](https://img.shields.io/github/languages/top/TheDeadShadow47/Universal-Lead-Dashboard?style=flat-square&color=00fff7&labelColor=0a0a0f)

</td>
<td>

**[React-Quiz](https://github.com/TheDeadShadow47/Quiz-for-learning-js-react-dom-npm)**
<br>
![stars](https://img.shields.io/github/stars/TheDeadShadow47/Quiz-for-learning-js-react-dom-npm?style=flat-square&color=E0115F&labelColor=0a0a0f)
![lang](https://img.shields.io/github/languages/top/TheDeadShadow47/Quiz-for-learning-js-react-dom-npm?style=flat-square&color=00fff7&labelColor=0a0a0f)

</td>
<td>

**[Snake-SFML](https://github.com/TheDeadShadow47/Snakegame-with-sfml)**
<br>
![stars](https://img.shields.io/github/stars/TheDeadShadow47/Snakegame-with-sfml?style=flat-square&color=E0115F&labelColor=0a0a0f)
![lang](https://img.shields.io/github/languages/top/TheDeadShadow47/Snakegame-with-sfml?style=flat-square&color=00fff7&labelColor=0a0a0f)

</td>
</tr>
<tr>
<td>

**[Grades-System](https://github.com/TheDeadShadow47/Student-Grades-Management-System)**
<br>
![stars](https://img.shields.io/github/stars/TheDeadShadow47/Student-Grades-Management-System?style=flat-square&color=E0115F&labelColor=0a0a0f)
![lang](https://img.shields.io/github/languages/top/TheDeadShadow47/Student-Grades-Management-System?style=flat-square&color=00fff7&labelColor=0a0a0f)

</td>
<td></td>
<td></td>
</tr>
</table>

<img src="./assets/divider.svg" width="100%"/>

## `// TECH STACK`

<table>
<tr>
<td valign="top" width="25%">

**Languages**
- JavaScript
- Python
- C
- C++
- HTML
- CSS
- SQL

</td>
<td valign="top" width="25%">

**Frontend / Mobile**
- React
- React Native
- Expo · Expo Router
- Vanilla JavaScript

</td>
<td valign="top" width="25%">

**Backend / Data**
- SQLite (expo-sqlite, WAL mode)
- Supabase
- Netlify Forms
- Local-first / offline data architecture

</td>
<td valign="top" width="25%">

**Tools**
- Git & GitHub
- VS Code
- npm
- Expo CLI · EAS Build
- Docker (kernel build env)
- QEMU

</td>
</tr>
</table>

<img src="./assets/divider.svg" width="100%"/>

## `// PHILOSOPHY`

```
It is the privilege of the gods to want nothing, and of godlike men to want little.
```

<img src="./assets/divider.svg" width="100%"/>

<div align="center">
<sub><code>[ END OF FILE — TheDeadShadow47 ]</code></sub>
</div>
