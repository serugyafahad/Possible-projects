# CircuitBench

**Status:** Future exploration — deferred until Venus Msingi is done.

## Vision

Build a focused electrical and electronic circuit workbench for drawing circuits, running analyses and understanding how component values affect circuit behaviour.

## Intended scope

- Schematic capture with correctly connected components and readable wiring.
- Component library with units, tolerances and configurable parameters.
- DC operating-point analysis and circuit solving.
- AC/frequency response and Bode analysis.
- Transient analysis for RC, RL and RLC circuits.
- Interactive instruments and plots linked to circuit parameters.
- Clear solver assumptions, warnings and validation examples.
- Export of schematics, plots and reports.

## Engineering principles

Use a well-defined circuit representation and solver boundary. Validate results against analytical examples and trusted reference cases. Distinguish idealised models from real component behaviour. A schematic must represent actual electrical connectivity, not merely visual proximity of symbols.

## Relationship to EngineeringLab

CircuitBench is the focused circuit-design and simulation workbench. EngineeringLab is the broader engineering learning and analysis environment. They may share a circuit engine or CircuitBench may become a specialised module, but this must be decided after requirements and architecture are reviewed.

## Exploration roadmap

1. Audit existing CircuitBench/EngineeringLab circuit code and identify reusable verified components.
2. Define the schematic model, connectivity rules and supported analyses.
3. Validate the solver against a reference circuit suite.
4. Build reliable schematic editing and simulation workflows.
5. Add interactive analysis, instruments and exports.
6. Evaluate standalone packaging and integration options.

## Open questions

- Which analyses and component families define the first release?
- What level of SPICE compatibility is required, if any?
- Should it be standalone or integrated with EngineeringLab?
- Which reference circuits will form the acceptance test suite?