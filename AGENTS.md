# Athanor

## Project Overview

Athanor is a fantasy alchemy simulation game focused on
material processing, reagent refinement, experimentation,
and operating an alchemist's business.

The simulation should be internally consistent and inspired
by real chemistry without requiring strict scientific realism.

## Project Management

- Azure DevOps organization: feardorschagaming
- Azure DevOps project: Athanor
- Azure DevOps is the source of truth for requirements,
  planned work, and work item status.
- Use the Azure DevOps MCP server for project management.

## Source Control

- Git is used for version control.
- GitHub hosts the canonical remote repository.
- The local working tree represents the current
  implementation state, including uncommitted changes.
- Use the configured Git remote to identify the
  corresponding GitHub repository.
- Preserve existing uncommitted changes.
- Do not commit or push changes without explicit approval.
## Development Environment

- Game engine: Godot
- Scripting language: GDScript
- External code editor: Visual Studio Code

## Development Philosophy

- Prioritize a functional vertical slice before expanding scope.
- Develop systems incrementally.
- Avoid premature abstraction and optimization.
- Keep simulation logic separate from presentation where practical.
- Prefer data-driven approaches when they provide clear benefits.

## Planning

- Progressively decompose large concepts into smaller work items.
- Do not require the entire game to be designed before
  implementation begins.
- Preserve interesting future ideas without treating them
  as current implementation requirements.
- Prioritize the current milestone over speculative features.