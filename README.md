<h1 align="center">Bahut</h1>

<p align="center">
  <strong>Software Engineering student</strong><br>
  Cybersecurity · Systems Engineering · Linux · Rust
</p>

<p align="center">
  I build defensive security tools, and I'm learning how to test them properly.
</p>

<p align="center">
  <a href="#featured-projects">Projects</a> ·
  <a href="#current-focus">Focus</a> ·
  <a href="#technologies-and-tools">Stack</a> ·
  <a href="#github-statistics">Stats</a> ·
  <a href="#contact">Contact</a>
</p>

---

## About me

I'm a software engineering student interested in defensive security and systems programming on Linux. I usually build practical tools for my own machines first, then polish the useful ones into real projects.

- **Blue team first.** Detection, hardening, integrity monitoring and secure coding. Offensive research comes later, and only in controlled settings.
- **Rust and Linux.** Ownership, borrowing, small CLI tools, then larger systems software.
- **AI-assisted workflow.** I use AI assistants, mostly Claude, as a daily pair programmer.
- **Ethics.** I only practise on my own machines and on legal training platforms.

## Current focus

| Area | What I'm doing |
|---|---|
| **Rust** | Building small CLI tools with only the standard library, and a larger desktop security suite (SENTINEL). |
| **Linux and defensive security** | Networking and Linux fundamentals, then TryHackMe, OverTheWire and PortSwigger labs. Detection, integrity monitoring and configuration auditing in practice. |
| **Security research** | Planning SPECTER, a framework for reproducible validation inside authorized lab environments. |

## Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Bahut/sentinel-endpoint">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/sentinel-dark.svg">
          <source media="(prefers-color-scheme: light)" srcset="assets/sentinel-light.svg">
          <img src="assets/sentinel-light.svg" alt="SENTINEL — Linux Endpoint Security and System Diagnostics. Defense, detection, monitoring. v0.6.0, released." width="100%">
        </picture>
      </a>
    </td>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/specter-dark.svg">
        <source media="(prefers-color-scheme: light)" srcset="assets/specter-light.svg">
        <img src="assets/specter-light.svg" alt="SPECTER — Independent Security Validation Framework. Research, simulation, validation. Planning, target v0.1.0 Genesis." width="100%">
      </picture>
    </td>
  </tr>
</table>

### SENTINEL — Linux Endpoint Security & System Diagnostics

[`Bahut/sentinel-endpoint`](https://github.com/Bahut/sentinel-endpoint) · **v0.6.0** · Released, under active development · Focus: defensive security / blue team

A lightweight, local-first endpoint security, privacy monitoring, and system diagnostics suite for Linux.

**Capabilities**

- Real-time filesystem monitoring
- Antivirus integration (ClamAV, YARA)
- Secure quarantine and restoration
- System integrity monitoring
- Privacy and network monitoring
- Security configuration auditing
- Hardware diagnostics
- Native desktop dashboard

**Engineering notes**

- 67 passing Rust unit tests
- About 0.71% average collector CPU and about 6 MiB of collector memory in local benchmarks (one machine, small sample)
- 10 desktop GUI pages
- GitHub Actions CI workflow
- MIT License

SENTINEL is a detection and triage tool. It does not guarantee protection, and its limitations are documented in the repository.

`Rust` `Tauri` `React` `TypeScript` `Linux` `ClamAV` `YARA`

### SPECTER — Independent Security Validation Framework

Target milestone: **v0.1.0 — Genesis** · Status: planning, upcoming project · Focus: authorized security research and controlled adversary simulation

An independent security validation framework focused on reproducible, evidence-based testing within explicitly authorized laboratory environments.

**Planned capabilities**

- Controlled security validation scenarios
- Scope and authorization enforcement
- File integrity verification
- Defensive control validation
- Safe test fixture management
- Evidence-based security reporting

SPECTER is still in the planning stage: there is no code, repository or release yet. It is intended for authorized laboratory use only.

`Rust` `Linux` *(planned)*

SENTINEL covers defense, detection and monitoring. SPECTER is meant to cover research, simulation and validation, so the two can check each other's assumptions.

## Other projects

| Project | Description |
|---|---|
| [**FitApp**](https://github.com/Bahut/fitapp) | Personal Android fitness app with an AI coach. Food photos become calories, macros and sugar through Gemini vision; the coach can swap training days, lighten a session or replace an exercise (with confirmation). Includes GPS activity tracking, weekly progress, body weight and body-fat estimate, and a gym plan with exercise how-tos, sets, reps and weights, with a 10k step goal on rest days. Serverless backend on Cloudflare Workers, so it runs without my laptop. `React Native` `Expo` `Cloudflare Workers` `Gemini API` |
| [**guardkit**](https://github.com/Bahut/guardkit) | Defensive security toolkit in Rust: SHA-256 from scratch, file integrity monitor, SSH brute-force detector and password checker. |
| [**liftkit**](https://github.com/Bahut/liftkit) | Zero-dependency Rust CLI for lifters. |

## Technologies and tools

| | |
|---|---|
| **Languages** | `Rust` (learning) · `Python` · `Java` · `C++` · `JavaScript` · `TypeScript` · `PowerShell` |
| **Frameworks and runtime** | `React` · `React Native` · `Expo` · `Node.js` · `Tauri` |
| **Security and systems** | `Linux` (learning) · `ClamAV` · `YARA` |
| **Cloud, AI and tooling** | `Cloudflare Workers` · `Claude` · `Google Gemini` · `Git` · `GitHub` · `GitHub Actions` · `Windows` · `Android` |

<!-- To add a skill, put it in the matching row above. -->

## GitHub statistics

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=Bahut&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117">
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=Bahut&show_icons=true&theme=default&hide_border=true&bg_color=ffffff">
    <img height="170" src="https://github-readme-stats.vercel.app/api?username=Bahut&show_icons=true&theme=default&hide_border=true&bg_color=ffffff" alt="GitHub stats for Bahut">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Bahut&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117">
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Bahut&layout=compact&theme=default&hide_border=true&bg_color=ffffff">
    <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Bahut&layout=compact&theme=default&hide_border=true&bg_color=ffffff" alt="Most used languages for Bahut">
  </picture>
</p>

## Contact

Reach me through GitHub: open an issue on any of my repositories or message me from this profile.

<!-- Add contact links here (email, LinkedIn, website) when you want them shown. -->
