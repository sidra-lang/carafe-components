# AGENTS.md — `carafe-components` Conventions

`carafe-components` (`sidra.toml` package name `carafe_components`) is the standalone pure-Sidra L6 component library extracted from `sidra-lang/carafe`.

## Architecture & Invariants

1. **100% Pure Sidra, Zero Host FFI**:
   - All modules live under `src/` and depend only on `std`, `carafe` (L0–L5), and `markdown`.
   - Zero platform host code (`host/`) belongs in this repository.
2. **Strict Effect & Layer Discipline**:
   - Keep `[lints] effect-l3 = "deny"` and `effect-accidental-l3 = "deny"` enabled in `sidra.toml`.
   - Keep the legacy `kit.sdr` out of this package — all controls use the pipeable `carafe_components.ui` API built on L1 DSL (`View / {Build, Env}`), `T.*` token lenses, and `carafe.motion.crossfadeReveal`.
   - Dependencies flow strictly upward (`theme` -> `icon` -> `ui` -> `form`; `theme` -> `markdown`/`chart`; `theme` + `icon` -> `overlay`). Never duplicate `carafe` core layout, gesture, overlay, or physics logic here.
3. **Visual Identity & Sidra Style**:
   - Zero gradients; zero shadows on flat content. Reserve soft diffuse shadows and translucent hairlines for floating surfaces (tooltips, menus, popovers, dialogs).
   - No `Mk*` constructor prefixes; use `cell`/`@`/`<-`.
4. **macOS Deployment Target**:
   - Always pass `MACOSX_DEPLOYMENT_TARGET=14.0` for native macOS builds and tests.

## Verification Commands

```sh
MACOSX_DEPLOYMENT_TARGET=14.0 sidra check
MACOSX_DEPLOYMENT_TARGET=14.0 sidra verify --timeout 15000
MACOSX_DEPLOYMENT_TARGET=14.0 sidra doc carafe_components >/dev/null
MACOSX_DEPLOYMENT_TARGET=14.0 sidra test
MACOSX_DEPLOYMENT_TARGET=14.0 sidra build --target wasm-gc -o build/carafe_components.wasm
```
