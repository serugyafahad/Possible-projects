# Dataviz

**Status:** Future exploration — deferred until Venus Msingi is done.

## Vision

Build a statistics-first data visualisation toolkit that helps learners, analysts and technical users explore data, understand statistical distributions and communicate results accurately.

## Intended scope

- Foundational charts: bar, line, scatter, pie, histogram and frequency polygon.
- Statistical visualisations: box plots, ogives, stem-and-leaf displays, grouped-frequency charts and distribution comparisons.
- Grouped-data support including class limits and boundaries, class width, frequency, cumulative frequency and frequency density.
- Data validation, sensible axis scaling, labels, legends, titles and export.
- Useful hover details and interactive exploration without sacrificing statistical correctness.

## Quality principles

Correctness comes before decoration. Discrete and continuous data must be treated appropriately; class boundaries and class limits must not be confused; automatic binning and axis ranges must be explainable; empty or invalid datasets must produce helpful feedback.

## Non-goals for the first exploration

Do not assume this must become a general-purpose business intelligence platform or a replacement for every scientific plotting library. Define a focused first audience and workflow before choosing scope.

## Exploration roadmap

1. Review the existing Dataviz repository and preserve working features.
2. Define supported data types, statistical conventions and chart requirements.
3. Design a consistent plotting/data model and validation layer.
4. Establish a reliable chart catalogue and automated statistical tests.
5. Refine interaction, accessibility and export workflows.
6. Evaluate desktop, web and packaging options based on actual user needs.

## Open questions

- Which audiences and curricula should be supported first?
- Which statistical conventions and textbook definitions should be configurable?
- Should the first product be a desktop application, web application or reusable library?
- What export formats and offline workflows are essential?

No technology stack or release commitment has been approved.