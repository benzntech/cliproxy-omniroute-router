# cliproxy-omniroute-router

An all-in-one native plugin (`omniroute-router`) for [cliproxy-rs](https://github.com/vayungodara/cliproxy-rs) and [CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI), bringing [OmniRoute](https://github.com/diegohsilva/OmniRoute)-style combo routing, health/priority scheduling, persistent usage tracking, and an embedded management UI into a single plugin binary.

## Features

- **Combo Model Router (`model.route` + `model.static`):** Exposes virtual combo models (`coding`, `pro`, `research`, `hydrogen`, `simple`, `free`, `deepseek-flash`, etc.) and routes across ready providers (`priority` or `round-robin`), automatically skipping soft-cooled targets.
- **Quota- & Health-Aware Scheduler (`scheduler.pick`):** Supports `health-first`, `round-robin`, and `fill-first` selection across credentials using host `Priority`, failure count, and request load.
- **Soft Cooldowns & Manual Reset (`usage.handle` + UI):** Automatically cools failing credentials/models after `max_failures` for `cooldown_seconds`, with a one-click **Reset Cooldowns & Failures** button in the dashboard.
- **Persistent Usage Stats:** Atomically saves per-model, per-credential, token, failure, and mismatch counters to `~/.cliproxy-rs/plugins/omniroute-router-stats.json`.
- **OpenCode Request Tracking (`request.normalize`):** Tracks and normalizes OpenCode CLI requests.
- **Anti-Model-Fallback (`response.normalize_after`):** Detects silent upstream model substitutions and records mismatch counts per model.
- **Embedded Management UI (`management_api`):** Adds an **OmniRoute** tab at `/v0/resource/plugins/omniroute-router/status` in the `cliproxy-rs` / `CLIProxyAPI` dashboard.

## Build & Install

Requires Go 1.26+ and a local checkout of `cliproxy-rs` (or `CLIProxyAPI` SDK):

```sh
# macOS (arm64)
go build -buildmode=c-shared -o ~/.cliproxy-rs/plugins/darwin/arm64/omniroute-router-v0.3.0.dylib .

# Linux (amd64)
go build -buildmode=c-shared -o ~/.cliproxy-rs/plugins/linux/amd64/omniroute-router-v0.3.0.so .
```

Enable in `~/.cliproxy-rs/config.yaml`:

```yaml
plugins:
  enabled: true
  dir: "~/.cliproxy-rs/plugins"
  configs:
    omniroute-router:
      enabled: true
      strategy: health-first
      cooldown_seconds: 60
      max_failures: 3
      anti_model_fallback: true
      opencode_cloak: true
      combos:
        - name: coding
          aliases: ["auto/coding"]
          strategy: priority
          targets:
            - provider: antigravity
              model: gemini-3.8-flash-high
            - provider: goedelmachines
              model: goedelmachines/deepseek/deepseek-v4.1-flash
            - provider: anymodel
              model: anymodel/am/free
```

## Credits & Acknowledgments

This plugin is inspired by and builds upon the ideas, SDKs, and ecosystems of the following projects:

- **[OmniRoute](https://github.com/diegohsilva/OmniRoute)** — Inspiration for multi-provider combos, health/cooldown routing, and unified gateway ergonomics.
- **[cliproxy-rs](https://github.com/vayungodara/cliproxy-rs)** — Rust rewrite of CLIProxyAPI and its `cpa-plugin` host.
- **[CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI)** — Upstream Go proxy, `sdk/pluginabi`, and `sdk/pluginapi`.
- **[CLIProxyAPI-Plugins-Store](https://github.com/router-for-me/CLIProxyAPI-Plugins-Store)** — Official plugin registry and community plugin ecosystem, including:
  - [`cpa-model-fallback-router`](https://github.com/thebtf/cpa-model-fallback-router) by **thebtf**
  - [`cpa-plugin-model-router`](https://github.com/markhuangai/cpa-plugin-model-router) by **markhuangai**
  - [`cpa-usage-statistics`](https://github.com/Fwindy/cpa-usage-statistics) by **Fwindy**
  - [`credential-priority`](https://github.com/Cody292/credential-priority) & [`quota-activation`](https://github.com/Cody292/quota-activation) by **Cody292**
  - [`cpa-quota-auto-balance`](https://github.com/brownsoo/cpa-quota-auto-balance) by **brownsoo**
  - [`cliproxy-plugin-opencode-cloak`](https://github.com/conversun/cliproxy-plugin-opencode-cloak) by **conversun**
  - [`cpa-plugin-anti-model-fallback`](https://github.com/lkangd/cpa-plugin-anti-model-fallback) by **lkangd**
  - [`antigravity-prompt-bridge`](https://github.com/ukiyo-dev/antigravity-prompt-bridge) by **ukiyo-dev**

## License

MIT — see [LICENSE](LICENSE).
