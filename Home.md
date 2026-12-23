# MCplugin_CommandHelper_quadaFork

An AI-assisted fork of [EngineHub/CommandHelper](https://github.com/EngineHub/CommandHelper), forked from master `e026498c`.
These pages list only the differences from upstream.
For everything else, see the upstream docs (`README.upstream.md` in the repository).

This is an unofficial fork and is not affiliated with EngineHub.
Changes were written with an AI coding tool (Claude Code) and checked by the maintainer on a test server.
Please make sure a problem is not caused by this fork before reporting it upstream.

## Server

- Built for Paper 26.4 (Java 25).
- The version is `3.3.5.7`, and `api-version` is `26.4`.
- Extensions must be built against this fork.
  Our [CHFeatures](https://github.com/kwangsoo-assemble/CHextension_CHFeatures) and [CHPaper](https://github.com/kwangsoo-assemble/CHextension_CHPaper_quadaFork) have builds for it.

## Pages

- [Text](Text): functions and events take and return MiniMessage strings, with QuadaAdvancedText tags and the legacy option.
- [Item Arrays](Item-Arrays): vanilla component keys, the old keys removed in 3.3.5.4 and 3.3.5.5, and the keys that stay.
- [Entities and Registry Values](Entities-and-Registry-Values): entity specs, vanilla entity type names and namespaced registry keys.
- [Functions and Events](Functions-and-Events): new functions, new event data and prefilters, and new events.
- [History](History): which version changed what.

The short overview lives in the [README](https://github.com/kwangsoo-assemble/MCplugin_CommandHelper_quadaFork#readme).
