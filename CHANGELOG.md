# Changelog

## Unreleased (feature/durable-recv)

### Changed
- `turbine.Recv` is now durable. It consumes a sequential `stepID` and checkpoints its outcome
  (the message, or a timeout) in `operation_outputs`. On replay the checkpoint is returned without
  waiting and without touching the mailbox, so a replayed workflow neither waits for the timeout
  again nor consumes a later message. The public signature is unchanged:
  `Recv[R](ctx, topic, timeout) (R, error)`.
- Workflows that already ran `Recv` before this change shift the step ids of the steps after the
  `Recv` call; drain or restart in-flight workflows when upgrading.

### Added
- `SystemDatabase.RecvStep(ctx, RecvStepInput)`: consumption of the message and the checkpoint are
  written in the same transaction. Implemented for the built-in SQLite and required from external
  providers (PostgreSQL in turbine-adapter). `RecvStepName` / `RecvTimeoutStepName` constants.
- `sysdbtest` group `DurableRecv` covering replay, timeout checkpoint, empty message, blocking,
  context cancellation and concurrent receivers.
