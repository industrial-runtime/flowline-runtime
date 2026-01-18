# Flowline Runtime

Flowline Runtime is the **execution host** for running flows deterministically.
It references `flowline-core` for all domain rules and Poka-Yoke enforcement.

## Responsibilities
- Load flow definitions via ports
- Validate flows before execution
- Execute flows deterministically (state machine / step progression)
- Enforce allowed actions and transitions (Poka-Yoke)
- Produce audit/log events
- Provide a simulation mode (no real hardware required)

## Non-Responsibilities
- No domain rules outside of `flowline-core`
- No UI logic (UI is a separate repo)
- No device-specific logic (handled via integrations/adapters)

## Integrations
Runtime communicates with external systems via adapters:
- C# adapters 
- C++ adapters

via IPC (TCP/Unix socket/named pipes), see `flowline-integrations`

## Documentation
Architecture and decisions: see `flowline-docs`.

## License
Apache License 2.0
