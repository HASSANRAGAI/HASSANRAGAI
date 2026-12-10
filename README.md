<div align="center">

<img src="https://hassanragai.dev/uikit/brand/logo/ribbon-128.png" alt="ZhEaIsNsAaBn ribbon" width="72" height="72">

# Hassan Mohamed Ragai

### Senior .NET Developer

**Backends that hold under load — .NET, EF Core, SignalR, SQL Server**

📍 Giza, Egypt · 🌍 Open to remote work in Europe and the USA, relocation later<br>
🌐 [hassanragai.dev](https://hassanragai.dev) · 💼 [LinkedIn](https://www.linkedin.com/in/hassanragai) · ✉️ [hassan.mohamed.ragai@gmail.com](mailto:hassan.mohamed.ragai@gmail.com) · 🏢 [ZhEaIsNsAaBn](https://github.com/ZHEAISNSAABN)

</div>

---

## About

Senior .NET Developer with 8+ years building backends in finance, healthcare, and insurance — .NET Core migrations, Entity Framework tuning, and real-time systems on SignalR, RabbitMQ, and SQL Server.

I care about the parts users never see: latency, correctness under load, and code the next developer can actually maintain. Currently at **ISTD (outsourced to ACIG, Saudi Arabia)**, and building **MarketPulse** — a real-time market-data platform — as my showcase project.

## What I do now

**Senior .NET Developer — ISTD / ACIG, 2024 – present**

- Built the DLI (Domestic Labor Insurance) policy module for ACIG in Saudi Arabia.
- Work on the general claims system, covering general claims including medical malpractice and travel insurance.
- Upgraded applications from .NET 6 to .NET 8, cutting deployment time by 25%.

## Showcase

### MarketPulse — real-time market data, latency first

A real-time market-data platform for EGX / Tadawul / Nordic-scale trading. One goal: reduce the time from receiving a change to the client receiving the data.

- O(1) incremental candle engine (1m / 5m / 15m / 30m / 1h / 1d), weighted shard assignment by load
- Redis Pub/Sub, SignalR backplane, PostgreSQL, BenchmarkDotNet measurements
- Live-path rule: bad or late data is dropped, counted, logged, and notified — never thrown, never silently swallowed
- Closed source — architecture, measurements, and progress are shared on [hassanragai.dev](https://hassanragai.dev)

### ZhEaIsNsAaBn.Essentials — building blocks for any .NET app

A thin bundle of reusable packages: result types, API responses, exception handling, Serilog logging, and OpenAPI basics. Built so every new app starts from proven pieces instead of from zero.

First package live: [ZhEaIsNsAaBn.LayerResponse 0.9.0 on NuGet](https://www.nuget.org/packages/ZhEaIsNsAaBn.LayerResponse). The design line is public back to 2020 — `Return<T>` → Libraries.V1 → Essentials — with the earlier generations archived on GitHub, original commit history intact.

### ZhEaIsNsAaBn.Sql — a neutral data layer

ADO.NET-based query model with SQL Server and PostgreSQL dialects, plus DataQuery — a JSON query definition with catalog, joins, soft-delete filtering, and validation that returns every error with its JSON path. Parameters only, never values written into SQL text.

More of my work lives in the [ZhEaIsNsAaBn organization](https://github.com/ZHEAISNSAABN), with build reports at [hassanragai.dev/BuildReports](https://hassanragai.dev/BuildReports/) and package docs at [hassanragai.dev/Documentations](https://hassanragai.dev/Documentations/).

## Experience

| Period | Role |
| --- | --- |
| 2024 – present | **Senior .NET Developer, ISTD** (outsourced to ACIG) |
| — | **Senior .NET Developer, Link Development** |
| — | **Senior .NET Developer, PaxeraHealth** — built ARK AI on .NET Core from scratch |
| 2018 – 2021 | **.NET Developer, ArabFinance** — real-time stock screen, designed for 100K feeds/day |
| — | **.NET Developer, Watheeqa Securities** |

Full history, with outcomes, is on my [CV](https://hassanragai.dev/Hassan_Ragai_CV.pdf) and [LinkedIn](https://www.linkedin.com/in/hassanragai).

## Stack

**Core:** C#, .NET 8 / .NET 10 LTS, ASP.NET Core, Entity Framework Core, SQL Server, PostgreSQL

**Real-time & messaging:** SignalR, RabbitMQ, Redis Pub/Sub, SQL Server Service Broker

**Architecture:** Clean Architecture, DDD, CQRS, event-driven design, microservices

**Delivery:** Azure DevOps, GitHub Actions, Docker, SonarQube, CI/CD, Clean Code / SOLID

**Also:** MAUI (Windows / macOS / iOS / Android), Next.js, TypeScript, Angular

## Currently learning

- **.NET 10 LTS** — the production target going forward (.NET 8/9 reached end of support on 10 Nov 2026)
- **AI-200** — the exam that replaced the retired AZ-204
- Architecture and Tech Lead skills: system design, leading engineers, and shipping under real constraints

## Contact

The fastest way to reach me is email or LinkedIn. I am open to Senior / Lead .NET roles, remote-first in Europe and the USA, with relocation later.

- 🌐 Website: [hassanragai.dev](https://hassanragai.dev)
- 💼 LinkedIn: [linkedin.com/in/hassanragai](https://www.linkedin.com/in/hassanragai)
- ✉️ Email: [hassan.mohamed.ragai@gmail.com](mailto:hassan.mohamed.ragai@gmail.com)
- 🏢 Organization: [github.com/ZHEAISNSAABN](https://github.com/ZHEAISNSAABN)
