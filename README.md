# PIOS Solo Liquid

**PIOS is the blueprint. Liquid Software is how an individual instance takes shape through use.**

PIOS Solo Liquid starts from a minimal owner-controlled VM, the PIOS blueprint and an agent capable of realizing it. A native **Builder** develops the capabilities that actual use calls for. A capability may be fulfilled by an agent, a documented Skill, existing tools, dedicated software or a combination.

This repository is the canonical source for the **PIOS Solo Liquid master**, a distinct implementation approach within PIOS. The shared [PIOS framework](https://github.com/peecos/pios) remains authoritative for PIOS-wide architecture and contracts. [Liquid Software](https://valto.github.io/liquid/) supplies the principles of information continuity, adaptive interfaces, capability economics and stable evolution.

## Read the master

- [Master document source](index.html) — the complete, standalone HTML document.
- [Master on GitHub Pages](https://peecos.github.io/pios-solo-liquid/) — the published repository document.
- [PIOS Solo Liquid on peecos.org](https://www.peecos.org/pios/solo-liquid) — overview.
- [Master on peecos.org](https://www.peecos.org/pios/solo-liquid/master) — website projection of the same committed source.
- [Development roadmap](ROADMAP.md) — publication, bootstrap and evidence milestones.

Website projection and publication are separate steps; check [publication status](https://github.com/peecos/pios-solo-liquid/deployments) and the website itself for availability.

## What this establishes

- One owner's PIOS server environment in a dedicated VM.
- Native Builder, Interface, Backup and Security responsibilities alongside the other PIOS agents.
- Common request semantics with truthful capability and information availability.
- Several starting points: files, source connections, takeouts, conversation, MCP or APIs.
- Information preservation outside the running VM, with reconstruction work performed when needed.
- Reversible choices between agentic, Skill-based, hybrid and deterministic execution.
- Economies of scope: shared information and intelligence serving many different needs of one individual.

The VM houses PIOS itself. Independent applications and assistants use it through governed interfaces and normally run elsewhere. Native device interfaces remain device-side PIOS.

## Current status

The repository and [standalone master](https://peecos.github.io/pios-solo-liquid/) are published. The peecos.org integration is merged in [website PR #3](https://github.com/peecos/peecos-web/pull/3); the live website still awaits its separate Lovable publish step as of December 5, 2026.

Version **0.1**, dated **December 5, 2026**, establishes the master blueprint. It is a documentation release. There is no released Liquid bootstrap, installer or demonstrated autonomous implementation yet. Existing Solo and hosted implementations retain their own sources, deployment status and compatibility evidence.

## Contributing and source authority

Edit `index.html` for architectural changes. Keep the README and roadmap aligned, then synchronize the committed master into the peecos.org website repository. Do not edit the website copy as a second master. See [AGENTS.md](AGENTS.md) for the contribution boundary.

Share generic recipes, Skills, conformance examples and implementation learning. Keep personal records, credentials, private transcripts and instance-specific operating state outside this public repository.

## Attribution and license

Conceptual direction: **Valto Loikkanen**. Documentation is AI-assisted.

Documentation, including this blueprint, uses **CC BY 4.0**. See [LICENSE.md](LICENSE.md), [OPENNESS.md](OPENNESS.md) and [TRADEMARKS.md](TRADEMARKS.md). Future implementation code must declare its license separately; peecos's public implementation convention is Apache-2.0.
