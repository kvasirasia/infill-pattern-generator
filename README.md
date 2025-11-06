# Infill Pattern Generator for CNC/Laser Applications

This repository contains the comprehensive development roadmap and technical analysis for an open-source decorative infill pattern generation system, tentatively named **InfillCraft**.

The goal of this project is to create a Python-based library capable of generating complex decorative patterns (such as Islamic geometric, Celtic knots, Voronoi mosaics, and L-Systems) and clipping them precisely to arbitrary boundary shapes for use in CNC, laser etching, and engraving applications.

## Documentation

The full technical analysis and development roadmap are detailed in the following documents:

1.  **[Technical Analysis and Algorithm Selection](pattern_analysis.md)**: A deep dive into the open-source algorithms selected for each pattern type and the core boundary-constrained filling techniques.
2.  **[Comprehensive Development Roadmap](development_roadmap.md)**: Outlines the system architecture, proposed code structure, agile implementation phases, and the integration strategy for Image2Crafts.

## Core Technologies

The system is designed around the following powerful open-source libraries:

*   **`Shapely`**: For all geometric operations, including boundary processing and pattern clipping.
*   **`SciPy`**: For mathematical foundations, particularly Voronoi diagram generation.
*   **`LindenmayerSystem` (or similar)**: For procedural L-System and fractal pattern generation.
*   **`svgwrite`**: For generating final vector output suitable for CNC/laser applications.

## Integration with Image2Crafts

The architecture is modular, allowing **InfillCraft** to be easily integrated as a backend library for Image2Crafts, providing a powerful new feature for generating custom decorative infills.

## Status

This repository currently holds the planning and documentation phase. Future development will focus on implementing the code as outlined in the roadmap.
