# Changelog

All notable changes to this project are documented in this file. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project follows
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.3.post1] - 2026-12-30

### Fixed

- The MCP Registry name is `io.github.FabianIMV/voice-coach-mcp` again. The registry matches the
  GitHub account name including its capitals, and the account went back to `FabianIMV` after
  0.1.2, so 0.1.3 reached PyPI but not the registry. The server itself is the same as 0.1.3.
- The release workflow checks that name before publishing anything.

## [0.1.3] - 2026-12-17

### Added

- Guided practice in the skill (`references/guided-practice.md`): when the voice-coach tools
  are not available, it still runs a session with warm-ups, exercises and feedback built on what
  the user hears and reports, without inventing measurements. The skill text describes the
  measuring tools as optional tools of the session, so the directory version doesn't read as
  asking for an undeclared server.

### Changed

- The MCP Registry name is now `io.github.fabianimv/voice-coach-mcp`, in lowercase. The registry
  only lets this repository publish under `io.github.fabianimv/*`, so 0.1.2 could not be
  published under `io.github.FabianIMV/voice-coach-mcp`, whose entry stays at 0.1.1.
- The release workflow accepts a PyPI post-release tag such as `v0.1.3.post1`: the manifests keep
  the base version and only the PyPI package uses the full one.

## [0.1.2] - 2026-12-11

### Added

- Python 3.13 support, and Windows declared as a supported platform. CI runs the tests on
  Linux, macOS and Windows with Python 3.12 and 3.13.
- `.github/repo-metadata.json` and a workflow that applies its description and topics to the
  GitHub repository, using a fine-grained token in the `REPO_ADMIN_TOKEN` secret.
- README: PyPI version badge and mcprush badge.
- `directory-plugin/`: a skill-only plugin for the Claude plugin directory, which accepts local
  MCP servers and non-text files only from Verified organizations. CI checks that its skill
  matches `skills/voice-coach`. It has no README and no install, command or address text, which
  the directory's automated review refuses.

### Changed

- The release workflow attaches its files to a release published from the GitHub web UI instead
  of failing because that release already exists.
- The Claude Code plugin starts the server with `uv run --locked`, pinned by `uv.lock` (a PyPI
  version alone is not accepted by the Claude plugin directory).
- The plugin passes the pronunciation backend and the optional Azure key and region from its
  `userConfig` (the key is stored as a secret) instead of reading them from the shell
  environment, and installs the `azure` extra so that backend works from the plugin.

## [0.1.1] - 2026-10-23

### Changed

- The Claude Code plugin and the MCPB extension start the server with `uv run --frozen`, so the
  dependencies always come from `uv.lock` (required by the Claude plugin directory).
- Dropped the CPU-only PyTorch index from `pyproject.toml`: every dependency now comes from PyPI.
- README: privacy and network access section; absolute links and image so it renders on PyPI.

### Added

- README screenshots of a real speaking session and a singing session in Claude Code.
- `glama.json` so the maintainer can claim the server on Glama.

## [0.1.0] - 2026-10-23

### Added

- `record_audio`: microphone recording to 16 kHz mono WAV with macOS microphone-permission detection.
- `analyze_pitch`: pitch accuracy against equal temperament, a key or a MIDI reference melody
  (octave shift, start offset, relative tempo, missed/extra/wrong notes, late/early onsets,
  stability and vibrato).
- `transcribe`: local transcription with faster-whisper and word-level timestamps.
- `speech_metrics`: pace, energy-based long pauses, filler words (English and Spanish lists),
  pitch monotony and volume variation.
- `assess_pronunciation`: phoneme-level English pronunciation assessment with a local wav2vec2
  phoneme model, with an optional Azure Pronunciation Assessment backend.
- `read_progress` and `log_progress`: a local markdown progress log.
- MCP prompts `singing_session`, `pronunciation_session` and `speaking_session`.
- `voice-coach` skill with session structure, feedback rules and per-mode references.
- Distribution as a PyPI package, a Claude Code plugin marketplace, a Claude Desktop extension
  (`.mcpb`) and an MCP Registry entry.

[Unreleased]: https://github.com/FabianIMV/voice-coach-mcp/compare/v0.1.3.post1...HEAD
[0.1.3.post1]: https://github.com/FabianIMV/voice-coach-mcp/compare/v0.1.3...v0.1.3.post1
[0.1.3]: https://github.com/FabianIMV/voice-coach-mcp/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/FabianIMV/voice-coach-mcp/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/FabianIMV/voice-coach-mcp/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/FabianIMV/voice-coach-mcp/releases/tag/v0.1.0
