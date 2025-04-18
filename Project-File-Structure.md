This project follows Domain-Driven Design (DDD) principles and adopts a clean onion architecture.
The core dependency rule: a layer can only depend on its own tools or layers closer to the core (farther from input/output).

## Layers Overview

1. `shared`

   - Contains utilities and reusable components accessible to all other modules.
   - Submodules:
     - `extensions`: Enhances functionality of third-party or built-in libraries (e.g., custom decorators, patches).

1. `domain`

   - The heart of the application. Contains business logic, entities, and domain rules.
   - Highest abstraction layer – no dependencies on outer layers.

1. `application`

   - Orchestrates use cases (e.g., user registration, data processing).
   - Translates domain logic into actionable workflows.

1. `infrastructure`

   - Implements interfaces defined in the `domain` layer.
   - Handles external integrations: databases, APIs, file systems, etc.

1. `presentation`

   - Entry points for user interaction.
   - Submodules:

     - `cli`: Command-line interface for terminal-based interactions.
     - `web`: Django/flask/fastapi REST API application.
     - `bot`: Interaction with telegram bot API.

## Key Architecture Rules

- **Dependency Flow**: Inner layers (e.g., `domain`) must never depend on outer layers (e.g., `presentation`).
- **Testability**: Business logic in `domain` is framework-agnostic for easy unit testing.
- **Extensibility**: Add new features (e.g., a REST API) by extending the `presentation` layer without modifying core logic.

## Example Workflow

A CLI command (`presentation.cli`) → triggers a use case (`application`) → leverages domain logic (`domain`) → persists data via a database adapter (`infrastructure`).
