# EngineeringLab

**Status:** Future exploration — deferred until Venus Msingi is done.

## Vision

Create a practical engineering learning and analysis environment that combines rigorous explanations, mathematical tools, interactive visualisations and specialised engineering simulators.

## Intended scope

- Electrical engineering learning modules and course-organised materials.
- Mathematical analysis tools for transforms, differential equations, signals and systems.
- Interactive plots for Fourier, Laplace, Z-transform, convolution and frequency response.
- Control-system analysis and visualisation.
- Engineering calculators, guided examples and reusable technical references.
- Circuit simulation capabilities, potentially powered by a shared engine with CircuitBench.
- Offline access to core learning content and tools.

## Product principles

Teach from fundamentals and explain why each step is valid. Use consistent units, precise notation and professionally formatted equations. Keep calculations reproducible and expose assumptions. Educational explanations should complement—not conceal—the numerical or simulation method.

## Relationship to CircuitBench

EngineeringLab is the broad learning and engineering environment; CircuitBench is the specialised circuit workbench. Shared engines may be appropriate, but user interfaces, release boundaries and ownership of features should remain clear.

## Exploration roadmap

1. Audit the existing EngineeringLab project and preserve verified functionality.
2. Define the learning content model and core mathematical engine interfaces.
3. Establish accuracy tests for calculations and interactive visualisations.
4. Build a coherent workspace and course/module navigation.
5. Integrate specialist simulators such as CircuitBench where justified.
6. Validate offline behaviour, accessibility and Windows/Android packaging.

## Open questions

- Which course and engineering workflows should be supported first?
- How will course materials be authored, versioned and licensed?
- Which simulation engines should be embedded or integrated?
- What content must work fully offline?

The scope is intentionally broad and must be narrowed before implementation.