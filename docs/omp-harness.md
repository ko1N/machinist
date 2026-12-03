# OMP harness

The OMP harness runs `omp --print --mode json --no-session --no-title --auto-approve` (D-005). Model overrides use
`--model`. The task arrives on stdin. The system prompt uses OMP's protected file-input support, so private prompt
material does not appear in process arguments.

OMP emits a session header followed by Pi-compatible agent, turn, message, and tool events. Machinist recognizes the
session header without printing it. It records assistant text, tool actions, terminal errors, token counts, and cost.
Thinking blocks, thinking deltas, provider replay payloads, and tool-result contents do not enter the job activity
log. Unknown event types pass through unchanged for forward compatibility, as they do for the other harnesses.

The adapter uses the same runner detection, pipeline override, executor conformance, cancellation, and usage
contracts as Claude, Codex, Pi, and agy. The deployment selects the model in its own configuration; the adapter does
not pin a provider or credential.
