# Copilot instructions for `RunInBash`

## Project overview
- This repository is a small native Windows C++ utility that forwards commands to WSL and returns the child process exit code.
- Core implementation lives in `RunInBash/RunInBash.cpp`; treat this file as the source of truth for behavior.
- The app is intentionally single-purpose: command parsing, command escaping, process launch, and exit-code propagation.

## Runtime flow (important for behavior changes)
1. `_tmain` disables WOW64 filesystem redirection (`Wow64DisableWow64FsRedirection`) to support launching `system32\wsl.exe` from x86.
2. It resolves `%windir%\system32\wsl.exe` and fails fast if missing.
3. It reconstructs the raw argument tail with `GetCommandLine()` + `GetArgumentString(...)` instead of relying on parsed argv tokens.
4. Optional switches (`--help`, `--verbose`, `--debug` and slash variants) are handled before command execution.
5. User command is escaped by `Escape(...)`, wrapped as `bash -c "..."`, and launched through `wsl.exe` with `CreateProcess`.
6. The tool waits for completion and returns the child process exit code unchanged.

## Code patterns to preserve
- Use Windows/TCHAR portability style consistently (`TCHAR`, `_T`, `_tcs*`, `_tprintf_s`, `_ftprintf`).
- Keep argument-option matching through `is_any_of(...)` in `RunInBash/ArgHelper.h` (variadic helper used for flag aliases).
- Preserve stderr output format for diagnostics (verbose line includes `wsl.exe` command and launch failures print Win32 error code).
- Keep quoting/escaping logic in `Escape(...)` aligned with current behavior (only escapes `"` and `\\`).

## Integration boundaries
- External dependency is WSL availability through `%windir%\system32\wsl.exe`.
- Process execution boundary is Win32 API (`CreateProcess`, `WaitForSingleObject`, `GetExitCodeProcess`).
- Current working directory is explicitly passed to the child process via `GetCurrentDirectory`.

## Developer workflow notes
- No test project or automated test scripts are present in this repo snapshot; verify changes by running the built executable manually with representative commands and flags.
- Resource/version metadata is defined in `RunInBash/RunInBash.rc` and `RunInBash/resource.h`; update these when changing product identity/version text.

## Examples to validate after edits
- `RunInBash --help`
- `RunInBash --verbose uname -a`
- `RunInBash printf "It's just like \"%s\"!" magic`
- Confirm `%ERRORLEVEL%`/`$LASTEXITCODE` matches the WSL command's exit status.
