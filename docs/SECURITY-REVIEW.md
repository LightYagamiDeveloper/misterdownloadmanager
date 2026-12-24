# Security review — SRM findings

Review of the static-analysis (Codacy SRM) findings on `origin/main`
(`3f22f02`), branch `fix/srm-sicurezza`. Assignment date: 2026-12-21. Local
review only; no push.

Method: every flagged pattern (`innerHTML`/`outerHTML`/`document.write`,
`Command::new`/`process::Command`, dynamic path construction) was grepped, then
the data flow was followed from the web page, the server's answer or the archive
to the sink. No `Command` in this workspace goes through a shell: there is no
`cmd /c`, `sh -c`, `shell=True`-equivalent or `.bat` invocation in product code
with external data (the only `cmd`/`powershell` uses are in integration tests).

No true positive was found, so no behaviour changed: none of the entries below
is suppressed, each is documented with the reason it is not exploitable.

## `innerHTML` with data

| Location | Why it is not exploitable |
| ---------- | --------------------------- |
| `extension/video.js:1049` | The template literal is fixed markup; the only interpolation is the `ICON` constant. Every value that comes from the page (title, quality text, host, tooltip, note, link) is written with `textContent` (`video.js:1114-1118,1372-1393,1969-2017,2029-2040`). `tools/extension/test.mjs:2597-2598` pins the extension to exactly this one `innerHTML`. |
| `website/bench.js:73,269` | Only clears a container with `innerHTML = ""`. |
| `website/bench.js:87-93` | Interpolates translation strings (source-controlled) and numbers formatted with `toFixed()`; scenario titles and table cells use `textContent` (`bench.js:291`). The data is a build-time JSON file, not a runtime input. |
| `crates/engine/src/html.rs:663` | `document.write(...)` inside an HTML fixture string used by tests; it is never executed. |
| `tools/extension/test.mjs:2177` | Fake browser element in a unit test (`innerHTML: ""`), no DOM. |
| `website/vendor/echarts.min.js`, `.claude/skills/…` | Third-party/minified vendor code and an agent skill's own scripts, not MDM product code. |

## Subprocess with data

Every process in product code is started with `std::process::Command` (argv
array, no shell), so arguments are never re-parsed by a command interpreter.

| Location | Why it is not exploitable |
| ---------- | --------------------------- |
| `crates/tools/src/proc.rs:609-626` (`gallery_dl`) | User extras go through `safe()` (rejects `\r`, `\n`, `\0`), then `--`, then the address: a URL cannot become an option. |
| `crates/tools/src/proc.rs:835-865` (`helper_command`, `layers`) | The executable is an installed helper; every user-supplied extra is passed through `safe()`. |
| `crates/tools/src/proc.rs:1099-1114` (yt-dlp) | Fixed flags; the address is added after `--`. |
| `crates/extract/src/external.rs:49-59`, `hatchzip.rs:153-158` | 7-Zip/HatchZip argv: password and output are option values, `--` precedes the archive path. |
| `crates/tools/src/chosen.rs:119-124` | Fixed `--version`/`-version` on the chosen helper's executable. |
| `crates/tools/src/update.rs:72-79` (`linux_package`) | Fixed tool name and args. |
| `crates/tools/src/workdir.rs:180-201` (`icacls`) | Real executable, argv array; the folder is MDM's own work dir. |
| `crates/tools/src/folder.rs:174-176,369-379` (`xattr`) | Real executable, argv array, path from the install folder. |
| `crates/nmhost/src/main.rs:1056-1058,1096,1369` | `open`/`reg` argv arrays, no shell. |
| `crates/cli/src/main.rs:40-52`, `crates/crash/src/client.rs:84-90` | Re-exec of MDM's own binary with fixed args. |

## Dynamically built paths

| Location | Why it is not exploitable |
| ---------- | --------------------------- |
| `crates/engine/src/naming.rs:429-450` (`sanitize`), `:674-745` (`destination`, `stem_place`) | Names from `Content-Disposition`, the URL or the page title are reduced to one path component (`/ \ : < > " \| ? *` replaced, leading/trailing dots trimmed, reserved DOS names prefixed); test `sanitizes` shows `../../evil.exe` → `evil.exe`. `typed_stem_destination` keeps a path the person typed themselves in the save dialog — their own choice, not remote input. |
| `crates/tools/src/folder.rs:113-144` (`unpack`) | `ZipArchive::enclosed_name()` rejects escaping names, and symlink targets must stay inside the extraction root; `nothing_lands_outside_the_install` and `links_inside_are_kept_and_links_out_refuse_the_archive` cover it. The release version is also validated (`:64`). |
| `crates/extract/src/safe.rs:360-411`, `hatchzip.rs:44-57` | Extraction staging is checked before files are moved into place (`check_tree`), and the work folder name is `sanitize`d. |
| `crates/tools/src/proc.rs:869-880` (`program_in`, `file_in`) | Only absolute `PATH` entries are searched, so a relative entry cannot plant an executable. |
| `crates/tools/src/pieces.rs:139-231` | `Url::join`, not a filesystem path: the result stays a URL handed to the downloader. |
| `crates/ipc/src/lib.rs:327-347,390-434` | Data/endpoint paths come from the OS data dir and `std::path::absolute`, not from messages. |

## Summary

| Reported | True | Fixed | False positives |
|---------:|-----:|------:|----------------:|
| 22 | 0 | 0 | 22 |

Tests: `cargo test -p mdm-engine -p mdm-extract -p mdm-tools`; all green.
