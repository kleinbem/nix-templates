# Architecture

High-level flake template layout for `nix-templates`.

## System Overview

```mermaid
flowchart LR
  Default["default/ (flake-parts + treefmt + pre-commit)"] --> Flake["flake.nix (templates.default)"]
  Module["module/ (Standalone NixOS / Home-Manager module)"] --> Flake
  Flake --> Init["nix flake init -t github:kleinbem/nix-templates#<name>"]
```

## Layout & Key Entry Points

| Path | Role | Key Entry Points |
|---|---|---|
| `flake.nix` | Exposes the `templates` attrset (`default`, `module`). | `flake.nix` |
| `default/` | Minimal `flake-parts` project template with formatting and pre-commit hooks. | `default/` |
| `module/` | Standalone NixOS / Home-Manager module flake template. | `module/` |

## Invariants

1. **One directory per template:** Each template has its own top-level directory and a matching entry in `flake.nix`, `README.md`, and `AGENTS.md`.
