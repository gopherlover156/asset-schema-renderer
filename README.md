# asset-schema-renderer

A framework for managing structured data definitions, visual assets, and dependency graphs.

This repository provides the foundation for a system that links structured data schemas with visual assets (SVG) and defines the relationships between project components through dependency graphs. It aims to provide a unified way to define, manage, and render complex data structures and associated graphical elements.

## Features

*   **Structured Data Management:** Defines schemas using Protocol Buffers (`.proto`) and XML definitions to manage data structures.
*   **Asset Definition:** Supports the management of visual assets, specifically Scalable Vector Graphics (SVG), ensuring assets are linked directly to their definitions.
*   **Dependency Graphing:** Provides tools and annotations to define and track dependencies between project files and assets.
*   **Configuration and Manifests:** Utilizes property lists (`.plist`) and various XML formats to handle configuration and manifest data.
*   **Backend Logic:** Includes Kotlin-based modules for managing dependencies, system interaction, and dependency injection.

## Setup

This project requires a development environment capable of handling Protocol Buffers and Kotlin compilation.

1.  **Prerequisites:**
    *   Java Development Kit (JDK)
    *   Kotlin Compiler
    *   Build tools (e.g., Gradle or Maven)

2.  **Building and Compilation:**
    The core logic and schema definitions are handled via Kotlin modules (`.kt`). Dependencies should be resolved using the included dependency graph annotations.

3.  **Asset Integration:**
    Visual assets (SVGs) and configuration files (XML, PLIST) are used to define and enrich the data structures specified in the schema files.

## Usage

The framework is designed to be used by defining data models and linking them to visual components.

1.  **Define Schema:** Start by defining the core data structures using the Protocol Buffer definitions (e.g., `greeter.proto`, `commit_hydrated_manifests.proto`).
2.  **Define Assets:** Create and link visual assets (e.g., `svg`, `svg_icon.svg`) to schema elements using appropriate configuration files.
3.  **Map Dependencies:** Utilize the `dependency_graph_annotations.kt` and project XML files to map out the relationships between data definitions and assets, allowing for structured rendering and dependency resolution.
4.  **Implement Logic:** Use the Kotlin modules (`guice_module.kt`, `metro_interop.kt`) to implement the runtime logic for loading, resolving, and rendering these structured assets.