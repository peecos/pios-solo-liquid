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

The repository and [standalone master](https://peecos.github.io/pios-solo-liquid/) are published. The peecos.org integration is merged into the website source; the live website still awaits its separate Lovable publish step as of December 5, 2026.

Version **0.2**, dated **December 5, 2026**, adds initial interface contracts, bootstrap and native Builder Skill drafts, an explicit handoff and external-agent standby policy, and a minimal golden-image profile. This remains a documentation release. There is no tested runtime bootstrap, installer, released image or demonstrated autonomous implementation yet. Existing Solo and hosted implementations retain their own sources, deployment status and compatibility evidence.

## Starting interfaces and setup

The intended first interaction is a conversation with native PIOS: give it one
item, retrieve it and inspect what is available. A small browser console is the
default golden-image entry. A selected machine adapter can let an existing
assistant or application use the same governed capabilities. A protected owner
administration/recovery route remains available if normal interaction fails.

Read the requirements and instruction drafts:

- [First interfaces and their Liquid contracts](docs/initial-interfaces.md)
- [Bootstrap, native acceptance and external-agent standby](docs/bootstrap-and-handoff.md)
- [Minimal golden-image profile and release evidence](docs/golden-image.md)
- [Instance capability-record example](docs/capability-record.md)
- [External bootstrap / owner-requested support Skill](skills/pios-liquid-bootstrap/SKILL.md)
- [Native PIOS Builder Skill](skills/pios-liquid-builder/SKILL.md)

A setup agent uses the bootstrap Skill, then proves that the native Builder can
operate without its session or credentials and stands down. It remains an
owner-requested helper. Fresh-VM and golden-image routes must pass the same
first-use, handoff and recovery checks. Merely reading or installing the Skills
does not establish a runnable agent or a completed setup.

## Contributing and source authority

Edit `index.html` for architectural changes. Keep the README and roadmap aligned, then synchronize the committed master into the peecos.org website repository. Do not edit the website copy as a second master. See [AGENTS.md](AGENTS.md) for the contribution boundary.

Share generic recipes, Skills, conformance examples and implementation learning. Keep personal records, credentials, private transcripts and instance-specific operating state outside this public repository.

## Attribution and license

Conceptual direction: **Valto Loikkanen**. Documentation is AI-assisted.

Documentation, including this blueprint, uses **CC BY 4.0**. See [LICENSE.md](LICENSE.md), [OPENNESS.md](OPENNESS.md) and [TRADEMARKS.md](TRADEMARKS.md). Future implementation code must declare its license separately; peecos's public implementation convention is Apache-2.0.
