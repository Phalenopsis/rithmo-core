# Rithmomachie — Core

`rithmo-core` is the orchestration layer of the Rithmomachia project.

While **rithmo-engine** computes the game rules, the core manages the complete lifecycle of a game by applying those rules to immutable game states.

It is **UI-agnostic**, **framework-independent**, and follows a Clean Architecture approach.

---

# ⚙️ rithmo-core

The core is responsible for:

* Turn sequencing and multi-phase flow
* Player decision processing
* Game state evolution
* Capture resolution
* Victory resolution
* Coordination between repositories and the rule engine

Unlike the engine, the core is **stateful** and represents the orchestration layer of a complete game.

### Key characteristics

* Immutable game states
* Deterministic orchestration
* Built on top of **rithmo-engine**
* Framework-independent
* Designed for multiplayer, AI and UI integration

---

# 🧠 Architecture Overview

```text
UI (DTOs) ↔ GameFacade ↔ Core (Domain) ↔ Engine (Rules)
```

The project is intentionally split into independent modules.

## rithmo-engine

Computes:

* legal moves
* captures
* victory opportunities
* mathematical progressions

The engine never mutates the game state.

## rithmo-core

Responsible for:

* game lifecycle
* turn progression
* move application
* capture application
* victory resolution
* interaction with repositories

The core delegates every rule computation to the engine.

---

# ⚙️ Key Components

## GameFacade

Main entry point.

Acts as the boundary between external applications and the domain model.

Responsibilities include:

* converting internal options into DTOs
* repository interactions
* configuring the game according to selected variants

---

## TurnProcessor

Central orchestrator.

A pure transformation from one immutable `TurnState` to the next.

Responsibilities:

* enforcing turn phases
* applying player actions
* automatically progressing through hidden phases

---

## TurnState & TurnPhase

### TurnPhase

Represents the current step of a turn.

Examples include:

* `PRE_CAPTURE`
* `MOVE`
* `POST_CAPTURE`
* `VICTORY`

### TurnState

Immutable snapshot containing:

* current `GameState`
* current player
* available legal options

---

## ActionApplier

Bridge responsible for applying validated actions to immutable game states.

Current implementations include:

* `MoveApplier`
* `CaptureApplier`

---

# 🧩 Type Safety

The project makes extensive use of Java 21 sealed hierarchies to guarantee exhaustive handling.

## TurnOption

Represents legal choices exposed to the player.

Examples:

* `MoveOption`
* `SkipPreCaptureOption`

## TurnAction

Represents the player's actual decision.

Examples:

* `MoveAction`
* `PreCaptureAction`

This design allows exhaustive pattern matching and compile-time safety.

---

# 🧠 Design Principles

## Engine = Pure Query

The engine answers:

> What is legal?

It computes:

* movements
* captures
* victories

It never:

* mutates state
* manages turns
* knows the game flow

---

## Core = Orchestration

The core answers:

> What happens next?

It applies:

* moves
* captures
* victories
* turn progression

It never reimplements the engine's algorithms.

---

## Persistence = SPI

The core defines repository interfaces only.

Implementations belong to infrastructure modules such as:

* SQL
* Redis
* In-memory repositories
* Custom persistence layers

---

# 🚧 Project Status

Current features include:

* ✅ Complete turn orchestration
* ✅ Immutable game state management
* ✅ Movement execution
* ✅ Capture resolution
* ✅ Victory handling
* ✅ Engine integration
* ✅ Repository abstraction

Future work focuses on API stabilization and additional gameplay variants.

---

# 🛠️ Development

Development documentation has been moved to dedicated documents.

See:

* [doc/contributing.md](doc/contributing.md)
* [doc/release.md](doc/release.md)

---

# 🚀 Continuous Integration

GitHub Actions automatically validates:

* every pull request targeting `main`
* every push to `main`

The CI pipeline performs:

* project compilation
* `mvn verify`
* `spotless:check`

---

# 🚀 Continuous Delivery

Official releases are triggered by pushing a version tag (`vX.Y.Z`).

Before publishing, the release pipeline verifies:

* version consistency
* `CHANGELOG.md`
* project build
* tests
* formatting

Successful releases are automatically published to GitHub Packages.

See [doc/release.md](doc/release.md) for the complete release process.

---

# 🧹 Code Formatting

This project uses Spotless together with Google Java Format.

Format the project:

```bash
mvn spotless:apply
```

Validate formatting:

```bash
mvn spotless:check
```

Intentional formatting in tests may be preserved using:

```java
// spotless:off
...
// spotless:on
```

---

# 🚀 Getting Started

Instantiate a `GameFacade` using repository implementations:

```java
GameFacade facade = new GameFacade(gameRepository, optionRepository);

GameStatusDTO status = facade.startGame(options, board);
```

---

# 📜 Changelog

See [CHANGELOG.md](CHANGELOG.md).

---

# 🎯 Project Goals

The purpose of this project is to provide a reusable orchestration layer for Rithmomachia while keeping a strict separation between game rules and game lifecycle.

The project aims to:

* provide a reusable backend
* expose a clean public API
* remain deterministic and fully testable
* simplify integration with UI, AI and network layers

---

# 📄 License

See the project license for usage terms.
