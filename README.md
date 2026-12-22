# Mike Hall

**Staff Software Engineer** focused on making complex production systems easier to change, operate, and understand. I work across legacy modernization, observability, distributed systems, and human-led AI-assisted tooling.

![Mike Hall (just3ws) Panoramic View Labs and Open-Source Ecosystem](diagrams/svg/ecosystem.svg)

## Focus

- **Modernization:** Find safe seams in legacy systems, instrument current behavior, and make change safer through migrations, contracts, and reversible steps.
- **Observability:** Use OpenTelemetry, Jaeger v2 tracing, service-level objectives, and build-time system maps to connect technical behavior to business outcomes.
- **Panoramic View & Panoramic View Labs (`PVL`, pronounced "Pavel"):** Map workflows from entry to outcome across three accounts (what teams intend, what code encodes, and what runtime proves), consolidated under [`panoramicviewlabs`](https://github.com/panoramicviewlabs) ([`panoramicviewlabs.github.io`](https://panoramicviewlabs.github.io/)). Runs alongside **Pavel**, the Panoramic View specialist agent on `zdots` that pairs non-deterministic AI exploration with deterministic verification seams (first presented at SCMC with [Phalanx Duel: Make the Rules Legible](https://www.just3ws.com/2026/10/20/phalanx-duel-make-the-rules-legible-scmc-presentation-and-game-architecture.html)).
- **Bounded AI:** Use local or controlled AI tools for search, transcription, and analysis. Keep provenance, automated checks, and human judgment in the loop.

## Panoramic View Labs (Concepts First, Native OTel Second)

- **[`panoramicviewlabs/spec`](https://github.com/panoramicviewlabs/spec):** OpenTelemetry-inspired `panoramic.*` semantic conventions, Draft 2020-12 JSON Schemas, `Gates and Waits` model, container-free polyglot showcase (`make showcase`), and the [4-Stage Proof & Teaching Lab](https://github.com/panoramicviewlabs/spec/tree/main/examples/proof-lab) (`make proof-lab`).
- **Thin Idiomatic Adapters:** [`panoramic-go`](https://github.com/panoramicviewlabs/panoramic-go) (`panoramic` CLI, `otel-project`, Z3/D2 verification), [`panoramic-ts`](https://github.com/panoramicviewlabs/panoramic-ts) (`@panoramicviewlabs/core/ui`), [`panoramic-rb`](https://github.com/panoramicviewlabs/panoramic-rb), [`panoramic-py`](https://github.com/panoramicviewlabs/panoramic-py), and [`panoramic-pg`](https://github.com/panoramicviewlabs/panoramic-pg).
- **Portal & Live Viewer:** [panoramicviewlabs.github.io](https://panoramicviewlabs.github.io/) and [Live Portable Evidence Viewer](https://panoramicviewlabs.github.io/viewer/).

## Open-source platform & tooling

- **[zdots](https://github.com/just3ws/zdots):** Observable Zsh control plane with bare-metal OpenTelemetry + Jaeger v2, local `llama.cpp` inference, a PostgreSQL/pgvector knowledge layer, and build-time D2 architecture diagrams.
- **[adots](https://github.com/just3ws/adots):** Home-directory dotfiles and XDG curator layer managed as a bare Git repository (`tmux`, `ghostty`, `git`, `mise`).
- **[vdots](https://github.com/just3ws/vdots):** Native-first Neovim configuration built on Lua, `vim.pack`, built-in LSP, and dynamic Kanagawa Wave/Lotus macOS appearance switching.
- **[ztranscribe](https://github.com/just3ws/ztranscribe):** Apple Silicon audio/video transcription and speaker diarization CLI powered by `whisper.cpp`, `ffmpeg-full`, `yt-dlp`, and `pyannote.audio` (`AGPL-3.0`).
- **[media-pipeline](https://github.com/just3ws/media-pipeline):** Local-first Rails 8 media intake, review cockpit, and YouTube publisher (`AGPL-3.0`) that consumes `ztranscribe` and `zdots` and syncs published artifacts to [just3ws.github.io](https://github.com/just3ws/just3ws.github.io) and `@just3ws-mike`.

## Featured project

[Phalanx Duel](https://play.phalanxduel.com/) is a tactical game and architecture laboratory for deterministic simulation, replayable action logs, server-authoritative state, Z3 formal proofs, living C4 architecture diagrams, and a 33-episode video curriculum.

- [Play Phalanx Duel](https://play.phalanxduel.com/)
- [Phalanx Duel site & rules](https://phalanxduel.com/)
- [Read the source](https://github.com/phalanxduel/phalanxduel)
- [YouTube playlist (Phalanx Duel)](https://www.youtube.com/playlist?list=PLHenvAZhJjHo)

## Video series & playlists (`@just3ws-mike`)

All current video series and preserved oral-history interviews publish to [Mike Hall on YouTube (`@just3ws-mike`)](https://www.youtube.com/@just3ws-mike):

- [Ramblin' & Amblin' (Field Notes)](https://www.youtube.com/playlist?list=PLNtb969T2-l0)
- [Ramblin' & AImblin' (AI Archive Explorations)](https://www.youtube.com/playlist?list=PLBL0frEzrqqQ) ([series page](https://www.just3ws.com/series/ramblin-aimblin/))
- [Studio Workbench (Process Cinema & Systems Forensics)](https://www.youtube.com/playlist?list=PLHsdpV47tSqk) ([series page](https://www.just3ws.com/series/studio-workbench/))
- [The Sound Above (UGtastic Archive Rewatch)](https://www.youtube.com/playlist?list=PLVcmLmfz2uyA) ([series page](https://www.just3ws.com/series/the-sound-above/))
- [The Sound Above: Errata (Forensic Walkthroughs & Demos)](https://www.youtube.com/playlist?list=PLKPAHha6I990)
- [Phalanx Duel (Walkthroughs & Architecture Lab)](https://www.youtube.com/playlist?list=PLHenvAZhJjHo) ([project page](https://www.just3ws.com/phalanx-duel/))
- [Chicago Code Camp -> Code Camp Server (2010-2012 Rails Archaeology)](https://www.youtube.com/playlist?list=PLFRktsUF3P4o) ([source](https://github.com/just3ws/ccs))
- [UGtastic Marginalia (Historical Community Notes)](https://www.youtube.com/playlist?list=PLCun5kLIQkSQ)

## Public archive

I maintain a public archive of technical conversations, community history, and engineering practice.

- [Website and portfolio](https://www.just3ws.com/)
- [Career timeline](https://www.just3ws.com/timeline/)
- [UGtastic Archive Atlas](https://www.just3ws.com/archive-atlas/)
- [Video and transcript archive](https://www.just3ws.com/interviews/)
- [Architecture case studies](https://www.just3ws.com/case-studies/)
- [Panoramic View](https://www.just3ws.com/panoramic-view/)
- [Causal Chain: From 2009 Logs & AOP to OTel WG & Proof Lab](https://www.just3ws.com/2026/12/22/from-runtime-logs-and-aop-to-panoramic-view-labs.html)
- [Panoramic View Labs (Open Spec, Adapters & Live Viewer)](https://panoramicviewlabs.github.io/)

The archive distinguishes source-backed material from AI-assisted synthesis and identifies evidence and uncertainty. Synthetic workflow control runs are not presented as operational performance.

## Connect & Support

- [Résumé](https://www.just3ws.com/resume/)
- [Support & project map](https://www.just3ws.com/support/)
- [GitHub Sponsors](https://github.com/sponsors/just3ws)
- [Patreon & Hallway Track chat](https://www.patreon.com/c/just3ws)
- [GitHub projects](https://github.com/just3ws?tab=repositories)
- [YouTube (`@just3ws-mike`)](https://www.youtube.com/@just3ws-mike)
- [LinkedIn](https://www.linkedin.com/in/just3ws/)
