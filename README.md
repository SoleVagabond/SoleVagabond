# Hi, I'm Devin

I build web applications, connect services and work through the technical problems behind them. My background spans our family business, computer support and independent software and home-server projects.

I was involved in Inkjet Express from its founding through its closure, working across commercial accounts, purchasing, vendors, inventory and customer support. I also started doing small paid computer repairs for family and friends in 2009. That experience is part of how I approach software: understand what someone needs to get done, then make the steps and information usable.

[Portfolio](https://solevagabond.github.io/) · [Experience and background](https://solevagabond.github.io/profile.html) · [Résumé (PDF)](https://solevagabond.github.io/assets/devin-crockrel-resume.pdf) · [Project inquiries](https://www.upwork.com/freelancers/~01e5e1f1782f59fb21)

## Selected work

### [Northline Workshop](https://github.com/SoleVagabond/northline-cycle)

A fictional bicycle workshop's customer website and repair-management application. It connects intake, estimates, customer decisions, parts, scheduling and repair history.

One important rule: approving an estimate doesn't authorize every later change. A revised price or scope needs a decision on that version. Staff notes stay private, and the public visitor demo has its own sample records.

[Try the workshop demo](https://northline-cycle-devin.netlify.app/demo/workshop.html) · [Customer website](https://northline-cycle-devin.netlify.app/) · [Source and checks](https://github.com/SoleVagabond/northline-cycle)

JavaScript · Node.js · Netlify · customer and staff workflows

### [Job discovery and application workspace](https://solevagabond.github.io/job-discovery.html)

I built both the employer-feed collection and the job seeker's workspace: search, filtering, saved searches, comparison and application tracking.

Much of the work is behind the results page—handling duplicates, distinguishing original posting dates from later checks, respecting request limits and resuming an interrupted import without skipping unfinished work.

[Read the case study](https://solevagabond.github.io/job-discovery.html). The application runs locally; public hosting is pending. Source, configuration and member records remain private.

Original: Next.js · Node.js · SQLite · Redis · data imports and account workflows

A newer local iteration uses React/TypeScript and Express/SQLite, with search, source-specific freshness checks, listing provenance and safer import behavior. It remains in development; private source and data are not linked publicly.

### [SentinelNode](https://github.com/SoleVagabond/sentinel-node)

A runnable Python application for checking services and investigating incidents. It keeps acknowledgement, notes and recovery history, with notification retries, exports and database backups.

A failed alert delivery is tracked separately from the monitored service's health. Restarting the app doesn't erase the investigation.

[Download and run](https://github.com/SoleVagabond/sentinel-node/releases/tag/v1.0.0) · [Setup guide](https://github.com/SoleVagabond/sentinel-node/blob/main/release/QUICKSTART.md) · [Recorded browser lab](https://solevagabond.github.io/lab.html)

Python · SQLite · scheduled HTTP checks · webhook delivery and recovery

### [Connected systems lab and troubleshooting](case-studies/connected-systems-lab.md)

A personal, AI-assisted systems project focused on making existing hardware useful and reliable before adding new infrastructure.

- Authenticated local controls for Vizio and LG televisions, including verified input switching, on-screen settings and a lightweight desktop remote.
- A Raspberry Pi terminal toolbox for on-demand network, service, storage and repair utilities, without adding unnecessary background services.
- A resumable file-transfer worker with bounded chunks, destination-size checks and measured progress.
- Windows performance and startup diagnostics, including a controlled workload test and recovery of an incomplete Python environment.

[Read the case study and verification boundaries](case-studies/connected-systems-lab.md). This is a personal lab, not a production deployment; private credentials, network details and file contents remain private.

Python · PowerShell · Linux · local HTTPS/WebSocket APIs · SSH · troubleshooting and recovery

## Beyond the featured projects

- **StreamEasy:** a private React/Express media application with discovery, search, external API orchestration, a browser-local library and viewing progress.
- **21 West Lounge:** a multi-page venue website and content-management workflows. I worked on making events, specials, pool and visitor pages answer distinct questions.
- **Systems and self-hosting:** Linux, Raspberry Pi, a home server, CasaOS, Docker-based services and storage/NAS projects. Practical experience includes Tailscale, Syncthing, AdGuard Home and Uptime Kuma, plus experimentation with Ollama and Open WebUI.
- **Technical support:** Windows, hardware and software troubleshooting, printers and peripherals, basic connectivity, and explaining options to nontechnical users.

## What I bring to a project

I question whether a feature solves the actual problem, not just whether it appears on screen. That includes a changed estimate, a save that fails, an empty search, or a service that stops replying. My project work includes browser verification, automated checks and setup/recovery documentation alongside the implementation.

The featured applications are self-directed projects. Northline represents a fictional business. Sentinel is a single-operator local/server application; its browser lab replays recorded evidence and live AWS operation is not established.

For a role or collaboration, see my [experience profile](https://solevagabond.github.io/profile.html). For project work, [reach me through Upwork](https://www.upwork.com/freelancers/~01e5e1f1782f59fb21).
