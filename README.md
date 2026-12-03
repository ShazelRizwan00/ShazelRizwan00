# SHAZEL RIZWAN

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero/terminal-hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero/terminal-hero-light.svg" />
    <img width="100%" src="./assets/hero/terminal-hero-light.svg" alt="SHAZEL RIZWAN — terminal boot screen" />
  </picture>
</p>

<p align="center">
  <a href="https://www.shazel-rizwan.live/">PORTFOLIO</a> &nbsp;//&nbsp;
  <a href="https://github.com/ShazelRizwan00">GITHUB</a> &nbsp;//&nbsp;
  <a href="https://www.linkedin.com/in/shazel-rizwan/">LINKEDIN</a> &nbsp;//&nbsp;
  <a href="mailto:shazelrizwan00@gmail.com">EMAIL</a>
</p>

<p align="center"><code>SESSION OPEN // CS UNDERGRAD @ NUST // BUILDING IN PUBLIC</code></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/graphics/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/graphics/divider-light.svg" />
  <img width="100%" src="./assets/graphics/divider-light.svg" alt="Section divider" />
</picture>

## 01 // SYSTEM IDENTITY

I'm **Shazel Rizwan**, a Computer Science student at **NUST, Pakistan**. I like owning the whole stack of a problem — the interface, the backend, the data structures under it and the crypto that moves the file — because the fastest way to understand a system is to be responsible for every layer of it.

```text
USER       shazel@nust
ROLE       CS undergrad / software developer
BASE       NUST · Pakistan
STACK      React · TypeScript · Node · Java/Spring · C++ · Python
FOCUS      systems programming · security · backend architecture
MODE       learn() -> build() -> debug() -> repeat()
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/graphics/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/graphics/divider-light.svg" />
  <img width="100%" src="./assets/graphics/divider-light.svg" alt="Section divider" />
</picture>

## 02 // SELECTED BUILDS

> Four builds, four different problem spaces. Every claim below is checkable in the source.

<table>
<tr>
<td width="50%" valign="top">

### FORGE

<sub><code>01 // 3D CONFIGURATOR · LIVE</code></sub>

A studio-style configurator where a desktop PC is assembled, inspected and customised in a real-time WebGL viewport — nine part slots, and equipping a part swaps in its actual geometry.

The model is the interesting part: a seeded catalogue with per-part compatibility rules, an inspector that explains every verdict, a Zustand store driving both, and tests that run headless over domain logic **and** 3D geometry.

**Stack:** React · TypeScript · three.js · React Three Fiber · GSAP · Tailwind · Vitest

[LIVE ↗](https://3dsample-nine.vercel.app/) &nbsp;//&nbsp; [SOURCE ↗](https://github.com/ShazelRizwan00/FSample)

</td>
<td width="50%" valign="top">

### DiskScope

<sub><code>02 // SYSTEMS · C++17</code></sub>

A Windows disk-space analyzer: scan a drive, then rank every folder by inclusive size, with a desktop UI and a searchable Top-K table.

Nothing interesting is delegated — an N-ary directory tree with post-order size aggregation and a max binary heap written from scratch (no STL heap algorithms), rounded off with a visualizer that replays recorded frames of the real heap operations instead of a decorative animation.

**Stack:** C++17 · Dear ImGui · CMake · Worker-thread scanner

[SOURCE ↗](https://github.com/ShazelRizwan00/DiskScope)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### SecureStream

<sub><code>03 // APPLIED CRYPTO · MEASURED</code></sub>

End-to-end encryption for large files: chunk the file, encrypt each chunk with AES-256-GCM, derive the key from a password with Argon2id, then move the `.secure` container over plain TCP.

It doesn't invent a cipher — it implements and measures known ones, and the repo ships the benchmark that justifies the design: peak RSS and encrypt throughput, chunked versus whole-file, median of three trials.

**Stack:** Python · AES-256-GCM · Argon2id · TCP

[SOURCE ↗](https://github.com/ShazelRizwan00/Secure-Stream)

</td>
<td width="50%" valign="top">

### PitLane

<sub><code>04 // DATA APP · LIVE</code></sub>

A 2026 Formula 1 dashboard: season progress, race calendar, classifications, and driver and constructor standings, with a client-side cache and no background polling.

Zero mock data is a hard rule here — when the upstream API fails you get a real error state and a retry, never invented numbers. Strict TypeScript across every API transform, and resilient error states instead of placeholder charts.

**Stack:** React · TypeScript · Vite · Recharts · Tailwind

[LIVE ↗](https://pit-lane-zeta.vercel.app/) &nbsp;//&nbsp; [SOURCE ↗](https://github.com/ShazelRizwan00/PitLane)

</td>
</tr>
</table>

<p align="center">
  <sub><code>ALSO LIVE RIGHT NOW</code></sub><br/>
  **CrewSpace** — a team collaboration workspace for shared team workflows · <a href="https://crewspace.runs-on.dev/">LIVE DEMO ↗</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/graphics/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/graphics/divider-light.svg" />
  <img width="100%" src="./assets/graphics/divider-light.svg" alt="Section divider" />
</picture>

## 03 // ARCHIVE

<details>
<summary><b>INSPECT ARCHIVE</b> — five more public builds, plus one concept still taking shape</summary>

<br />

| Build | Stack | What it is |
| :--- | :--- | :--- |
| [Logistics-System](https://github.com/ShazelRizwan00/Logistics-System) | Java 21 · Spring Boot · Spring Security | Order, shipment and delivery lifecycle management with JWT auth and three roles (customer, delivery agent, admin), plus a built-in web frontend. |
| [Murder-Mystery](https://github.com/ShazelRizwan00/Murder-Mystery) | C++ · Raylib | A deduction game with a real game loop: read every suspect's statement, then commit to a verdict. |
| [Fractal-Design](https://github.com/ShazelRizwan00/Fractal-Design) | Python · Matplotlib | A Sierpiński triangle generated with the chaos game — a point repeatedly moving halfway toward a random vertex. |
| [DSA-Lab](https://github.com/ShazelRizwan00/DSA-Lab) | C++ | Data-structures and algorithms lab work, committed exercise by exercise. |
| [Next-Dash](https://github.com/ShazelRizwan00/Next-Dash) | Next.js · TypeScript | A Next.js App Router dashboard with SQL-backed invoices and customers. Source only — the deployment sits behind Vercel SSO, so there is no public demo to click. |
| Cricket Prediction League | — | A concept still taking shape: leagues, leaderboards, match data. No demo claimed while the scope is unsettled. |

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/graphics/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/graphics/divider-light.svg" />
  <img width="100%" src="./assets/graphics/divider-light.svg" alt="Section divider" />
</picture>

## 04 // SOFTWARE INVENTORY

<div align="center">

<img src="https://skillicons.dev/icons?i=js,ts,react,nodejs,express,java,spring,cpp,python,html,css,tailwind,postgres,mysql,supabase,git,github,docker,vscode&theme=dark&perline=10" alt="Technologies and tools: JavaScript, TypeScript, React, Node.js, Express, Java, Spring, C++, Python, HTML, CSS, Tailwind CSS, PostgreSQL, MySQL, Supabase, Git, GitHub, Docker and VS Code" />

</div>

```text
[ FRONTEND ]   React · TypeScript · Tailwind CSS · Vite
[ BACKEND  ]   Node.js · Express · Java · Spring Boot · Spring Security / JWT
[ SYSTEMS  ]   C++17 · Custom data structures · Algorithms · Threading
[ SECURITY ]   AES-256-GCM · Argon2id · Applied cryptography · Auth flows
[ DATA     ]   PostgreSQL · MySQL · Supabase
[ TOOLS    ]   Git · GitHub · Docker · VS Code · CMake
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/graphics/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/graphics/divider-light.svg" />
  <img width="100%" src="./assets/graphics/divider-light.svg" alt="Section divider" />
</picture>

## 05 // ENGINEERING PRINCIPLES

```text
01.  Understand the problem before choosing the abstraction.
02.  Prefer simple and maintainable over clever and fragile.
03.  Measure the bottleneck instead of guessing at it.
04.  Treat security and failure handling as requirements, not extras.
05.  Keep sharpening the fundamentals the tools sit on.
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/graphics/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/graphics/divider-light.svg" />
  <img width="100%" src="./assets/graphics/divider-light.svg" alt="Section divider" />
</picture>

## 06 // ACTIVITY MONITOR

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=ShazelRizwan00&hide_border=true&background=0A0A0C&border=2A1010&stroke=2A1010&ring=FF5B5B&fire=FFBF69&currStreakNum=C9D1D9&currStreakLabel=FFBF69&sideNums=C9D1D9&sideLabels=FFBF69&dates=6E6E76" />
  <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com?user=ShazelRizwan00&hide_border=true&background=F7F3EC&border=E0D5C2&stroke=E0D5C2&ring=C2321A&fire=A8681B&currStreakNum=1B1712&currStreakLabel=A8681B&sideNums=1B1712&sideLabels=A8681B&dates=7A7264" />
  <img height="165" src="https://streak-stats.demolab.com?user=ShazelRizwan00&hide_border=true" alt="Contribution streak: current streak, longest streak and total contributions" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=ShazelRizwan00&bg_color=0A0A0C&title_color=FF5B5B&text_color=C9D1D9&icon_color=FFBF69&border_color=2A1010" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=ShazelRizwan00&bg_color=F7F3EC&title_color=C2321A&text_color=1B1712&icon_color=A8681B&border_color=E0D5C2" />
  <img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=ShazelRizwan00" alt="Share of public repositories by primary language" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=ShazelRizwan00&bg_color=0A0A0C&title_color=FF5B5B&text_color=C9D1D9&icon_color=FFBF69&border_color=2A1010" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=ShazelRizwan00&bg_color=F7F3EC&title_color=C2321A&text_color=1B1712&icon_color=A8681B&border_color=E0D5C2" />
  <img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=ShazelRizwan00" alt="Public repositories, stars, commits and contributions over the last year" />
</picture>

</div>

<sub>Language shares count code in public repositories only. They say what I have been writing lately, not how well I write it.</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/graphics/divider-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/graphics/divider-light.svg" />
  <img width="100%" src="./assets/graphics/divider-light.svg" alt="Section divider" />
</picture>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/graphics/workstation-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/graphics/workstation-light.svg" />
  <img width="72%" src="./assets/graphics/workstation-light.svg" alt="A retro workstation: a monitor running a terminal with lines typing themselves in, a keyboard, a steaming coffee mug and a desk lamp" />
</picture>

### SESSION ACTIVE // MORE BUILDS IN PROGRESS

`learn(); build(); debug(); repeat();`

<a href="https://www.shazel-rizwan.live/">PORTFOLIO ↗</a> &nbsp;//&nbsp;
<a href="https://github.com/ShazelRizwan00">GITHUB ↗</a> &nbsp;//&nbsp;
<a href="https://www.linkedin.com/in/shazel-rizwan/">LINKEDIN ↗</a> &nbsp;//&nbsp;
<a href="mailto:shazelrizwan00@gmail.com">EMAIL ↗</a>

<br /><br />

<img src="https://komarev.com/ghpvc/?username=ShazelRizwan00&color=FF5B5B&style=flat-square&label=TERMINAL+VISITS" alt="Profile view counter" />

</div>
