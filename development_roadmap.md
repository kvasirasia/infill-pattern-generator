# Comprehensive Development Roadmap for Decorative Infill Pattern Generator

This roadmap outlines the technical architecture, implementation phases, and integration strategy for an open-source decorative infill pattern generation system, designed for CNC/laser applications and integration with Image2Crafts.

## 1. System Architecture: The Modular Pattern Pipeline

The proposed system, tentatively named **InfillCraft**, will follow a modular pipeline architecture to ensure flexibility, extensibility, and separation of concerns.

| Module | Responsibility | Key Technology/Library |
| :--- | :--- | :--- |
| **1. Input Processor** | Ingests and normalizes the boundary shape from various formats (SVG, raster image outlines) into a standardized geometric object (a `Shapely` Polygon). | `Shapely`, `svgpathtools`, `scikit-image` |
| **2. Core Pattern Generator** | Generates the raw, unconstrained pattern (lines or polygons) over the bounding box of the input shape. This module is pattern-specific (e.g., `CelticGenerator`, `VoronoiGenerator`). | `Shapely`, `scipy.spatial`, `LindenmayerSystem` |
| **3. Boundary Hatcher (Clipper)** | The core constraint-handling module. It takes the raw pattern and the boundary shape, and performs geometric intersection (clipping) to produce the final, constrained infill. | `Shapely` (specifically `intersection()` and `within()` methods) |
| **4. Output Renderer** | Converts the final clipped geometric objects into a format suitable for CNC/laser applications. | `svgwrite` (for vector output), `matplotlib` (for preview/raster output) |

## 2. Code Structure and Implementation Phases

The project will be structured as a Python package, `infillcraft`, to promote reusability and clean code.

### 2.1. Proposed Code Structure

```
infillcraft/
├── __init__.py
├── core/
│   ├── boundary_processor.py  # Handles input parsing and normalization
│   └── hatcher.py             # Implements the core clipping logic (Shapely-based)
├── generators/
│   ├── base_generator.py      # Abstract base class for all pattern generators
│   ├── celtic_generator.py    # Implements Celtic Knot logic
│   ├── islamic_generator.py   # Implements Islamic Geometric Pattern logic
│   ├── lsystem_generator.py   # Implements L-System/Fractal logic
│   └── voronoi_generator.py   # Implements Voronoi/Mosaic logic
├── renderers/
│   ├── svg_renderer.py        # Generates final SVG output
│   └── preview_renderer.py    # Generates raster preview (PNG/JPEG)
└── cli.py                     # Command-line interface for standalone use
```

### 2.2. Implementation Phases (Agile Iterations)

The development will be broken down into four distinct phases, each resulting in a functional, testable product increment.

| Phase | Goal | Key Tasks | Deliverable |
| :--- | :--- | :--- | :--- |
| **Phase 1: Foundation (MVP)** | Establish the core pipeline and boundary handling with a simple pattern. | 1. Set up project structure and dependencies (`Shapely`, `scipy`). 2. Implement `BoundaryProcessor` (SVG input only). 3. Implement `Hatcher` (clipping logic). 4. Create a simple `LineGenerator` (e.g., parallel lines). 5. Implement `SVGRenderer`. | Functional CLI tool that fills an SVG shape with parallel lines. |
| **Phase 2: Core Pattern Implementation** | Implement the first set of complex, decorative patterns. | 1. Implement `VoronoiGenerator` (using `scipy.spatial`). 2. Implement `LSystemGenerator` (using `LindenmayerSystem`). 3. Refine `Hatcher` to handle both line and polygon clipping. | CLI tool supporting Voronoi and L-System infill patterns. |
| **Phase 3: Advanced Patterns and Refinement** | Implement the more complex, custom-logic patterns and add advanced features. | 1. Implement `IslamicGenerator` (custom geometric construction). 2. Implement `CelticGenerator` (grid-based pathing and offsetting). 3. Add raster input support to `BoundaryProcessor` (`scikit-image` contour finding). 4. Implement pattern parameterization (density, line thickness). | CLI tool supporting all core pattern types and raster input. |
| **Phase 4: Integration and Documentation** | Prepare the system for external use and integration with Image2Crafts. | 1. Finalize comprehensive documentation (API reference, usage guide). 2. Develop the Image2Crafts integration API wrapper (see Section 4). 3. Extensive testing and bug fixing. | Fully documented, production-ready `infillcraft` package and integration guide. |

## 3. Algorithm Selections and Variations

The following table summarizes the selected algorithms and their variations to cover the user's requested patterns.

| Pattern Category | Specific Pattern | Core Algorithm | Variation/Parameterization |
| :--- | :--- | :--- | :--- |
| **Geometric** | Arabic, Moroccan, Islamic | Tiling and Symmetry (Custom) | Star points (4, 6, 8, 10, 12-fold), grid size, line thickness. |
| **Topological** | Gaelic Knots | Grid-Based Pathing (Custom) | Grid density, knot complexity (number of passes), ribbon width. |
| **Procedural** | L-Systems, Fractals | Lindenmayer System | Axiom, production rules, angle, number of iterations. |
| **Tessellation** | Voronoi Mosaics | Voronoi Tesselation (`scipy`) | Seed point distribution (random, grid, weighted), cell color/fill style. |
| **Illusion** | Escher, Depth | Gradient Infill (Conceptual) | Line density/thickness mapped to a scalar field (e.g., distance from center or boundary). |

## 4. Integration Strategy for Image2Crafts

The **InfillCraft** system is designed to be a backend service or library for Image2Crafts. The integration will focus on a clean, simple API call.

### 4.1. Integration API Specification

The primary function for integration will be a single, high-level function:

```python
def generate_infill(
    boundary_data: str,      # SVG path data or file path to boundary image
    pattern_type: str,       # e.g., "voronoi", "celtic", "islamic"
    parameters: dict,        # Pattern-specific parameters (e.g., density, iterations)
    output_format: str = "svg"
) -> str:
    """
    Generates a decorative infill pattern constrained by the provided boundary.
    Returns the final pattern data as a string (e.g., SVG XML).
    """
    # 1. Process Boundary
    boundary_polygon = BoundaryProcessor.process(boundary_data)
    
    # 2. Generate Raw Pattern
    generator = GeneratorFactory.get_generator(pattern_type)
    raw_pattern = generator.generate(boundary_polygon.bounds, parameters)
    
    # 3. Clip Pattern
    clipped_pattern = Hatcher.clip(raw_pattern, boundary_polygon)
    
    # 4. Render Output
    return SVGRenderer.render(clipped_pattern, boundary_polygon)
```

### 4.2. Image2Crafts Workflow

The integration within Image2Crafts will follow these steps:

1.  **User Input:** The user uploads or selects a shape (e.g., a knife handle outline) in Image2Crafts.
2.  **Boundary Extraction:** Image2Crafts extracts the shape's boundary as an SVG path string.
3.  **Parameter Selection:** The user selects a `pattern_type` (e.g., "Celtic Knot") and adjusts `parameters` (e.g., "Grid Density: High").
4.  **API Call:** Image2Crafts calls the `generate_infill` function with the boundary data and parameters.
5.  **Result Display:** The returned SVG XML string is displayed as the infill pattern, ready for final processing (e.g., g-code generation for CNC/laser).

This modular approach ensures that the complex geometric logic is encapsulated within **InfillCraft**, keeping the Image2Crafts codebase clean and focused on its primary function.
