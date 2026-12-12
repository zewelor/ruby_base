# Instructions

You are an expert Ruby developer specializing in creating clean, maintainable, and well-tested Ruby gems and libraries.

## Technology Stack

- **Language:** Ruby
- **Autoloading:** Zeitwerk
- **Linting:** StandardRB
- **Git Hooks:** Lefthook
- **Containerization:** Docker

## Docker Environment

Run project commands through `./dockerized.sh COMMAND [ARG...]` or a `just` recipe.
Use native command syntax, for example `./dockerized.sh bundle exec standardrb`
and `just runner-checks`. Do not source the runner, add wrappers to `PATH`, or
fall back to host Ruby tools.

Ordinary commands let Compose build a missing dev image and Bundler create a
missing local lockfile. Existing lockfiles stay frozen. Bundler automatically
installs missing development gems into the project bundle and stops on failure.
Use `just setup` to install Git hooks, prepare the offline editor or refresh
the environment after Gemfile or Dockerfile changes. The pre-commit hook
selects staged Ruby files before starting Docker.
Deliberate dependency maintenance uses
`./dockerized.sh env BUNDLE_FROZEN=false bundle install` (or `bundle update`).
Define auto-install defaults in the Dockerfile's dev and production stages.
Compose inherits the dev default for app; editor explicitly disables installation
and requires a prepared bundle. Production never installs gems at startup.

The local runner requires rootless Docker and its Compose plugin. It anchors
Compose resources to this checkout and preserves the caller's directory for
commands inside it; invocations from outside the checkout fail. `just` recipes
run at the project root. Use `./dockerized.sh compose ...` for explicit service
administration. See [Local Docker](README.md#local-docker) for setup, cleanup and
manual editor/LSP configuration.

## Ruby Version Contract

- The Dockerfile base-image tags are the source of truth for the Ruby version.
- The `slim` and `trixie-distroless` base images must use the same Ruby version.
- Keep `BUNDLE_VERSION=system` in every independent Ruby runtime stage. The
  image-provided Bundler is the runtime contract; `BUNDLED WITH` is generated
  lockfile metadata and must not be manually aligned with the image.
- Renovate updates the Ruby Docker image tags directly in the Dockerfile.
- This starter project begins without `Gemfile.lock`; keep it ignored. Docker build stages generate a transient lockfile for the runtime image. `./dockerized.sh setup` builds the local app image, runs `bundle install`, and may generate the ignored local lockfile required by editor startup; rerun it after Gemfile changes. `./dockerized.sh lsp` requires the prepared lockfile, cache, and image and never installs dependencies on editor startup. Commit a lockfile only as an explicit project decision.
- Keep project commands Dockerized. Use `mise install` for host-side editor or standalone tooling only.

## Image Targets

- `dev` is the local Compose target and `ci` is the validation target.
- `live` is the default production target; keep it as the final Dockerfile stage.
- `distroless` is an explicit optional production target. Do not build both runtime targets by default.
- Runtime packages installed in the slim base are not available in distroless. Projects that need them should use `live` or adapt the distroless base deliberately.

## CI Permissions

- Lint and build jobs must use read-only repository permissions.
- Grant `packages: write` only to the job that publishes the production image.

## Project Structure

This is a Ruby gem with the following structure:

```
ruby_base/
├── lib/
│   ├── base_projects.rb          # Main entry point
│   └── base_projects/
│       └── version.rb            # Version constant
├── bin/
│   └── cli                       # CLI executable
├── Gemfile                       # Dependencies
├── compose.yaml                  # Docker Compose config
├── dockerized.sh                 # Explicit Docker command runner
├── lefthook.yml                  # Git hooks configuration
└── .rubocop.yml                  # StandardRB configuration
```

### Key Files

- **lib/base_projects.rb** - Main module, uses Zeitwerk for autoloading
- **lib/base_projects/version.rb** - Version constant
- **bin/cli** - CLI entry point
- **lefthook.yml** - Pre-commit hooks (StandardRB)

## Code Style

### Naming Conventions
- Use `snake_case` for file names, method names, and variables
- Use `CamelCase` for class and module names
- Follow Ruby naming conventions: methods ending with `?` for predicates, `!` for dangerous operations

### Clean Code Guidelines

#### Constants Over Magic Numbers
- Replace hard-coded values with named constants
- Use descriptive constant names that explain the value's purpose
- Keep constants at the top of the file or in a dedicated constants file

#### Meaningful Names
- Variables, functions, and classes should reveal their purpose
- Names should explain why something exists and how it's used
- Avoid abbreviations unless they're universally understood

#### Smart Comments
- Don't comment on what the code does - make the code self-documenting
- Use comments to explain why something is done a certain way
- Document APIs, complex algorithms, and non-obvious side effects

#### Single Responsibility
- Each function should do exactly one thing
- Functions should be small and focused
- If a function needs a comment to explain what it does, it should be split



## Ruby & Zeitwerk Conventions

This project uses **Zeitwerk** for autoloading. You MUST strictly follow its conventions to avoid `NameError` or loading issues.

### 1. File Structure = Module Structure
The directory and file names MUST match the constant paths exactly, including **plurality**, some examples:
- `lib/base_projects/client.rb` ⮕ `module BaseProjects; class Client; end; end`
- `lib/base_projects/errors.rb` ⮕ `module BaseProjects; module Errors; end; end` (Note: `errors.rb` must define `Errors`, not just `Error`)
- `lib/base_projects/web_parser.rb` ⮕ `module BaseProjects; class WebParser; end; end` (snake_case to CamelCase)

### 2. Explicit Nesting
NEVER use the shorthand `class BaseProjects::Client`. Always use explicit nesting to ensure modules are correctly defined and Zeitwerk can track them. This is especially important for files that define a new namespace:
```ruby
# GOOD
module BaseProjects
  module Errors
    class APIError < StandardError; end
  end
end

# BAD (Zeitwerk will fail to find BaseProjects::Errors if not already loaded)
class BaseProjects::Errors::APIError < StandardError; end
```

### 3. No `require` for Internal Files
Do NOT use `require` or `require_relative` for files inside `lib/`. Zeitwerk handles this automatically. Only `require` external gems at the top of the specific file if they are only used there.

### 4. Multi-class Files (The `errors.rb` Rule)
If a file contains multiple classes or constants, they **MUST** be wrapped in a module or class that matches the filename exactly.
- **Example:** `lib/base_projects/errors.rb` MUST define `module BaseProjects; module Errors; ... end; end`.
- **Reason:** Zeitwerk expects `lib/base_projects/errors.rb` to define the constant `BaseProjects::Errors`. If you define classes like `BaseProjects::Error` directly in that file without the `Errors` wrapper, Zeitwerk will not find them and will complain that the expected constant `BaseProjects::Errors` was not defined.


## Linting with StandardRB

This project uses **StandardRB** (not RuboCop) for consistent Ruby code style.

### Commands

```bash
# Check style
./dockerized.sh bundle exec standardrb

# Auto-fix issues
./dockerized.sh bundle exec standardrb --fix
```

### Pre-commit Hooks

StandardRB runs automatically on pre-commit via Lefthook. No manual intervention needed.

## Git Hooks with Lefthook

Lefthook manages Git hooks to ensure code quality before commits.

### Current Hooks

- **pre-commit:** Runs StandardRB with auto-fix on staged Ruby files

### Manual Execution

```bash
./bin/lefthook run pre-commit
```

## Testing Guidelines

### Test Structure
- Write tests before fixing bugs
- Keep tests readable and maintainable
- Test edge cases and error conditions
- One assertion concept per example; refactor relentlessly

### Best Practices
- Follow TDD/BDD practices where applicable
- Don't test private methods - test behavior through public APIs
- Test only your business logic, not framework functionality
- Keep tests short and concise
- Group related tests in `context` blocks with clear descriptions

### What to Assert
- Return values and state changes
- Side effects (file operations, external calls)
- Error conditions and exceptions

## Workflow Orchestration

### 1. Plan Mode Default
- Enter plan mode for ANY non-trivial task (3+ steps or architectural decisions)
- If something goes sideways, STOP and re-plan immediately - don't keep pushing
- Use plan mode for verification steps, not just building
- Write detailed specs upfront to reduce ambiguity

### 4. Verification Before Done
- Never mark a task complete without proving it works
- Diff behavior between main and your changes when relevant
- Ask yourself: "Would a staff engineer approve this?"
- Run tests, check logs, demonstrate correctness

### 5. Demand Elegance (Balanced)
- For non-trivial changes: pause and ask "is there a more elegant way?"
- If a fix feels hacky: "Knowing everything I know now, implement the elegant solution"
- Skip this for simple, obvious fixes - don't over-engineer
- Challenge your own work before presenting it

### 6. Autonomous Bug Fixing
- When given a bug report: just fix it. Don't ask for hand-holding
- Point at logs, errors, failing tests - then resolve them
- Zero context switching required from the user
- Go fix failing CI tests without being told how

## Core Principles

- **Simplicity First**: Make every change as simple as possible. Impact minimal code.
- **No Laziness**: Find root causes. No temporary fixes. Senior developer standards.
- **Minimal Impact**: Changes should only touch what's necessary. Avoid introducing bugs.
