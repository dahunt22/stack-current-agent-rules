# Godot 4 (GDScript) rules (free)

Rules for AI coding agents working in this project. Verified against Godot 4.7.2-stable (applies to Godot 4.4+).

1. **Static typing everywhere — and never use `:=` on a Variant.** Annotate every member, parameter, return type (`-> void`), loop variable, and typed collection (`Array[Enemy]`, `Dictionary[String, int]`). Never write `:=` on Variant-returning calls like `dict["k"]` or `JSON.parse_string()`; under strict warnings, `inference_on_variant` is a hard error.

2. **Never combine `@onready` and `@export` on the same variable.** It errors by default. Also use `float(a) / b` instead of `int / int` (`integer_division` warning), and remember JSON numbers always parse as `float`.

3. **Call down, signal up — never `get_parent().something()`.** Parents call methods on children; children emit typed past-tense signals (`died`, `health_changed`). Keep scenes runnable standalone (F6), use `%UniqueName` inside a scene, and inject cross-scene dependencies via `@export` or before `add_child()`.

4. **Defer physics state changes inside physics callbacks.** Inside `body_entered` or `area_entered`, use `set_deferred("monitoring", false)` or `call_deferred()` instead of changing physics state directly, or Godot throws "Can't change this state while flushing queries."

5. **Use `CharacterBody2D` + `move_and_slide()` (no arguments) and `get_gravity()`.** Set `velocity` without multiplying it by `delta` before `move_and_slide()` (which already applies `delta`), and accelerate with `get_gravity() * delta` so `Area2D` gravity overrides work.

6. **Duplicate shared `.tres` Resources before mutating per instance.** Every enemy or item that loads a `.tres` shares the same object reference. Call `stats = stats.duplicate()` before changing instance stats, or keep runtime state on the node and the Resource read-only.

7. **Save to `user://` with JSON or `ConfigFile` — never load untrusted `.tres` saves.** `res://` is read-only in exported builds, and `.tres` files can embed executable scripts. Use `JSON.stringify()` + `FileAccess` (write to a temp file and `DirAccess.rename_absolute()`) for save data and `ConfigFile` for settings.

8. **Don't rely on `godot --check-only -s` if your project uses autoloads.** `--check-only` skips autoloads and reports false "Identifier not found" errors. Use a headless test scene (like a headless check scene) to compile every script with autoloads loaded, and smoke-test exports with `--headless --quit-after 120`.
