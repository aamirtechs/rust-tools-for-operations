# Rust Tools for Operations

A curated list of 58 Rust tools for operations, support, logistics, and e-commerce teams.

Developers keep rewriting infrastructure in Rust for a reason: fast startup, low memory, single binary deploys, and fewer runtime surprises. This list collects the tools an operator would actually reach for, not every Rust project on GitHub.

## Selection criteria

- Real, public, and actively maintained. Every entry was verified on GitHub on 2026-12-15, with approximate star count noted.
- Useful to operations, support, logistics, or e-commerce work, not only to Rust developers.
- Original one-line verdict per tool. No copied marketing descriptions.
- Quality over padding. If a category has five strong tools, it lists five.

## Contents

- [CLI and terminal productivity](#cli-and-terminal-productivity)
- [Log, CSV, and data processing](#log-csv-and-data-processing)
- [APIs and web services](#apis-and-web-services)
- [Databases, search, and queues](#databases-search-and-queues)
- [Monitoring and reliability](#monitoring-and-reliability)
- [Self-hosted business tools](#self-hosted-business-tools)

## CLI and terminal productivity

These examples are for macOS with [Homebrew](https://brew.sh/) already installed. The tool links also lead to upstream instructions for other platforms.

| Tool | What it does | Best for | Stars | Install with Homebrew |
|------|--------------|----------|-------|-----------------------|
| [ripgrep](https://github.com/BurntSushi/ripgrep) | Search huge codebases and log folders in seconds. | support investigations | 71k | [`brew install ripgrep`](https://formulae.brew.sh/formula/ripgrep) |
| [fd](https://github.com/sharkdp/fd) | Find files by name without remembering find syntax. | ops file hunts | 45k | [`brew install fd`](https://formulae.brew.sh/formula/fd) |
| [bat](https://github.com/sharkdp/bat) | Read configs and logs with syntax highlighting. | config review | 62k | [`brew install bat`](https://formulae.brew.sh/formula/bat) |
| [eza](https://github.com/eza-community/eza) | List directories with git status and icons. | daily terminal work | 24k | [`brew install eza`](https://formulae.brew.sh/formula/eza) |
| [zoxide](https://github.com/ajeetdsouza/zoxide) | Jump to frequent project folders by partial name. | multi project ops | 41k | [`brew install zoxide`](https://formulae.brew.sh/formula/zoxide) |
| [starship](https://github.com/starship/starship) | One fast prompt across shells and servers. | team shell setup | 61k | [`brew install starship`](https://formulae.brew.sh/formula/starship) |
| [hyperfine](https://github.com/sharkdp/hyperfine) | Benchmark commands before and after a fix. | performance proof | 29k | [`brew install hyperfine`](https://formulae.brew.sh/formula/hyperfine) |
| [procs](https://github.com/dalance/procs) | See processes in a readable modern table. | server triage | 6k | [`brew install procs`](https://formulae.brew.sh/formula/procs) |
| [bottom](https://github.com/ClementTsang/bottom) | Watch CPU, memory, disk, and network live. | incident response | 14k | [`brew install bottom`](https://formulae.brew.sh/formula/bottom) |
| [zellij](https://github.com/zellij-org/zellij) | Keep panes and sessions for long running ops work. | remote sessions | 37k | [`brew install zellij`](https://formulae.brew.sh/formula/zellij) |
| [nushell](https://github.com/nushell/nushell) | Treat command output as structured data. | data heavy shell work | 41k | [`brew install nushell`](https://formulae.brew.sh/formula/nushell) |
| [just](https://github.com/casey/just) | Save repeatable runbook commands in one file. | runbooks | 37k | [`brew install just`](https://formulae.brew.sh/formula/just) |
| [mise](https://github.com/jdx/mise) | Manage tool versions and tasks per project. | dev environments | 37k | [`brew install mise`](https://formulae.brew.sh/formula/mise) |
| [dust](https://github.com/bootandy/dust) | Find what is eating disk space, visually. | disk incidents | 13k | [`brew install dust`](https://formulae.brew.sh/formula/dust) |
| [broot](https://github.com/Canop/broot) | Navigate and act on deep folder trees fast. | file cleanup | 13k | [`brew install broot`](https://formulae.brew.sh/formula/broot) |
| [gitui](https://github.com/gitui-org/gitui) | Stage, commit, and inspect git without leaving terminal. | release work | 23k | [`brew install gitui`](https://formulae.brew.sh/formula/gitui) |
| [delta](https://github.com/dandavison/delta) | Read diffs clearly during reviews and hotfixes. | code review | 33k | [`brew install git-delta`](https://formulae.brew.sh/formula/git-delta) |

**Native Windows builds.** Upstream releases publish Windows binaries or installers for
[ripgrep](https://github.com/BurntSushi/ripgrep/releases/tag/16.0.0), [fd](https://github.com/sharkdp/fd/releases/tag/v10.5.2),
[bat](https://github.com/sharkdp/bat/releases/tag/v0.27.0), [eza](https://github.com/eza-community/eza/releases/tag/v0.23.5),
[zoxide](https://github.com/ajeetdsouza/zoxide/releases/tag/v0.11.0), [starship](https://github.com/starship/starship/releases/tag/v1.28.0),
[hyperfine](https://github.com/sharkdp/hyperfine/releases/tag/v2.0.0), [procs](https://github.com/dalance/procs/releases/tag/v0.14.12),
[bottom](https://github.com/ClementTsang/bottom/releases/tag/0.15.0), [zellij](https://github.com/zellij-org/zellij/releases/tag/v0.46.1),
[nushell](https://github.com/nushell/nushell/releases/tag/0.117.0), [just](https://github.com/casey/just/releases/tag/1.59.0),
[mise](https://github.com/jdx/mise/releases/tag/v2026.12.10), [dust](https://github.com/bootandy/dust/releases/tag/v1.2.8),
[gitui](https://github.com/gitui-org/gitui/releases/tag/v0.28.1), and [delta](https://github.com/dandavison/delta/releases/tag/0.23.0).
[Broot](https://github.com/Canop/broot/releases/tag/v1.63.0) uses a shared ZIP;
its [release targets](https://github.com/Canop/broot/blob/v1.63.0/build-scripts/_targets.sh) include x86-64 Windows.
Check the release assets for your architecture.

## Log, CSV, and data processing

| Tool | What it does | Best for | Stars |
|------|--------------|----------|-------|
| [qsv](https://github.com/dathere/qsv) | Slice, join, validate, and profile large CSV exports. | e-commerce exports | 4k |
| [xan](https://github.com/medialab/xan) | Fast CSV wrangling with a friendly command set. | catalog cleanup | 5k |
| [hl](https://github.com/pamburus/hl) | Read JSON and logfmt logs like a human. | log debugging | 3k |
| [Polars](https://github.com/pola-rs/polars) | DataFrames that handle large operational datasets fast. | reporting pipelines | 41k |
| [DataFusion](https://github.com/apache/datafusion) | Run SQL over files and streams with an embeddable engine. | analytics services | 10k |
| [Vector](https://github.com/vectordotdev/vector) | Collect, transform, and route logs and metrics. | observability pipelines | 23k |
| [Quickwit](https://github.com/quickwit-oss/quickwit) | Search logs and traces at scale on object storage. | log search | 12k |
| [Arroyo](https://github.com/ArroyoSystems/arroyo) | Stream processing with SQL for live operational data. | real time pipelines | 5k |
| [RisingWave](https://github.com/risingwavelabs/risingwave) | Streaming database for always fresh dashboards. | live metrics | 9k |

## APIs and web services

| Tool | What it does | Best for | Stars |
|------|--------------|----------|-------|
| [Axum](https://github.com/tokio-rs/axum) | Build ergonomic HTTP APIs on Tokio and Tower. | internal APIs | 28k |
| [Actix Web](https://github.com/actix/actix-web) | Very fast web framework for high traffic services. | customer facing APIs | 25k |
| [Rocket](https://github.com/rwf2/Rocket) | Typed routes and guards for safer web services. | small services | 26k |
| [Hyper](https://github.com/hyperium/hyper) | Low level HTTP building block used across the ecosystem. | custom gateways | 17k |
| [reqwest](https://github.com/seanmonstar/reqwest) | HTTP client for integrations, webhooks, and sync jobs. | third party integrations | 12k |
| [xh](https://github.com/ducaale/xh) | Send and inspect HTTP requests from the terminal. | API debugging | 8k |
| [Pingora](https://github.com/cloudflare/pingora) | Proxy framework built for serious traffic. | edge and proxy work | 28k |
| [rustls](https://github.com/rustls/rustls) | Modern TLS without OpenSSL pain. | secure services | 8k |
| [Tokio](https://github.com/tokio-rs/tokio) | Async runtime behind most Rust network services. | concurrent workloads | 34k |

## Databases, search, and queues

| Tool | What it does | Best for | Stars |
|------|--------------|----------|-------|
| [Meilisearch](https://github.com/meilisearch/meilisearch) | Instant search for stores, docs, and help centers. | e-commerce search | 60k |
| [Qdrant](https://github.com/qdrant/qdrant) | Vector search for recommendations and AI retrieval. | AI support search | 36k |
| [SurrealDB](https://github.com/surrealdb/surrealdb) | Document and graph database with realtime queries. | app backends | 33k |
| [InfluxDB](https://github.com/influxdata/influxdb) | Time series store for metrics and events. | metrics storage | 32k |
| [TiKV](https://github.com/tikv/tikv) | Distributed transactional key value store. | scaled storage | 17k |
| [Tantivy](https://github.com/tantivy-search/tantivy) | Embed full text search inside your own service. | custom search | 17k |
| [Sonic](https://github.com/valeriansaliou/sonic) | Lightweight search backend for small products. | lean search | 21k |
| [GreptimeDB](https://github.com/GreptimeTeam/greptimedb) | Observability database for metrics, logs, and traces. | telemetry storage | 7k |
| [Iggy](https://github.com/apache/iggy) | Persistent message streaming with low overhead. | event pipelines | 5k |
| [Fluvio](https://github.com/infinyon/fluvio) | Streaming platform for realtime data applications. | event driven ops | 5k |
| [redb](https://github.com/cberner/redb) | Embedded key value database, simple and safe. | local first tools | 5k |
| [SQLx](https://github.com/launchbadge/sqlx) | Async SQL with compile time checked queries. | database services | 18k |
| [Diesel](https://github.com/diesel-rs/diesel) | Safe ORM and query builder for relational data. | typed data access | 14k |

## Monitoring and reliability

| Tool | What it does | Best for | Stars |
|------|--------------|----------|-------|
| [tracing](https://github.com/tokio-rs/tracing) | Structured diagnostics for async Rust services. | service debugging | 7k |
| [OpenTelemetry Rust](https://github.com/open-telemetry/opentelemetry-rust) | Export traces, metrics, and logs to your stack. | observability | 3k |
| [Sentry Rust](https://github.com/getsentry/sentry-rust) | Crash and error reporting for Rust services. | error tracking | 1k |
| [gping](https://github.com/orf/gping) | Ping with a live graph during network checks. | network triage | 13k |

## Self-hosted business tools

| Tool | What it does | Best for | Stars |
|------|--------------|----------|-------|
| [Vaultwarden](https://github.com/dani-garcia/vaultwarden) | Self-hosted password manager compatible with Bitwarden clients. | team credentials | 73k |
| [RustDesk](https://github.com/rustdesk/rustdesk) | Remote desktop you can self-host for support teams. | remote support | 136k |
| [Tauri](https://github.com/tauri-apps/tauri) | Build small desktop apps with web UI and Rust core. | internal desktop tools | 114k |
| [Deno](https://github.com/denoland/deno) | Secure JavaScript runtime for automation scripts. | scripting and tooling | 109k |
| [uv](https://github.com/astral-sh/uv) | Extremely fast Python package and project manager. | Python ops tooling | 93k |
| [Ruff](https://github.com/astral-sh/ruff) | Python linter and formatter that runs in milliseconds. | code quality gates | 52k |

## How to use this list

Start with the CLI section. Those tools pay back in the first week. Then pick one data tool, one API framework, and one observability piece that match your stack. Do not adopt all of it at once.

## Contributing

Suggestions are welcome. Open an issue or pull request with:

1. The tool name and GitHub link.
2. One original sentence on the operational problem it solves.
3. The category it belongs in and a best for tag.
4. Evidence it is maintained, such as a recent release or commit.

Tools that are abandoned, duplicated by a stronger entry, or only useful inside Rust development will not be added.

## License

MIT. See [LICENSE](LICENSE).
