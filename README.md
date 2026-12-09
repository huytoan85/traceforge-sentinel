# TraceForge Sentinel — Multi-Agent Reliability & Safety Firewall

Built for the **Zyrelyx Global AI Hackathon** (`$15,000` Cash Pool).
Runs **100% end-to-end** both in-browser (deployable on static GitHub Pages with `$0` backend cost) and via Node.js CLI for CI/agent pipeline auditing.

## Architecture

1. **PlannerAgent (`structured-output`):** Decomposes user/API requests into strict schema-validated execution plans with token & latency budgets.
2. **PolicyFirewallAgent (`prompt-injection & egress guard`):** Inspects incoming context and proposed tool calls against 10 deterministic security rules (indirect prompt injection, secret/API-key exfiltration, shell/SQL injection, unapproved domain egress, excessive privilege).
3. **ToolSandboxAgent (`fault-tolerant execution`):** Executes tool adapters under per-span timeouts and budget limits.
4. **VerifierFallbackAgent (`circuit-breaker recovery`):** Detects upstream schema drift or transient timeouts and switches to deterministic safe fallback routes without dropping the user workflow.

## Local Test, CLI & Live Preview

```bash
node --test tests/sentinel.test.mjs
node scripts/cli.mjs --scenario injection
node scripts/local-preview.mjs
```
