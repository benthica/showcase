<p align="center">
  <img src="assets/showcase_banner.jpg" width="100%" alt="Yant Showcase — Zero-Trust Sandbox & Deception Vault">
</p>

# Yant Showcase

Production-ready security and AI-native reference applications written in **[Yant](https://github.com/yantna/yant)** (`v2.5.1`).

## Apps

### 1. [`zero_trust_agent/`](zero_trust_agent/) — Zero-Trust AI Agent Sandbox
Demonstrates how Yant eliminates prompt-injection-to-shell exploits at compile time:
- Scoped AI capabilities (`uses [AI.Infer("llama3"), AI.Embed("llama3"), Human.Approve]`) with `yant.toml` `[ai]` policy (`allow_models`, `local_only = true`, `max_steps = 10`) and `[policy] deny = ["Proc", "FS.Write", "FFI"]`.
- `ai_infer_retry` returns `res[untrusted[str], str]` — untrusted LLM output must pass `validate_action` before `trust(...)`.
- Semantic drift check via `ml_cosine_sim`, bounded step budget via `autonomy_budget_check`, and Risk-Tier 2 human escalation via `human_approve`.

- **Probabilistic `uncertain[T]` (`E248_UNCERTAIN_UNHANDLED`)**: validated AI outputs are wrapped with confidence scores and must pass `settle(assessed, 0.80)` before execution.
- **Capability Ratchet (`E247_CAPABILITY_RATCHET`)**: after `AI.Infer`, high-impact mutation sinks statically require `Human.Approve`.
- **Formal Contract Proof (`yant prove`) & Offline Replay (`--record` / `replay`)**: prove `clamp_step_budget` contracts via SMT-LIB2, record an `AI.Infer` trace once, and replay it offline with zero API calls.

```sh
yant test --ai zero_trust_agent/src/main.yant
yant prove --emit-smt2 zero_trust_agent/src/main.yant
YANT_AI_MOCK="deploy staging-v2.5.1" YANT_AUTO_APPROVE=1 yant run --record agent.ytrace zero_trust_agent/src/main.yant
YANT_AUTO_APPROVE=1 yant replay agent.ytrace zero_trust_agent/src/main.yant
```

### 2. [`deception_vault/`](deception_vault/) — Honey Encryption & Canary Deception Vault
Demonstrates active defense against autonomous AI attackers:
- **Honey Encryption (`honey_encrypt` / `honey_decrypt`)**: the real key returns `yant_vault_REAL_VAULT_SECRET`, while *any* wrong key returns a plausible deterministic decoy (`yant_vault_<hex>`) with zero MAC failure oracle.
- **First-class `canary[str]` + Air-Gapped Lure Isolation**: `handle_suspicious_probe` declares `uses [Deception.Alert, Deception.Tarpit]` — the compiler statically forbids it from ever accepting `secret[T]` (`E225`) or holding `FS.*`/`Proc`/`KeyStore`/`FFI` (`E226`).

```sh
yant test --ai deception_vault/src/main.yant
yant run --manifest deception_vault/yant.toml
```

## License

MIT
