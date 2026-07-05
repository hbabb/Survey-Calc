# SurveyCalc

<!-- TODO: Add project logo when ready.
Example:
![SurveyCalc Logo](docs/assets/surveycalc-logo.png)
-->

<!-- TODO: Add project badges when ready.
Examples:
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen)](https://example.com/build)
[![License](https://img.shields.io/badge/license-TODO-blue)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.x-blue)](https://www.python.org/)
-->

<!-- TODO: Add important project links when ready.
Examples:
[Live Demo](https://example.com) |
[Documentation](https://example.com/docs) |
[API Reference](https://example.com/api) |
[Issue Tracker](https://example.com/issues)
-->

SurveyCalc is a land-survey calculation application built around a clear separation between the user interface, API layer, and calculation core.

The goal of this project is to keep survey-related calculations readable, testable, and reviewable while still providing a modern frontend and API-driven architecture.

## Table of Contents

- [About](#about)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Quick Start](#quick-start)
- [Repository Structure](#repository-structure)
- [Architecture Overview](#architecture-overview)
- [Development Commands](#development-commands)
- [Testing](#testing)
- [API Types](#api-types)
- [Example API Endpoints](#example-api-endpoints)
- [Project Status](#project-status)
- [Contributing](#contributing)
- [Version Control](#version-control)
- [License](#license)

## About

SurveyCalc is designed for survey calculation workflows where the calculation logic should remain isolated from the frontend and API framework.

The project is structured around three main parts:

- Frontend: browser-based user interface
- Backend/API: FastAPI layer that receives requests and returns structured responses
- Core: pure Python calculation package containing the domain logic

This separation makes it easier to test the calculations independently, expose them through an API, and eventually replace or refactor the API layer without rewriting the core calculation logic.

<!-- TODO: Add a project screenshot when the frontend has a stable screen.
Example:
![SurveyCalc calculation screen](docs/assets/screenshots/calculation-screen.png)
-->

<!-- TODO: Add a demo GIF when the workflow is stable.
Example:
![SurveyCalc demo](docs/assets/demo/surveycalc-demo.gif)
-->

## Features

- Pure Python calculation core
- FastAPI backend for exposing calculation operations
- Pydantic models for request and response validation
- Svelte frontend built with TypeScript
- Generated TypeScript API types from the FastAPI OpenAPI schema
- Centralized project commands through mise
- Automated checks, tests, and builds
- Survey calculation forms
- Reusable calculation modules
- Validation for survey-specific inputs
- Clear calculation output formatting
- Developer documentation for formulas and assumptions
- Example calculation requests and responses

<!-- TODO: Add links to feature documentation when available.
Examples:
- [Calculation Modules](docs/calculations.md)
- [Formula Assumptions](docs/formula-assumptions.md)
- [API Usage](docs/api-usage.md)
-->

## Tech Stack

### Frontend

- Svelte
- Vite+
- TypeScript

<!-- TODO: Add frontend documentation link when ready.
Example:
See [Frontend README](frontend/README.md).
-->

### Backend / API

- FastAPI
- Pydantic

<!-- TODO: Add backend documentation link when ready.
Example:
See [Backend README](backend/README.md).
-->

### Core

- Python package: `surveycalc_core`
- Pure calculation and domain logic

<!-- TODO: Add core package documentation link when ready.
Example:
See [Core README](core/README.md).
-->

### Python Tooling

- uv
- Ruff
- Pyright
- pytest
- Hypothesis

### Frontend Tooling

- Vite+ commands
- Generated TypeScript API types from FastAPI OpenAPI

### Environment / Tasking

- mise
- mise tasks for project commands

### Version Control

- Jujutsu
- Git remote

## Quick Start

### Prerequisites

Install the project tooling required by the repository:

- mise
- uv
- Python
- Node runtime managed through mise
- Vite+ frontend tooling

<!-- TODO: Add official install links when documentation is finalized.
Examples:
- [mise installation guide](https://example.com/mise-install)
- [uv installation guide](https://example.com/uv-install)
- [Vite+ documentation](https://example.com/vite-plus-docs)
-->

### Clone the Repository

```bash
git clone <TODO: repository-url>
cd surveycalc
```

<!-- TODO: Replace the clone command with the real repository URL.
Example:
git clone https://github.com/username/surveycalc.git
-->

### Install Tooling

```bash
mise install
```

### Run the Development Environment

```bash
mise run dev
```

### Run Checks

```bash
mise run check
```

### Run Tests

```bash
mise run test
```

### Build the Project

```bash
mise run build
```

## Repository Structure

```text
surveycalc/
  frontend/
    # Svelte + TypeScript frontend

  backend/
    # FastAPI application layer
    # Translates frontend/API requests into core calculation calls

  core/
    # surveycalc_core Python package
    # Pure calculation and domain logic

  docs/
    # Project notes, formulas, assumptions, and developer documentation

  mise.toml
    # Project tasks and tool configuration

  jj/
    # Jujutsu-related project metadata or notes
```

<!-- TODO: Add links to important directories when they have their own README files.
Examples:
- [Frontend](frontend/)
- [Backend](backend/)
- [Core](core/)
- [Docs](docs/)
-->

## Architecture Overview

SurveyCalc follows a layered architecture:

```text
Frontend
   |
   v
Backend / API
   |
   v
Core Calculation Package
```

### Frontend

The frontend provides the user interface for entering survey calculation inputs and displaying results.

It should not own calculation rules. Its job is to collect input, call the API, and present the returned result clearly.

### Backend / API

The backend exposes calculation operations through FastAPI.

It is responsible for:

- Request validation
- Response formatting
- Calling the calculation core
- Exposing OpenAPI metadata
- Supporting generated TypeScript API types

The backend should not contain the main calculation formulas unless they are API-specific transformations.

### Core

The core package contains the calculation logic.

It should be:

- Framework-independent
- Easy to test
- Easy to review
- Written in clear Python
- Independent from frontend and API concerns

The core should not import from the frontend or backend.

<!-- TODO: Add architecture diagram when ready.
Example:
![SurveyCalc architecture diagram](docs/assets/diagrams/architecture.png)
-->

<!-- TODO: Add architecture documentation link when ready.
Example:
See [Architecture Notes](docs/architecture.md).
-->

## Development Commands

The project uses mise tasks as the main command surface.

```bash
mise run dev
```

Starts the development environment.

```bash
mise run check
```

Runs project checks such as formatting, linting, and type checking.

```bash
mise run test
```

Runs the automated test suite.

```bash
mise run build
```

Builds the project for release or deployment.

<!-- TODO: Add full task reference when mise tasks are finalized.
Example:
See [Development Commands](docs/development-commands.md).
-->

## Testing

SurveyCalc uses automated tests to protect the calculation logic and API behavior.

Expected testing layers:

- Unit tests for pure calculation functions
- Property-based tests for calculation invariants
- API tests for request and response behavior
- Frontend checks for TypeScript and build correctness

Python testing tools:

- pytest
- Hypothesis

Quality tools:

- Ruff
- Pyright

Run the test suite with:

```bash
mise run test
```

Run all checks with:

```bash
mise run check
```

<!-- TODO: Add test coverage badge when coverage reporting is configured.
Example:
[![Coverage](https://img.shields.io/badge/coverage-TODO-yellow)](https://example.com/coverage)
-->

<!-- TODO: Add testing documentation link when ready.
Example:
See [Testing Guide](docs/testing.md).
-->

## API Types

The frontend should use generated TypeScript API types from the FastAPI OpenAPI schema.

This keeps the frontend aligned with the backend request and response contracts.

Expected flow:

```text
FastAPI OpenAPI schema
        |
        v
Generated TypeScript API types
        |
        v
Frontend API client usage
```

<!-- TODO: Add the exact type-generation command once finalized.
Example:
mise run generate-api-types
-->

<!-- TODO: Add OpenAPI schema link when available.
Example:
[OpenAPI Schema](http://localhost:8000/openapi.json)
-->

<!-- TODO: Add API documentation link when available.
Example:
[Swagger UI](http://localhost:8000/docs)
-->

## Example API Endpoints

<!-- TODO: Add actual endpoints once the API routes are finalized.
Example:
POST /api/calculations/inverse
POST /api/calculations/traverse
POST /api/calculations/area
-->

Planned example structure:

```text
POST /api/calculations/<calculation-name>
```

Example request:

```json
{
  "input": "TODO"
}
```

Example response:

```json
{
  "result": "TODO"
}
```

<!-- TODO: Replace the placeholder request and response with real examples.
Example:
{
  "point_a": {
    "northing": 1000.0,
    "easting": 5000.0
  },
  "point_b": {
    "northing": 1250.0,
    "easting": 5450.0
  }
}
-->

## Project Status

SurveyCalc is in early active development.

Current focus:

- Establish project structure
- Keep the calculation core isolated
- Prepare the frontend and backend for implementation
- Define clean project commands
- Build reliable tests around calculation behavior

<!-- TODO: Add project board or roadmap link when available.
Examples:
[Roadmap](docs/roadmap.md)
[Project Board](https://example.com/project-board)
-->

## Contributing

This project is currently maintained as a focused development project.

General contribution expectations:

- Keep calculation logic inside the core package
- Keep API translation inside the backend
- Keep UI behavior inside the frontend
- Add or update tests when changing calculation behavior
- Run checks before committing
- Keep documentation updated when formulas, assumptions, or workflows change

Before submitting changes, run:

```bash
mise run check
mise run test
```

<!-- TODO: Add contribution guide when ready.
Example:
See [Contributing Guide](CONTRIBUTING.md).
-->

<!-- TODO: Add code of conduct if this becomes a public/open contribution project.
Example:
See [Code of Conduct](CODE_OF_CONDUCT.md).
-->

## Version Control

This project uses Jujutsu with a Git remote.

Expected commit focus:

- Small, clear changes
- Tests included with calculation changes
- Documentation updated when behavior changes
- No generated noise unless intentionally required

<!-- TODO: Add version-control workflow notes when finalized.
Example:
See [Version Control Workflow](docs/version-control.md).
-->

## License

<!-- TODO: Add license details once the project license is selected.
Examples:
This project is licensed under the MIT License. See [LICENSE](LICENSE).
This project is proprietary software. All rights reserved.
-->

License information has not been finalized yet.