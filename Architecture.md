# Architecture

toolgun is laid out in layers that depend inwards only, so the same rules and
use cases serve the command line, the GUI and the tests.

```
src/
  jsondoc/    JSON documents that keep their order       (no dependencies)
  keyvalues/  Valve KeyValues, for Steam's files          (no dependencies)
  domain/     s&box's rules: projects, idents, checks, templates, installs
  usecases/   what toolgun does, against ports for the disk and environment
  adapters/   the ports on the operating system
  presenters/ the words, tables and JSON both front ends show
  cli/        the command line: parses arguments, wires adapters in, prints
  gui/        the desktop app: Clay and SDL3, use cases on worker threads
  vendor/     Clay
tests/
```

| Layer | Depends on | Holds |
|---|---|---|
| `domain` | `jsondoc`, `keyvalues` | `Project`, `Project_Settings`, `Package_Ident`, `check_config`, `Template`, `Engine`, `Engine_Version`, `Steam_App`, `Upstream`, `Report` and `report_problems`. Nothing here reads the disk or the environment. |
| `usecases` | `domain`, `jsondoc`, `keyvalues` | `find_engine`, `use_engine`, `find_project`, `load_project`, `list_projects`, `check_project`, `list_templates`, `plan_project`, `create_project`, `open_in_editor`, `doctor`, and the ports `File_System`, `Environment`, `Processes`, `System_Probe` and `Http` |
| `adapters` | `usecases` | `os_services`, the ports on `core:os`, `core:sys/info`, `curl` and the Windows registry, with folder listing on `getdents` on Linux and Wine paths followed to the host |
| `presenters` | `domain`, `jsondoc` | The Doctor report as text, sections and JSON, tables, plurals and the `toolgun` command line a screen shows |
| `cli` | all of the above | The composition root: `main` builds the services and each command calls one use case |
| `gui` | all of the above, Clay, SDL3 | A second composition root: each screen starts use cases as jobs on worker threads and draws their results |

Use cases take a `Services` value holding the ports, and return results and
error messages rather than printing. Only `cli` prints, and only `gui` draws;
neither holds a rule of its own.

## Rules from the engine

Each rule names where the engine has it, so it can be checked when the engine
changes:

| toolgun | Engine |
|---|---|
| `domain.check_config`, `domain.project_settings` | `Sandbox.DataModel.ProjectConfig` (attributes, `Init`, `Upgrade`) |
| `domain.parse_package_ident` | `Package.TryParseIdentParts` |
| `domain.ident_from_title`, `usecases.create_project` | `ProjectTemplateFiles`, `Sandbox.Cli.Projects` |
| `jsondoc.parse` | The engine's `Json` options: comments skipped, names matched without case |
| `jsondoc.to_string` | `WriteIndented` with `UnsafeRelaxedJsonEscaping` |
| `usecases.find_engine` | `sbox-cli`'s skill, "Find sbox-cli" |
| `domain.parse_engine_version` | `Application.TryLoadVersionInfo` |
