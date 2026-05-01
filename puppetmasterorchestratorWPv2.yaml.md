# ============================================================
# puppetmasterorchestratorWPv2.yaml.md
# PuppetMasterOrchestrator — Architecture Whitepaper
# Version: 2.0.0  |  Status: LOCKED — DIAMOND GRADE
# Date: 2026-05-01
# Authors: Jerald Sibbeston + AI pair
# Preceding document: puppetmasterorchestratorWPv1.md
# Audit basis: stack_audit_report_2026-04-30
#              18 findings identified. All resolved herein.
# All design markers closed. No open decisions remain.
# Implementation may proceed on all sections.
# ============================================================

document:
  name: puppetmasterorchestratorWPv2
  component: puppetmasterorchestrator
  abbreviation: pmo
  version: "2.0.0"
  status: LOCKED
  grade: diamond
  date: "2026-05-01"
  preceding_document: puppetmasterorchestratorWPv1.md
  audit_basis: stack_audit_report_2026-04-30
  audit_findings_total: 18
  audit_findings_resolved_herein: 13
  audit_findings_resolved_in_snm_wp: 3
  audit_findings_resolved_in_lfl_wp: 2
  authority_statement: |
    This whitepaper supersedes v1 in all respects. v1 was authored before
    the full stack was designed. v2 is authored with the wisdom of a completed
    three-layer stack: pmo, snm, lfl. lfl WPv2 is the most authoritative
    source on domain behaviour. This document is authoritative on orchestration
    behaviour. types.ts is a downstream artifact of this document.
    types.ts does not precede this document. This document precedes types.ts.
    No design decisions are left for implementation time. All markers are
    closed. Every branch of every state machine is fully specified.
    Implement exactly what is written. Do not invent beyond it.

# ============================================================
# AUDIT RESOLUTION INDEX
# Every finding from stack_audit_report_2026-04-30 is listed here
# with its resolution location. Cross-check before implementation.
# ============================================================

audit_resolution_index:
  - finding: "1.1"
    title: "No listener on TCP:50000 for Alpine IPC relay"
    resolution_location: "ipc_contract.topology"
    summary: |
      pmo owns a Unix domain socket IPC server. snm's lflbridge_N spawns a
      socat relay (apk: socat, present in Alpine base layer) after Alpine
      reconnect is confirmed, bridging TCP:50000 (reverse-tunnelled from Alpine
      via ssh -R) to pmo's Unix socket. pmo has no socat awareness. From pmo's
      perspective all IPC clients are equivalent regardless of transport.
      Fully specified in snm WPv2 reconnect sequence. Port allocation documented
      in architecture_overview.port_allocation.

  - finding: "1.2"
    title: "Session layer cleanup payload stale at T=0"
    resolution_location: "ipc_contract.inbound_messages.mutation_snapshot_request"
    summary: |
      lfl drives build_session_layer.ts timing via IPC. pmo provides a
      mutation_snapshot_response on demand — a point-in-time read from
      CockroachDB mutations table. Session layer cleanup_payload.json is
      built post-setup, pre-kexec. The stale T=0 payload problem is eliminated.

  - finding: "1.3"
    title: "userdel blocks Alpine clean exit path"
    resolution_location: "lfl WPv2 — lflguard context detection"
    summary: |
      pmo records Alpine context in session state. lflguard context detection
      (Alpine vs production Linux cleanup path) is a lfl WPv2 concern.
      pmo receives mutation_event results from lflguard cleanup regardless
      of which path executed. pmo does not prescribe cleanup steps to lflguard.

  - finding: "1.4"
    title: "pmo FSM has no extension mechanism"
    resolution_location: "fsm.extension_api"
    summary: |
      lifecycle_state_register IPC message defined. Any component may register
      custom states with valid transition topology and TUI display labels.
      Registered states are persisted in CockroachDB lifecycle_states table
      and reconstructed on --resume.

  - finding: "1.5"
    title: "Alpine host key mismatch on snm reconnect"
    resolution_location: "fsm.core_states.PREFLIGHT (CHECK_ALPINE_KEYGEN)"
    summary: |
      During PREFLIGHT, pmo's session builder generates a session-specific
      Ed25519 SSH host key pair for Alpine. Public key is stored in
      CockroachDB sessions.alpine_ssh_host_pubkey and added to operator
      known_hosts before kexec fires. Private key is queued for baking into
      the Layer 2 session cpio at build_session_layer time. Alpine boots
      with a known host key. snm reconnect never encounters a mismatch.

  - finding: "1.6"
    title: "Firewall implementation not probed before nft rule insertion"
    resolution_location: "fsm.core_states.PREFLIGHT (CHECK_FIREWALL)"
    summary: |
      CHECK_FIREWALL is a mandatory PREFLIGHT gate. Result stored in
      hw_profiles.firewall_impl (nft | iptables_legacy | none). snm reads
      this before hop setup step 8 and selects the appropriate rule insertion
      method. If none: step 8 is skipped, mutation_event records skip.
      Fully specified in snm WPv2. pmo treats CHECK_FIREWALL as a required
      gate — PREFLIGHT does not pass without a firewall_impl value written.

  - finding: "2.1"
    title: "lflguard built in lfl, deployed by snm — artifact handoff undefined"
    resolution_location: "dependencies.artifact_handoffs"
    summary: |
      lfl CI publishes lflguard as a GitHub release asset with sha256 manifest.
      snm prebuild script downloads and verifies. Pinned version tag and sha256
      committed to snm repository. Explicit, auditable, versioned inter-repo
      dependency. No automatic version following.

  - finding: "2.2"
    title: "mutation_confirm missing from pmo outbound IPC contract"
    resolution_location: "ipc_contract.outbound_messages.mutation_confirm"
    summary: |
      mutation_confirm is a defined outbound message. pmo sends it after
      WAL write to CockroachDB is durably confirmed (fsync + readback).
      This is the trigger for any operation that depends on confirmed
      durable state, including session layer rebuild.

  - finding: "2.3"
    title: "snm_request undefined in pmo and snm IPC contracts"
    resolution_location: "ipc_contract.inbound_messages.client_request"
    summary: |
      General client_request routing message defined. snm_request is a struck
      term. All inter-component operations use client_request { target_component,
      op, payload } routed by pmo. snm handles sftp_push_request, sftp_pull_request,
      and secrets_push ops from client_request payloads.

  - finding: "2.4"
    title: "NIC bonding/VLAN not detected — Alpine boot reachability unwarned"
    resolution_location: "fsm.core_states.PREFLIGHT (CHECK_NIC_TOPOLOGY)"
    summary: |
      NIC topology is a mandatory PREFLIGHT probe item stored in hw_profiles.
      If bonded or VLAN interfaces are detected: non-blocking TUI warning
      surfaced. Operator acknowledges risk via NIC_TOPOLOGY_RISK_ACK consent
      gate before proceeding. Acknowledgement is a permanent consent_event.

  - finding: "2.5"
    title: "pmo supervisor vs snm internal reconnect — dual authority conflict"
    resolution_location: "supervisor"
    summary: |
      Mode A (dead process) and Mode B (dead ControlMaster, live process)
      are explicitly separated. reconnect_window_declare suppresses FATAL
      classification during expected reconnect windows. Mode B is handled
      entirely inside snm. pmo receives process_state events and updates TUI.

  - finding: "2.6"
    title: "IPMI password delivery in Alpine undefined"
    resolution_location: "ipc_contract.inbound_messages.client_request (secrets_push op)"
    summary: |
      IPMI password is held in pmo memory only after operator entry at PREFLIGHT.
      Never written to disk by pmo. lfl emits client_request { target: snm,
      op: secrets_push } routed by pmo to snm. snm delivers via authenticated
      SFTP to Alpine tmpfs after reconnect. lflguard sets env var. tmpfs file
      deleted after lflcore reads it. Fully specified in snm WPv2.

  - finding: "2.7"
    title: "pmo --resume in ALPINE_BOOTING state undefined"
    resolution_location: "resume.state_specific_paths.ALPINE_BOOTING + meshprobe"
    summary: |
      All four Banner outcomes for ALPINE_BOOTING resume are fully specified.
      Banner outcome A sub-paths are fully defined including the CockroachDB
      join pending edge case, which resolves to INTERVENTION_REQUIRED as the
      final accepted contract (DESIGN_PENDING_001 CLOSED).
      meshprobe probe configuration (5-minute baseline, 30-second interval,
      early exit on positive signal, operator-consented extended wait) is
      fully specified in the meshprobe section (DESIGN_PENDING_002 CLOSED).
      No design markers remain open. FATAL classification in this state
      is always operator-consented. pmo never autonomously decides the
      outcome of an unknown boot state.

# ============================================================
# LEXICON
# Locked terms for puppetmasterorchestrator domain.
# Non-substitutable per lexicon_protocol v1.1.
# ============================================================

lexicon:
  authority: |
    All terms below are LOCKED. Locked terms are non-substitutable.
    No paraphrase, no synonym, no industry-equivalent swap.
    RAG, MoE, KG, Saga, Orchestrator (as a generic term) are comparisons only.
    Use the locked term or [NAME PENDING] + plain-prose description.

  terms:
    - term: puppetmasterorchestrator
      abbreviation: pmo
      build_state: planned
      definition: |
        The top-level orchestration component. Owns the engagement lifecycle FSM,
        the IPC hub (Unix domain socket), the CockroachDB cluster bootstrap,
        the Ink TUI, the consent protocol, child process supervision, meshprobe
        coordination, --resume logic, and sessionoutcome artifact generation.
        Does not perform SSH, firmware flashing, or hardware discovery directly.
        Orchestrates registered components that do.

    - term: sshninjamaster
      abbreviation: snm
      build_state: planned
      definition: |
        The SSH session management component. Registered with pmo as a component.
        Owns hop topology, ControlMaster management, lflbridge_N processes,
        internal reconnect FSMs, socat relay spawn, meshprobe SSH probe loop,
        and secure file delivery. Defined fully in snm WPv2.

    - term: linuxfirmwareflasher
      abbreviation: lfl
      build_state: planned
      definition: |
        The firmware flashing component. Registered with pmo as a component.
        Owns PREFLIGHT checks, session layer construction, kexec sequence,
        lflguard deployment, lflcore orchestration, and all firmware operations.
        Defined fully in lfl WPv2.

    - term: lflguard
      build_state: planned
      definition: |
        A Bun-compiled Node.js single executable (~30–80 MB). Runs as PID 1
        in Alpine. Owns the deadman timer, lflcore process lifecycle, state_query
        responder, and autonomous cleanup sequence. Built in lfl repository.
        Deployed to target by snm via SFTP. Baked into Layer 2 session cpio.
        No Bun runtime required in Alpine — the binary is self-contained.
        Same Node.js runtime as lflcore. Single language across the entire stack.

    - term: lflcore
      build_state: planned
      definition: |
        Firmware operation executor. Runs as a child of lflguard in Alpine.
        Shells out to ipmiutil, nvme-cli, fwupd, flashrom, kexec-tools,
        and hardware discovery tools. Emits lifecycle_transition and
        mutation_event messages to pmo via the IPC relay tunnel.

    - term: lflbridge_N
      build_state: planned
      definition: |
        A snm child process managing a single hop-chain SSH connection.
        N is a session-unique integer. Owns ControlMaster lifecycle, reverse
        tunnel establishment on :50000 (IPC relay) and :26257 (CockroachDB
        join), socat relay spawn, meshprobe SSH probe loop during reconnect
        windows, and internal reconnect FSM with backoff.

    - term: meshprobe
      build_state: planned
      definition: |
        pmo's distributed target state observation mechanism. During ALPINE_BOOTING
        and POST_FLASH_REBOOT states, snm runs a continuous SSH probe loop against
        the target. Every probe result is written to the mesh_observations table.
        When Alpine is reached: pmo issues a state_query to lflguard via the
        established IPC relay, and lflguard reports its flash state. When production
        Linux is reached: POST_FLASH_VERIFY confirms firmware version.
        Probe interval: 30 seconds (configurable). Baseline timeout: 300 seconds
        (5 minutes, configurable). Early exit fires immediately on positive signal.
        Multi-hop engagements benefit from CockroachDB Alpine nodes writing
        mesh_observations directly to the shared cluster. Single-hop engagements
        are fully supported — meshprobe operates over direct SSH without CockroachDB
        join being required for basic probe functionality.

    - term: sessionoutcome
      build_state: planned
      definition: |
        The dual-artifact session record generated by pmo at DONE state.
        Comprises sessionoutcome.log (JSON, machine-readable, authoritative)
        and sessionoutcome.md (Markdown, human-readable, boardroom artifact).
        Both are generated from CockroachDB tables. Both are written atomically
        before pmo exits. The sessionoutcome.md is the document that goes into
        the boardroom debrief.

    - term: mutation_event
      build_state: planned
      definition: |
        An IPC message sent by any registered component to pmo, recording a
        discrete reversible state change. Written to CockroachDB mutations table
        as a WAL entry before the operation executes. Status updated to confirmed
        or rolled_back after the operation completes. WAL semantics are enforced
        in application logic. CockroachDB handles the durability.

    - term: mutation_confirm
      build_state: planned
      definition: |
        An IPC message sent by pmo to the originating component after a
        mutation_event has been durably written to CockroachDB (fsync + readback
        verified). This is the authoritative trigger for any downstream operation
        that depends on confirmed durable state, including session layer rebuild
        (build_session_layer.ts). Resolves audit finding 2.2.

    - term: mutation_snapshot
      build_state: planned
      definition: |
        A point-in-time read of all confirmed mutations for a session, provided
        by pmo on demand via mutation_snapshot_request / mutation_snapshot_response.
        Used by lfl to build cleanup_payload.json post-setup, pre-kexec.
        Replaces the stale T=0 session layer payload. Resolves audit finding 1.2.

    - term: lifecycle_state_register
      build_state: planned
      definition: |
        An IPC message sent by a registered component to extend pmo's FSM with
        a custom state. Defines state name, valid transition topology, TUI display
        labels, and reconnect_tolerant flag. Persisted in CockroachDB
        lifecycle_states table. Reconstructed on --resume. Resolves audit finding 1.4.

    - term: reconnect_window_declare
      build_state: planned
      definition: |
        An IPC message sent by a registered component informing pmo that a child
        process death during a named FSM state is expected behaviour, not a fault.
        Suppresses FATAL classification during the declared window.
        Fields: session_id, component_id, state_name.
        No TTL field — the component's deadman owns timeout. pmo reacts to events.
        Window is active until reconnect_window_clear is received.

    - term: reconnect_window_clear
      build_state: planned
      definition: |
        An IPC message sent by a registered component to close an active
        reconnect window. Fields: session_id, component_id.
        pmo updates reconnect_windows.cleared_at. FATAL classification resumes.

    - term: client_request
      build_state: planned
      definition: |
        An IPC message sent by any registered component to pmo, requesting
        routing to another registered component. pmo looks up the target
        component's active IPC connection and forwards the payload.
        This is the only inter-component communication mechanism.
        All formerly-named snm_request operations use this message.

    - term: consent_request
      build_state: planned
      definition: |
        An IPC message sent by pmo to the TUI layer requesting operator
        authorization before a gated operation. Ink TUI renders a full-screen
        consent gate. The gated operation does not proceed until consent_response
        is received. Operator identity and decision are permanently logged.

    - term: consent_response
      build_state: planned
      definition: |
        An IPC message sent by the Ink TUI to pmo carrying the operator's
        decision (approved | denied), operator identifier, timestamp, and
        optional justification. Written to CockroachDB consent_events table.
        The basis for boardroom accountability. Never deleted. Only appended.

    - term: manual_override
      build_state: planned
      definition: |
        A mutation_event subtype emitted when an operator manually declares a
        flash outcome or session status during INTERVENTION_REQUIRED state.
        Carries: operator identifier, declared status, and required free-text
        justification. Written to both mutations and manual_overrides tables.
        Permanent record. Surfaces prominently in sessionoutcome.md with a
        callout before the summary section.

    - term: INTERVENTION_REQUIRED
      build_state: planned
      definition: |
        A pmo FSM core state entered when the resume decision tree cannot
        autonomously determine session state, or when requires_intervention
        is signalled. TUI displays all known mesh_observations, last confirmed
        mutation, and the manual_override form. Session is fully paused.
        No operations proceed without operator action.

  struck_terms:
    - term: snm_request
      struck_date: "2026-05-01"
      reason: |
        Replaced by client_request { target_component: snm, op: [...] }.
        The generic routing mechanism is architecturally correct.
        Domain-specific message names at the routing layer are incorrect.
        snm_request must never reappear in any document, diagram, or code comment.

    - term: ssh-hop
      struck_date: "2026-05-01"
      reason: |
        npm package oharu121/ssh-hop. Insufficient maturity (5 months old,
        no visible community adoption at time of lock). Raw ssh2 is used
        directly for lflbridge_N implementation. Patterns from ssh-hop source
        may be studied for implementation reference — the library is not imported.
        ssh-hop may be re-evaluated for snm v2 if maturity improves. Not a loss.

# ============================================================
# ARCHITECTURE OVERVIEW
# ============================================================

architecture_overview:
  summary: |
    pmo is a Node.js TypeScript process running on the operator workstation.
    It is the single point of authority for engagement lifecycle, operator
    consent, state persistence, child process supervision, meshprobe
    coordination, and sessionoutcome generation. It does not SSH. It does not
    flash firmware. It does not run in Alpine. It orchestrates registered
    components that do those things.

    The operator sees one Ink TUI screen for the entire engagement.
    Every state change, every consent gate, every probe result, every
    intervention, every outcome is visible on that single screen in real time.

  process_topology: |
    OPERATOR WORKSTATION
    ─────────────────────────────────────────────────────────
    pmo  (Node.js TypeScript, Ink TUI)
      │
      ├── Unix domain socket IPC server
      │     path: /tmp/pmo_<session_uuid>.sock
      │     ├── snm  registered as component
      │     ├── lfl  registered as component
      │     └── Ink TUI app  registered as rendering client
      │
      ├── CockroachDB cluster  (3 nodes, localhost)
      │     wire:  localhost:26257 / :26258 / :26259
      │     admin: localhost:8080  (not exposed externally)
      │     client: pg (node-postgres) for all SQL access
      │
      └── Child process supervisor
            watches: snm, lfl, CockroachDB nodes
            reconnect_window integration per reconnect_window_declare

    ALPINE TARGET NODE  (via snm lflbridge_N SSH tunnels over port 22)
    ─────────────────────────────────────────────────────────────────
    TCP:50000  ← ssh -R  ← lflbridge_N ← socat ← /tmp/pmo_<uuid>.sock
    TCP:26257  ← ssh -R  ← lflbridge_N ← CockroachDB local cluster

    lflguard  (PID 1, Bun-compiled Node.js)
      ├── lflcore  (child process, shells out to firmware tools)
      └── CockroachDB  (in-memory, joined to operator cluster via :26257 tunnel)

  port_allocation:
    principle: |
      All inter-node communication travels over port 22 (SSH).
      Additional ports (:50000, :26257) are reverse-tunnelled inside the SSH
      session established by snm lflbridge_N. External firewall posture:
      only port 22 is required between nodes. No additional firewall rules
      are needed for IPC relay or CockroachDB join — they ride inside SSH.

    operator_workstation:
      - port: 26257
        protocol: TCP
        purpose: |
          CockroachDB node 1 wire protocol.
          Also the join endpoint for Alpine in-memory CockroachDB nodes
          (via :26257 reverse tunnel established by lflbridge_N).
      - port: 26258
        protocol: TCP
        purpose: CockroachDB node 2 wire protocol (localhost only)
      - port: 26259
        protocol: TCP
        purpose: CockroachDB node 3 wire protocol (localhost only)
      - port: 8080
        protocol: TCP
        purpose: CockroachDB admin UI (localhost only, not exposed)
      - path: /tmp/pmo_<session_uuid>.sock
        protocol: Unix domain socket
        purpose: pmo IPC server — all registered components connect here

    alpine_target:
      - port: 22
        protocol: TCP
        purpose: SSH — carries all inter-node communication
        external_firewall_requirement: this port only
      - port: 50000
        protocol: TCP localhost-only (inside reverse SSH tunnel)
        purpose: IPC relay to pmo Unix socket via socat
      - port: 26257
        protocol: TCP localhost-only (inside reverse SSH tunnel)
        purpose: |
          CockroachDB Alpine node join to operator workstation cluster.
          Alpine CockroachDB writes mesh_observations directly to the
          shared cluster once joined. meshprobe reads these during
          --resume decisions and INTERVENTION_REQUIRED state.

  runtime_requirements:
    operator_workstation:
      - Node.js LTS
      - OpenSSH (for snm ControlMaster)
      - CockroachDB binary (embedded in release artifact, spawned by pmo)
    build_time_only:
      - Bun (for lflguard and lflcore compilation — not present in Alpine)
    alpine:
      - gcompat + libc6-compat (glibc shim for CockroachDB)
      - socat (IPC relay bridge)
      - See dependencies.system_binaries.alpine_base_layer for full list

# ============================================================
# COCKROACHDB
# ============================================================

cockroachdb:
  role: |
    CockroachDB is the sole persistence layer across pmo, snm, and lfl.
    It replaces: custom WAL, mutation log, session state file, resume parser,
    gossip protocol, and inter-node observation bus. The pg (node-postgres)
    library is the client for all three components. No other database is used.
    No custom serialization format is used for persistent state.

  license_gate:
    status: MANDATORY PRE-BUILD GATE
    detail: |
      CockroachDB releases after v24.3.0 are under the CockroachDB Software
      License (CSL), not Apache 2.0. For internal enterprise tooling,
      self-hosted, non-DBaaS use, the CSL is very likely permissible.
      Legal review MUST be completed before the Alpine base layer is finalized.
      If CSL is not acceptable: CockroachDB v23.1 LTS remains available
      under its earlier license terms. This is a gate, not an assumption.
      Do not embed the binary until this gate is cleared.

  musl_compatibility_gate:
    status: MANDATORY PRE-BUILD MEASUREMENT
    detail: |
      CockroachDB official binaries are glibc-linked. Alpine uses musl libc.
      The gcompat + libc6-compat shim approach is demonstrated in practice
      (junron/cockroachdb-alpine-docker). Known historical issues are documented
      (pthread_mutex SIGSEGV — resolved; strptime POSIX format — verify).
      Compatibility MUST be measured against the chosen release binary on
      an Alpine environment with gcompat installed before the base layer is built.
      Test matrix: cluster init, SELECT 1, in-memory node join to operator cluster,
      write to shared table, read from shared table, mesh_observations insert.
      Not optional. Not a design assumption. A measurement.
      On failure: evaluate CockroachDB v23.1 LTS or alternative.

  cluster_bootstrap:
    description: |
      pmo bootstraps a 3-node CockroachDB cluster on the operator workstation
      at session start. Three nodes establish quorum. Single-node mode is not
      used because it disables replication and makes the cluster unjoinable
      by Alpine nodes. All three nodes run on localhost on separate ports.
      Stores are session-scoped on-disk directories on the operator workstation.

    init_sequence:
      - step: 1
        description: |
          pmo spawns CockroachDB nodes 1, 2, 3 in parallel via execa.
          Command pattern (node 1):
            cockroach start --insecure
              --listen-addr=localhost:26257
              --http-addr=localhost:8080
              --store=<session_dir>/crdb-node1
              --join=localhost:26257,localhost:26258,localhost:26259
          Nodes 2 and 3 follow the same pattern on their respective ports.
      - step: 2
        description: |
          After all three nodes report ready (health endpoint probe),
          pmo runs cluster init:
            cockroach init --insecure --host=localhost:26257
          This runs exactly once per session. Safe to skip on --resume
          (init on an already-initialized cluster is a no-op or error,
          either is handled gracefully).
      - step: 3
        description: |
          pmo runs schema migrations via pg client.
          All CREATE TABLE IF NOT EXISTS statements.
          Schema is idempotent. Safe to re-run on every --resume.
      - step: 4
        description: |
          Cluster health check: SELECT 1 via pg client.
          Retry: 5 attempts, 2s initial delay, 2x backoff.
          On failure after all retries: TUI error, session cannot proceed.
          CockroachDB bootstrap failure is always classified as FATAL.

    alpine_join:
      description: |
        When snm reconnects to Alpine, lflbridge_N establishes a reverse
        tunnel from Alpine localhost:26257 to operator workstation localhost:26257.
        lflguard starts CockroachDB in Alpine in in-memory mode.
        The Alpine CockroachDB node joins the operator cluster via the tunnel.
        CockroachDB handles the join natively. No pmo code required for join.
        From pmo's perspective: a new cluster node appears. This is normal.
      alpine_start_command: |
        cockroach start --insecure
          --store=type=mem,size=512MB
          --listen-addr=localhost:26257
          --join=localhost:26257
          --logtostderr
      join_address_source: |
        The join address (localhost:26257) is baked into the Alpine session layer
        as an environment variable at build_session_layer time. Not hardcoded in
        lflguard binary. Session-layer baking ensures the address is always current.
      meshprobe_note: |
        Once joined, the Alpine CockroachDB node writes mesh_observations rows
        directly to the shared cluster. pmo reads these during resume decisions
        and INTERVENTION_REQUIRED state. This is the meshprobe distributed
        observation mechanism. Build_state: planned. Full spec in meshprobe section.
        CockroachDB join handshake reliability over reverse tunnel is measured
        during lflbridge_N integration testing — it is not a pre-condition to build.
        The meshprobe.probe_config 5-minute baseline accounts for real-world boot
        timing, which conservatively includes the join handshake window.

  schema:
    authority: |
      Conceptual columns are defined here. TypeScript field-level schema
      (column types, constraints, indices) is defined in types.ts.
      All tables live in a database named by session_uuid.
      Schema is applied idempotently at cluster init time by pmo.

    tables:
      - name: sessions
        purpose: |
          One row per engagement session. The authoritative session record.
          pmo --resume reads this table first to reconstruct session context.
          FSM state is the last confirmed state written. Not in-memory state.
        conceptual_columns:
          - session_uuid (primary key)
          - operator_id
          - target_host
          - target_port
          - engagement_config_json
          - fsm_state (last confirmed, updated on every lifecycle_transition)
          - alpine_ssh_host_pubkey (generated at PREFLIGHT, baked into session layer)
          - ipmi_pass_hint (NOT the password — a reference only, e.g. "operator-held")
          - created_at
          - updated_at

      - name: mutations
        purpose: |
          WAL-style mutation log. One row per mutation_event. Write before act,
          update status after confirmation. pmo --resume reads this to reconstruct
          mutation history and determine rollback requirements.
          Rollback is always executed in reverse insertion order.
        conceptual_columns:
          - mutation_id (primary key)
          - session_uuid (foreign key → sessions)
          - component_id
          - op (operation name, lowercase_underscore, e.g. account_created)
          - before_state_json
          - after_state_json (null on initial pending write, populated on confirm)
          - status (pending | confirmed | rolled_back | rollback_failed)
          - created_at
          - confirmed_at

      - name: components
        purpose: Registered component registry for the session.
        conceptual_columns:
          - component_id (primary key within session)
          - session_uuid
          - version
          - capabilities_json
          - registered_at
          - last_heartbeat_at

      - name: lifecycle_states
        purpose: |
          Custom FSM states registered by components via lifecycle_state_register.
          pmo reads this table to validate lifecycle_transition messages and
          determine TUI display labels. Reconstructed on --resume to restore
          the full valid FSM graph.
        conceptual_columns:
          - state_name (primary key within session)
          - session_uuid
          - registered_by (component_id)
          - valid_from_states_json (array of valid predecessor state names)
          - valid_to_states_json (array of valid successor state names)
          - tui_label (human-readable string for Ink display)
          - reconnect_tolerant (boolean)
          - registered_at

      - name: reconnect_windows
        purpose: |
          Active reconnect windows declared by components.
          pmo checks this table before classifying a dead child as FATAL.
          A window with cleared_at IS NULL is active.
        conceptual_columns:
          - window_id (primary key)
          - session_uuid
          - component_id
          - state_name (FSM state during which this window is active)
          - declared_at
          - cleared_at (null if active)

      - name: hw_profiles
        purpose: |
          Hardware discovery results from lfl PREFLIGHT probe.
          pmo reads NIC topology to evaluate Alpine boot risk.
          snm reads firewall_impl to select rule insertion method.
          Pre-flash firmware fingerprint stored here for POST_FLASH_VERIFY diff.
        conceptual_columns:
          - session_uuid (primary key)
          - target_host
          - dmi_json (full dmidecode output)
          - pci_json (lspci -vvv output)
          - nic_topology_json (ip link show + /proc/net/bonding/bond*)
          - firewall_impl (nft | iptables_legacy | none)
          - kernel_version (uname -a output)
          - efi_mode (boolean — efibootmgr exit code 0 = true)
          - nvme_devices_json (nvme list output)
          - bios_version_pre_flash (dmidecode BIOS version)
          - nvme_fw_version_pre_flash (nvme id-ctrl firmware revision)
          - probed_at

      - name: mesh_observations
        purpose: |
          meshprobe observations. Written by snm probe loop (SSH probe attempts
          and results), by Alpine CockroachDB nodes directly (when joined),
          and by pmo's probe sequence during --resume. Provides distributed
          target state evidence for resume decisions and INTERVENTION_REQUIRED.
          Every SSH probe attempt in every reconnect window is a row here.
          This is the audit trail of what pmo knew, and when it knew it.
        conceptual_columns:
          - observation_id (primary key)
          - session_uuid
          - observed_by (component_id or literal 'pmo_resume_probe')
          - target_host
          - observation_type (ssh_banner | ssh_refused | ssh_timeout |
                              reachability | flash_status | crdb_join)
          - observation_value_json
          - observed_at

      - name: consent_events
        purpose: |
          Immutable record of every consent_request / consent_response pair.
          The boardroom accountability table. Append-only. Never updated.
          Never deleted. The source of truth for "who authorized what and when."
        conceptual_columns:
          - event_id (primary key)
          - session_uuid
          - gate_id
          - gate_type
          - context_json (snapshot of what was presented to operator at consent time)
          - operator_id (as provided by operator at TUI prompt)
          - decision (approved | denied | timeout)
          - justification_text (optional, required for some gate_types)
          - requested_at
          - responded_at

      - name: manual_overrides
        purpose: |
          Records every manual_override event separately for explicit boardroom
          surfacing. Cross-referenced in sessionoutcome.md with prominence.
          If manual_overrides has any rows, sessionoutcome.md opens with a
          prominent callout before the summary section.
        conceptual_columns:
          - override_id (primary key)
          - session_uuid
          - operator_id
          - declared_status (flash_succeeded | flash_failed | flash_unknown | session_aborted)
          - justification_text (required, non-empty)
          - last_confirmed_mutation_id (foreign key → mutations)
          - mesh_observations_at_override_json (snapshot of mesh_observations at time of override)
          - created_at

# ============================================================
# MESHPROBE
# ============================================================

meshprobe:
  build_state: planned
  description: |
    meshprobe is pmo's target state observation mechanism. During
    ALPINE_BOOTING and POST_FLASH_REBOOT states — both reconnect_tolerant —
    the target is unreachable while it reboots or Alpine comes up.
    meshprobe provides: a continuous SSH probe loop driven by snm,
    mesh_observations persistence in CockroachDB, lflguard state_query
    on Alpine reconnect, and distributed observation via Alpine CockroachDB
    join for multi-hop engagements.
    Single-hop engagements are fully supported without Alpine CockroachDB join.

  probe_config:
    probe_interval_seconds: 30
    probe_interval_configurable: true
    probe_interval_note: |
      Default 30 seconds. Configurable in engagement_config.
      Probe fires immediately on reconnect window entry — do not wait for
      the first interval to elapse before the first attempt.
    probe_timeout_baseline_seconds: 300
    probe_timeout_baseline_configurable: true
    probe_timeout_baseline_rationale: |
      Five minutes. Derived from real-world observation: a poorly configured
      BIOS with all boot options active, combined with a slow-initialising
      NIC and RAID card, can take up to five minutes to reach sshd.
      This is the observed upper bound for normal hardware boot with no faults.
      The baseline is not a ceiling — after 5 minutes pmo escalates to the
      operator for a consented extended wait decision. It is not automatic FATAL.
    early_exit_on_positive_signal: true
    early_exit_description: |
      If a positive signal is received before the baseline timeout expires,
      the probe loop terminates immediately. No minimum wait. No full-interval
      delay after a successful banner read. Respond to what the system tells us.

  probe_sequence:
    description: |
      snm drives the probe loop during reconnect_tolerant FSM states.
      pmo tracks probe state via process_state messages and mesh_observations.
    steps:
      - step: 1
        action: |
          On entry to ALPINE_BOOTING or POST_FLASH_REBOOT (via reconnect_window_declare):
          snm begins probe loop immediately.
          Each cycle: SSH to target port 22, read banner.
          Result written to mesh_observations (one row per attempt):
            type: ssh_banner | ssh_refused | ssh_timeout
            value_json: { banner_text, latency_ms, attempt_number }
      - step: 2
        action: |
          snm sends process_state { state: RECONNECTING, detail: "attempt N elapsed Xs" }
          to pmo after each probe attempt.
          pmo updates TUI probe status section (see tui.screens.PROBE_ACTIVE).
      - step: 3
        action: |
          On positive signal (SSH banner received):
          snm classifies banner per state_query_protocol Banner Outcomes A/B.
          Writes mesh_observations row: type: ssh_banner, value: { banner_text, outcome: A|B }.
          Sends process_state { state: RUNNING } to pmo.
          pmo routes to Banner Outcome A or B path in resume or normal sequence.
      - step: 4
        action: |
          On baseline timeout (300 seconds elapsed, no positive signal):
          snm sends process_state { state: RECONNECTING, detail: "baseline_timeout_reached" }.
          pmo issues PROBE_TIMEOUT_EXTENDED_WAIT consent_request to TUI.
          TUI renders consent gate (see consent_protocol.gate_types.PROBE_TIMEOUT_EXTENDED_WAIT).
          On extended wait approved: probe loop continues indefinitely.
          No second automatic escalation. Probe continues until operator aborts or
          target responds. Operator may abort at any time from TUI.
          On abort: FSM transitions to FATAL → FATAL_CLEANING_CONSENT gate.

  state_query_protocol:
    description: |
      When snm reconnects to Alpine and the :50000 IPC relay (socat) is established,
      pmo issues a component_query { op: state_query } to lflguard (registered as lfl).
      lflguard responds with a component_query_response carrying its local flash state.
      This is the primary mechanism for pmo to reconstruct flash status during --resume
      when CockroachDB mutation events may not have been received by pmo before crash.
      state_query is also used in normal ALPINE_BOOTING to confirm lflguard health
      before authorizing lflcore start via lflcore_start op.
    response_values:
      - value: flash_not_started
        meaning: |
          lflguard is running. lflcore has not been invoked. Flash has not begun.
        pmo_action: |
          During --resume: flash can still proceed.
          pmo requests operator authorization before issuing lflcore_start.
          Normal flash engagement path resumes.
        during_normal_flow: |
          Expected response when ALPINE_BOOTING first connects.
          pmo authorizes lflcore_start after confirming lflguard health.

      - value: flash_in_progress
        meaning: |
          lflcore is currently running. Flash is actively executing.
        pmo_action: |
          FSM transitions to FLASH_RUNNING.
          pmo monitors for flash completion via subsequent lflcore mutation_events.
          Normal flash completion path resumes.

      - value: flash_complete
        meaning: |
          lflcore exited with success. Flash is finished.
          Alpine is still running — reboot has not yet been issued.
        pmo_action: |
          FSM transitions to FLASH_COMPLETE.
          lflguard awaits reboot command.
          Operator consents to proceed to POST_FLASH_REBOOT.
          Normal reboot path resumes.

      - value: flash_failed
        meaning: |
          lflcore exited with non-zero status. Flash did not complete successfully.
        pmo_action: |
          session_error { requires_intervention: false } sent to TUI.
          Operator reviews lflcore output from mesh_observations.
          Consent gate for CLEANING (rollback) or operator may request retry
          if engagement_config permits retry.

      - value: crdb_join_pending
        meaning: |
          lflguard has flash state in local memory but CockroachDB has not yet
          completed joining the operator cluster. lflguard will not assert a
          state it cannot verify against the shared WAL. It returns this value
          rather than potentially inconsistent state information.
          This occurs when pmo crashes in the precise window between kexec firing
          and CockroachDB join completing — a genuinely rare event.
        pmo_action: |
          FINAL PATH: transition to INTERVENTION_REQUIRED.
          This is the accepted final resolution for this edge case.
          The probability of pmo crashing in this precise window is very low.
          When it does occur: a human decides. This is the honest contract.
          TUI displays:
            "lflguard responded: CockroachDB join not yet complete.
             Flash state cannot be verified against the write-ahead log.
             Manual override required to proceed."
          Operator submits manual_override with declared_status and justification.
          Permanent record in sessionoutcome.md.
          No further autonomous action is taken.

      - value: unknown
        meaning: |
          lflguard cannot determine its own state. Should not occur in normal
          operation. Treated identically to crdb_join_pending.
        pmo_action: |
          Transition to INTERVENTION_REQUIRED.
          Same path as crdb_join_pending.
          Human decides.

# ============================================================
# IPC CONTRACT
# ============================================================

ipc_contract:
  transport: |
    Unix domain socket: /tmp/pmo_<session_uuid>.sock
    Wire format: newline-delimited JSON (NDJSON)
    Each message is one JSON object, one line, terminated by \n.
    Field-level schema (TypeScript interfaces) is defined in types.ts.
    This section defines: message names, direction, purpose,
    key concepts, and flow. It does not define TypeScript types.

  topology: |
    pmo is the hub. All components connect to pmo's Unix socket.
    Direct component-to-component communication does not exist.
    All inter-component messaging is routed through pmo via client_request.

    Alpine-side IPC path:
      lflguard / lflcore connect to TCP localhost:50000 inside Alpine.
      This port is an ssh -R reverse tunnel terminating on the operator workstation.
      snm lflbridge_N spawns socat after Alpine reconnect is confirmed:
        socat TCP-LISTEN:50000,fork UNIX-CONNECT:/tmp/pmo_<session_uuid>.sock
      From pmo's perspective: a TCP client connected. Identical to any other client.
      pmo has zero socat awareness. socat lifecycle is snm's responsibility.
      socat is present in the Alpine base layer (apk: socat). Audit finding 1.1 resolved.

  inbound_messages:
    note: All messages pmo receives from registered components.

    - name: register_component
      sender: snm, lfl, or TUI Ink app
      purpose: |
        First message any component sends. Registers the component with pmo for
        this session. pmo writes to components table. pmo responds with
        component_registered. No other IPC message from a component is accepted
        before register_component is processed.
      key_concepts:
        - component_id (unique per session: snm | lfl | tui)
        - version (semver string of the component)
        - capabilities (array of capability flag strings)

    - name: mutation_event
      sender: snm, lfl, or any registered component
      purpose: |
        Records a discrete reversible state change in the WAL. pmo writes the
        event to the mutations table with status: pending before confirming.
        After durable write (fsync + readback), pmo sends mutation_confirm
        to the sender. Components must send mutation_event BEFORE executing
        the operation (WAL semantics). A second mutation_event with the final
        status is sent after the operation completes.
      key_concepts:
        - session_uuid
        - component_id
        - op (operation name, lowercase_underscore convention)
        - before_state (JSON snapshot of relevant state before the change)
        - after_state (JSON snapshot after the change, or null on initial pending write)
        - status (pending | confirmed | rolled_back | rollback_failed)
        - mutation_id (absent on initial write, returned by pmo via mutation_confirm)
      flow: |
        1. Component sends mutation_event { status: pending, before_state, after_state: null }
        2. pmo writes row to mutations table. fsync. readback.
        3. pmo sends mutation_confirm { mutation_id, status: written } to sender.
        4. Component executes the operation using the returned mutation_id.
        5. Component sends mutation_event { mutation_id, status: confirmed, after_state }
           OR mutation_event { mutation_id, status: rolled_back, after_state }
        6. pmo updates the mutations row. Sends mutation_confirm { status: updated }.

    - name: lifecycle_state_register
      sender: any registered component
      purpose: |
        Extends pmo's FSM with a custom state. pmo validates and writes to
        lifecycle_states table. All subsequent lifecycle_transition messages
        are validated against this registry. Registration must occur during
        PREFLIGHT state. Attempting to register after PREFLIGHT ends is rejected.
      key_concepts:
        - state_name (UPPERCASE_UNDERSCORE convention, unique within session)
        - valid_from (array of state names that may transition into this state)
        - valid_to (array of state names this state may transition into)
        - tui_label (human-readable string for Ink TUI display)
        - reconnect_tolerant (boolean — if true, reconnect_windows is checked before FATAL)
      validation:
        - state_name must be unique within the session
        - valid_from and valid_to must reference known states (core or previously registered)
        - registration rejected if FSM state is not PREFLIGHT
      on_validation_failure: |
        pmo sends session_error { error_code: STATE_REGISTRATION_INVALID, detail }.
        The state is not registered. lifecycle_transition into it will be rejected.

    - name: lifecycle_transition
      sender: any registered component
      purpose: |
        Requests a FSM state transition. pmo validates the transition against
        lifecycle_states. On success: updates sessions.fsm_state, triggers TUI
        re-render, writes to mutations if this transition is mutation-bearing.
        On failure: pmo sends session_error. FSM does not transition.
      key_concepts:
        - session_uuid
        - component_id
        - from_state (must match current sessions.fsm_state)
        - to_state (must be in valid_to for from_state)

    - name: reconnect_window_declare
      sender: snm (primary), any component that manages reconnecting children
      purpose: |
        Informs pmo that a child process death during the named FSM state is
        expected behaviour. pmo writes to reconnect_windows table. Supervisor
        checks this table before classifying a dead child as FATAL. Resolves
        audit finding 2.5.
      key_concepts:
        - session_uuid
        - component_id (the component whose children may die expectedly)
        - state_name (the FSM state during which this window is active)
      no_ttl_field: |
        No max_wait_seconds. The window is open until reconnect_window_clear.
        The component's deadman timer and meshprobe probe_config own timeout.
        pmo reacts to events. An unclosed reconnect_window at session end is
        flagged as an anomaly in sessionoutcome.md. The operator reviews it.

    - name: reconnect_window_clear
      sender: snm or any component that declared a reconnect window
      purpose: |
        Closes an active reconnect window. pmo sets reconnect_windows.cleared_at.
        FATAL classification for child process death resumes immediately.
        snm sends this after Alpine connection is confirmed (post-ALPINE_BOOTING)
        or after production Linux returns (post-POST_FLASH_REBOOT).
      key_concepts:
        - session_uuid
        - component_id

    - name: process_state
      sender: snm or any component managing child processes
      purpose: |
        Reports the internal state of a component's child process.
        Used by snm to inform pmo of probe loop status (RECONNECTING),
        baseline timeout (RECONNECTING, detail: "baseline_timeout_reached"),
        and successful reconnect (RUNNING).
        Does not trigger supervisor action — it IS the component's notification
        that it is managing the situation internally.
      key_concepts:
        - session_uuid
        - component_id
        - state (RUNNING | RECONNECTING | FATAL | STOPPED)
        - detail (optional human-readable string for TUI display)

    - name: mutation_snapshot_request
      sender: lfl (primarily), any component needing a point-in-time mutation read
      purpose: |
        Requests a point-in-time read of all confirmed mutations for the session.
        Used by lfl to build session layer cleanup_payload.json post-setup,
        pre-kexec. Resolves audit finding 1.2. pmo reads CockroachDB mutations
        table synchronously and responds immediately.
      key_concepts:
        - session_uuid

    - name: client_request
      sender: any registered component
      purpose: |
        Routes a message from one component to another via pmo.
        This is the only inter-component communication mechanism.
        pmo looks up the target component's active IPC connection
        and forwards the payload as client_request_routed.
      key_concepts:
        - session_uuid
        - source_component
        - target_component (must be a registered component_id)
        - op (operation name understood by the target component)
        - payload (arbitrary JSON, interpreted by target)
      known_ops:
        - op: sftp_push_request
          target: snm
          purpose: Request snm to push a file to target via SFTP

        - op: sftp_pull_request
          target: snm
          purpose: Request snm to retrieve a file from target via SFTP

        - op: secrets_push
          target: snm
          purpose: |
            Deliver IPMI password to Alpine tmpfs via snm SFTP.
            pmo provides the secret from in-memory storage (entered by operator
            at PREFLIGHT consent gate, held in pmo process memory only,
            never written to disk at any point). snm delivers to Alpine tmpfs
            via authenticated SFTP after reconnect. lflguard sets LFL_IPMI_PASS
            env var for lflcore. tmpfs file is deleted after lflcore reads it.
            Resolves audit finding 2.6.
          sequence: |
            1. lfl sends client_request { target: snm, op: secrets_push, payload: { dest_path } }
            2. pmo intercepts: retrieves IPMI password from in-memory session state.
            3. pmo forwards to snm with secret included in routed payload.
            4. snm performs SFTP put to Alpine tmpfs path.
            5. snm responds via client_request { target: lfl, op: secrets_push_complete }.
            6. lfl receives confirmation, authorizes lflcore to proceed.

        - op: lflcore_start
          target: lfl
          purpose: |
            Authorize lflcore to begin firmware operations in Alpine.
            Only valid after state_query returns flash_not_started and
            secrets_push is confirmed, during ALPINE_BOOTING transition to
            FLASH_RUNNING.

    - name: component_query_response
      sender: any registered component, in response to a component_query
      purpose: |
        Response to a pmo-originated component_query. pmo matches on query_id.
        For state_query: carries flash state per meshprobe.state_query_protocol.
        pmo routes the response to the resume or normal-flow decision logic.
      key_concepts:
        - session_uuid
        - query_id (matches the originating component_query)
        - op (same as the originating component_query.op)
        - payload (response data specific to op)

    - name: consent_response
      sender: TUI Ink app
      purpose: |
        Carries the operator's decision for a pending consent_request gate.
        pmo writes to consent_events table. On approved: the gated operation
        proceeds. On denied: FSM transitions per gate_type definition.
        Operator identity is required — no anonymous consent events are accepted.
      key_concepts:
        - session_uuid
        - gate_id (matches the pending consent_request)
        - decision (approved | denied)
        - operator_id (name or identifier provided by operator at TUI prompt)
        - justification_text (optional unless gate_type requires it)

    - name: manual_override
      sender: TUI Ink app during INTERVENTION_REQUIRED state
      purpose: |
        Operator declares flash outcome or session status when pmo cannot
        determine it autonomously. pmo writes to both manual_overrides table
        and mutations table. pmo transitions FSM based on declared_status.
        This is a permanent, attributed, irreversible record.
      key_concepts:
        - session_uuid
        - operator_id (required, non-empty)
        - declared_status (flash_succeeded | flash_failed | flash_unknown | session_aborted)
        - justification_text (required, minimum 20 characters enforced by TUI)

    - name: heartbeat
      sender: any registered component
      purpose: |
        Periodic liveness signal. pmo updates components.last_heartbeat_at.
        TUI displays component health indicators based on heartbeat recency.
        No pmo response required. Missing heartbeat does not trigger FATAL —
        process monitoring handles that. Heartbeat age is informational only.
      key_concepts:
        - session_uuid
        - component_id

    - name: session_complete
      sender: lfl (or any component reaching natural session end)
      purpose: |
        Signals that the engagement has reached a natural completion point.
        pmo transitions FSM to CLEANING, then DONE after rollback completes.
        sessionoutcome artifacts are generated at DONE entry.
      key_concepts:
        - session_uuid
        - outcome (success | partial | failed)

  outbound_messages:
    note: All messages pmo sends to registered components.

    - name: component_registered
      receiver: the registering component
      purpose: |
        Acknowledges successful register_component or lifecycle_state_register.
        Provides session_uuid and session configuration the component needs to
        operate (e.g. cockroachdb connection string, session directory path).

    - name: component_query
      receiver: any registered component
      purpose: |
        pmo-originated query to a component. Used for state_query during --resume
        and normal ALPINE_BOOTING flow. pmo sends on the component's IPC connection
        and awaits a component_query_response. Components may not ignore a
        component_query — a response is required within the component's heartbeat
        interval. Timeout: 2x heartbeat interval, then session_error.
      key_concepts:
        - session_uuid
        - query_id (unique per query invocation, UUID)
        - op (state_query | heartbeat_ping)
        - payload (optional, op-dependent)

    - name: mutation_confirm
      receiver: the component that sent the mutation_event
      purpose: |
        Confirms that the mutation_event has been durably written to CockroachDB.
        Sent after every mutation_event write (pending and status-update).
        This is the authoritative trigger for downstream operations that depend
        on confirmed durable state. Including build_session_layer.ts.
        Resolves audit finding 2.2.
      key_concepts:
        - mutation_id (assigned by pmo on initial write)
        - status (written | updated | error)

    - name: mutation_snapshot_response
      receiver: the component that sent mutation_snapshot_request
      purpose: |
        Point-in-time read of all confirmed mutations for the session, returned
        as an ordered array. lfl uses this to build cleanup_payload.json.
        Read directly from CockroachDB. Consistent by CockroachDB's guarantees.
      key_concepts:
        - session_uuid
        - mutations (ordered array, insertion order, confirmed status only)

    - name: consent_request
      receiver: TUI Ink app
      purpose: |
        Requests operator authorization before a gated operation. Ink TUI
        renders a full-screen consent gate overlay. All other TUI interaction
        is blocked until consent_response is received. pmo does not time out
        consent gates — the operator decides. If the operator is not present,
        the session waits.
      key_concepts:
        - session_uuid
        - gate_id (unique per gate invocation, UUID)
        - gate_type (PREFLIGHT_CONSENT | NIC_TOPOLOGY_RISK_ACK | KEXEC_CONSENT |
                     PROBE_TIMEOUT_EXTENDED_WAIT | FATAL_CLEANING_CONSENT |
                     MANUAL_OVERRIDE_CONSENT)
        - context (human-readable description of what is being authorized)
        - risk_level (REVERSIBLE | DESTRUCTIVE | SECURITY_IMPACTING)
        - mutations_so_far (array of confirmed mutations, for operator context)

    - name: client_request_routed
      receiver: the target component named in the original client_request
      purpose: |
        pmo forwards a client_request payload to its target component.
        If target component is not connected: pmo sends session_error back
        to the source component. Does not queue for later delivery.
      key_concepts:
        - session_uuid
        - source_component
        - op
        - payload (with any pmo-injected additions, e.g. secret material for secrets_push)

    - name: session_error
      receiver: TUI Ink app and all registered components
      purpose: |
        Signals a session-level error requiring operator attention. TUI surfaces
        the error prominently. May trigger INTERVENTION_REQUIRED transition.
      key_concepts:
        - session_uuid
        - error_code
        - detail
        - requires_intervention (boolean)

# ============================================================
# FSM — LIFECYCLE STATE MACHINE
# ============================================================

fsm:
  description: |
    pmo owns the session lifecycle FSM. Core states are defined here and are
    not extendable — they are pmo's domain. Custom states from registered
    components are registered via lifecycle_state_register and stored in
    CockroachDB. The FSM is the authoritative record in sessions.fsm_state.
    pmo --resume reconstructs the full valid FSM graph from sessions +
    lifecycle_states tables before accepting any operator action.

  core_states:

    - name: INIT
      build_state: planned
      description: |
        pmo process has started. CockroachDB cluster is bootstrapping.
        No components are registered. IPC server is not yet accepting connections.
        Ink TUI has started but shows only bootstrap progress.
      entry_condition: pmo process start
      exit_condition: |
        CockroachDB cluster health check passes.
        IPC server accepting connections.
        Ink TUI initialized.
      valid_transitions_to:
        - PREFLIGHT
        - FATAL (CockroachDB bootstrap failure after all retries)

    - name: PREFLIGHT
      build_state: planned
      description: |
        All PREFLIGHT checks execute before any state-changing operation.
        Every check is a go/no-go gate. Any hard failure blocks progression.
        This state is read-only on the target system.
        hw_profiles row is written to CockroachDB during this state.
        All custom state registrations from lfl and snm occur during PREFLIGHT.
        IPMI password is entered by operator during PREFLIGHT (held in pmo memory only).
      checks:
        - name: CHECK_CONNECTIVITY
          description: SSH to target reachable. sshd responding. Port 22 open.
          failure: hard (cannot proceed without SSH)

        - name: CHECK_FIREWALL
          description: |
            Firewall implementation detected on target.
            nft list tables → nft_available.
            iptables -L -n → iptables_legacy_available.
            Neither → none.
            Result stored in hw_profiles.firewall_impl.
            snm reads this field before hop setup step 8.
          failure: soft (none is a valid result — step 8 skipped if none)

        - name: CHECK_HW_PROFILE
          description: |
            Full hardware discovery. Runs: dmidecode, lspci -vvv, ethtool -k,
            uname -a, dkms status, ip link show, /proc/net/bonding/bond*.
            All results stored in hw_profiles. BIOS version and NVMe firmware
            revision stored as pre-flash fingerprints.
          failure: hard (cannot flash without knowing what we are flashing)

        - name: CHECK_NIC_TOPOLOGY
          description: |
            Evaluates hw_profiles NIC topology data. If bonded or VLAN interfaces
            are detected: non-blocking TUI warning surfaced. Operator acknowledges
            via NIC_TOPOLOGY_RISK_ACK consent gate. Acknowledgement is a
            consent_event. Resolves audit finding 2.4.
          failure: soft (operator may acknowledge risk and proceed)

        - name: CHECK_FIRMWARE_VERSION
          description: |
            Reads dmidecode BIOS version and nvme id-ctrl firmware revision.
            Stores as bios_version_pre_flash and nvme_fw_version_pre_flash in
            hw_profiles. Used for POST_FLASH_VERIFY diff.
          failure: hard (cannot verify flash outcome without pre-flash baseline)

        - name: CHECK_EFI_MODE
          description: |
            efibootmgr exit code 0 = UEFI mode (fwupd path).
            Non-zero = legacy BIOS mode (flashrom path).
            Result stored in hw_profiles.efi_mode.
          failure: soft (legacy is a valid result — different flash path)

        - name: CHECK_ALPINE_KEYGEN
          description: |
            Generates a session-specific Ed25519 SSH host key pair for Alpine.
            Public key stored in sessions.alpine_ssh_host_pubkey.
            Public key added to operator known_hosts file before kexec fires.
            Private key queued for baking into Layer 2 session cpio.
            Resolves audit finding 1.5 (Alpine host key mismatch on reconnect).
          failure: hard (Alpine reconnect will fail without this)

        - name: CHECK_KEXEC_BINARY
          description: kexec-tools available on target (which kexec returns a path).
          failure: hard (cannot proceed to kexec path without kexec-tools)

        - name: CHECK_DISK_SPACE
          description: |
            Sufficient /tmp space on target for session layer cpio.
            Minimum threshold is configurable in engagement_config.
          failure: hard (kexec load will fail without sufficient /tmp space)

        - name: CHECK_OPERATOR_CONSENT
          description: |
            Operator reviews all PREFLIGHT results and hw_profile summary.
            Explicitly authorizes proceeding via consent gate PREFLIGHT_CONSENT.
            IPMI password entered here (held in pmo memory, never written to disk).
            Operator provides their name/identifier for all consent events.
          failure: hard (operator denied → FATAL, no mutations have been made)

      entry_condition: INIT complete
      exit_condition: All PREFLIGHT checks passed. Operator PREFLIGHT_CONSENT received.
      valid_transitions_to:
        - RUNNING
        - FATAL (hard check failure or operator denied PREFLIGHT_CONSENT)

    - name: RUNNING
      build_state: planned
      description: |
        Active engagement phase. Custom states registered by lfl are sub-states
        within the RUNNING epoch. pmo tracks current sub-state in sessions.fsm_state.
        The label RUNNING is never directly shown in the TUI — the active custom
        state tui_label is shown. snm hop setup sequence (11 steps) executes
        during the PREFLIGHT-to-RUNNING transition. All mutations from this
        point are WAL-logged before execution.
      entry_condition: PREFLIGHT complete. PREFLIGHT_CONSENT approved.
      exit_condition: session_complete received | operator abort | FATAL
      valid_transitions_to:
        - CLEANING
        - INTERVENTION_REQUIRED
        - FATAL
        - any registered custom state (per lifecycle_states topology)

    - name: INTERVENTION_REQUIRED
      build_state: planned
      description: |
        pmo cannot autonomously determine session state. Entered when:
          1. pmo --resume encounters an unresolvable state (including crdb_join_pending
             response from lflguard state_query).
          2. A component sends session_error { requires_intervention: true }.
          3. Meshprobe Banner outcome D (snm unavailable, cannot probe).
        TUI shows all mesh_observations, last confirmed mutation, manual_override
        form. Session is fully paused. No operations proceed without operator.
        Operator must submit manual_override or abort. Both are logged permanently.
      entry_condition: |
        resume unresolvable OR session_error { requires_intervention: true }
        OR state_query returns crdb_join_pending | unknown
        OR meshprobe Banner outcome D
      exit_condition: manual_override received OR session abort
      valid_transitions_to:
        - CLEANING (after manual_override or abort)
        - RUNNING (if manual_override resolves to a resumable sub-state)

    - name: CLEANING
      build_state: planned
      description: |
        Reverse-order rollback of all confirmed mutations for the session.
        snm executes rollback via its rollback engine. pmo tracks progress via
        mutation_event { status: rolled_back | rollback_failed } messages.
        CLEANING runs regardless of session outcome: success, failure, operator
        abort, or FATAL. No confirmed mutation is left without a rollback attempt.
        Session layer cleanup on Alpine (if applicable) is initiated by lflguard
        deadman before production Linux rollback executes. snm coordinates the
        ordering via mutation log read.
      entry_condition: |
        session_complete received OR operator abort OR FATAL resolved via consent
      exit_condition: |
        All mutations in status confirmed | rollback_failed have been processed.
        (rollback_failed entries are flagged in sessionoutcome, not blocking.)
      valid_transitions_to:
        - DONE

    - name: DONE
      build_state: planned
      description: |
        Rollback complete. Session finished. pmo generates sessionoutcome artifacts:
        sessionoutcome.log (JSON) and sessionoutcome.md (Markdown). Both written
        atomically from CockroachDB tables before pmo exits. sessionoutcome.md
        is displayed inline in Ink TUI for operator review. Operator acknowledges
        before pmo exits. CockroachDB cluster is shut down gracefully after
        artifacts are written.
      entry_condition: CLEANING complete
      exit_condition: sessionoutcome artifacts written. Operator acknowledges TUI.
      valid_transitions_to: []

    - name: FATAL
      build_state: planned
      description: |
        An unrecoverable error has occurred. FATAL is entered only when:
          1. CockroachDB cluster is unrecoverable after all retries.
          2. A component sends process_state { state: FATAL } and no
             reconnect_window is active for that component.
          3. A hard PREFLIGHT check fails and operator declines override.
          4. Operator selects ABORT SESSION from probe active TUI or
             after PROBE_TIMEOUT_EXTENDED_WAIT denial.
        FATAL does NOT trigger automatic CLEANING. The operator must authorize
        CLEANING via FATAL_CLEANING_CONSENT gate. pmo never silently cleans
        after FATAL. The operator decides what to do with the open mutations.
      entry_condition: unrecoverable error with no active reconnect_window,
        or operator abort from probe state.
      exit_condition: FATAL_CLEANING_CONSENT approved or abort
      valid_transitions_to:
        - CLEANING (FATAL_CLEANING_CONSENT approved)
        - DONE (operator aborts without cleaning — all confirmed mutations flagged)

  extension_api:
    name: lifecycle_state_register
    build_state: planned
    description: |
      Any registered component may extend the FSM by registering custom states
      during PREFLIGHT. Registered states are persisted in CockroachDB and
      reconstructed on --resume. pmo does not need to understand the semantics
      of custom states — only their topology (valid_from, valid_to) and their
      reconnect_tolerant flag. pmo validates transitions. Components own meaning.
    constraints:
      - Must be sent during PREFLIGHT state only.
      - state_name must be unique within the session.
      - valid_from must contain at least one known state.
      - valid_to must contain at least one known state.
      - UPPERCASE_UNDERSCORE naming convention enforced by validation.

  lfl_registered_states:
    note: |
      Documented here for cross-reference. Canonical definition in lfl WPv2.
      pmo receives these via lifecycle_state_register during lfl's PREFLIGHT phase.
      pmo stores them in lifecycle_states table. pmo validates transitions against them.
      pmo does not interpret their operational semantics.

    states:
      - name: KEXEC_PENDING
        valid_from: [RUNNING]
        valid_to: [ALPINE_BOOTING, FATAL]
        tui_label: "KEXEC PENDING — awaiting operator authorization"
        reconnect_tolerant: false
        notes: |
          Transition into KEXEC_PENDING triggers consent_request gate KEXEC_CONSENT.
          This is the point of no return. Production Linux will be terminated.
          Operator must explicitly type the target hostname to enable the AUTHORIZE button.
          The consent_event for KEXEC_CONSENT is the last reversible action.
          snm sends reconnect_window_declare immediately before kexec -e executes.

      - name: ALPINE_BOOTING
        valid_from: [KEXEC_PENDING]
        valid_to: [FLASH_RUNNING, INTERVENTION_REQUIRED, FATAL]
        tui_label: "ALPINE BOOTING — awaiting snm reconnect"
        reconnect_tolerant: true
        probe_config_ref: meshprobe.probe_config
        notes: |
          reconnect_tolerant: true because lflbridge_N is expected to cycle
          while Alpine boots. snm sends reconnect_window_declare at kexec fire.
          snm begins meshprobe probe loop immediately (no first-interval wait).
          TUI shows PROBE_ACTIVE screen for the duration.
          snm sends reconnect_window_clear after Alpine connection is confirmed
          and socat relay + :26257 CockroachDB tunnel are established.
          state_query is issued to lflguard after IPC relay is live.
          Probe baseline: 300 seconds (configurable). Per real-world observation:
          poorly configured BIOS + NIC + RAID card can take up to 5 minutes.

      - name: FLASH_RUNNING
        valid_from: [ALPINE_BOOTING]
        valid_to: [FLASH_COMPLETE, FATAL]
        tui_label: "FLASH RUNNING — firmware operation in progress"
        reconnect_tolerant: false

      - name: FLASH_COMPLETE
        valid_from: [FLASH_RUNNING]
        valid_to: [POST_FLASH_REBOOT, FATAL]
        tui_label: "FLASH COMPLETE — initiating controlled reboot"
        reconnect_tolerant: false

      - name: POST_FLASH_REBOOT
        valid_from: [FLASH_COMPLETE]
        valid_to: [POST_FLASH_VERIFY, INTERVENTION_REQUIRED, FATAL]
        tui_label: "POST-FLASH REBOOT — awaiting production Linux"
        reconnect_tolerant: true
        probe_config_ref: meshprobe.probe_config
        notes: |
          reconnect_tolerant: true because the target is rebooting.
          snm sends reconnect_window_declare at reboot initiation.
          snm begins meshprobe probe loop immediately.
          TUI shows PROBE_ACTIVE screen.
          Probe baseline: 300 seconds (configurable).
          snm sends reconnect_window_clear when production Linux sshd responds
          and ControlMaster is re-established.
          No state_query is issued during POST_FLASH_REBOOT — production Linux
          has no lflguard. Banner outcome B is determinative.

      - name: POST_FLASH_VERIFY
        valid_from: [POST_FLASH_REBOOT]
        valid_to: [CLEANING, FATAL]
        tui_label: "POST-FLASH VERIFY — confirming firmware version"
        reconnect_tolerant: false
        notes: |
          lflcore probes firmware version on production Linux (dmidecode, nvme id-ctrl).
          Compares against hw_profiles pre-flash fingerprint.
          Match: session_complete { outcome: success }.
          Mismatch: session_error { requires_intervention: false } — operator reviews,
          then manual decision to proceed to CLEANING or FATAL.

# ============================================================
# SUPERVISOR
# ============================================================

supervisor:
  description: |
    pmo supervises all child processes it spawns directly: CockroachDB nodes (3),
    snm process, lfl process. socat relay processes are spawned by snm —
    pmo does not supervise them. Process monitoring uses execa persistent handles.
    Each process death triggers a classification decision: RECONNECTING or FATAL.
    The reconnect_windows table is the authoritative input to that decision.

  process_registry:
    - process: cockroachdb_node_1
      restart_policy: FATAL on death
      reconnect_window_applicable: false
      reason: CockroachDB node death is never expected. Always FATAL.

    - process: cockroachdb_node_2
      restart_policy: FATAL on death
      reconnect_window_applicable: false

    - process: cockroachdb_node_3
      restart_policy: FATAL on death
      reconnect_window_applicable: false

    - process: snm
      restart_policy: never respawn (snm manages its own internal reconnect)
      reconnect_window_applicable: true
      classification: |
        Check reconnect_windows WHERE component_id = 'snm' AND cleared_at IS NULL.
        If active window exists: TUI RECONNECTING. Not FATAL.
        If no active window: FATAL.

    - process: lfl
      restart_policy: never respawn (lfl manages its own lifecycle)
      reconnect_window_applicable: true
      classification: |
        Same logic as snm.

  mode_a:
    name: "Dead Process — snm or lfl process exits unexpectedly"
    description: |
      pmo's supervisor detects that snm or lfl process has exited.
      This is distinct from Mode B — the process itself is gone.
    decision_flow: |
      1. execa handle reports process exit.
      2. Query reconnect_windows:
           SELECT * FROM reconnect_windows
           WHERE session_uuid = ? AND component_id = ?
           AND cleared_at IS NULL
      3. Active window found:
           Emit to TUI: process_state { component_id, state: RECONNECTING }
           Do NOT classify as FATAL.
           Wait for component to re-register OR window to close.
      4. No active window found:
           Classify as FATAL.
           Transition FSM to FATAL.
           TUI: FATAL ERROR — [component_id] died outside reconnect window.
    contract: |
      snm MUST send reconnect_window_declare before any expected disconnect.
      If snm fires kexec and does not declare a window first, a dead
      lflbridge_N process inside snm that causes snm to exit will correctly
      be classified as FATAL. The contract is enforced by the declaration,
      not by pmo guessing expected behaviour.

  mode_b:
    name: "Dead ControlMaster — lflbridge_N process alive, SSH session dead"
    description: |
      lflbridge_N process is alive. Its ControlMaster socket reports the
      underlying SSH connection is dead. snm's internal reconnect FSM and
      meshprobe probe loop handle this entirely. snm emits process_state
      { state: RECONNECTING } to pmo. pmo updates TUI. pmo does not intervene.
    pmo_actions:
      - Receive process_state { state: RECONNECTING }
      - Update TUI snm component status to RECONNECTING
      - If current FSM state has reconnect_tolerant: true — display PROBE_ACTIVE screen
      - If current FSM state has reconnect_tolerant: false — surface TUI WARNING
        (This should not occur if snm properly declares reconnect windows.)
    note: |
      Mode B is the expected normal path during ALPINE_BOOTING and POST_FLASH_REBOOT.
      The ControlMaster cycles as the target reboots. lflbridge_N stays alive.
      The supervisor never sees a dead process. pmo receives process_state events only.

# ============================================================
# CONSENT PROTOCOL
# ============================================================

consent_protocol:
  principle: |
    Informed consent and informed authorization are first-class architectural
    features of pmo, not afterthoughts. No destructive, SECURITY_IMPACTING,
    or point-of-no-return operation proceeds without explicit operator authorization.
    Every authorization is: specific (operator sees exactly what will happen),
    durable (written to CockroachDB consent_events), attributed (operator provides
    identity), and irreversible (consent_events are append-only, never amended).
    This is not UX decoration. The sessionoutcome.md goes into a boardroom.
    Every decision in that document has a name on it.

  gate_types:

    - gate_type: PREFLIGHT_CONSENT
      trigger: All PREFLIGHT checks complete (hard passes and soft acks)
      presented_to_operator:
        - Complete PREFLIGHT check results (pass / warn / fail per check)
        - Full hw_profile summary (vendor, model, BIOS version, NIC topology)
        - Any active WARN conditions with explanations
        - Engagement config (target, flash image path, operation type, flash method)
        - Request: enter name/identifier, enter IPMI password (memory only)
      operator_action: |
        Explicit typed authorization. Operator enters name and types "I AUTHORIZE".
        Ink enforces: AUTHORIZE button disabled until both fields are non-empty.
      on_approved: FSM transitions PREFLIGHT → RUNNING.
      on_denied: FSM transitions PREFLIGHT → FATAL. Zero mutations have occurred.

    - gate_type: NIC_TOPOLOGY_RISK_ACK
      trigger: CHECK_NIC_TOPOLOGY detects bonded or VLAN interfaces
      presented_to_operator:
        - Detected NIC topology (bond members, VLAN IDs, interface names)
        - Risk statement: Alpine may lose network reachability after kexec if
          bonding kernel module or VLAN sub-interface is not in Alpine base layer
        - Operator options: acknowledge risk and proceed, or abort
      operator_action: Acknowledge or abort.
      blocking: false (non-blocking — session proceeds on acknowledgement)

    - gate_type: KEXEC_CONSENT
      trigger: lfl requests lifecycle_transition RUNNING → KEXEC_PENDING
      presented_to_operator:
        - POINT OF NO RETURN header (prominent)
        - Full list of all confirmed mutations to this point
        - Exact kexec command that will execute (verbatim, not paraphrased)
        - Alpine image details: kernel version, session layer sha256
        - Last known good state summary
        - Warning: production Linux will be terminated. This cannot be undone.
      operator_action: |
        Operator must type the exact target hostname into a confirmation field.
        Ink enforces: AUTHORIZE button is disabled until the typed hostname
        matches sessions.target_host exactly. Case-sensitive.
      on_approved: lfl authorized to fire kexec. mutation_event written. kexec -e executes.
      on_denied: FSM remains in RUNNING. Engagement continues without kexec.
      risk_level: DESTRUCTIVE

    - gate_type: PROBE_TIMEOUT_EXTENDED_WAIT
      trigger: |
        meshprobe baseline timeout (300 seconds, configurable) expires with no
        positive signal during ALPINE_BOOTING or POST_FLASH_REBOOT.
      presented_to_operator:
        - Elapsed probe time
        - Total probe attempts made
        - All mesh_observations from the probe period (table: attempt, result, timestamp)
        - Last confirmed mutation with timestamp
        - Current FSM state and reconnect_window status
        - Risk statement: target may have faulted during boot, or boot is unusually slow
      operator_action: Authorize extended wait or abort.
      on_extended_wait_authorized: |
        Probe continues indefinitely. No second automatic escalation.
        TUI continues showing elapsed time and live mesh_observations.
        Operator may abort at any time via ABORT SESSION in TUI.
      on_abort: FSM transitions to FATAL → FATAL_CLEANING_CONSENT gate.
      risk_level: REVERSIBLE

    - gate_type: FATAL_CLEANING_CONSENT
      trigger: FSM transitions to FATAL
      presented_to_operator:
        - Error detail (from session_error or supervisor)
        - Complete list of confirmed mutations requiring rollback
        - Warning: cleanup may partially fail if target is in unknown state
      operator_action: Authorize CLEANING or abort without cleaning.
      on_cleaning_authorized: FSM transitions FATAL → CLEANING.
      on_abort: FSM transitions FATAL → DONE. All confirmed mutations flagged unrolled.

    - gate_type: MANUAL_OVERRIDE_CONSENT
      trigger: |
        Operator completes manual_override form during INTERVENTION_REQUIRED.
        The form submission IS the consent gate — they are the same UX action.
      presented_to_operator:
        - All known mesh_observations
        - Last confirmed mutation with timestamp
        - state_query response from lflguard (if received, including crdb_join_pending reason)
        - Proposed override status and full justification text
        - Warning: this is a permanent record that will appear in sessionoutcome.md
      operator_action: |
        Operator enters name, selects declared_status, writes justification
        (minimum 20 characters enforced by Ink). Submits.
        A confirmation step: "You are about to submit a permanent manual override.
        Confirm?" with separate button press.

# ============================================================
# TUI — TERMINAL USER INTERFACE (INK)
# ============================================================

tui:
  framework: "Ink — React-style paradigms, TypeScript-native"
  build_state: planned
  design_principles:
    - |
      One screen. No tab-switching. No modal navigation outside consent gates.
      All data visible by scrolling within screen sections.
    - |
      Live data. Every state change in CockroachDB is reflected within 500ms.
      Ink re-renders on state change. CockroachDB LISTEN/NOTIFY or polling
      at 500ms interval drives re-renders. React hooks pattern throughout.
    - |
      Operator identity persistent. After operator enters name at first consent
      gate, the name is visible in the persistent header for the entire session.
    - |
      Risk always visible. Current FSM state risk level shown with both colour
      and symbol coding (no colour-only distinction — accessibility requirement).
    - |
      Consent gates cannot be dismissed accidentally. Deliberate input required.
      KEXEC_CONSENT requires typing the hostname. No keyboard shortcuts bypass gates.
    - |
      Probe state is always visible during reconnect_tolerant FSM states.
      Operator is never left wondering if pmo is running or hung.

  persistent_header:
    description: Visible on all screens. Shown behind (dimmed) during consent overlays.
    fields:
      - label: Session
        value: session_uuid truncated to 8 chars + "..."
      - label: Operator
        value: operator_id (from first consent gate, or "unset" before PREFLIGHT_CONSENT)
      - label: Target
        value: sessions.target_host
      - label: Elapsed
        value: hh:mm:ss from session creation
      - label: State
        value: current sessions.fsm_state or active tui_label
      - label: CockroachDB
        value: "Node1:[O/X] Node2:[O/X] Node3:[O/X]"
      - label: snm
        value: component state (RUNNING | RECONNECTING | FATAL | UNREGISTERED)
      - label: lfl
        value: component state (RUNNING | IDLE | FATAL | UNREGISTERED)
      - label: Mutations
        value: "[confirmed_count] confirmed / [total_count] total"

  screens:
    - phase: INIT
      layout: |
        [header — partial, operator unknown]
        ────────────────────────────────────────────────────────
        INITIALIZING
        ────────────────────────────────────────────────────────
        CockroachDB cluster:
          node 1 :26257  [STARTING | READY | FAILED]
          node 2 :26258  [STARTING | READY | FAILED]
          node 3 :26259  [STARTING | READY | FAILED]
        IPC server: [STARTING | READY | FAILED]
        ────────────────────────────────────────────────────────
        Awaiting component registration:
          snm  [ WAITING | REGISTERED ]
          lfl  [ WAITING | REGISTERED ]

    - phase: PREFLIGHT
      layout: |
        [header]
        ────────────────────────────────────────────────────────
        PREFLIGHT                                   [hh:mm:ss]
        ────────────────────────────────────────────────────────
        [✓] CHECK_CONNECTIVITY
        [✓] CHECK_FIREWALL            nft_available
        [✓] CHECK_HW_PROFILE
        [!] CHECK_NIC_TOPOLOGY        WARN: bond0 detected — see below
        [✓] CHECK_FIRMWARE_VERSION    BIOS: v2.1.3  NVMe: FN1QF
        [✓] CHECK_EFI_MODE            EFI: YES (fwupd path)
        [✓] CHECK_ALPINE_KEYGEN
        [✓] CHECK_KEXEC_BINARY
        [✓] CHECK_DISK_SPACE          /tmp: 4.2 GB available
        [⧖] CHECK_OPERATOR_CONSENT    AWAITING
        ────────────────────────────────────────────────────────
        HW PROFILE
        Vendor: [value]  Model: [value]  BIOS: [version]
        NIC: [interface summary]  NVMe: [device list]
        ────────────────────────────────────────────────────────
        DETAIL  (scrollable)
        [raw check output — most recent check expanded]

    - phase: RUNNING
      layout: |
        [header]
        ────────────────────────────────────────────────────────
        [FSM CUSTOM STATE TUI LABEL]                [hh:mm:ss]
        ────────────────────────────────────────────────────────
        MUTATIONS  [n] confirmed / [n] total
        (scrollable, most recent first)
        ──── [timestamp]  [op]  [status]
        ──── [timestamp]  [op]  [status]
        ────────────────────────────────────────────────────────
        LIVE OUTPUT — [active component]  (scrollable, last 20 lines)
        [raw stdout/stderr from lflcore or snm]
        ────────────────────────────────────────────────────────
        TUNNELS
          IPC relay  :50000  [UP | DOWN | RECONNECTING]
          meshprobe  :26257  [UP | DOWN | N/A]

    - phase: PROBE_ACTIVE
      description: |
        Shown instead of RUNNING screen during reconnect_tolerant states
        (ALPINE_BOOTING, POST_FLASH_REBOOT). Replaces LIVE OUTPUT section
        with probe status. Operator always knows pmo is actively working.
      layout: |
        [header — State shows: ALPINE BOOTING — PROBE ACTIVE
                             or POST-FLASH REBOOT — PROBE ACTIVE]
        ────────────────────────────────────────────────────────
        [FSM CUSTOM STATE TUI LABEL]
        ────────────────────────────────────────────────────────
        PROBE STATUS
          Target:    [target_host]:22
          Attempts:  [n]
          Elapsed:   [mm:ss] / [baseline_seconds]s baseline
          Last:      [timestamp]  →  [ssh_refused | ssh_timeout | banner: ...]
          Status:    [PROBING | BASELINE TIMEOUT — awaiting your decision]
        ────────────────────────────────────────────────────────
        MESH OBSERVATIONS  (last 5, scrollable)
          [observed_at]  [type]  [value]
        ────────────────────────────────────────────────────────
        MUTATIONS  [n] confirmed / [n] total  (last 3 shown)
        ──── [timestamp]  [op]  [confirmed]
        ────────────────────────────────────────────────────────
        [ ABORT SESSION ]
        (always available — triggers FATAL → FATAL_CLEANING_CONSENT)

    - phase: CONSENT_GATE_OVERLAY
      layout: |
        [persistent_header — visible, dimmed]
        ╔═══════════════════════════════════════════════════════╗
        ║  AUTHORIZATION REQUIRED                               ║
        ║  Gate: [gate_type]                                    ║
        ║  Risk: [REVERSIBLE | DESTRUCTIVE | SECURITY_IMPACTING]║
        ║  ─────────────────────────────────────────────────── ║
        ║  [context description — full text, scrollable]        ║
        ║  ─────────────────────────────────────────────────── ║
        ║  Operator name:  [text input field]                   ║
        ║  [gate-specific confirmation field — see gate_types]  ║
        ║  ─────────────────────────────────────────────────── ║
        ║  [ AUTHORIZE — disabled until all fields filled ]     ║
        ║  [ DENY ]                                             ║
        ╚═══════════════════════════════════════════════════════╝
      kexec_specific_note: |
        For KEXEC_CONSENT, the confirmation field reads:
        "Type target hostname to confirm: [text input]"
        AUTHORIZE is disabled until input exactly matches sessions.target_host.

    - phase: INTERVENTION_REQUIRED
      layout: |
        [header — State field shows: ! INTERVENTION REQUIRED]
        ────────────────────────────────────────────────────────
        ! INTERVENTION REQUIRED
        ────────────────────────────────────────────────────────
        REASON
        [reason — e.g. "lflguard: CockroachDB join not yet complete.
         Flash state cannot be verified against the write-ahead log."]
        ────────────────────────────────────────────────────────
        LAST CONFIRMED MUTATION
        [op]  [timestamp]
        ────────────────────────────────────────────────────────
        MESH OBSERVATIONS  [n] known  (scrollable)
        [observed_by]  [type]  [value]  [timestamp]
        ────────────────────────────────────────────────────────
        MANUAL OVERRIDE
        Operator name:  [text input, required]
        Declared outcome:
          ( ) flash_succeeded    ( ) flash_failed
          ( ) flash_unknown      ( ) session_aborted
        Justification:  [text area, required, min 20 chars]
        ────────────────────────────────────────────────────────
        [ SUBMIT OVERRIDE ]              [ ABORT SESSION ]

    - phase: CLEANING
      layout: |
        [header]
        ────────────────────────────────────────────────────────
        CLEANING — ROLLBACK IN PROGRESS
        ────────────────────────────────────────────────────────
        [n] of [total]  [current op]  [ROLLING BACK | DONE | FAILED]
        ████████████████░░░░░░░░░░░  [progress bar]
        ────────────────────────────────────────────────────────
        ROLLBACK OUTPUT  (scrollable)
        [live output from snm rollback engine]

    - phase: DONE
      layout: |
        [header — elapsed shows total session duration]
        ────────────────────────────────────────────────────────
        SESSION [COMPLETE | FAILED | PARTIAL]
        ────────────────────────────────────────────────────────
        [sessionoutcome.md rendered inline — full content, scrollable]
        ────────────────────────────────────────────────────────
        ARTIFACTS WRITTEN
          sessionoutcome.log  →  [full path]
          sessionoutcome.md   →  [full path]
        ────────────────────────────────────────────────────────
        [ ACKNOWLEDGE AND EXIT ]

# ============================================================
# RESUME INTERFACE
# ============================================================

resume:
  invocation: "pmo --resume [session_uuid]"
  build_state: planned
  description: |
    pmo --resume reads CockroachDB to reconstruct session state after a crash.
    CockroachDB data lives on-disk in the session directory on the operator
    workstation. pmo bootstraps the cluster first (same sequence as normal start,
    init step is skipped if cluster is already initialized — idempotent).
    Then reads sessions, lifecycle_states, mutations, consent_events tables.
    Resume is always operator-consented. No autonomous actions before the operator
    reviews and authorizes the reconstructed state and the proposed probe.

  entry_sequence:
    - step: 1
      action: Bootstrap CockroachDB cluster from session directory (same as normal start).
    - step: 2
      action: |
        Read sessions table: session record, last known fsm_state, target_host.
    - step: 3
      action: |
        Read lifecycle_states table: reconstruct full FSM graph including custom states.
    - step: 4
      action: |
        Read mutations table: ordered list of all mutations with status.
    - step: 5
      action: |
        Read consent_events table: all prior operator authorizations for context.
    - step: 6
      action: |
        Read mesh_observations table: all probe observations from prior session.
    - step: 7
      action: |
        Display reconstructed state in Ink TUI.
        Present to operator:
          "Session [uuid] interrupted at state [fsm_state].
          [n] confirmed mutations. [n] consent events on record.
          Last confirmed mutation: [op] at [timestamp].
          Authorize resume probe? [AUTHORIZE] [ABORT]"
        This is a consent_request gate. No network traffic is sent before authorization.
    - step: 8
      action: |
        On AUTHORIZE: proceed to state-specific resume path (below).
        On ABORT: transition to DONE. All confirmed mutations flagged as unrolled
        in sessionoutcome. Operator enters justification for the abort.

  state_specific_paths:

    - from_state: INIT
      path: |
        CockroachDB may have partial schema. Re-run schema migrations (idempotent).
        Restart from PREFLIGHT. No mutations to roll back.

    - from_state: PREFLIGHT
      path: |
        hw_profiles may be partial. No state-changing mutations have occurred.
        Restart from PREFLIGHT. Offer operator option to skip already-passed checks
        (pmo reads hw_profiles to determine which checks completed).

    - from_state: RUNNING
      path: |
        Identify last confirmed FSM sub-state from lifecycle_states + mutations tables.
        Route to the sub-state-specific path below.

    - from_state: KEXEC_PENDING
      path: |
        kexec has not yet fired (kexec_issued mutation absent or pending).
        Target is still running production Linux.
        Attempt SSH probe to target port 22.
        On connection: snm reconnects. Resume engagement from before kexec consent.
        KEXEC_CONSENT gate is re-presented — the operator must re-authorize.

    - from_state: ALPINE_BOOTING
      path: |
        kexec_issued mutation is confirmed in CockroachDB.
        Production Linux has been terminated by kexec.
        Target state is unknown.

        Pre-probe consent gate (step 7 in entry_sequence):
          "Session interrupted during ALPINE_BOOTING.
           Production Linux was terminated by kexec.
           Target state is unknown. A network probe will attempt to determine it.
           Authorize probe? [AUTHORIZE] [ABORT]"
        No network traffic before this gate is cleared.

        On AUTHORIZE: snm begins meshprobe SSH probe loop per meshprobe.probe_config.
        Probe interval: 30 seconds (configurable). Baseline: 300 seconds (configurable).
        TUI shows PROBE_ACTIVE screen. Every probe attempt written to mesh_observations.

        ── BANNER OUTCOME A ── Alpine lflguard SSH banner identified ──
          Target is still running Alpine. Flash state unknown until state_query.
          snm reconnects fully:
            Establishes :50000 IPC relay (socat).
            Establishes :26257 CockroachDB reverse tunnel.
            Sends reconnect_window_clear to pmo.
          pmo issues component_query { op: state_query } to lfl (lflguard).

          state_query response: flash_not_started:
            Flash has not begun. lflguard is running and healthy.
            Resume from pre-FLASH_RUNNING.
            Operator authorized to proceed before lflcore_start is issued.
            No manual override required. Normal engagement continues.

          state_query response: flash_in_progress:
            Flash is actively running in lflcore.
            FSM transitions to FLASH_RUNNING.
            pmo monitors for flash completion via lflcore mutation_events.
            Normal flash completion path resumes.

          state_query response: flash_complete:
            Flash finished successfully. lflcore has exited.
            Alpine is still running — reboot has not yet been issued.
            FSM transitions to FLASH_COMPLETE.
            Operator consents before reboot is issued.
            Normal POST_FLASH_REBOOT path resumes.

          state_query response: flash_failed:
            Flash finished with failure. lflcore exited non-zero.
            session_error { requires_intervention: false } sent to TUI.
            Operator reviews lflcore output from mesh_observations.
            Consent gate for CLEANING (rollback) or retry (if engagement_config permits).

          state_query response: crdb_join_pending:
            lflguard has flash state in local memory.
            CockroachDB join has not completed.
            State cannot be verified against the WAL. lflguard will not assert.
            FINAL PATH: transition to INTERVENTION_REQUIRED.
            This is the accepted final resolution for this edge case.
            This window (pmo crash between kexec firing and CockroachDB join completing)
            is genuinely rare. When it occurs: a human decides. This is the honest contract.
            TUI displays in INTERVENTION_REQUIRED:
              "lflguard responded: CockroachDB join not yet complete.
               Flash state cannot be verified against the write-ahead log.
               Manual override required to proceed."
            Operator submits manual_override with declared_status and justification.
            Permanent record in sessionoutcome.md. pmo takes no further autonomous action.

          state_query response: unknown:
            Treated identically to crdb_join_pending.
            Transition to INTERVENTION_REQUIRED. Human decides.

        ── BANNER OUTCOME B ── Production Linux sshd banner identified ──
          Target has rebooted into production Linux.
          kexec and flash sequence completed. Alpine has exited.
          snm reconnects to production Linux normally.
          Sends reconnect_window_clear.
          FSM transitions to POST_FLASH_VERIFY.
          lfl probes firmware version (dmidecode, nvme id-ctrl).
          Compares against hw_profiles pre-flash fingerprint.
          Match: session_complete { outcome: success }.
          Mismatch: session_error { requires_intervention: false } — operator reviews,
          then consent gate for CLEANING or retry decision.

        ── BANNER OUTCOME C ── Connection refused or timeout ──
          Target is mid-boot. meshprobe probe loop continues.
          TUI shows PROBE_ACTIVE screen with live attempt count and elapsed time.
          Each result written to mesh_observations.
          At baseline timeout (300s, configurable):
            PROBE_TIMEOUT_EXTENDED_WAIT consent gate.
            Operator authorizes extended indefinite wait or aborts.
          On abort: FSM → FATAL → FATAL_CLEANING_CONSENT.

        ── BANNER OUTCOME D ── snm unavailable, cannot probe ──
          Middle hop unreachable. snm cannot reach the target.
          Cannot probe autonomously.
          Transition to INTERVENTION_REQUIRED.
          Display all mesh_observations from CockroachDB (prior session + resume probe).
          Operator submits manual_override with justification.
          Permanent record in sessionoutcome.md.

    - from_state: FLASH_RUNNING
      path: |
        Flash was in progress. Outcome unknown.
        Probe per ALPINE_BOOTING Banner Outcomes A–D.
        lflguard state_query should return flash_in_progress or flash_complete
        if Alpine is still running.

    - from_state: FLASH_COMPLETE
      path: |
        Flash completed. Reboot was pending.
        Probe per ALPINE_BOOTING Banner Outcomes A–D.
        On Banner Outcome B (production Linux): proceed to POST_FLASH_VERIFY.

    - from_state: POST_FLASH_REBOOT
      path: |
        Target is rebooting. Probe SSH with meshprobe.probe_config.
        Baseline: 300 seconds (configurable). Interval: 30 seconds.
        On production Linux sshd banner (Banner Outcome B): proceed to POST_FLASH_VERIFY.
        On baseline timeout: PROBE_TIMEOUT_EXTENDED_WAIT consent gate.
        On snm unavailable (Banner Outcome D): INTERVENTION_REQUIRED.

    - from_state: POST_FLASH_VERIFY
      path: |
        Reconnect to production Linux. Run firmware version probe.
        Compare against hw_profiles pre-flash fingerprint.
        Surface result to operator. Proceed to CLEANING on confirmation.

    - from_state: CLEANING
      path: |
        Identify mutations with status confirmed but not rolled_back.
        Resume rollback from that point. Rollbacks are idempotent — safe to re-run.

    - from_state: DONE
      path: |
        Session already complete. Regenerate sessionoutcome artifacts from
        CockroachDB tables (idempotent). Display to operator.

    - from_state: INTERVENTION_REQUIRED
      path: |
        Resume at INTERVENTION_REQUIRED. Display all mesh_observations.
        Operator must submit manual_override or abort.

    - from_state: FATAL
      path: |
        FATAL was unresolved. Re-present FATAL_CLEANING_CONSENT gate.
        On authorize: proceed to CLEANING.
        On abort: proceed to DONE with all confirmed mutations flagged.

# ============================================================
# SESSIONOUTCOME
# ============================================================

sessionoutcome:
  build_state: planned
  description: |
    pmo generates both sessionoutcome artifacts at DONE state entry.
    Both are derived exclusively from CockroachDB tables.
    Neither reads from in-memory state. Both are idempotent — regenerating
    from the same CockroachDB data produces identical output.
    Both are written atomically before pmo initiates CockroachDB shutdown.
    The Ink TUI renders sessionoutcome.md inline at DONE for operator review.
    Operator acknowledges before pmo exits.

  sessionoutcome_log:
    filename: "sessionoutcome_<session_uuid>_<YYYYMMDD_HHmmss>.log"
    format: JSON
    authority: machine-readable authoritative session record
    description: |
      Complete export of all session tables for the session_uuid.
      Suitable for future tooling, automated audit, and long-term archival.
      All timestamps in ISO 8601. All JSON values unescaped.
    top_level_keys:
      - session
      - mutations
      - consent_events
      - manual_overrides
      - hw_profile
      - mesh_observations
      - components
      - lifecycle_states
      - generated_at

  sessionoutcome_md:
    filename: "sessionoutcome_<session_uuid>_<YYYYMMDD_HHmmss>.md"
    format: Markdown
    authority: boardroom artifact — human-readable, printable, self-contained
    description: |
      Narrative session record for the boardroom debrief. Plain English.
      No raw JSON. Tables for structured data. Prose for narrative.
      Self-contained — readable with any text viewer, no tooling required.
    opening_rule: |
      If manual_overrides table has any rows: the document OPENS with a
      prominently boxed callout BEFORE the summary section:

        ┌─────────────────────────────────────────────────────┐
        │  MANUAL OVERRIDES WERE SUBMITTED DURING THIS SESSION │
        │  [n] override(s). See Section: Manual Overrides.     │
        └─────────────────────────────────────────────────────┘

      This cannot be buried. It is the first content after the document title.
    sections:
      - title: "1. Engagement Summary"
        content: |
          Target, operator, engagement type, start time, end time,
          total duration, final outcome.

      - title: "2. Preflight Results"
        content: |
          Table: check name | result | detail.
          Hardware profile summary: vendor, model, BIOS version, NIC topology,
          NVMe devices, EFI mode, firewall implementation, kernel version.

      - title: "3. Consent Record"
        content: |
          Table: gate_type | operator_id | decision | timestamp | justification.
          Every consent_event in chronological order.
          This section is the complete chain of operator authorization for the engagement.

      - title: "4. Mutation Log"
        content: |
          Table: timestamp | component | operation | status.
          Every mutation in insertion order.
          Status: confirmed | rolled_back | rollback_failed.

      - title: "5. Manual Overrides"
        content: |
          Present only if manual_overrides has rows.
          For each override:
            Operator: [operator_id]
            Time: [timestamp]
            Declared: [declared_status]
            Reason for INTERVENTION_REQUIRED: [reason text from TUI display]
            Last confirmed mutation: [op] at [timestamp]
            Justification: [full justification_text]
            Mesh observations at time of override: [table]

      - title: "6. Firmware Version Record"
        content: |
          Table: field | pre-flash | post-flash | match.
          BIOS version. NVMe firmware revision.
          If post-flash value is from manual_override declared_status rather than
          measured probe: this is explicitly stated with the override reference.

      - title: "7. Rollback Record"
        content: |
          Table: order | operation | status | timestamp.
          Every rollback in reverse-mutation order.
          rollback_failed entries highlighted.

      - title: "8. Probe Record"
        content: |
          Present only when mesh_observations has rows (i.e., whenever
          meshprobe ran — ALPINE_BOOTING and POST_FLASH_REBOOT states).
          Table: attempt | timestamp | result | elapsed.
          Total probe attempts. Duration of probe window. Outcome.
          Extended wait events noted (PROBE_TIMEOUT_EXTENDED_WAIT consent events
          are cross-referenced from the Consent Record).

      - title: "9. Outcome"
        content: |
          Final outcome: success | partial | failed.
          Narrative explanation of what completed, what did not, and why.
          If manual_overrides were submitted: explicit callout and cross-reference.

# ============================================================
# DEPENDENCIES
# ============================================================

dependencies:
  npm_packages:
    - package: ink
      purpose: All TUI rendering — React-style components in terminal
      decision: LOCKED

    - package: react
      purpose: Ink peer dependency
      decision: LOCKED

    - package: pg
      full_name: node-postgres
      version_floor: "8.20.0"
      purpose: |
        CockroachDB wire protocol client (CockroachDB speaks PostgreSQL wire protocol).
        Used by pmo, snm, and lfl for all database access.
        Single package across the entire stack.
      decision: LOCKED

    - package: ssh2
      version_floor: "1.17.0"
      purpose: |
        SSH exec channels, SFTP subsystem, port forwarding (-L, -R) for snm.
        ControlMaster management (ssh -M, -O check, -O exit) is shelled out
        to the OpenSSH binary — ssh2 does not implement ControlMaster.
        The two coexist cleanly: OpenSSH handles ControlMaster,
        ssh2 handles all programmatic SSH operations.
      decision: LOCKED
      study_reference: |
        ssh-hop (oharu121) source may be studied for ProxyJump chain construction
        patterns before implementing lflbridge_N hop topology. Do not import the
        package. Study the approach, write our own. ssh-hop is a struck dependency.

    - package: ssh2-sftp-client
      purpose: |
        Promise-based SFTP wrapper around ssh2.
        Used for secrets_push delivery and lflguard deployment.
        Promise API is worth the dependency for blocking SFTP operations.
      decision: LOCKED

    - package: execa
      purpose: |
        All child_process management across pmo, snm, and lfl.
        Replaces every hand-rolled child_process.spawn call.
        Consistent error handling, timeout enforcement, stdout/stderr streaming.
      decision: LOCKED

    - package: typescript
      purpose: Build tooling
      decision: LOCKED

  embedded_binaries:
    - binary: cockroachdb
      source: "https://www.cockroachlabs.com/docs/releases/"
      embed_method: |
        Bundled in release artifact. Downloaded at build time.
        sha256 verified against official Cockroach Labs checksum.
        Binary committed to repository (Git LFS or equivalent) after verification.
        Never fetched at runtime.
      gates:
        - gate: LICENSE_REVIEW
          status: MANDATORY_PRE_BUILD
          detail: |
            CockroachDB releases after v24.3.0 are under the CockroachDB Software
            License (CSL), not Apache 2.0. For internal enterprise tooling,
            self-hosted, non-DBaaS use, the CSL is very likely permissible.
            Legal review MUST be completed before the Alpine base layer is finalized.
            If CSL is not acceptable: CockroachDB v23.1 LTS remains available
            under its earlier license terms. Do not embed the binary until cleared.
        - gate: MUSL_COMPATIBILITY
          status: MANDATORY_PRE_BUILD_MEASUREMENT
          detail: |
            CockroachDB official binaries are glibc-linked. Alpine uses musl libc.
            gcompat + libc6-compat shim approach demonstrated in practice.
            Test matrix on Alpine with gcompat installed:
              cluster init, SELECT 1, in-memory node join to operator cluster,
              write to shared table, read from shared table, mesh_observations insert.
            Any failure requires fallback evaluation (v23.1 LTS or alternative).
            This is a measurement, not an assumption. Measure it.
      decision: LOCKED (subject to gate clearance)

  system_binaries:
    operator_workstation:
      - binary: openssh
        purpose: ControlMaster management (ssh -M, -O check, -O exit, -R)
        assumed_present: true
        note: pmo will emit CHECK_CONNECTIVITY failure if openssh is absent

    alpine_base_layer:
      - binary: openssh
        install: "apk add openssh"
        purpose: sshd for lflguard SSH connectivity

      - binary: socat
        install: "apk add socat"
        purpose: |
          TCP:50000 to pmo Unix socket IPC relay bridge.
          Spawned by snm lflbridge_N after Alpine reconnect.
          Resolves audit finding 1.1.

      - binary: ipmiutil
        install: "apk add ipmiutil"
        purpose: |
          IPMI operations (primary). Preferred over ipmitool for embedded
          use: runs in direct user-space I/O mode, no IPMI kernel driver required.

      - binary: ipmitool
        install: "apk add ipmitool"
        purpose: IPMI operations fallback if ipmiutil fails on specific BMC hardware.

      - binary: nvme-cli
        install: "apk add nvme-cli"
        purpose: |
          NVMe firmware download, slot commit, and firmware version verification.
          Multi-slot mandatory: flash to inactive slot, verify, activate on reset.
          Active slot is never overwritten directly.

      - binary: fwupd
        install: "apk add fwupd"
        purpose: |
          UEFI BIOS update via LVFS. Used when efi_mode: true and vendor is
          on LVFS. Vendor-blessed path. Preferred over flashrom when available.

      - binary: flashrom
        install: "apk add flashrom"
        purpose: |
          Direct SPI flash for legacy BIOS and OCP hardware.
          Used when efi_mode: false or vendor not on LVFS.
          Mandatory sequence: flashrom -r backup.bin (pre-flash backup, uploaded
          to operator via snm SFTP as mutation_event firmware_backup_retrieved),
          flashrom -w image.bin, flashrom -v image.bin (verify).
          Backup upload occurs before write consent gate. Risk: DESTRUCTIVE.

      - binary: kexec-tools
        install: "apk add kexec-tools"
        purpose: |
          kexec -l (load kernel + initramfs into memory).
          kexec -e (execute — the second call does not return).
          Production Linux is gone after kexec -e. This is the most consequential
          shell-out in the stack. It does exactly what it says and nothing more.

      - binary: dmidecode
        install: "apk add dmidecode"
        purpose: |
          Hardware discovery: vendor, model, serial, BIOS version, RAM topology.
          BIOS version is the pre-flash firmware fingerprint.

      - binary: pciutils
        install: "apk add pciutils"
        purpose: "lspci -vvv — full PCI topology including NIC, NVMe, GPU"

      - binary: ethtool
        install: "apk add ethtool"
        purpose: "ethtool -k — NIC offload flags"

      - binary: efibootmgr
        install: "apk add efibootmgr"
        purpose: |
          UEFI mode detection (exit code 0 = UEFI, non-zero = legacy).
          Next-boot entry management for POST_FLASH_REBOOT when needed.

      - binary: gcompat
        install: "apk add gcompat"
        purpose: glibc compatibility shim for CockroachDB (glibc binary on musl Alpine)
        gate: MUSL_COMPATIBILITY

      - binary: libc6-compat
        install: "apk add libc6-compat"
        purpose: Additional glibc compat layer for CockroachDB
        gate: MUSL_COMPATIBILITY

      - binary: lflguard
        install: "embedded in Layer 2 session cpio at build_session_layer time"
        build_method: "bun build --compile"
        runtime: |
          Bun-compiled Node.js single executable (~30–80 MB, self-contained).
          No Bun runtime in Alpine. Same Node.js runtime as lflcore.
          Single language across the entire stack. Binary size is not a constraint —
          CockroachDB is larger, and neither is fetched at runtime.

      - binary: lflcore
        install: "embedded in Layer 2 session cpio alongside lflguard"
        build_method: "bun build --compile (same toolchain as lflguard)"
        note: |
          May be a single binary with lflguard or a separate binary.
          lfl WPv2 owns this decision. Both are built by lfl CI.

      - binary: cockroachdb
        install: "embedded in Alpine base layer cpio at build time"
        purpose: |
          In-memory cluster node for meshprobe CockroachDB join.
          Writes mesh_observations directly to operator workstation cluster
          once joined via :26257 reverse tunnel.
        start_command: |
          cockroach start --insecure
            --store=type=mem,size=512MB
            --listen-addr=localhost:26257
            --join=localhost:26257
            --logtostderr

  artifact_handoffs:
    description: |
      Cross-repository binary dependencies. Must be established in CI
      before implementation of the consuming component begins.
      Resolves audit finding 2.1.

    - artifact: lflguard
      produced_by: linuxfirmwareflasher CI (GitHub Actions)
      consumed_by: sshninjamaster (deployment to target via SFTP)
      mechanism: |
        lfl CI publishes lflguard as a GitHub release asset on every release tag.
        sha256 manifest published alongside the binary.
        snm package.json includes a prebuild script:
          downloads lflguard binary from pinned lfl release tag.
          verifies sha256 against committed manifest.
          fails hard if sha256 does not match.
        Pinned release tag and expected sha256 are committed to snm repository.
        Version bump in snm is an explicit commit, not automatic.
      anti_pattern: |
        snm must never bundle lflguard source code.
        snm must never build lflguard itself.
        snm consumes only the verified pre-built binary artifact.

    - artifact: cockroachdb
      produced_by: cockroachlabs.com/dl (official release)
      consumed_by: |
        pmo — operator workstation cluster bootstrap.
        lfl — Alpine base layer embedding.
      mechanism: |
        Build script downloads CockroachDB binary from official release URL.
        sha256 verified against official Cockroach Labs published checksum.
        Binary stored in repository via Git LFS (or equivalent large file mechanism).
        Both pmo and lfl consume the same pinned binary from the same source.
        Never fetched at runtime. Never auto-updated. Version bump is explicit commit.

# ============================================================
# OPEN MARKERS
# Per lexicon_protocol v1.1: surfaced at every revision boundary.
# ============================================================

open_markers:
  directive: |
    Every marker listed here is an open ticket. Surface at every revision boundary.
    A marker must never be silently deleted. Resolution requires a design session
    and a whitepaper amendment that documents the resolution before code is written.

  markers: []

  note: |
    All markers as of 2026-05-01 are CLOSED.
    No open design decisions remain in this document.
    Implementation may proceed on all sections without further design gates.

  closed_markers:
    - id: NAME_PENDING_001
      label: "[NAME PENDING] — Postmortem Report Artifact"
      status: CLOSED
      closed_date: "2026-05-01"
      resolution: |
        Term locked: sessionoutcome. Artifacts: sessionoutcome.log (JSON) +
        sessionoutcome.md (Markdown). Fully defined in sessionoutcome section.

    - id: DESIGN_PENDING_001
      label: "[DESIGN PENDING] — Resume in ALPINE_BOOTING State"
      status: CLOSED
      closed_date: "2026-05-01"
      resolution: |
        All four Banner Outcomes for ALPINE_BOOTING resume are fully specified
        in resume.state_specific_paths.ALPINE_BOOTING.

        The specific unresolved sub-path that held this marker open was:
          Banner outcome A when flash_started is absent from CockroachDB (pmo
          crashed before receiving the event) AND lflguard state_query is called
          before CockroachDB join completes.

        Resolution: lflguard returns crdb_join_pending when it has local flash
        state but CockroachDB has not yet joined. pmo transitions to
        INTERVENTION_REQUIRED. A human decides. This is the final accepted
        contract. It is not an interim contract.

        Rationale: the probability of pmo crashing in the precise window between
        kexec -e executing and the Alpine CockroachDB node completing its join
        to the operator cluster is genuinely low. The cost of that rare event is
        an operator override. The cost of autonomous decision-making in that edge
        case is a potential wrong assertion in the WAL. Honest uncertainty beats
        confident wrongness. The interim contract IS the final contract.

        state_query protocol fully specified in meshprobe.state_query_protocol.
        component_query and component_query_response messages defined in
        ipc_contract.outbound_messages and ipc_contract.inbound_messages.

    - id: DESIGN_PENDING_002
      label: "[DESIGN PENDING] — meshprobe Alpine CockroachDB Join Reliability"
      status: CLOSED
      closed_date: "2026-05-01"
      resolution: |
        meshprobe is built. build_state: planned.

        The measurement-gate approach is superseded by: build it and measure it
        during lflbridge_N integration testing. CockroachDB join handshake
        reliability over the reverse tunnel is a testable implementation detail,
        not a pre-condition to beginning work.

        Probe configuration is grounded in real-world observation:
          A poorly configured BIOS with all boot options active, combined with a
          slow-initialising NIC and RAID card, has been observed to take up to
          five minutes to reach sshd. This is the empirical upper bound for
          normal hardware boot with no faults. The CockroachDB join handshake
          window fits within this envelope.

        Probe baseline: 300 seconds (5 minutes), configurable.
        Probe interval: 30 seconds, configurable.
        Early exit on positive signal: true.
        After baseline: operator-consented PROBE_TIMEOUT_EXTENDED_WAIT gate.
        pmo does not auto-FATAL on probe timeout.

        Full specification: meshprobe section of this document.
        MUSL_COMPATIBILITY gate remains a separate mandatory pre-build measurement
        (CockroachDB binary compatibility with Alpine musl is unrelated to
        join handshake timing and is not closed by this marker resolution).


