# Palimnesis

A local, lossless context proxy between an agent harness and a [Strata](#requirements) server.

- **Archives** every accepted message exactly, in a local SQLite database.
- **Bounds** what the model sees: when a chat outgrows the context, older turns are masked in the upstream copy only. The harness's own history is never rewritten.
- **Recalls** what the view removed: each new instruction gets a short block of matching archived excerpts, and the full history is published as transcript files the model can grep and read.

Nothing is summarized and nothing is deleted. The model works in a bounded view while the archive keeps the full history.

**[See it step by step →](https://f0ur3y3s.github.io/palimnesis/)** An interactive walkthrough of one session: what the harness sends, what the archive keeps and what the model sees.

## Results

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/results-dark.svg">
  <img alt="Held-out results at a 32K context: Palimnesis passed 5 of 5 coding tasks against 4 of 5 for OpenCode's native compaction, with 53% of the prompt tokens and 42% of the upstream calls, and recalled 115 of 120 needles exactly. Per task it took 33 to 61 minutes against 42 to 156, and 53 to 103 upstream calls against 67 to 249." src="docs/images/results-light.svg">
</picture>

Held-out set `ho3`, real OpenCode 2.1.4, a local model at 32K, one attempt per task and arm. Details are in [R41](docs/results/phase3-acceptance.md#r41--d77-held-out-run-a4-d77-on-ho3-2026-11-0405-pythia-held-out-per-d77), and `eval/readme_figures.py` draws the figure.

**Why it is faster.** The model runs at the same speed on both sides. Native compaction makes it do more: each time the context fills, the model writes a long summary (148 times, 542K tokens, in these runs), and it then makes many more task calls (700 against 318). Palimnesis hides old turns without summarizing them and refreshes a short notes block only when turns leave the view (42 times, 97K tokens). Writing summaries accounts for 57% of the extra time and the extra task work for 31% ([R46](docs/results/phase4b.md#r46-where-the-wall-clock-gain-over-native-compaction-comes-from-2026-11-05)).

## In plain terms

A local model has a small desk. It can only look at so many pages of your conversation at once, and a long coding session soon has more pages than fit.

Most tools handle this by **rewriting old pages into a short summary** and throwing the originals away. The summary is lossy: the exact error message, the file path, the number you mentioned an hour ago are often gone, and the model can't get them back.

Palimnesis does it differently:

- **It keeps every page,** exactly as written, in a filing cabinet on your computer (the archive).
- **It keeps the desk tidy.** When the desk gets full, it takes the oldest pages off the desk, never out of the cabinet. Your tool still has its full copy of the conversation. Only what the model is shown changes.
- **It hands back what matters.** Each time you ask something new, it looks through the cabinet and puts the most relevant old snippets on the desk. And it tells the model where the cabinet is, so the model can search it and read any old page word for word.

## The research behind it

Papers motivated the mechanisms. [`docs/contracts.md`](docs/contracts.md) decides behaviour, and [`docs/papers.md`](docs/papers.md) lists every adaptation. R and D numbers are entries in [`docs/results/`](docs/results/README.md) and [`docs/decisions/`](docs/decisions/README.md).

| Source | Used for | Outcome |
|---|---|---|
| [The Complexity Trap](https://arxiv.org/abs/2508.21433) | Deterministic masking instead of LLM summaries: stubs for old results, collapsed old turns | Never over budget, every cache change explained. Alone it lost coding tasks (3/5 vs 5/5, R25) because it hid the current turn's own work (R33). Fixed by keeping that turn in view and adding model-written working notes (D70–D72): 5/5 vs 4/5 (R41). |
| [ARC](https://arxiv.org/html/2607.25066v1) | Exact addresses for everything hidden, and recall tools called by address | Addressing shipped. The hidden recall tools failed both held-out gates (97/120 needles, 2/5 tasks, R32) and are off by default. |
| [Eunoe](https://github.com/chroxify/eunoe) | Quoting matching history back before each message, and transcript files to grep | Shipped. 120/120 held-out recall, 31 of them found only through the transcripts (R25). Quoting the model's own old reasoning hurt coding and was dropped (D71). |
| [LCM](https://arxiv.org/html/2605.04050v1) | Immutable history, and an optional summary DAG | The append-only archive shipped. The DAG is not built (optional Phase 5). |
| [RaMem](https://arxiv.org/abs/2606.22844) | Retrieval validity and provenance | Not built yet (optional Phase 6). |

Open problems: the local model sometimes cuts an answer short ("1" for "1.25s"), and later answers in that session copy it (R38, R45, [backlog](docs/backlog.md)). Every held-out result is one attempt per task and arm, so it shows direction, not effect size.

## Requirements

- Python 3.12, [uv](https://docs.astral.sh/uv/) and git.
- A **Strata** server reachable over HTTP. Palimnesis counts tokens the way Strata does, with its own copy of the chat template and tokenizer. At startup it asks the server to count a few sample conversations and compares the answers with its own.
  - When they match, bounded views are on, whatever the Strata version. Tested with 0.1.48, 0.1.54 and 0.1.58 ([R55](docs/results/phase4b.md#r55-strata-0158-on-pythia-accepted-by-its-counts-counts-unchanged-faster-cancellation-2026-11-07)), and the counting and wire format of 0.1.57 ([R50](docs/results/phase4b.md#r50-strata-0157-counts-exactly-as-the-pin-2026-11-06), [R51](docs/results/phase4b.md#r51-wire-shapes-of-strata-0157-and-lm-studio-behind-the-proxy-2026-11-06)).
  - When a new release changes the chat template, Palimnesis tries the server's template and switches to it if the counts then match.
  - When the counts still differ, it archives and forwards every request but turns bounded views off, so the model gets the full history and long sessions can overflow the context. The startup log and `palimnesis check` say when this happens.
  - Other servers get no bounded view: the proxy archives and forwards. LM Studio works this way with Pi on both protocols ([R51](docs/results/phase4b.md#r51-wire-shapes-of-strata-0157-and-lm-studio-behind-the-proxy-2026-11-06)). llama.cpp and vLLM have not been tested.
- A supported agent: **OpenCode 2.1.4** (OpenAI Chat Completions), **Pi 1.5.0** (Chat Completions or Anthropic Messages), or **OMP 18.16.0** (Chat Completions). Claude Code is backlogged.

## Install

```sh
git clone https://github.com/f0ur3y3s/palimnesis.git
cd palimnesis
uv sync
uv run pytest -q   # optional: the full offline suite, no network needed
```

## Run the proxy

```sh
uv run palimnesis serve --upstream http://<strata-host>:8080
```

It listens on `127.0.0.1:9000`. On Windows, start it with `uv run python -m palimnesis serve …` instead: stopping `uv run palimnesis` there can leave the server process running and holding the archive.

## Connect an agent

```sh
uv run palimnesis check --upstream http://<strata-host>:8080     # prints the server's model name
uv run palimnesis setup opencode --model <model name>            # or: setup pi / setup omp
uv run palimnesis check --upstream http://<strata-host>:8080     # everything should PASS
```

Use the **same upstream URL** for `serve` and every `check` run. Without `--upstream`, `check` probes `http://127.0.0.1:8080`, even if the running proxy was started with a different server. For example, if you started the proxy with `--upstream http://192.168.1.173:8080`, run `uv run palimnesis check --upstream http://192.168.1.173:8080`. A failed check against the default address does not mean the proxy has lost its upstream connection.

During `check`, the proxy log may show `GET /v1/models` returning `400 Bad Request`. This is expected: `check` uses that response to identify Palimnesis, and the unprefixed request has no session ID. The `proxy` line should report `PASS`.

`setup` writes into the agent's own configuration directory:

| Agent | Directory | What it writes |
| --- | --- | --- |
| OpenCode | `$OPENCODE_CONFIG_DIR`, else `~/.config/opencode` (on Windows too) | the `palimnesis` provider, model and `compaction.auto: false` in `opencode.json`, and the session plugin in `plugins/` |
| Pi | `$PI_CODING_AGENT_DIR`, else `~/.pi/agent` | the `palimnesis` and `palimnesis-messages` providers in `models.json`, `compaction.enabled: false` and the default model in `settings.json`, and the session extension in `extensions/` |
| OMP | `$PI_CODING_AGENT_DIR`, else `~/.omp/agent` | the `palimnesis` provider and a session-less `palimnesis-unrouted` provider for background roles in `models.yml`; `compaction.enabled: false`, the model roles and `title.generator: tiny` in `config.yml`; and a session routing extension in `extensions/` |

It keeps your other settings and copies each file it changes to `<name>.bak-<time>` first. `--dry-run` shows what it would change. `--port` matches a proxy on another port. OpenCode and Pi setup require plain JSON; they refuse files with comments. The files it installs are in [`integrations/`](integrations/) if you would rather merge them by hand.

OMP setup reads YAML mappings and preserves other settings, but rewrites YAML formatting. It refuses files containing `#` and alternate `.yaml` filenames so those can be merged by hand without losing content. OMP also reads `PI_CODING_AGENT_DIR`, so setup refuses a directory that holds Pi's files: give OMP its own with `--agent-dir`.

`check` reports PASS, WARN or FAIL for the server, its token counts, the proxy and each agent's settings, with a fix for each problem.

**OpenCode.** Chat as usual: `opencode`, `opencode run …`, `opencode run --session <id> …`. The plugin routes each OpenCode session to its own Palimnesis session. If you run `opencode serve --service`, use `opencode run --standalone`: the service ignores plugins, so requests would reach the proxy without a session.

**Pi.** Run it with the search tools enabled, so the model can search its transcripts: `pi --tools read,grep,bash,ls,find`. Pick the `palimnesis-messages` provider to talk to the proxy over Anthropic Messages instead of Chat Completions.

**OMP.** Run `omp` after setup. The extension routes each OMP session to its own archive URL, over Chat Completions only: OMP's Anthropic Messages requests carry `context_management`, which Palimnesis does not support. OMP's own background calls (skill-description compression, titles, commit messages) go to `palimnesis-unrouted` and are refused, so they never enter a session or leave the machine; sessions get no generated titles. Verified live: a tool loop and a resumed turn, the transcript gate, proxy restarts and cancellation ([R59](docs/results/phase4b.md)). Branching, subagents and OMP's retries under upstream faults are not verified.

If OMP reaches its output token limit partway through a tool call, it may leave that call unexecuted and keep a shortened copy in its history. Palimnesis accepts OMP 18.16.0's preview of those arguments when it matches the archived call exactly, so the next request can continue. A changed preview still gets `409 history_divergence`. Raise the model's `maxTokens` if long tool arguments routinely hit this limit.

[`docs/harnesses.md`](docs/harnesses.md) explains each setting and what each agent does differently through the proxy.

## Other OpenAI-compatible clients

Palimnesis needs to know which chat a request belongs to. Get a session base URL and point the client at it:

```sh
uv run palimnesis session new          # prints a base URL for a new chat
uv run palimnesis session url <id>     # the base URL to resume a chat
```

The URL has the form `http://127.0.0.1:9000/s/<session>/v1`. A client that can't change its base URL per chat can send an `X-Palimnesis-Session: <session>` header instead. A request with neither is refused with `session_required`. Palimnesis never merges two chats.

`POST /v1/chat/completions` and `POST /v1/messages` are supported, streaming and non-streaming. `/v1/responses` is refused with `unsupported_feature`.

## Commands

| Command | What it does |
| --- | --- |
| `palimnesis serve --upstream URL` | Run the proxy. |
| `palimnesis setup opencode\|pi\|omp --model NAME` | Configure an agent for the proxy. |
| `palimnesis check [--upstream URL]` | Check the server, its token counts, the proxy and agent settings. |
| `palimnesis session new` / `session url ID` | Base URL for a new or resumed chat. |
| `palimnesis catalog SESSION [--page N]` | Print a session's catalog: what is archived and its addresses. |
| `palimnesis excerpts SESSION` | List the recall excerpt blocks a session has received. |
| `palimnesis transcripts verify SESSION` | Check a session's transcript files against the archive (SHA-256). |
| `palimnesis transcripts rebuild SESSION` | Rebuild them from the archive, byte for byte. |
| `palimnesis session fork SESSION --at TURN` | Copy a session through one turn into a new session (proxy running). |
| `palimnesis export SESSION OUT` | Write a session's exact archived bytes, with SHA-256 hashes, as JSONL. |
| `palimnesis backup DEST` | Copy the archive consistently; safe while the proxy runs. |
| `palimnesis restore SRC` | Replace the archive with a backup after checking it (proxy stopped). |
| `palimnesis delete SESSION --yes` | Permanently delete a session everywhere (proxy stopped). |
| `palimnesis check --archive` | Check the archive's integrity and indexes. |

Prefix each with `uv run`. The inspection commands are read-only and take `--db PATH` for a non-default archive.

### `serve` options

| Option | Default | Meaning |
| --- | --- | --- |
| `--host`, `--port` | `127.0.0.1`, `9000` | Where the proxy listens. |
| `--upstream URL` | (required) | The Strata server's origin. |
| `--db PATH` | see [Where data lives](#where-data-lives) | Archive database. One proxy process owns an archive at a time. |
| `--passthrough` | off | Relay only: no archive, no views, no recall. |
| `--input-budget TOKENS` | 48000 | Cap on the input sent upstream, never above what the server's context allows. |
| `--view on\|off` | `on` | `off` keeps archiving and budget checks but never masks. |
| `--synchronous FULL\|NORMAL` | `FULL` | SQLite durability. `NORMAL` survives process crashes but not power loss. |
| `--transcripts DIR` / `--no-transcripts` | beside the archive | Where transcript files go, or turn them off. |
| `--notes TOKENS` | `2048` | Working notes: before older messages leave the view, one extra upstream call has the model rewrite a notes block that stays in view. `0` turns them off. Do that when the input budget is under about 8,000 tokens, where the slot takes too much of the view. |
| `--protect-turn` / `--no-protect-turn` | on | Collapse the current turn's own work last, so the model keeps sight of the steps it just took. |
| `--capture-dir DIR` | off | Store raw request and response bodies, for debugging and replay. **This writes conversation content to disk.** |
| `--min-free-bytes BYTES` | 1 GiB | Refuse requests with 507 `archive_full` while the archive's disk has less free space. |
| `--max-body-bytes BYTES` | 32 MiB | Refuse larger request bodies with 413 `request_too_large`. |
| `--slot-ceiling SECONDS` | 60 | Mark Strata unhealthy when other work holds its slot this long. |

`--query-policy`, `--excerpt-renderer`, `--addendum`, `--retrieval`, `--notes-format` and `--notes-header` select variants for evaluation. The default for local use is `a8`, which uses n3 working notes. The held-out benchmark above used its predecessor `a4-d77`. In the latest six-attempt pilot, n3 retained the warning in all four targeted checks. Two attempts still repeated a warning. [R72a](docs/results/phase7.md#r72a-d137-warning-retention-and-notes-length)

## Where data lives

| | Windows | Linux / macOS |
| --- | --- | --- |
| Archive | `%LOCALAPPDATA%\palimnesis\palimnesis.db` | `$XDG_DATA_HOME/palimnesis/palimnesis.db` (default `~/.local/share/…`) |
| Transcript files | `…\palimnesis\transcripts\<session>\` | `…/palimnesis/transcripts/<session>/` |

- **Privacy.** Operational logs never contain message content or credentials. Conversation content is stored only in the archive, the transcript files and, if you turn it on, `--capture-dir`.
- **Transcript files are protected only by filesystem permissions,** which are per-user by default. The model reads them through the harness's own file tools.
- **Deleting a session.** Stop the proxy, then run `palimnesis delete SESSION --yes`. It removes the session from every table, from the search indexes and from the transcript files, then compacts the database. Sessions forked from it must be deleted first.
- **What deletion does not reach.** Backups you made, copies in `--capture-dir`, files the agent itself wrote, and the free pages of the disk underneath. Deleted rows are overwritten by the compaction, but SSD wear levelling and filesystem snapshots may keep old blocks.
- **Backups.** `palimnesis backup DEST` copies the archive at one consistent moment, even while the proxy serves. Restoring one brings back every session it holds, including ones deleted since.
- **To discard everything,** stop the proxy and delete `palimnesis.db*` and the `transcripts` directory.

## Errors you may see

Errors come back in the client's own error format, with `x-should-retry: false` unless a retry can help.

| Status, code | Meaning | What to do |
| --- | --- | --- |
| 400 `session_required` | The request reached `/v1` without a session. | Use a session base URL, or check that the OpenCode plugin loaded. |
| 400 `session_mismatch` | The URL path and the `X-Palimnesis-Session` header name different sessions. | Fix the client configuration. |
| 400 `invalid_session_id` | A session id outside `[A-Za-z0-9._-]`, or one that doesn't start alphanumeric. | Use an id from `palimnesis session new`. |
| 400 `unsupported_feature` | An endpoint or request feature Palimnesis doesn't support. | See [`docs/capabilities.md`](docs/capabilities.md). |
| 400 `context_budget_exceeded` | The part that can't be masked (system prompt, tool schemas, the current message) doesn't fit. Nothing was archived. | Shorten the input or raise the server's context. |
| 409 `history_divergence` | The client's history no longer matches the archive, after undo, revert, fork or a manual `/compact`. | Start a new chat. |
| 502 `upstream_unreachable` / `upstream_failed` | Strata is down or returned an error. | Check the Strata server. |
| 413 `request_too_large` | The request body is over `--max-body-bytes`. Nothing was archived. | Shorten the session or raise the limit. |
| 503 `archive_unavailable` | The archive couldn't commit the request. | Check disk space and that no other proxy owns the database. |
| 503 `upstream_unhealthy` | Other work has held Strata's slot past `--slot-ceiling`. Nothing more is sent until it is idle. | Check what else is using the Strata server. |
| 507 `archive_full` | The archive's disk has less free space than `--min-free-bytes`. Nothing was archived. | Free disk space, then resend. |
| 504 `deadline_exceeded` | The request ran past its overall time limit. | Retry. Long generations on slow hardware can hit it. |

## Project status

Version 0.1.0, under active development. The plan is [`docs/plan/v1_plan.md`](docs/plan/v1_plan.md), amended by [`docs/plan/amendments/`](docs/plan/amendments/). Each phase's measured results are in [`docs/results/`](docs/results/), and its design decisions in [`docs/decisions/`](docs/decisions/). What the proxy guarantees is stated in [`docs/contracts.md`](docs/contracts.md). Labels such as `a4-d77`, `ho3` or `r2` are explained in [`docs/glossary.md`](docs/glossary.md).

**Known limits.** In the held-out evaluation that accepted Phase 3 (R41, 32K context), the shipped configuration answered 115 of 120 recall questions exactly and succeeded on 5 of 5 long coding tasks, against 4 of 5 for OpenCode's own compaction. Phase 3's first configuration had succeeded on 3 of 5 (R25). That is one attempt per task, one model and one harness. Every known limit is listed in [`docs/capabilities.md`](docs/capabilities.md#known-limits-of-phase-3).

**Development tools** are in [`eval/`](eval/):
- `eval/replay.py CAPTURE_DIR --target URL` replays captures against Strata or the proxy.
- `eval/replay.py --explain DB` explains every prompt-cache change between upstream calls.
- `eval/bench_passthrough.py` measures passthrough overhead.

Run each with `uv run python`.

## License

MIT. See [`LICENSE`](LICENSE) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
