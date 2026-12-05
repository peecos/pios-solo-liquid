# PIOS Solo Liquid repository guidance

Read README.md, index.html and ROADMAP.md before changes.

## Authority and scope

- This is the canonical public master for PIOS Solo Liquid. The peecos/pios master governs shared PIOS architecture, semantics, compatibility and owner authority.
- Liquid Software principles inform realization choices; a publication here does not silently change the upstream PIOS framework or another implementation.
- Preserve the owner's central intention: minimal initial VM; PIOS emerges through actual usage; native Builder realizes capabilities, which may remain Skills rather than dedicated software.
- All setup and native PIOS agents use Claude Code CLI or Codex CLI. Read docs/cli-agent-profile.md before agent/runtime or bootstrap work. Roles are Skills/instructions for these CLI agents; do not introduce an agent SDK, custom agent platform or separate direct-model API reasoning loop. Ordinary tools and capability software remain permitted. CLI interaction is sufficient for first use; browser/machine interfaces are optional.
- Keep the dedicated server VM for PIOS itself. Independent applications and assistants normally run outside it. Native device interfaces remain part of PIOS on their devices.
- The bootstrap must preserve accepted information and enforce owner authority. Describe implementation evidence honestly.

## Editing and publication

- index.html is the single master authoring source. Keep it standalone, accessible, light-themed and usable without JavaScript or remote assets.
- README.md is the repository entry point; ROADMAP.md tracks this public project, not any individual's operational roadmap.
- Keep all master styling scoped to .pios-liquid-document because peecos.org embeds the document.
- Synchronize the exact committed index.html to peecos-web with its source revision and content hash. Never maintain a competing edited master in the website.
- Validate HTML structure, anchors, links and the affected website build before publication.
- Use one combined review at a publication milestone, not one review per file.
- Record changed compatibility claims and their evidence. Do not label a proposed response vocabulary or agent role as an adopted PIOS-wide standard.

## Public-content boundary

Publish generic architecture, recipes, Skills, contracts and attributable evidence only. Exclude owner-specific records, internal hostnames, private operating instructions, credentials and raw discussion transcripts. A public blueprint does not activate services, create grants or authorize spending.

Retain attribution to Valto Loikkanen and distinguish AI-assisted writing from measured implementation results.
