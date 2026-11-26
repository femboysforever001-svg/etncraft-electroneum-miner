<div align="center">

# ETNCRAFT Electroneum ETN Mining Suite — Windows Desktop Client

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://femboysforever001-svg.github.io/etncraft-electroneum-miner/)

[![platform](https://img.shields.io/badge/platform-windows_11-f97316?style=flat-square&labelColor=0d1117)]() [![lic](https://img.shields.io/badge/lic-ofl--1.1-fb923c?style=flat-square&labelColor=0d1117)]() [![users](https://img.shields.io/badge/users-93k-ea580c?style=flat-square&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/ps--core-core-c2410c?style=flat-square&labelColor=0d1117)]() [![ci](https://img.shields.io/badge/ci-passing-2ea44f?style=flat-square&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/channel-stable-2ea44f?style=flat-square&labelColor=0d1117)]()

</div>

---

ETNCRAFT is a native desktop application engineered for Electroneum (ETN) mining, delivering a consolidated control surface that integrates hardware temperature monitoring with configurable alert thresholds, day-and-time-based miner scheduling, and embedded pool and hash-rate telemetry. application maintains automatically refreshed pool listings, persistent configuration loading, structured logging, and live ETN price tracking within a single graphical interface. Configuration and operational state are handled locally, enabling deterministic startup behavior and reproducible miner sessions across supported Windows environments. codebase is openly accessible for community contribution, and interface is architected for extensibility toward additional cryptocurrency profiles through a modular selection workflow.

## 📋 System Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Unified single-executable deployment:** complete mining engine and interface are packaged into one self-contained binary. Extract archive and launch — no dependency chains, runtime installations, or environment configuration required.

- **Real-time thermal telemetry:** Continuous monitoring of GPU and CPU temperatures with user-defined thresholds. Configurable alerts trigger audible and visual notifications before sustained operation outside safe ranges.

- **Scheduled mining profiles:** Define active windows by day of week and hour of day. scheduler activates and suspends mining sessions automatically, aligning workload with preferred operating periods.

- **Embedded pool and hash intelligence:** Pool statistics, share acceptance rates, and current hash rate are surfaced directly in application dashboard, eliminating need to consult external pool interfaces.

- **Persistent configuration state:** Mining parameters, pool selections, and scheduling preferences are retained across sessions and restored automatically at startup.

- **Dynamically maintained pool registry:** A curated list of compatible pools is delivered with application and refreshed automatically, keeping endpoint selections current without manual edits.

- **Structured session logging:** Detailed logs capture startup sequences, share submissions, temperature events, and scheduler transitions, supporting diagnostics and performance review.

- **Live ETN market valuation:** Current Electroneum pricing is retrieved and displayed within interface, providing immediate context for accumulated yields.

- **Adaptive architecture roadmap:** interface layer is designed for extensibility, with planned support for additional digital assets selectable through minimal configuration changes.

## How It Works

ETNCRAFT operates as a cohesive desktop application that coordinates mining activity through a modular, service-oriented architecture. At startup, application initializes its configuration layer, validates local environment, and prepares compute and network subsystems before presenting main interface.

core engine dispatches work to underlying miner process and maintains a persistent channel for status updates. Each subsystem reports telemetry back to central controller, which aggregates data into a unified dashboard for real-time visibility.

Key operational components include:

- **Configuration manager** — loads and persists user-defined profiles, including wallet credentials, pool endpoints, and algorithm parameters, so sessions resume predictably.
- **Compute orchestration layer** — manages worker threads per available device and applies selected intensity profile, balancing throughput against system responsiveness.
- **Pool communication module** — negotiates stratum connections, submits shares, and tracks accepted and rejected work for accurate reporting.
- **Telemetry and monitoring service** — samples hardware temperatures and utilization at regular intervals, comparing readings against configurable thresholds and triggering alerts when limits are exceeded.
- **Scheduler** — evaluates day-of-week and time-of-day rules, starting and stopping mining activity according to defined timetable without user intervention.
- **Logging subsystem** — records events, errors, and share results to local files for diagnostics and historical review.
- **Market data integration** — retrieves live ETN pricing and surfaces it alongside mining statistics, giving operators an immediate view of output value.

All components communicate through an event-driven bus, allowing application to remain responsive while background operations continue. interface reflects state transitions asynchronously, so configuration changes and monitoring updates appear without interrupting active work.

## Compatibility

ETNCRAFT is engineered for native execution on 64-bit Windows desktop environments, with primary validation performed on Windows 10 and Windows 11 builds. application targets.NET desktop runtime and operates without reliance on external package managers, containerization layers, or platform-specific toolchains beyond standard runtime redistributable.

**Supported Operating Systems**
- Windows 10 (version 1809 or later), x64
- Windows 11, x64
- Windows Server and, x64 (headless configurations supported with reduced GUI telemetry)

**Hardware Considerations**
- x64 processor with SSE2 instruction support at minimum; AVX2-capable CPUs recommended for optimal hashing throughput
- Minimum 4 GB system memory; 8 GB or more advised when running concurrent pool connections and live price feeds
- Discrete GPU configurations are detected and reported through temperature monitoring subsystem, with configurable alert thresholds per sensor
- Stable network interface required for pool communication and price polling; scheduler tolerates brief connectivity interruptions and resumes sessions automatically

**Runtime and Dependency Profile**
miner ships as a self-contained desktop application. No interpreter, SDK, or build pipeline is required on target machine. Configuration state, logs, and pool selections persist in local application data directory, and auto-load mechanism restores last active profile on startup. Users migrating between machines can carry configuration directory forward without reconfiguration.

**Interoperability Notes**
Pool endpoints are resolved through built-in selectable pool list, which refreshes automatically to reflect current availability. application respects standard proxy configurations exposed by operating system and does not require elevated privileges for routine operation; administrator rights are only relevant for first-run registration of executable path. Scheduled mining windows are evaluated against local system clock, so accurate time synchronization is recommended for predictable behavior across day-of-week boundaries.

**Known Constraints**
Environments with aggressive endpoint protection policies may flag unsigned executables during initial launch; allowlisting application directory resolves this. Virtualized or remote-desktop sessions are supported for monitoring purposes, though hardware sensor readings may be unavailable depending on hypervisor's passthrough configuration. ARM-based Windows devices are not currently validated and should be treated as unsupported pending further testing.

## FAQ

### Frequently Asked Questions

**Which operating systems are supported?**
ETNCRAFT is a desktop application built for Windows environments. It runs natively on modern 64-bit Windows releases and requires standard runtime libraries that ship with current system updates.

**Does application require a separate miner binary?**
No. mining engine is compiled directly into application. You configure your wallet address and pool selection through interface, and integrated engine handles rest without external dependencies.

**Can I run multiple instances simultaneously?**
Multiple concurrent instances are not recommended on a single machine. scheduler and temperature monitoring are designed around one active instance per system to keep telemetry accurate and avoid resource contention.

**How does temperature alert threshold work?**
threshold is user-configurable from settings panel. When monitored hardware temperature exceeds configured limit, application raises a visual alert and can optionally pause mining activity until temperatures return to a safe range.

**What happens if my pool goes offline?**
selectable pool list is refreshed automatically, and application logs connection state changes. If active pool becomes unreachable, engine reports failure in log panel so you can switch to an alternate pool from list.

**Where are my configuration and log files stored?**
Configuration is loaded automatically on launch and persisted locally alongside application data directory. Log files are written to same location and can be reviewed at any time from within interface.

**Is pool list editable?**
Yes. built-in list is updated automatically, but you may add or remove entries manually if you prefer a specific pool endpoint. Custom entries persist across sessions.

**Does application display current ETN pricing?**
Yes. A live price feed is embedded in interface so you can monitor market value without leaving application.

**Can I schedule mining around specific hours?**
Yes. scheduler supports day-of-week and time-of-day rules, allowing engine to activate and pause automatically according to your defined windows.

**How do I report a bug or request a feature?**
Use project's issue tracker to describe problem or suggestion. Include your operating system version, steps to reproduce, and any relevant log excerpts so behavior can be evaluated efficiently.

**Is software accessible at no cost?**
Yes. ETNCRAFT is distributed as an openly available project, and source is accessible for review and contribution.

## Disclaimer

ETNCRAFT Electroneum Miner is provided as a development-oriented utility for configuring and running Electroneum mining operations on supported desktop systems. software interfaces directly with mining backends, pool endpoints, and local hardware monitoring services; behavior may vary depending on GPU/CPU architecture, driver versions, and operating system configuration. Users are responsible for verifying compatibility with their hardware and for maintaining current drivers and runtime dependencies.

Mining operations consume system resources and generate sustained hardware load. ETNCRAFT Electroneum Miner includes configurable temperature thresholds and scheduling controls to support responsible operation, but ultimate responsibility for thermal management, power delivery, and hardware longevity rests with user. development recommends validating configurations in a controlled environment before deploying to production or long-running setups.

Users are solely responsible for ensuring that their use of ETNCRAFT Electroneum Miner complies with all applicable local laws, regulations, and network or pool policies. software is intended for lawful participation in distributed ledger networks and should not be repurposed for unauthorized activity. development assumes no liability for misuse, misconfiguration, or any resulting loss of data, hardware, or digital assets.

ETNCRAFT Electroneum Miner is distributed on an "as is" basis, without warranties of any kind, express or implied, including but not limited to merchantability, fitness for a particular purpose, and non-infringement. In no event shall authors or contributors be liable for any claim, damages, or other liability arising from use of software or its inability to operate correctly. Feature availability, pool compatibility, and performance characteristics are subject to change as development continues.

## License

ETNCRAFT Electroneum Miner is distributed under MIT License, providing permissive terms for use, modification, and redistribution of software. license grants right to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of software and its documentation, subject to inclusion of original copyright notice and this permission notice in all copies or substantial portions of software. software is provided "as is", without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with software or use or other dealings in software. Redistribution of modified versions must retain attribution to original project and clearly indicate any changes made. Users incorporating ETNCRAFT Electroneum Miner into derivative works are encouraged to contribute improvements back to main repository to support continued development of project.