<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/header-mobile.svg" />
    <img src="./assets/header.svg" width="100%" alt="DELUXEG4: server systems, plugins and embedded devices" />
  </picture>
</p>

<p align="center">
  <samp>
    <a href="#01--about">about</a> ·
    <a href="#03--featured-projects">projects</a> ·
    <a href="#04--technical-stack">stack</a> ·
    <a href="#05--current-work">current</a> ·
    <a href="https://www.youtube.com/@Leaking256">youtube&#8599;</a>
  </samp>
</p>

<br>

## <samp>01 / About</samp>

I'm **G**, a computer science student in Bangkok. I build server-side software for Minecraft multiplayer, mostly plugins for Paper, Folia and Velocity, along with web tooling and small embedded devices.

<br>

## <samp>02 / Areas of interest</samp>

| <samp>area</samp> | <samp>scope</samp> |
| :--- | :--- |
| **Server software** | Plugins, proxy extensions, player queues, admin tools |
| **Protocol and hardening** | Packet-level filtering, permission controls |
| **Reverse engineering** | Decompiling and deobfuscating Java |
| **Embedded systems** | GPS instrumentation, USB-serial desk display |

<br>

## <samp>03 / Featured projects</samp>

### <samp>P1</samp>&ensp;[UtilityPlus](https://github.com/Deluxeg4/UtilityPlus)

Chat controls, player utilities and administration tools for Paper and Folia servers, including per-region TPS on Folia.

<sub><samp>Java · Paper · Folia · Gradle<br>release v1.0.1 · last push Oct 2026 · GPL-3.0</samp></sub>

### <samp>P2</samp>&ensp;[VelocityQueue](https://github.com/Deluxeg4/VelocityQueue)

A proxy queue that holds players until the main server has a free slot, with separate normal and priority lines.

<sub><samp>Java · Velocity · Gradle<br>release 1.0 · Apr 2026</samp></sub>

### <samp>P3</samp>&ensp;[HidePacketPvP](https://github.com/Deluxeg4/HidePacketPvP)

Masks other players' health by rewriting or dropping selected outgoing packets.

<sub><samp>Java · PacketEvents · Gradle<br>last push May 2026</samp></sub>

### <samp>P4</samp>&ensp;[2b2t-th website](https://github.com/Deluxeg4/2b2t-th-website)

Site and status page for 2b2t-th, with uptime history and player-count charts. Built with collaborators.

<sub><samp>TypeScript · React · Vite · Cloudflare Workers<br>last push Oct 2026</samp></sub>

### <samp>P5</samp>&ensp;[CodexUsageMonitor](https://github.com/Deluxeg4/CodexUsageMonitor)

Shows Codex CLI rate limits on a Wio Terminal. The board stays offline; a PC bridge feeds it over USB serial.

<sub><samp>C++ · Python · LVGL · PlatformIO<br>last push Nov 2026</samp></sub>

### <samp>P6</samp>&ensp;[GpsSpeedometer10Hz](https://github.com/Deluxeg4/GpsSpeedometer10Hz)

ESP32 speedometer that configures a u-blox NEO-M8 for 10 Hz updates over UBX and draws to an OLED.

<sub><samp>C++ · ESP32 · Arduino · PlatformIO<br>last push Jun 2026 · GPL-3.0</samp></sub>

<br>

## <samp>04 / Technical stack</samp>

| <samp>layer</samp> | <samp>tools</samp> |
| :--- | :--- |
| **Languages** | Java, C++, TypeScript, Python |
| **Server** | Paper, Folia, Velocity, PacketEvents |
| **Web** | React, Vite, Tailwind CSS, Cloudflare Workers |
| **Embedded** | ESP32, Wio Terminal, Arduino, LVGL, U8g2 |
| **Build and deploy** | Gradle, PlatformIO, GitHub Actions, Docker, nginx |

<br>

## <samp>05 / Current work</samp>

Recent public activity, as of January 2027:

- **Windows screen mirroring:** packaging [UxPlay](https://github.com/FDH2/UxPlay), an open-source AirPlay server by its upstream authors, for [low-latency use on Windows](https://github.com/Deluxeg4/UxPlaySuperFast) (Nov 2026)
- **Desk instrumentation:** the [Wio Terminal usage monitor](https://github.com/Deluxeg4/CodexUsageMonitor) (Nov 2026)
- **Server tooling:** moved [UtilityPlus](https://github.com/Deluxeg4/UtilityPlus) to Paper 26.2, Java 25 and MiniMessage (Oct 2026)

<br>

## <samp>06 / GitHub activity</samp>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile/stats-dark.svg" />
    <img src="./profile/stats-light.svg" width="467" alt="GitHub statistics for Deluxeg4: stars, commits, pull requests, issues and contributions" />
  </picture>
</p>

<br>

---

<p align="center">
  <samp><sub>read the protocol · write the code · keep the server up</sub></samp><br>
  <samp><sub>── EOF ──</sub></samp>
</p>
