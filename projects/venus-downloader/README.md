# VenusDownloader

**Status:** Future exploration — deferred until Venus Msingi is done.

## Vision

Develop a dependable media downloading and conversion application with clear diagnostics, resilient job handling and a consistent user experience.

## Intended scope

- Supported-source discovery and metadata retrieval.
- Download queue, progress, pause/resume where the source and downloader support it, and retry/recovery.
- Audio/video format conversion and media inspection.
- Download history, settings and configurable storage locations.
- Accurate error reporting for source restrictions, network failures, dependencies and unavailable media.
- Search and feed experiences only where supported by legitimate, reliable data sources.
- Windows desktop first, with web and Android feasibility assessed separately.

## Product principles

Reliability is more important than a large list of nominally supported sites. Never promise that every website can be downloaded. Respect source terms, copyright, privacy and applicable law. Explain failures rather than silently showing stale results or claiming a successful download.

## Exploration roadmap

1. Audit the existing Venus/VenusDownloader code and document its actual working state.
2. Establish a testable download-job lifecycle and diagnostic model.
3. Validate source compatibility, metadata handling and recovery behaviour.
4. Stabilise conversion, history, settings and storage management.
5. Build regression tests around previously observed failures.
6. Evaluate platform packaging and update delivery.

## Open questions

- Which sources and use cases are in scope and permitted?
- Which behaviours can be guaranteed by the engine versus dependent on a source?
- What are the minimum supported operating systems and hardware?
- What update, privacy and telemetry policies should apply?

The folder is a concept record, not a statement that the application is currently maintained or release-ready.