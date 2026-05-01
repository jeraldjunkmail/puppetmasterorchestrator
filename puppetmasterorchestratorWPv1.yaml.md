# PUPPETMASTERORCHESTRATOR (pmo)
# WHITEPAPER v1.0 | 2026-04-30
# Status: spec_complete_pre_implementation
# Author: Jerald Sibbeston
#
# "The whitepaper is the compiler. The code is the binary."
# "Complex multi-phase operations keep reinventing the same infrastructure.
#  pmo ends that cycle."

---

## SECTION 1: PREAMBLE

puppetmasterorchestrator (pmo) is a general-purpose process orchestration
daemon. It provides a reusable, hardened infrastructure layer for complex
multi-phase operations that require: write-ahead mutation logging, cascading
deadman timers, process supervision that correctly distinguishes recoverable
from fatal failures, a cleanup sequence guaranteed to run regardless of how
an engagement ends, and a TUI that shows actual system state rather than
optimistic assumptions.

pmo is not an application. It does nothing useful on its own. It is a
platform. Its clients -- sshninjamaster and linuxfirmwareflasher -- provide
the domain logic that pmo orchestrates. pmo provides the scaffolding on
which that logic runs safely.

The genesis of pmo was linuxfirmwareflasher v1 and v2, both of which embedded
orchestration infrastructure directly inside domain logic. The lesson of those
two versions was that the orchestration concerns -- the WAL, the deadman, the
cleanup sequence, the process supervision, the TUI -- were more complex than
the firmware flashing itself, and they kept getting rebuilt from scratch every
time a new operation needed this level of rigor. pmo exists to end that cycle.

This whitepaper defines what pmo is, what it is not, how it is built, and
how client projects integrate with it. Every implementation decision that
deviates from this document is wrong. If the implementation proves a part of
this document wrong, the document is updated and the implementation follows.
The whitepaper is the authority.

---

## SECTION 2: THE PROBLEM THIS SOLVES

Before pmo existed, every operation that required this level of rigor had to
build the same six things from scratch:

1. A way to log what happened before doing it, so cleanup could always run
   correctly from any point in an operation, even if the operator workstation
   crashed mid-engagement.

2. A way to track which external processes were running and restart only the
   ones that should be restarted -- distinguishing a process that died because
   it was never configured correctly from one that died because the remote
   target rebooted.

3. A way to detect that the operator workstation died or lost network contact
   and trigger cleanup automatically on remote targets -- without any
   instruction from the dead workstation.

4. A way to show the operator what is actually happening on remote targets,
   not what the code hoped was happening -- including deadman countdowns,
   heartbeat freshness, and flash progress in real time.

5. A cleanup sequence that could run from any failure point in any order
   and produce a correct result -- including handling the case where some
   cleanup operations fail and the remainder need to be surfaced as a manual
   remediation list.

6. A session model that survived daemon crashes and allowed resumption --
   reading the mutation log to determine what was done, reconnecting to
   surviving remote resources, and continuing cleanup from where it stopped.

None of these six things are trivial. Each one requires careful thought about
failure modes that are not obvious until you encounter them in production.
The deadman alone has at least four distinct failure scenarios: normal fire
(operator workstation dies), planned suspension (target is expected to be
unreachable during kexec), clean cancel (operator initiates controlled
shutdown), and partial fire with rollback failure (deadman fires but cleanup
itself encounters errors). The mutation log requires write-before-execute
discipline enforced at the code level, not by convention. The cleanup sequence
requires idempotent rollback operations because the state of remote resources
cannot be assumed.

Building these six things correctly once, in isolation, tested against real
failure scenarios, and then using that implementation for every subsequent
operation that needs them -- that is the value proposition of pmo.

The alternative is what linuxfirmwareflasher v1 and v2 demonstrated:
interleaving orchestration logic with domain logic produces code that is hard
to reason about, impossible to test in isolation, and nearly impossible to
reuse. The SSH code in lfl v1 could not be separated from the firmware
flashing code because both were entangled with the same lifecycle management
that should have been a separate concern. The deadman was spread across three
files. The cleanup sequence was a mixture of domain-specific operations and
infrastructure teardown that could not be cleanly ordered.

pmo is the separation. The daemon owns the lifecycle. The clients own the
domain. The IPC socket is the boundary.

---

## SECTION 3: WHAT THIS IS AND IS NOT

### pmo IS:

- Process zero for any engagement it hosts. pmo owns the TTY, the session
  UUID, the lineage token, the engagement lock, the mutation log, the IPC
  socket, the cleanup sequence, and the cleanup backlog for every operation
  it orchestrates.

- A write-ahead log implementation that guarantees nothing is touched on any
  system before its mutation log entry has been written and fsynced to disk,
  with readback verification to catch silent fsync failures.

- A deadman timer system that runs inside the daemon process itself --
  monolithic, not spawnable -- and coordinates deadman suspension and
  cancellation signals to remote guard processes managed by sshninjamaster.

- A process supervisor that distinguishes BACKOFF (process died before it
  proved it was functional) from RECONNECT (process died after a period of
  valid operation, expected and recoverable). This distinction determines
  whether a failed child process is a configuration problem or a normal
  operational event.

- A TUI engine that renders actual system state to the terminal using raw
  ANSI escape sequences with no external library dependency. The TUI shows
  deadman countdowns, heartbeat freshness, process states, flash progress,
  and failure modes simultaneously.

- A session management system that generates session UUIDs and lineage tokens,
  maintains session state files, provides --resume for guided cleanup after
  a crash, and provides --force-unlock with lineage UUID verification.

- A cleanup orchestrator that replays the mutation log in reverse, applies
  idempotent compensating operations per mutation type, enforces per-step
  timeouts and a total cleanup budget, and records all failures to a backlog
  with exact manual remediation commands.

- An IPC server that accepts line-delimited NDJSON messages on a Unix domain
  socket and routes them to the correct session handler, lifecycle handler,
  or TUI renderer.

- A platform. Client projects plug in. pmo hosts them.

### pmo IS NOT:

- An SSH client. SSH ControlMaster chains, ProxyJump orchestration, SFTP
  push, and hop-level account management are sshninjamaster's domain.

- A firmware flashing tool. initramfs build, lflguard deployment, lflcore
  execution, coldproof verification, and no-symlink alpine payload management
  are linuxfirmwareflasher's domain.

- A configuration management system. pmo does not maintain ongoing state
  about target systems across sessions. It runs one engagement, cleans up,
  and exits.

- A scheduler. pmo does not run jobs on a schedule or manage recurring
  operations.

- A general-purpose task runner. pmo is specifically designed for operations
  with all five of these characteristics: multi-phase with a defined sequence,
  destructive with cleanup-always semantics, requiring operator consent at
  risk boundaries, requiring deadman protection for remote resources, and
  requiring write-ahead logging for correct cleanup.

- Useful in isolation. pmo without client projects does nothing. It is
  infrastructure. Evaluating pmo without sshninjamaster and
  linuxfirmwareflasher is like evaluating a WAL implementation without the
  database that uses it. The value is realized through use.

The uselessness-without-clients property is deliberate and important. It
defines the scope boundary cleanly. pmo is responsible for the platform
concerns. Client projects are responsible for the domain concerns. Nothing
crosses that boundary in either direction except IPC messages.

---

## SECTION 4: DESIGN PHILOSOPHY

### 4.1 Write-Before-Execute

Nothing is touched on any system before its mutation log entry has been
written and fsynced to disk. This is the PostgreSQL WAL invariant applied to
infrastructure operations.

The invariant has two parts. First: status=pending is written and fsynced
before any operation begins. Second: status=done or status=failed is appended
after the operation completes. The gap between these two writes is the only
time the system is in a state that requires interpretation on --resume: a
pending entry with no result means the operation may or may not have
succeeded, and the operator is presented with evidence and options rather
than an automated assumption.

The 2018 Linux fsync bug (PostgreSQL postmortem, February 2018) demonstrated
that fsync can silently swallow errors on certain Linux kernel and filesystem
combinations. PostgreSQL discovered that data it believed was on disk was not
there after a crash. pmo's mutation_log.ts wraps fs.fsync() and immediately
reads back the last 64 bytes of the log file to verify the write. If the
readback does not match the expected tail, pmo halts with the error code
PMO_MUTATION_FSYNC_FAIL and does not proceed. This is not defensive
programming. It is the minimum required correctness guarantee for a
write-ahead log.

### 4.2 Cleanup Always Runs

The CLEANING state is entered from every other state in the lifecycle FSM.
There is no path through pmo's state machine that bypasses cleanup. Operator
abort via SIGINT: CLEANING. Child process FATAL: CLEANING. Heartbeat lost on
any hop: CLEANING. Successful operation completion: CLEANING. The cleanup
sequence is not an error handler. It is the final phase of every engagement
without exception.

This design is drawn from the Saga pattern compensating transactions
(Garcia-Molina and Salem, 1987). Every mutation recorded in the log has an
explicit idempotent compensating operation defined in the rollback policy
table. Rollback is always a log replay in reverse. The mutation log is the
single source of truth for what the world looks like at any point in the
engagement. Cleanup is always correct because it reads the log rather than
trying to infer state.

The critical property is idempotency. Every compensating operation checks
whether the resource it is supposed to remove still exists before attempting
removal. If the firewall rule is already gone, the rollback marks it
rolled_back and moves on. If the user account is already absent, the
rollback marks it rolled_back and continues. A compensating operation that
fails because the resource was already gone is not a failure. It is the
idempotency check doing its job.

### 4.3 Zero Standing Privilege

Every account, key, firewall rule, sudoers entry, and network route created
by a client project through pmo's mutation log is ephemeral. It exists for
the minimum required duration and is removed by the cleanup sequence. If
cleanup fails, the backlog records the exact command to remove it manually.
Nothing from an engagement survives the CLEANING state except what was there
before the engagement began.

The HashiCorp Vault dynamic secrets model is the conceptual template. Every
ephemeral resource has a TTL. The deadman is the expiration manager. If the
operator workstation dies before cleanup runs, the deadman fires on remote
targets and runs the cleanup sequence defined in cleanup_payload.json without
any coordination from the dead workstation. The remote cleanup is autonomous,
predefined, and bounded.

The Vault irrevocable lease lesson: slow revocation combined with many leases
produces runaway cleanup that never completes. pmo imposes per-step timeouts
and a total cleanup budget to prevent this. Cleanup either completes within
budget or captures the remainder in the backlog. The backlog is the
acknowledgment that cleanup failed at a known point and manual action is
required. It does not pretend cleanup succeeded.

### 4.4 Operator Competence

pmo does not hand-hold. Every prompt gives the operator complete information
and trusts them to use it. Friction is calibrated to risk, not to
hand-holding. The consent model requires typing a hostname or a session UUID
to demonstrate contextual awareness -- proof that the operator knows what they
are authorizing, not just that they can press Enter.

The TUI shows failure modes alongside success paths. The consent prompt
includes what will happen, what can go wrong, what the recovery path is, and
the estimated time. The operator is treated as a competent professional making
informed decisions under pressure, not as someone who needs to be protected
from information.

This principle is borrowed from the surgical informed consent model: the
operator is the patient, pmo is the surgeon. Full disclosure before the
incision. The operator's consent is meaningful precisely because it is
informed.

### 4.5 The Daemon Does Not Guess

If pmo does not know what state a child process is in, it says so in the TUI.
If a mutation log entry is status=pending and pmo does not know whether the
operation succeeded, it surfaces that to the operator as UNKNOWN rather than
guessing. If a remote hop's state is ambiguous (heartbeat stale but no
deadman_fired sentinel), the TUI shows the ambiguity and asks the operator to
decide.

Ambiguity that is acknowledged and presented to the operator is recoverable.
Ambiguity that is hidden behind an optimistic assumption produces
unrecoverable failures. pmo never optimizes for appearing confident at the
cost of being wrong.

### 4.6 Deadman Monolithism: The One Exception

The deadman timer system is the one component that runs inside the pmo daemon
process itself, never spawned as a child process. This is a deliberate
architectural exception to the otherwise consistent model of spinning off
every function to a child process.

The reason is foundational: if the deadman were a child process and that
process crashed, there would be nothing remaining to trigger cleanup on remote
targets. The deadman is the safety mechanism. Safety mechanisms cannot depend
on the things they are designed to catch failing. A fire suppression system
that requires the building to be functional in order to operate provides no
protection when the building is on fire.

The spacecraft analogy is exact. The flight computer that monitors all other
subsystems cannot itself be monitored by any of those subsystems. The Voyager
spacecraft's command loss timers run in the central command computer, not in
the instruments they protect. The deadman in pmo runs in the main daemon
process, not in a child process that could crash independently.

The practical consequence: the deadman is implemented as an event loop within
the daemon's main async context. It does not run in a worker thread that could
be killed independently. It does not run as a spawned child. It shares process
fate with pmo itself. If pmo dies, the deadman dies -- but so does the IPC
server, and the lflguard processes on remote hops have their own independent
deadman timers that fire without any coordination from pmo.

The two-timer architecture (pmo-side and lflguard-side) provides defense in
depth. The pmo-side deadman handles the normal case: pmo is alive, detects
a stale heartbeat, transitions to CLEANING, orchestrates cleanup through
sshninjamaster. The lflguard-side deadman handles the catastrophic case: pmo
is dead, the SSH channel is gone, the hop cleans itself up using the
pre-deployed cleanup_payload.json and then deletes its own account.

---

## SECTION 5: ARCHITECTURE

### 5.1 The Three-Layer Stack

pmo is the foundation of a three-layer stack. Each layer has a bounded scope.
Each layer is useless without the others.

    Layer 1: puppetmasterorchestrator
    -----------------------------------------------
    Process zero. Session owner. Mutation log.
    IPC server. TUI. Deadman (monolithic). Cleanup.
    Lifecycle FSM. Process supervision.

    Layer 2: sshninjamaster
    -----------------------------------------------
    SSH ControlMaster chains. ProxyJump hop chains.
    SFTP push. Hop account setup. Firewall rules.
    Heartbeat maintenance. Reconnect handling.
    lflguard deployment. lflbridge process management.

    Layer 3: linuxfirmwareflasher
    -----------------------------------------------
    initramfs build. lflguard SEA. lflcore Python.
    kexec / cold reboot. Flash execution.
    coldproof verification. Post-restore probe.
    No-symlink alpine payload.

The dependency is one-directional: layer 3 depends on layer 2, which depends
on layer 1. Layer 1 has no dependency on layers 2 or 3. This enables pmo to
be used by a different client project stack without modification.

### 5.2 Process Hierarchy

    Operator Workstation
    |
    +-- pmo (process zero)
        |
        |-- IPC server (pmo.sock)
        |-- deadman timer (in-process, monolithic)
        |-- mutation log writer
        |-- TUI renderer
        |-- lifecycle FSM
        |-- session manager
        |
        +-- [spawned by sshninjamaster via pmo supervisor]
            |
            +-- lflbridge_0 ----> HOP0
            |                     lflguard_0 (TTL: 5 min)
            |
            +-- lflbridge_1 ----> HOP1
            |                     lflguard_1 (TTL: 10 min)
            |
            +-- lflbridge_N ----> TARGET
                                  lflguard_N (TTL: 15 min)
                                  lflcore (Python, alpine only)

The lflbridge processes are spawned by sshninjamaster but registered with
pmo's supervisor. pmo tracks their state. sshninjamaster manages their SSH
ControlMaster connections. The two concerns are cleanly separated. pmo knows
that lflbridge_0 is in RUNNING state with a last heartbeat 12 seconds ago.
sshninjamaster knows that lflbridge_0's ControlMaster socket is at
/tmp/pmo_cm_a3f2b1c9_0.sock and the SSH connection was established via
operator key.

### 5.3 Deadman Two-Timer Architecture

Timer 1 (pmo-side, in-process):

    Owner: pmo daemon, deadman.ts
    Monitors: .heartbeat mtime freshness per hop
    Heartbeat source: lflbridge process touching .heartbeat every 30 seconds
    TTL formula: (hop_index + 1) * 300 seconds
    On fire: transition to CLEANING, attempt orchestrated cleanup via
             sshninjamaster IPC if channel still live, else mark as
             assumed-clean-by-guard and record in engagement.log

Timer 2 (lflguard-side, autonomous):

    Owner: lflguard process on each hop (SEA binary, managed by sshninjamaster)
    Monitors: .heartbeat mtime freshness independently
    TTL: same formula as Timer 1
    On fire: read cleanup_payload.json, execute cleanup operations in listed
             order, write .guard.log transcript, write .deadman_fired sentinel,
             exec userdel -r lfl (self-termination)

Timer 1 and Timer 2 are independent. Timer 1 can fire and orchestrate cleanup
through an active SSH channel while Timer 2 is suppressed by the active
heartbeat from that same channel. Timer 2 fires autonomously when Timer 1's
source (the heartbeat) stops reaching the hop. A clean cancellation from
pmo writes .deadman_cancel_token on the hop via SFTP; lflguard reads this
and exits cleanly without running cleanup.

The STEREO-B lesson: before kexec or cold reboot, pmo sends deadman_suspend
with a calculated duration to lflbridge. lflbridge writes
deadman_suspended_until to .heartbeat_config on the hop via SFTP. lflguard
reads this on each poll cycle and suppresses firing during the expected
blackout window. This prevents the spacecraft-resetting-during-planned-
blackout failure mode.

### 5.4 Staggered TTL Rationale

The TTL formula (hop_index + 1) * 300 seconds produces a self-ordering
cascade without any coordination:

    HOP 0: TTL = 5 minutes
    HOP 1: TTL = 10 minutes
    HOP N: TTL = (N+1) * 5 minutes

If the operator workstation dies with 3 hops active:

    T+5min:  HOP0 deadman fires. HOP0 cleans itself. lflguard_0 deletes
             lfl account. SSH tunnel from pmo to HOP0 is severed.
             HOP1's heartbeat was relayed through HOP0 -- it also stops.

    T+10min: HOP1 deadman fires. HOP0 is already clean. HOP1 cleans itself.
             lflguard_1 deletes lfl account.

    T+15min: HOP_N deadman fires. HOP0 and HOP1 are clean. HOP_N fires
             lflcore SIGTERM if it is running, cleans the target, deletes
             lfl account.

This cascade requires no message passing between hops. Each hop independently
fires at a time that assumes the hop before it is already clean. The
staggered TTL IS the coordination protocol.

---

## SECTION 6: MUTATION LOG

The mutation log is the foundation of every guarantee pmo makes. Without the
mutation log, cleanup cannot be correct, --resume cannot work, and the backlog
cannot contain accurate remediation commands. The mutation log is not a
convenience feature. It is the system's ground truth.

### 6.1 Schema

Every entry in mutations.ndjson is a single JSON object on a single line:

    {
      "mutation_id": "nanoid(21)",
      "ts": "ISO8601 millisecond precision",
      "session_uuid": "engagement UUID",
      "lineage": "lineage UUID from session.json",
      "hop_index": 0,
      "host": "hostname or IP of affected system",
      "mutation_type": "discriminated union key",
      "status": "pending | done | failed | rolled_back | rollback_failed",
      "details": { ...type-specific fields for rollback... }
    }

The discriminated union is the critical design decision. Every mutation_type
has a fixed schema for its details object. The rollback operation is
deterministic given the details. There is no inference or guessing. The
rollback for a firewall_rule_added mutation knows which nft handle to delete
because the exact handle is recorded in details.handle at creation time.
The rollback for an lfl_account_created mutation knows which username to
delete because it is in details.username.

### 6.2 Write-Before-Execute Protocol

Step 1: Compose the mutation entry with status=pending.
Step 2: Call mutation_log.ts append():
        a. Serialize to NDJSON line.
        b. Append to mutations.ndjson.
        c. Call fs.fsync() on the file descriptor.
        d. Read back last 64 bytes.
        e. Compare to expected tail.
        f. If mismatch: halt with PMO_MUTATION_FSYNC_FAIL, do not proceed.
Step 3: Execute the operation.
Step 4: Append result entry (same mutation_id, status=done or status=failed,
        any additional details learned from execution).

The pair of entries -- pending + result -- share the same mutation_id. The
log is append-only. Entries are never modified or deleted. The log grows
monotonically throughout the engagement.

### 6.3 Checkpoint Policy

pmo performs named checkpoints (fsync + readback + checkpoint entry) at:

    - Before any kexec initiation
    - Before any cold reboot initiation
    - Before each firewall change
    - At CLEANING state entry (always)
    - After each successful rollback

And periodic checkpoints (unconditional, no trigger):

    - Every N=25 mutations

N=25 is defined in shared/constants.ts as PMO_CHECKPOINT_INTERVAL. It
applies uniformly. The periodic checkpoint bounds mutation log replay time
on --resume: a long engagement with 250 mutations has at most 25 mutations
to replay from the last checkpoint.

### 6.4 Core Mutation Type Catalogue (pmo-owned)

pmo owns these mutation types. Client projects register additional types:

    Local / session-scoped:
      engagement_lock_acquired:  { lock_path, lineage }
      keypair_generated:         { private_path, public_path, fingerprint }
      agent_spawned:             { pid, socket_path }
      session_checkpoint:        { checkpoint_number, ts, pending_count }

    Rollback policies for pmo-owned types:

      engagement_lock_acquired:
        rollback: "rm -f <lock_path>"
        idempotency: "test -f <lock_path>"
        timeout_seconds: 5
        on_failure: log_and_continue
        note: ALWAYS the last rollback step. Must succeed for clean exit.

      agent_spawned:
        rollback: "kill $pid && rm -f $socket_path"
        idempotency: "kill -0 $pid 2>/dev/null"
        timeout_seconds: 5
        on_failure: log_and_continue

Client projects (sshninjamaster, linuxfirmwareflasher) register their own
mutation types via the IPC mutation_type_register message during INIT state.
pmo stores the rollback policy in memory and applies it during CLEANING.
Client projects never write directly to mutations.ndjson. All mutation log
writes go through pmo's mutation_log.ts via the mutation_event IPC message.

### 6.5 Rollback Iterator

The CLEANING state runs the rollback iterator:

    1. Read mutations.ndjson from end to beginning.
    2. Build a set of mutation_ids that have rolled_back or rollback_failed
       entries (these are already handled).
    3. For each done entry not in the handled set, in reverse order:
       a. Look up rollback policy for mutation_type.
       b. Run idempotency check.
       c. If resource already absent: append rolled_back, continue.
       d. If resource present: run rollback command with timeout.
       e. If success: append rolled_back.
       f. If failure or timeout: append rollback_failed, write to backlog.
    4. Enforce total_budget_seconds = sum(pending_rollback_timeouts) * 1.5.
       If budget exceeded: write all remaining to backlog, exit 21.
    5. Hop ordering: process hop N before hop N-1. Within a hop:
       reverse chronological order of done entries.

---

## SECTION 7: LIFECYCLE STATE MACHINE

pmo implements a strict finite state machine. Every state has defined entry
conditions, exit conditions, and allowed next states. Transitions are guarded
by explicit invariant checks. Any attempt to transition to a state not in the
allowed-transition table throws immediately and triggers CLEANING entry via
the emergency path.

### 7.1 Core States

    INIT
      Entry conditions: pmo process started, session directory created.
      Work: generate session UUID and lineage, spawn ssh-agent, load keys,
            open IPC socket, initialize TUI, acquire engagement lock.
      Exit conditions: engagement lock fsynced, IPC socket accepting.
      Allowed next: PREFLIGHT (normal), CLEANING (lock failure, agent failure)

    PREFLIGHT
      Entry conditions: all INIT mutations fsynced, IPC socket live.
      Work: client project preflight runs (account setup, firewall, sshd
            dropin, guard deploy). Consent prompt rendered. Operator confirms.
      Exit conditions: all hops live, all bridges RUNNING, consent given.
      Allowed next: RUNNING (normal), CLEANING (hard failure, operator abort)

    RUNNING
      Entry conditions: all preflight mutations done, operator consented.
      Work: client project main operation (for lfl: kexec, flash, coldproof).
            Deadman active per hop. Supervisor monitoring all bridges.
      Exit conditions: client project reports operation complete, or trigger.
      Triggers to CLEANING: bridge FATAL, heartbeat lost, SIGINT, abort msg.
      Allowed next: custom client state (e.g. POST_FLASH_REBOOT), CLEANING

    CLEANING
      Entry conditions: any terminal trigger from any state.
      Work: rollback iterator, hop-ordered, reverse chronological. Budget.
      Exit conditions: rollback iterator completes (success or budget).
      Allowed next: DONE

    DONE
      Entry conditions: CLEANING complete.
      Work: set exit code, flush engagement.log, close IPC socket, print
            summary to TTY, release TTY raw mode.
      Exit conditions: process exit.
      Allowed next: (none)

### 7.2 Custom State Extension

Client projects register additional lifecycle states via the
lifecycle_state_register IPC message during INIT state:

    {
      "type": "lifecycle_state_register",
      "payload": {
        "state_name": "POST_FLASH_REBOOT",
        "entry_from": ["RUNNING"],
        "exit_to": ["POST_FLASH_VERIFY", "CLEANING"],
        "tui_label": "REBOOTING",
        "tui_color": "yellow",
        "deadman_extension_seconds": 600
      }
    }

pmo inserts the custom state between RUNNING and CLEANING in its FSM table.
The deadman_extension_seconds field tells pmo to extend the deadman window
when entering this state -- used for POST_FLASH_REBOOT where the target is
unreachable during POST.

The core FSM (INIT -> PREFLIGHT -> RUNNING -> CLEANING -> DONE) is always
present. Custom states occupy the middle between RUNNING and CLEANING. This
ensures that CLEANING is always reachable from any custom state, and DONE
is always the final state.

### 7.3 FSM Implementation

lifecycle.ts implements the FSM as a discriminated union of state values with
an explicit transition table. Every transition is guarded:

    function transition(from: State, to: State): void {
      const allowed = TRANSITION_TABLE[from];
      if (!allowed.includes(to)) {
        log_imprint.error(`Invalid transition ${from} -> ${to}`);
        emergencyClean();
        throw new Error(`FSM_INVALID_TRANSITION`);
      }
      // Write checkpoint to mutation log before state change
      mutation_log.checkpoint(`state_transition_${from}_to_${to}`);
      currentState = to;
      tui.renderStateChange(from, to);
      ipc_server.broadcast({ type: 'lifecycle_transition',
                             payload: { from, to } });
    }

The transition table is the complete specification of what pmo allows. No
code path bypasses it. emergencyClean() is the last-resort path that
attempts CLEANING entry even when the FSM is in an inconsistent state.

---

## SECTION 8: IPC SERVER

pmo exposes a Unix domain socket at:
    ~/.pmo/sessions/<uuid>/pmo.sock

All child processes and client project components communicate through this
socket using line-delimited NDJSON. One JSON object per line. Each line
terminated by newline. Messages are not framed with length prefixes.

### 8.1 Envelope Schema

    {
      "v": 1,
      "type": "message_type_name",
      "session_uuid": "engagement UUID",
      "source": "component identifier",
      "ts": "ISO8601 millisecond precision",
      "payload": { ...type-specific content... }
    }

The v field is the protocol version. Mismatched versions are rejected with
an error response. The source field identifies which component sent the
message. pmo routes based on source and type.

### 8.2 pmo-to-Client Messages

    lifecycle_transition:      { from, to }
    deadman_suspend:           { hop_index, duration_seconds, suspended_until }
    deadman_cancel:            { hop_index }
    mutation_confirm:          { mutation_id, final_status }
    operator_response:         { prompt_id, response }
    abort:                     { reason }
    shutdown:                  { grace_ms }

### 8.3 Client-to-pmo Messages

    register:                  { component_id, component_type, version }
    mutation_event:            { mutation_id, type, status, details }
    mutation_type_register:    { mutation_type, rollback_policy }
    heartbeat_ack:             { hop_index, ts }
    process_state:             { component_id, state, reason, pid }
    operator_input_required:   { prompt_id, prompt_type, data }
    lifecycle_state_register:  { state_name, entry_from, exit_to,
                                 tui_label, tui_color,
                                 deadman_extension_seconds }
    log_entry:                 { level, message, hop_index, ts }
    bridge_exit:               { hop_index, exit_code, reason }
    guard_sentinel_detected:   { hop_index, deadman_fired, log_excerpt }

### 8.4 Operator Input Routing

When any component sends operator_input_required, pmo routes the prompt to
input.ts, which renders it in the TUI INPUT region and blocks until the
operator responds. The response is sent back to the requesting component as
operator_response. The operator never interacts with any component directly.
All terminal I/O is centralized in pmo. Components are headless.

This centralization enables pmo to maintain a consistent TUI state even when
multiple components are sending updates simultaneously. The INPUT region is
exclusive: only one prompt is active at a time. A second operator_input_required
while one is active is queued and rendered after the first is resolved.

### 8.5 Connection Lifecycle

On pmo startup: bind pmo.sock, begin accepting connections.
On component connect: read register message, add to component registry.
On message receipt: validate envelope, route to handler, write response.
On component disconnect (expected): log, update process_table, supervisor acts.
On component disconnect (unexpected): log, supervisor determines BACKOFF or
    RECONNECT, updates TUI.
On pmo shutdown: send shutdown message to all connected components, wait
    grace_ms, close socket, delete socket file.

pmo.sock remains on disk if pmo crashes without clean shutdown. --resume
detects an existing pmo.sock and prompts the operator to determine if the
previous session is still live or if pmo is dead.

---

## SECTION 9: PROCESS SUPERVISION

pmo's supervisor is implemented in src/daemon/supervisor.ts. It maintains
a registry of all child processes spawned during the engagement and makes
autonomous decisions about restart behavior.

### 9.1 Process States

Every registered child process is in exactly one of these states:

    STOPPED:    Not yet started. Initial state.
    STARTING:   Spawned, startsecs timer running, no heartbeat yet.
    RUNNING:    Heartbeat received. startsecs timer cleared. Operational.
    BACKOFF:    Died within startsecs (30 seconds) of STARTING.
                Indicates configuration or authentication problem.
    STOPPING:   SIGTERM sent. grace_ms timer running.
    EXITED:     Exited with exit code 0. Expected.
    FATAL:      BACKOFF count exceeded max_retries (3). Not restarted.
                Triggers lifecycle transition to CLEANING.
    RECONNECT:  Died after startsecs of RUNNING. Expected operational event
                (target reboot, kexec, network interruption).
                Reconnect with exponential backoff.

### 9.2 BACKOFF vs RECONNECT

The startsecs constant (30 seconds, defined in shared/constants.ts as
PMO_PROCESS_STARTSECS) is the dividing line.

BACKOFF fires when: process exits with non-zero code AND time_alive < 30s.

This indicates a configuration problem. The process never proved itself
functional. Restarting with exponential backoff makes sense because the
problem might be transient (host not yet reachable) but should be escalated
to FATAL after three consecutive BACKOFF cycles.

RECONNECT fires when: process exits for any reason AND time_alive >= 30s.

This indicates an expected operational event. An SSH bridge that has been
running for 45 seconds and then exits did not die because of configuration
problems. It died because the remote target rebooted (kexec or cold boot)
or the network hiccupped. Reconnecting with exponential backoff is correct.
After 20 reconnect attempts exhausted, emit bridge_exit with
reason=reconnect_exhausted and trigger CLEANING.

Backoff schedules:
    BACKOFF:    initial=5s, multiplier=1.5, cap=30s, max_retries=3
    RECONNECT:  initial=30s, multiplier=1.5, cap=120s, max_attempts=20

### 9.3 SIGCHLD Handler

The supervisor installs a SIGCHLD handler via process.on('SIGCHLD'):

    1. Call waitpid (via child_process reap) to collect exit information.
    2. Look up process in registry by PID.
    3. Calculate time_alive = now - spawn_time.
    4. Determine BACKOFF (time_alive < startsecs) or RECONNECT (>= startsecs).
    5. Schedule next action per backoff schedule.
    6. Update process_table.ts with new state and last_seen.
    7. Send process_state update to TUI via tui.ts.
    8. If FATAL or reconnect_exhausted: call lifecycle.transition(CLEANING).

The SIGCHLD handler is the only code path that can transition to CLEANING
from outside the FSM's normal flow. It uses the same guarded transition
function. Emergency CLEANING triggered by SIGCHLD is indistinguishable from
any other CLEANING entry -- the same sequence runs.

### 9.4 Graceful Shutdown

On receiving shutdown { grace_ms } from lifecycle.ts:

    1. Send SIGTERM to all child processes simultaneously.
    2. Set shutdown timer for grace_ms milliseconds.
    3. Wait for all processes to exit.
    4. Any process alive after grace_ms: send SIGKILL.
    5. Wait for all waitpid calls to complete.
    6. Report all_children_stopped to lifecycle.ts.

Default grace_ms is 10000 (10 seconds). Client projects may request a longer
grace period via the lifecycle_state_register message's shutdown_grace_ms
field. pmo uses the maximum of all registered grace periods.

---

## SECTION 10: TUI

The TUI is implemented in src/daemon/tui.ts using raw ANSI escape sequences.
No external TUI library. No curses. No blessed. No ink. No react-based
terminal UI. Raw escape sequences on a raw-mode TTY.

### 10.1 Design Rationale

External TUI libraries are transitive dependencies with their own failure
modes. A broken dependency should not prevent the operator from seeing system
state during a production incident at 0200. ANSI escape sequences have been
stable since the ANSI X3.64 standard and will continue to work on any modern
terminal emulator. The dependency is the terminal itself, which pmo requires
to operate at all.

The frame buffer model renders fixed screen regions. Only changed cells are
redrawn. pmo does not clear the screen on each update cycle. It moves the
cursor to changed cells using ESC[row;colH and writes the new value in place.
This prevents flicker and keeps the TUI readable on slow connections or high
latency SSH sessions.

### 10.2 Screen Layout

    +-----------------------------------------------------------------+
    | HEADER: pmo version, session UUID short, current time, elapsed  |
    +-----------------------------------------------------------------+
    | STATE:  current lifecycle state, state message                   |
    +-----------------------------------------------------------------+
    | HOP TABLE:                                                       |
    | HOP  HOST         STATUS       ACK    GUARD  DEADMAN    MODE    |
    |  0   jump01       LIVE          1s     OK    4:58       SSH    |
    |  1   relay01      LIVE          3s     OK    9:54       SSH    |
    |  2   target01     ALPINE       11s     OK   14:41     KEXEC   |
    +-----------------------------------------------------------------+
    | FLASH: [progress bar] 78%                                        |
    |        STAGE: write_firmware_chunk_14_of_18                     |
    |        TOOL: storcli   DEVICE: /dev/sg2                         |
    +-----------------------------------------------------------------+
    | LOG: (last N entries)                                            |
    |  14:31:57  [hop2] lflcore: WRITE_BUFFER issued -> /dev/sg2     |
    |  14:31:49  [hop1] heartbeat ACK received                        |
    |  ...                                                             |
    +-----------------------------------------------------------------+
    | INPUT: (active only when operator input required)                |
    +-----------------------------------------------------------------+

### 10.3 STATUS Column Codes

    LIVE        green    Heartbeat current, SSH up.
    ALPINE      cyan     Host in alpine initramfs (expected during flash).
    REBOOTING   yellow   Cold reboot in progress, SSH will return.
    RECONNECT   yellow   lflbridge in exponential backoff reconnect.
    LOST        red      Heartbeat lost, reconnect failing.
    DEADMAN     red blink Outer deadman fired, guard cleanup running.
    CLEAN       grey     Deadman sentinel detected, assumed clean by guard.
    UNKNOWN     white    State cannot be determined. Operator decision needed.

### 10.4 DEADMAN Column Codes

    MM:SS green   Normal countdown. More than 60 seconds remaining.
    MM:SS yellow  Less than 60 seconds remaining. Urgency indicated.
    SUSPENDED     cyan   Planned suspension active. kexec/reboot window.
    FIRING        red    Deadman fire sequence running on this hop.
    CANCELLED     grey   Clean shutdown signal sent. Cancellation in flight.

### 10.5 Input Region

The INPUT region activates when operator_input_required arrives on the IPC
socket. The region expands to show the full consent prompt: probe results,
proposed operation, failure modes, recovery path, estimated time, and the
specific input the operator must provide.

The operator types into the INPUT region. pmo reads it with TTY raw mode.
On Enter, the input is validated, logged to engagement.log as a timestamped
operator action, and sent back to the requesting component as operator_response.
The INPUT region collapses. Normal TUI rendering resumes.

---

## SECTION 11: SESSION MANAGEMENT

### 11.1 Session Directory Structure

    ~/.pmo/sessions/<uuid>/
    |
    +-- session.json              State, lineage UUID, hop topology, agent PID,
    |                             component registry, current lifecycle state.
    +-- mutations.ndjson          THE mutation log. Append-only. Never deleted.
    +-- cleanup_backlog.ndjson    Failed rollbacks (manual remediation).
    +-- engagement.log            Human-readable chronological log (not NDJSON).
    +-- probe_result.json         Structured preflight probe output.
    +-- pmo.sock                  IPC socket. Deleted on clean exit.
    +-- agent.sock                Session-scoped ssh-agent socket.

    ~/.pmo/locks/<target_host>.lock    Engagement lock. Contains session UUID
                                       and lineage UUID.

    ~/.pmo/known_targets/<target>.json Previous session UUID, fingerprint, hops.

### 11.2 Lineage UUID

session.json contains two UUIDs:
  - session_uuid: the identifier for this engagement (used in paths, messages).
  - lineage: generated once at session creation, never changed, embedded in
             the engagement lock.

The lineage UUID is the basis for resume and unlock safety. --resume validates
that the session.json lineage matches the lineage in the engagement lock file.
--force-unlock requires typing the lineage UUID verbatim. An operator who
does not know the lineage UUID cannot unlock a session they did not start.

This is borrowed directly from Terraform's state locking model. The lineage
prevents accidental unlock of the wrong session when multiple sessions exist
for different targets on the same workstation.

### 11.3 --resume Semantics

--resume <uuid> is cleanup-only mode. It never re-runs preflight. It never
re-creates accounts. It never re-applies mutations. It reads the mutation log,
determines what was done, attempts reconnection to surviving resources, and
runs the rollback iterator with guided operator pauses at CRITICAL JUNCTIONs.

On resume:

    1. Read session.json. Validate lineage vs engagement lock.
    2. Read mutations.ndjson. Build pending rollback set.
    3. Render summary to TUI: what was done, what hops are affected,
       what is known to be unclean.
    4. For each affected hop:
       a. Attempt SSH reconnect using session ephemeral key.
       b. Check .deadman_fired sentinel:
          - Present: assume guard cleaned. Surface to operator. Skip hop.
          - lflguard alive: send cancel signal. Proceed to guided cleanup.
          - Neither: surface UNKNOWN. Operator decides.
    5. Run rollback iterator with CRITICAL JUNCTION pauses.
       At each CRITICAL JUNCTION:
         - Display state evidence (files present, account status).
         - Display proposed rollback with exact command.
         - Display known risk of proceeding vs skipping.
         - Operator types: confirm | skip <mutation_id>
    6. Write backlog for any failures.
    7. Exit with appropriate code.

### 11.4 --show-backlog

--show-backlog <uuid> renders cleanup_backlog.ndjson as a human-readable
ASCII table:

    MUTATION_ID     | HOP | HOST         | TYPE                | ROLLBACK COMMAND
    xyz123abc456def |  0  | jump01.corp  | firewall_rule_added | nft delete rule...
    abc456def789ghi |  0  | jump01.corp  | lfl_account_created | userdel -r lfl
    def789ghi012jkl |  2  | target.corp  | sudoers_written     | rm -f /etc/sudoers...

Each row contains the exact shell command to run manually. No interpretation
required. The operator can copy-paste each command directly into an SSH
session to the affected host.

---

## SECTION 12: CLEANUP SYSTEM

Cleanup is the most important part of pmo. Everything else exists to make
cleanup possible, correct, and complete. The mutation log exists so cleanup
can be replayed correctly. The deadman exists so cleanup runs even when pmo
is dead. The backlog exists so cleanup failures are surfaced rather than
silently skipped.

### 12.1 Cleanup Budget

The cleanup budget prevents cleanup from running forever:

    total_budget_seconds = sum(all pending rollback timeouts) * 1.5

The 1.5 multiplier provides headroom for slow network operations without
allowing unbounded runtime. If budget is exceeded: write all remaining
pending rollbacks to cleanup_backlog.ndjson, exit 21.

Exit code 21 is an explicit signal to the operator: cleanup did not fully
complete. Run --show-backlog to see what remains.

### 12.2 Hop Ordering

Cleanup processes hops in reverse order: hop N before hop N-1. This is
the Terraform dependency-ordered destroy model applied to SSH hop chains.

Hop N was set up through hop N-1's SSH tunnel. Hop N's resources depend on
hop N-1's lfl account for SSH access. If hop N-1's account is deleted before
hop N is cleaned, hop N's cleanup becomes unreachable.

Within a hop, mutations are rolled back in reverse chronological order:
the last mutation applied to a hop is the first to be rolled back.
The lfl_account_created mutation is always the last mutation applied to
any hop (it enables subsequent SSH access). It is therefore always the
first to be rolled back. Rolling back lfl_account_created deletes the lfl
user account, which terminates lflguard's own process on that hop. This
self-termination is the last act of cleanup on every hop.

### 12.3 Dead Letter Queue

cleanup_backlog.ndjson accumulates every rollback that failed or was skipped
due to budget exhaustion. Each entry contains the mutation_id, hop_index,
host, mutation_type, the exact rollback_command that failed, and the
failure_reason.

The backlog is written atomically using tmp+rename. It is read by
--show-backlog and --resume. --resume refuses to proceed if a backlog exists
without operator acknowledgment: exit code 31 prompts the operator to review
the backlog before attempting further automated cleanup.

---

## SECTION 13: CLIENT PROJECT INTEGRATION CONTRACT

Client projects integrate with pmo by connecting to pmo.sock during their
startup sequence and adhering to the IPC contract. The contract defines the
complete interface between pmo and its clients.

### 13.1 Integration Steps (every client project)

    1. Spawn with pmo.sock path provided via environment variable PMO_SOCK.
    2. Connect to pmo.sock on startup.
    3. Send register message: { component_id, component_type, version }.
    4. Register custom mutation types via mutation_type_register.
    5. Register custom lifecycle states via lifecycle_state_register if needed.
    6. Send mutation_event for every state change on remote systems.
    7. Send operator_input_required for any operator interaction.
    8. Report process_state changes for all child processes.
    9. Handle lifecycle_transition messages from pmo.
    10. Handle shutdown gracefully within the registered grace period.

### 13.2 sshninjamaster Integration

sshninjamaster is pmo's Layer 2 client. It provides SSH ControlMaster chains,
SFTP file transfer, and hop-level account management. It runs as a set of
lflbridge child processes supervised by pmo.

sshninjamaster registers these mutation types with pmo:

    lflguard_deployed, lfl_account_created, sshd_dropin_written,
    sshd_reloaded, firewall_rule_added, sudoers_written, lflcore_deployed,
    alpine_deployed, lflbridge_spawned, deadman_suspended

For each registered type, sshninjamaster provides the rollback_policy
including the rollback command, idempotency check, timeout, and on_failure
behavior. pmo stores these and applies them during the CLEANING state.

sshninjamaster's lflbridge processes receive deadman_suspend messages from
pmo and write .heartbeat_config to affected hops via SFTP. They receive
deadman_cancel messages and write .deadman_cancel_token. They touch .heartbeat
every 30 seconds as long as the SSH channel is live.

sshninjamaster is useless without pmo: it has no mutation log, no cleanup
orchestration, no TUI, no session management, no deadman coordination.
Its SSH tunnels are infrastructure without purpose.

sshninjamaster is also useless without linuxfirmwareflasher: its SSH tunnels
reach targets where payloads must run. Without a payload, the tunnels carry
nothing.

### 13.3 linuxfirmwareflasher Integration

linuxfirmwareflasher is pmo's Layer 3 client. It provides the firmware flash
payload: initramfs build, lflguard SEA binary, lflcore Python application,
coldproof verification, and post-restore probing.

linuxfirmwareflasher registers these mutation types with pmo:

    kexec_initiated, cold_reboot_initiated, flash_tool_selected,
    flash_executed, flash_aborted_partial, coldproof_verified, host_restored

linuxfirmwareflasher registers these custom lifecycle states:

    POST_FLASH_REBOOT:  entered after coldproof match=true, target rebooting.
                        deadman_extension_seconds=600 (10-minute POST window).
    POST_FLASH_VERIFY:  entered after SSH reconnect succeeds post-reboot.
                        Operator reviews restoration report, types hostname.

linuxfirmwareflasher sends operator_input_required for two prompts:
  - The preflight consent prompt (full probe results + what will happen).
  - The flash tool consent prompt (detected controller, proposed tool, override).

linuxfirmwareflasher is useless without sshninjamaster: lflguard and lflcore
cannot be deployed to remote targets without an SSH layer to carry them.

linuxfirmwareflasher is useless without pmo: its flash operations cannot be
logged, its cleanup cannot be orchestrated, its post-flash state cannot be
tracked through the operator confirmation sequence.

### 13.4 The Chain

All three projects form a chain where each is useless without the others.
This is not a design flaw. It is the correct decomposition of three distinct
concerns that happen to be necessary in combination for the firmware flashing
use case.

The decomposition enables each concern to be developed, tested, and reasoned
about independently. pmo can be tested without SSH. sshninjamaster can be
tested without firmware. linuxfirmwareflasher can be tested against a mock
pmo IPC server. The IPC contract is the test boundary.

---

## SECTION 14: FILE STRUCTURE

### 14.1 Source Tree

    puppetmasterorchestrator/
    |
    +-- src/
    |   |
    |   +-- shared/
    |   |   +-- types.ts         Result<T,E>, AppError, ErrCode, RiskClass
    |   |   +-- constants.ts     PMO_SOCK_PATH, PMO_CHECKPOINT_INTERVAL=25,
    |   |   |                    PMO_PROCESS_STARTSECS=30, TTL_FORMULA,
    |   |   |                    BACKOFF_INITIAL=5s, RECONNECT_INITIAL=30s,
    |   |   |                    RECONNECT_CAP=120s, MAX_RECONNECT_ATTEMPTS=20,
    |   |   |                    CLEANUP_BUDGET_MULTIPLIER=1.5
    |   |   +-- ipc.ts           Canonical IPC envelope, all message types,
    |   |   |                    NDJSON parser, connection utilities
    |   |   +-- session.ts       UUID generation, lineage generation,
    |   |                        path helpers (~/.pmo/sessions/<uuid>/*)
    |   |
    |   +-- mutation/
    |   |   +-- types.ts         MutationEntry discriminated union, all
    |   |   |                    pmo-owned mutation types, RollbackPolicy
    |   |   +-- mutation_log.ts  append(), checkpoint(), fsync+readback,
    |   |   |                    halt on PMO_MUTATION_FSYNC_FAIL
    |   |   +-- checkpoint.ts    periodic N=25 trigger, named checkpoints
    |   |   +-- rollback.ts      reverse iterator, idempotency check,
    |   |   |                    rollback dispatch, budget enforcement,
    |   |   |                    hop ordering
    |   |   +-- backlog.ts       cleanup_backlog.ndjson writer,
    |   |                        --show-backlog ASCII table renderer
    |   |
    |   +-- daemon/
    |       +-- index.ts         arg parse, session init, lifecycle.start()
    |       +-- lifecycle.ts     FSM, transition table, transition guards,
    |       |                    custom state registry, emergency CLEANING
    |       +-- supervisor.ts    child registry, SIGCHLD reap loop,
    |       |                    BACKOFF vs RECONNECT, exponential backoff,
    |       |                    graceful shutdown
    |       +-- process_table.ts PID-to-state map, time_alive tracking,
    |       |                    last_seen timestamps, restart policy lookup
    |       +-- ipc_server.ts    Unix domain socket bind, accept, route,
    |       |                    envelope validation, component registry,
    |       |                    operator_input queue
    |       +-- deadman.ts       per-hop TTL tracking, suspension window
    |       |                    management, cancel token coordination,
    |       |                    deadman_suspend/cancel IPC dispatch
    |       +-- tui.ts           raw ANSI frame buffer, fixed regions,
    |       |                    delta-redraw, color codes, status columns,
    |       |                    DEADMAN countdown, INPUT region
    |       +-- input.ts         TTY raw mode, consent prompt renderer,
    |       |                    hostname confirmation, option selection,
    |       |                    operator_input_required queue handler
    |       +-- log_imprint.ts   engagement.log writer (human-readable,
    |                            timestamped, not machine-parseable)
    |
    +-- tsconfig.base.json       target: ES2022, module: NodeNext, strict,
    |                            esModuleInterop, sourceMap, declaration
    +-- tsconfig.daemon.json     extends base, includes daemon + shared + mutation
    +-- tsconfig.shared.json     extends base, includes shared only
    +-- package.json             name: puppetmasterorchestrator
    |                            bin: { pmo: ./dist/daemon/index.js }
    |                            scripts: build, test, lint
    +-- .gitignore               dist/, node_modules/, ~/.pmo/ (never committed)
    +-- README.md

### 14.2 Runtime Tree

    ~/.pmo/
    +-- sessions/
    |   +-- <uuid>/
    |       +-- session.json
    |       +-- mutations.ndjson
    |       +-- cleanup_backlog.ndjson
    |       +-- engagement.log
    |       +-- probe_result.json
    |       +-- pmo.sock
    |       +-- agent.sock
    |
    +-- locks/
    |   +-- <target_host>.lock
    |
    +-- known_targets/
        +-- <target_host>.json

---

## SECTION 15: BUILD SYSTEM

### 15.1 Compilation

pmo is a standard Node.js TypeScript application. No bundling. No tree-shaking.
TypeScript compiled to JavaScript in dist/. The bin entry point is
dist/daemon/index.js.

    npm run build    # tsc -p tsconfig.daemon.json

Node.js version requirement: 22 LTS or later. pmo uses:
  - fs (mutation log, session files, fsync, readback)
  - net (Unix domain socket IPC server)
  - child_process (spawn, waitpid via SIGCHLD)
  - process (signal handling, TTY raw mode, stdout)
  - crypto (UUID generation using randomUUID())
  - os (homedir, tmpdir)
  - readline (not used -- TTY raw mode is manual)

No external npm dependencies. This is not aesthetic minimalism. It is a
reliability requirement. A daemon that manages production operations during
a maintenance window must not fail because a transitive dependency published
a breaking change. The only runtime dependency is Node.js itself.

### 15.2 Testing

    npm test     # runs test suite

Tests cover:

    mutation/mutation_log.ts:    write-before-execute protocol correctness.
                                 fsync readback verification logic.
                                 halt behavior on readback mismatch.
                                 concurrent write safety.

    mutation/rollback.ts:        reverse iterator order correctness.
                                 idempotency check behavior (present/absent).
                                 per-step timeout enforcement.
                                 budget calculation and exhaustion.
                                 hop ordering guarantee.

    daemon/lifecycle.ts:         FSM transition table completeness.
                                 invalid transition detection and handling.
                                 custom state registration and insertion.
                                 emergency CLEANING path.

    daemon/ipc_server.ts:        envelope validation (required fields).
                                 message routing by type and source.
                                 connection accept and close handling.
                                 operator_input_required queue ordering.

    daemon/deadman.ts:           TTL calculation per hop_index.
                                 suspension window logic.
                                 cancel token generation and validation.
                                 stale detection after suspension expires.

    daemon/supervisor.ts:        BACKOFF detection (time_alive < startsecs).
                                 RECONNECT detection (time_alive >= startsecs).
                                 backoff schedule calculation.
                                 FATAL trigger after max_retries.
                                 reconnect_exhausted trigger.

Not tested by unit tests (OS/terminal dependent):
    - TUI rendering (tested via manual integration scenario).
    - supervisor.ts SIGCHLD handling (tested via integration scenario).

### 15.3 package.json Scripts

    {
      "name": "puppetmasterorchestrator",
      "version": "1.0.0",
      "bin": {
        "pmo": "./dist/daemon/index.js"
      },
      "scripts": {
        "build":      "tsc -p tsconfig.daemon.json",
        "build:watch":"tsc -p tsconfig.daemon.json --watch",
        "test":       "node --test dist/test/**/*.test.js",
        "lint":       "tsc --noEmit -p tsconfig.daemon.json",
        "clean":      "rm -rf dist/"
      }
    }

---

## SECTION 16: CLI INTERFACE

pmo is not operator-facing in normal operation. Client projects provide their
own CLIs. pmo provides administrative commands for session management:

    pmo --resume <uuid>
        Cleanup-only resume. Guided rollback with pauses. Requires lineage match.

    pmo --show-backlog <uuid>
        Render cleanup_backlog.ndjson as ASCII table with remediation commands.

    pmo --list-sessions
        List ~/.pmo/sessions/ entries with state, hop count, mutation count,
        outstanding rollbacks.

    pmo --force-unlock <uuid>
        Remove engagement lock. Requires typing lineage UUID verbatim.

    pmo --version
        Print pmo version and Node.js version.

    pmo --help
        Print usage summary.

Internal use only (called by client projects):

    pmo --session <uuid> --sock <path>
        Start pmo daemon for an existing session directory. Client project
        passes PMO_SOCK via environment to child processes.

---

## SECTION 17: EXIT CODES

    0   Engagement complete. All cleanup done. All mutations rolled back.
    1   Operator abort (SIGINT or SIGTERM during engagement).
    2   IPC server failed to bind (address already in use).
    3   Session directory creation failed (permissions, disk full).
    4   Mutation log fsync verification failed (PMO_MUTATION_FSYNC_FAIL).
    5   Engagement lock acquisition failed (another session holds it).
    10  Child process entered FATAL state (BACKOFF retries exhausted).
    11  Preflight hard failure reported by client project.
    12  Operation failure. Client project reported abort. Operator confirmed.
    13  Deadman cascade detected. Guard cleanup assumed. Operator acknowledged.
    20  Cleanup complete but backlog non-empty. Manual remediation required.
    21  Cleanup budget exceeded. Partial cleanup. Backlog written.
    30  --resume: session UUID not found in ~/.pmo/sessions/.
    31  --resume: cleanup_backlog.ndjson exists. Manual review required first.
    32  --resume: session state is DONE. Nothing to do.
    33  --resume: lineage mismatch. UUID does not match engagement lock.

Exit codes 20 and 21 are the most important for operators to recognize.
Both indicate that cleanup did not fully complete. Both require running
--show-backlog and manually executing the listed commands on the affected
hosts before the target can be considered clean.

---

## SECTION 18: SECURITY CONSIDERATIONS

### 18.1 pmo.sock Permissions

pmo.sock is created with mode 0600. Only the user running pmo can connect
to the socket. Client projects run as the same user as pmo. No world-readable
or group-readable IPC socket.

### 18.2 Session Directory Permissions

~/.pmo/sessions/<uuid>/ is created with mode 0700. All files within are
created with mode 0600 unless they are executables (0700). The ephemeral
private key (agent.sock's backing key) is 0600. The engagement lock is 0600.

### 18.3 Lineage UUID Entropy

Lineage UUIDs are generated using crypto.randomUUID() which uses the OS
CSPRNG. The UUID provides 122 bits of entropy. --force-unlock requiring
the full lineage UUID typed verbatim is not a security control -- it is a
correctness control to prevent operating on the wrong session. The lineage
UUID is not secret, just specific.

### 18.4 ssh-agent Isolation

The session-scoped ssh-agent is bound to agent.sock in the session directory
(mode 0600). It is not the operator's default ssh-agent. Child processes
receive SSH_AUTH_SOCK pointing to this session-specific socket. When the
session ends, the agent is killed and the socket is deleted as part of the
agent_spawned rollback. The operator's persistent ssh-agent is not affected.

### 18.5 Mutation Log Integrity

mutations.ndjson is append-only during an engagement. pmo does not provide
cryptographic integrity for the mutation log. It is a local file owned by
the operator. The assumption is that the operator workstation is trusted.
An attacker with access to the operator workstation who can modify
mutations.ndjson can subvert cleanup. This is accepted risk: the threat
model for pmo is operational failure, not active adversarial attack on the
operator workstation.

---

## SECTION 19: DESIGN INSPIRATIONS (EXPLICIT)

### 19.1 PostgreSQL WAL

Applied in: mutation/mutation_log.ts, mutation/checkpoint.ts

Steals:
  - write-before-execute invariant (status=pending fsynced before operation)
  - fsync readback verification (2018 Linux fsync bug lesson)
  - periodic checkpoint (N=25, bounds replay time)
  - PITR model (--resume reads log from last checkpoint forward)

### 19.2 supervisord

Applied in: daemon/supervisor.ts, daemon/process_table.ts

Steals:
  - BACKOFF vs RECONNECT (startsecs as the dividing line)
  - named process states (STOPPED, STARTING, RUNNING, BACKOFF, STOPPING,
    EXITED, FATAL) plus pmo's addition: RECONNECT
  - SIGCHLD-based reap loop with waitpid
  - max_retries for BACKOFF, max_attempts for RECONNECT

### 19.3 HashiCorp Vault

Applied in: daemon/deadman.ts, mutation/backlog.ts, mutation/rollback.ts

Steals:
  - dynamic secrets model (every ephemeral resource has TTL, deadman revokes)
  - irrevocable lease UI equivalent (--show-backlog with exact commands)
  - cleanup budget (prevent lease-explosion equivalent in rollback)
  - prefix revocation model (cascade by hop_index, hop N before hop N-1)

### 19.4 Terraform

Applied in: daemon/lifecycle.ts, mutation/mutation_log.ts, session files

Steals:
  - lineage UUID in state file (prevents wrong-session operations)
  - force-unlock requiring lock ID verbatim
  - dependency-ordered destroy (hop N before hop N-1)
  - dead-letter backlog with --show-backlog equivalent

### 19.5 Spacecraft Command Loss Timers

Applied in: daemon/deadman.ts, (lflguard-side via sshninjamaster)

Steals:
  - predefined recovery sequence on heartbeat loss (cleanup_payload.json)
  - planned suspension for expected blackouts (deadman_suspended_until)
  - clean cancellation on re-established contact (deadman_cancel_token)
  - nested independent timers at different subsystem levels (outer + inner)
  - self-termination as final act (userdel -r lfl)

### 19.6 Saga Pattern

Applied in: mutation/rollback.ts

Reference: Garcia-Molina and Salem (1987), "Sagas"

Steals:
  - long-lived transaction decomposed into local transactions with compensating
    operations
  - idempotency requirement for compensating operations
  - dead-letter queue for failed compensations (cleanup_backlog.ndjson)
  - no held locks between saga steps

---

## SECTION 20: WHAT SURVIVES

This section documents the principle that governs every implementation
decision in pmo.

The whitepaper is written before the code. The code is written to implement
the whitepaper. When the implementation encounters a conflict with the
whitepaper, there are two resolutions:

1. The implementation is wrong. Fix the implementation to match the whitepaper.
2. The whitepaper is wrong. Update the whitepaper with the correct decision,
   then implement the updated design.

The whitepaper is never silently wrong. Either it is correct and authoritative,
or it is updated to reflect a design decision that survived contact with
implementation reality. The version number of the whitepaper advances when
the design changes. The old version is preserved in git history.

pmo v1.0 is the first expression of this infrastructure, extracted from
linuxfirmwareflasher v2's lessons. Every design decision in this document
was either learned from lfl v1 and v2's mistakes or borrowed from a
well-documented system that already solved a specific problem correctly.

The trajectory after v1.0 is determined by use, not by prediction. The first
client project that is not linuxfirmwareflasher will reveal what the IPC
contract gets wrong and what the extension model gets right. That experience
produces v1.1. After two distinct client projects have exercised pmo in
production, v2.0 generalizes what was hardcoded.

The rule: do not add extension points for use cases that do not yet exist.
The v1.0 IPC contract is exactly what sshninjamaster and linuxfirmwareflasher
need. Nothing more. Premature generalization produces interfaces that serve
neither the current use case well nor the anticipated future use case at all.

"What survives contact with reality becomes the whitepapered plan."
-- Jerald Sibbeston

---

END OF WHITEPAPER v1.0

open_markers: 0
status: spec_complete_pre_implementation
next_file: src/shared/types.ts
