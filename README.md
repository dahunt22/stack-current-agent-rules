# 16 Free Coding-Agent Rules: Next.js 16 + Supabase and Godot 4

16 verified coding-agent rules that stop AI coding assistants from generating outdated Next.js 16 + Supabase and Godot 4 code.

Coding agents still write Next.js 14 and Godot 3 by default. They reach for `middleware.ts` instead of `proxy.ts`, call `getSession()` on the server, skip React `Suspense` boundaries, or emit Godot 3 signals and untyped GDScript that won't parse in Godot 4. These rules fix the most common mistakes.

- **Next.js 16 + Supabase:** Verified against Next.js 16.4.6, `@supabase/ssr` 0.12.7, and Supabase CLI v3.
- **Godot 4 (GDScript):** Verified against Godot 4.7.2-stable (applies to Godot 4.4+).

## Quick start

Pick the folder for your stack: [`nextjs-supabase/`](nextjs-supabase/) or [`godot4/`](godot4/).

### Cursor (`.cursor/rules/`)

Copy the `.mdc` file into `.cursor/rules/` at your project root (for Godot, the folder with `project.godot`):

```bash
# Next.js 16 + Supabase
mkdir -p .cursor/rules && cp path/to/nextjs-supabase/.cursor/rules/nextjs-16-supabase-free.mdc .cursor/rules/

# Godot 4
mkdir -p .cursor/rules && cp path/to/godot4/.cursor/rules/godot-4-gdscript-free.mdc .cursor/rules/
```

The rules load automatically when the agent works on matching files (see the `globs` in each file's frontmatter).

### Claude Code (`CLAUDE.md`) or `AGENTS.md`

Append the matching `AGENTS.md` from this repo to your project's `CLAUDE.md` or `AGENTS.md`:

```bash
# Next.js 16 + Supabase
cat path/to/nextjs-supabase/AGENTS.md >> CLAUDE.md    # or >> AGENTS.md

# Godot 4
cat path/to/godot4/AGENTS.md >> AGENTS.md             # or >> CLAUDE.md
```

Or just open the file and paste its contents in. Then start a new agent session so the rules load.

## The 16 rules

### Next.js 16 + Supabase (8 rules)

| # | Rule |
|---|---|
| 1 | Use `proxy.ts`, not `middleware.ts` — and check your `src/` folder. |
| 2 | Verify identity with `getClaims()`, never `getSession()` on the server. |
| 3 | Call `getClaims()` immediately after `createServerClient` in `proxy.ts`, and copy cache headers. |
| 4 | Put every cookie and params reader inside `Suspense`. |
| 5 | Never put a user-scoped Supabase query inside `"use cache"`. |
| 6 | Lock down every table in the same migration that creates it. |
| 7 | Use `sb_publishable_...` and `sb_secret_...` keys with `import "server-only"`. |
| 8 | Pass `--remote --yes` for Supabase CLI v3 migrations in CI. |

Full text: [`nextjs-supabase/AGENTS.md`](nextjs-supabase/AGENTS.md)

### Godot 4 (GDScript) (8 rules)

| # | Rule |
|---|---|
| 1 | Static typing everywhere — and never use `:=` on a Variant. |
| 2 | Never combine `@onready` and `@export` on the same variable. |
| 3 | Call down, signal up — never `get_parent().something()`. |
| 4 | Defer physics state changes inside physics callbacks. |
| 5 | Use `CharacterBody2D` + `move_and_slide()` (no arguments) and `get_gravity()`. |
| 6 | Duplicate shared `.tres` Resources before mutating per instance. |
| 7 | Save to `user://` with JSON or `ConfigFile` — never load untrusted `.tres` saves. |
| 8 | Don't rely on `godot --check-only -s` if your project uses autoloads. |

Full text: [`godot4/AGENTS.md`](godot4/AGENTS.md)

## More from Stack Current

These 16 rules come from [Stack Current](https://stackcurrent.beehiiv.com), a free weekly newsletter on AI coding tools. If you want the complete sets, the full packs add more rules, scoped Cursor files, `CLAUDE.md` / `AGENTS.md` / Copilot instructions, and tested starter projects:

- [Next.js 16 + Supabase Rules Pack ($12)](https://buy.polar.sh/polar_cl_6xQbP09QDOEnEUwkDEvXRAeAGl9tLQD9zmnEc2StWu6)
- [Godot 4 Rules Pack ($12)](https://buy.polar.sh/polar_cl_kVP9vR0gi2LeBvuWhBdiBCqi92XSU3qXXKqWf2AQPmT)
- [Launch Bundle: both packs ($19)](https://buy.polar.sh/polar_cl_Z9lS1i99P1e7gcsG9POLPIkanpKCzENX8IaUx3IRje8)

## License

[MIT](LICENSE) © 2026 Jay Hunter / Stack Current
