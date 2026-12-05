# Claude Code CLI / Codex CLI agent profile

Status: selected Solo Liquid requirement, version 0.1, December 5, 2026.
No installed profile, successful VM bootstrap or golden image is certified here.

## The agent is the CLI

Use **Claude Code CLI (`claude`) or Codex CLI (`codex`)** for the external setup
agent, native Builder and other PIOS agent responsibilities. One supported CLI
is sufficient; both are not required. An instance can use either across roles
if its authority, context and execution ownership remain explicit.

Realize Main, Coordinator, Builder, Interface, Backup and Security responsibilities
as instructions and Skills executed by these CLI agents. A role does not need
a bespoke application, agent SDK, custom reasoning loop or independent agent
service. Do not substitute a direct-model API agent host or an orchestration
framework. Selecting the same model inside another host does not meet this rule.

Ordinary shell tools, storage, indexes, deterministic scripts and capability
software remain available under the owner's delegation. A CLI agent may use
and build them when useful. They provide capabilities; they do not replace the
Claude Code / Codex agent with a separate decision-making runtime.

This is the selected Solo Liquid implementation profile. It does not constrain
the shared PIOS framework or rewrite existing Solo/hosted implementations.

## Durable PIOS instructions and context

Keep one authoritative version of the PIOS foundation, adopted capability
requirements, role instructions and Skills. Use the selected CLI's documented
project-instruction and Skill-loading mechanisms to expose that material.
A short CLI-specific entry file may reference the common documents; avoid
maintaining divergent Claude and Codex copies of the same PIOS requirements.
Verify what was actually loaded in the selected CLI/version.

The instance record identifies the real working directory, owner and native
actor, CLI version and distribution source, adopted document revisions,
authorized tool scope, data authority, pending work, capabilities and recovery
procedure. Preserve enough accepted context to continue in a fresh CLI session.
CLI session history may help continuity, but it is not the sole information
master, permission record or recovery source.

Use the owner's approved authentication/account arrangement supported by the
selected CLI. The CLI may use its supported service connection; this does not
authorize a separate direct-API agent implementation. Keep authentication state
in protected instance custody and outside shared images and public records.
CLI availability or successful login does not establish spending permission.

## First interaction, restart and optional interfaces

The owner can begin through the CLI's native terminal interaction on the VM,
including a protected remote terminal where appropriate. This is sufficient
for the initial profile. Document the real entry and working directory; do not
make a new browser application a prerequisite for first use.

A browser console, MCP/API adapter or other interface can later expose the same
governed capabilities. Any agentic fulfillment still uses the selected CLI;
the interface must not silently introduce another agent engine. A storage API
or deterministic view need not invoke a model merely to serve a request.

A CLI process is not automatically a persistent service. Record and test how
an authorized owner or launcher starts or re-enters native PIOS after disconnect
and VM restart. A normal OS launcher or session manager may invoke/supervise the
CLI under the owner's execution policy; it must not become a custom agent
reasoning system or widen permissions. Unattended schedules require their own
applicable delegation. Retain the CLI's permission and sandbox controls.

## Handoff and image requirements

The external setup CLI session prepares a native CLI session **inside the PIOS
VM**, with its own durable PIOS working context and approved access. Setup and
native execution may use different permitted CLIs. Follow the
[handoff contract](bootstrap-and-handoff.md): a real native request and durable
acceptance, one responsible writer during transfer, installer disconnection,
restart/re-entry proof, then external standby.

Retire temporary setup access without removing the native CLI's authorized
account configuration or the owner's independent recovery route. Native
operation must not depend on the external setup session remaining alive.
Only an owner request brings the external helper back for a bounded check or
recovery. The helper also uses Claude Code CLI or Codex CLI.

The [golden image](golden-image.md) contains the selected CLI distribution where
its license permits, its required OS dependencies, shared Skills/instructions
and the minimal information/recovery tools. Confirm supported installation and
redistribution before packaging. Owner login, instance identity and recovery
settings remain first-run inputs. No authenticated CLI profile, personal
session history or producer access is embedded.

## Evidence required before declaring a profile usable

Record CLI version/source, loaded instructions, actual owner invocation and
permission scope. Demonstrate the synthetic intake/retrieval/recovery contract
through that CLI, then show native operation after setup disconnection and VM
restart using durable PIOS context. Record how the CLI was restarted/re-entered;
do not describe a manually resumed session as automatic unattended recovery.
Image acceptance also checks independent boots, unique identities and absence
of inherited CLI authentication. Documentation or a CLI version check alone
cannot establish these outcomes.

Consult the official [Claude Code documentation](https://code.claude.com/docs/en/overview)
and [Codex CLI documentation](https://developers.openai.com/codex/cli/) for the
selected version's installation, authentication and invocation details. This
profile deliberately does not promise unverified command flags or integrations.
