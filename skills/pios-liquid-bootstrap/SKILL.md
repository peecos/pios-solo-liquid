---
name: pios-liquid-bootstrap
description: Establish an owner-authorized PIOS Solo Liquid instance from a fresh VM or verified golden image, then hand operating responsibility to its native Builder. Use for setup or an owner-requested check or recovery of that instance.
---

# Bootstrap PIOS Solo Liquid and stand down

Status: instruction draft v0.2. No runtime profile, image or successful VM
bootstrap is certified by this Skill's presence.

Read the [master](../../index.html#bootstrap),
[interfaces](../../docs/initial-interfaces.md) and
[handoff contract](../../docs/bootstrap-and-handoff.md). Use adopted shared PIOS
contracts; this Skill cannot grant authority or redefine compatibility.

Read the [CLI agent profile](../../docs/cli-agent-profile.md). Execute this
Skill through Claude Code CLI or Codex CLI and establish the native Builder
through one of those CLIs inside the PIOS VM. Do not build or substitute a
custom agent host, SDK-based agent service or direct-model API reasoning loop.

## Select the task and authority

Determine whether the owner requested initial setup, a bounded check or recovery.
For an existing instance, inspect its current responsibility and handoff record
before any mutation. Do not replay setup or create another Core merely because
an earlier setup session ended. A request to check is not general repair authority.

For setup, establish the authorized target, owner/principal, selected CLI and its authorized account/service connection,
resource/spending limits, source/data scope and recovery route. Reuse explicit
choices and existing valid grants. Ask only for required missing decisions;
provider access is not spending permission. Keep credentials out of transcripts.

## Establish the smallest useful native environment

1. Choose the fresh-VM recipe or a released, verifiable
   [golden image](../../docs/golden-image.md). If no tested artifact/profile exists,
   state that limitation; implement a selected profile only within the owner's
   actual development/deployment authorization. Never invent a download or command.
2. Record the exact OS, Claude Code CLI or Codex CLI, dependency and foundation versions. Establish
   unique owner/instance identity through a protected setup channel and preserve
   an independent owner administration/recovery route.
3. Put the shared native Builder Skill and durable operating context in the VM.
   Load them through the selected CLI's supported mechanisms and verify actual
   instruction loading. Record its real entry and restart/re-entry procedure.
   A copied Skill or CLI version check alone does not prove a working Builder.
   Use the owner's authorized CLI connection and retain permission controls.
4. Realize the minimal conversation/intake/retrieval path through the native CLI.
   This is sufficient for both starting routes. Browser/machine interfaces are
   optional and must not introduce another agent engine. Keep acceptance, original
   evidence and Derived processing distinct; record real capability availability.
5. Establish the declared independent copy and recovery-material access. Exercise
   synthetic acceptance, exact readback, restart and restoration. Retain results
   and gaps; do not claim broad compatibility from this single path.

## Complete native acceptance and retire setup authority

Prepare the handoff record specified in the handoff contract. Have the native
[Builder](../pios-liquid-builder/SKILL.md) read it and execute a fresh request
in a native Claude Code or Codex CLI session with its own durable context, tools
and delegated identity. Obtain its durable
acceptance, quiesce the setup writer, commit the responsibility transition and
retire only the agreed setup credentials/jobs. Preserve native CLI account
configuration and the owner's recovery access. Check native operation after
installer disconnection and VM restart/re-entry; report manual versus automated
startup honestly.

If native acceptance or responsibility reconciliation fails, preserve state and
report incomplete setup. Continue only within existing authority; never leave
competing writers or silently reinitialize owner information.

Return the real owner entry, supported scope, current native operator,
acceptance/recovery evidence, unresolved limits and how the owner can request
help. Retain only the authorized support pointer outside PIOS. Stop routine
operation, scheduled checks and maintenance. Remain a standby helper.

## Owner-requested check or recovery

Use the current instance record and the narrow requested access. Report a check's
findings first; make repairs only if that scope is authorized. If native PIOS is
unavailable, use the owner-controlled recovery path under explicit recovery
scope, establish one recovery writer and preserve the retained checkpoint.
Restore and verify accepted information, repeat native acceptance, remove
helper access and record return to standby. Unavailability is not permission
for autonomous takeover.
