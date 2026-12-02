# Architecture

toolgun is laid out in layers that depend inwards only, so the same rules and
use cases serve the command line, a GUI to come and the tests.

```
src/
  jsondoc/    JSON documents that keep their order       (no dependencies)
  keyvalues/  Valve KeyValues, for Steam's files          (no dependencies)
  domain/     s&box's rules: projects, idents, checks, templates, installs
  usecases/   what toolgun does, against ports for the disk and environment
  adapters/   the ports on the operating system
  cli/        the command line: parses arguments, wires adapters in, prints
tests/
```

| Layer | Depends on | Holds |
|---|---|---|
| `domain` | `jsondoc`, `keyvalues` | `Project`, `Project_Settings`, `Package_Ident`, `check_config`, `Template`, `Engine`, `Engine_Version`, `Steam_App`, `Upstream`, `Report` and `report_problems`. Nothing here reads the disk or the environment. |
| `usecases` | `domain`, `jsondoc`, `keyvalues` | `find_engine`, `find_project`, `load_project`, `list_projects`, `check_project`, `list_templates`, `create_project`, `doctor`, and the ports `File_System`, `Environment`, `Processes`, `System_Probe` and `Http` |
| `adapters` | `usecases` | `os_services`, the ports on `core:os`, `core:sys/info`, `curl` and the Windows registry, with folder listing on `getdents` on Linux and Wine paths followed to the host |
| `cli` | all of the above | The composition root: `main` builds the services and each command calls one use case |

Use cases take a `Services` value holding the ports, and return results and
error messages rather than printing. Only `cli` prints.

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
