# KCore

KCore is a Rust library for applications that use language, speech and image models. The application selects the engine and supplies credentials when needed. KCore has no account database, web server or background service.

## What the library does

- Read an engine catalog and validate settings, context limits and reasoning levels.
- Check an API server and list models without starting a chat.
- Stream an OpenAI-compatible reply. Handle reasoning, tool calls, usage, cancellation and timeouts.
- Read text-based tool calls from local models.
- Send speech synthesis and image requests.

The application decides which tools to run. It also owns the workspace, the credential store and any external agent processes. The engine settings include Claude Code and Codex backend names for compatibility. The client does not launch these programs.

## Read usage

A chat response covers one request. Input includes cached tokens. When the server reports cache reads, subtract them once to get the number of new input tokens. Missing cache information stays unknown. The client uses the last reported counts for a stream.

`first_token_ms` measures the wait for streamed output. A buffered response only has a total time. Prompt and generation rates use server measurements when available, including oMLX and llama.cpp timings. A section marked `estimated` gives an approximate token count.

## Use KCore

Install Rust 1.89 or later and the native build tools needed by aws-lc-rs. To select a revision, run this command in the Rust application that will use KCore. Replace `<commit>` with a full Git commit ID.

```sh
cargo add kcore --git https://github.com/effishen/KCore.git --rev <commit>
```

Commit the application's manifest and lockfile together. Cargo fetches the selected revision at build time. The application can then start without a KCore checkout.

To check the library from its own checkout, run the existing tests.

```sh
cargo test --all-targets
```

The client installs the rustls provider when it starts. Applications that create TLS connections earlier can call `kcore::crypto::install()` during startup. The negotiated key exchange depends on both endpoints.

## Source and license

On 26 December 2026, we extracted the engine from [KodoKuru at 9eb9c1143db3](https://github.com/effishen/KodoKuru/tree/9eb9c1143db3a9490376460af00ad72bbbf2c47e). The source includes the client from `kk-llm` and the engine settings, common types, identifiers and TLS provider from `kk-core`. The thinking preference now takes an optional level instead of a workspace object.

KCore uses the [GNU General Public License, version 3 or later](LICENSE). SPDX identifier `GPL-3.0-or-later`.
