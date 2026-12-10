# Validation status

**RegQry 0.1.3 is released.** Its [actual first-release record](first-release-0.1.3-2026-11-20.md) covers frozen-source and crates.io installations on both native hosted architectures, fourteen acceptance groups, official OIDC recovery, exact Cargo archive equality, immutable GitHub publication and eleven verified public downloads. The original source/registry/validation archives are attached to the [Release](https://github.com/inaku-Gyan/RegQry/releases/tag/v0.1.3).

The first [v0.1.0 tag attempt](https://github.com/inaku-Gyan/RegQry/actions/runs/44608849190) stopped at Inspect before creating a candidate or publishing either channel. The [installation-token diagnosis and correction](release-draft-access-2026-11-20.md) records actual permission controls and the new 0.1.1 preparation. The original tag remains unchanged.

The [v0.1.1 attempt](https://github.com/inaku-Gyan/RegQry/actions/runs/44614892151) subsequently passed that gate and both native builds, then froze its originals on recovery. Input export stopped on incompatible gh formatting flags before source acceptance or publication. The [pagination/readback checks](release-pagination-2026-11-20.md) record the real CLI regression, preserved candidate and 0.1.2 correction; existing tags/assets are not replaced.

The [v0.1.2 attempt](https://github.com/inaku-Gyan/RegQry/actions/runs/44628919528) froze its original candidate and passed both standard-user source suites. Collection then stopped on a case-sensitive stage comparison, before staging evidence or publishing a channel. The [stage normalization checks](release-stage-2026-11-20.md) record the exact regression, full model checks, original-payload diagnostic replay and 0.1.3 preparation.

Frozen-candidate acceptance and both publication channels passed for 0.1.3. This index distinguishes actual hosted release evidence from earlier development checks and deferred client/manual coverage. Older dated records retain their state at that point; current policy is the [hosted acceptance contract](../hosted-acceptance.md).

Local development checks are recorded in [foundation checks, 2026-11-19](foundation-2026-11-19.md).

The subsequent query implementation has its own [readonly query checks](readonly-query-2026-11-19.md). These records do not replace the formal matrix below.

Portable test tooling is recorded in [portable bundle checks](portable-bundle-2026-11-19.md), including native x64 static CRT, relocation, PowerShell 5.1/7, and failure probes.

The explicit two-phase global suite and its unexecuted VM boundary are recorded in [VM tooling checks](vm-tools-2026-11-19.md).

Private-hive mutation, malformed names/data and real closed-pipe output are recorded in [native read stability checks](native-read-2026-11-19.md).

Hidden-console delivery and process-control tooling are recorded in [CLI process tooling checks](cli-processes-2026-11-19.md); actual frozen-candidate process cases subsequently passed in 0.1.3's hosted suites.

Initial no-query calls through cmd/Windows PowerShell 5.1/PowerShell 7 and their byte/exit-code checks are recorded in [shell tooling checks](shells-2026-11-19.md). Owned-fixture query cases subsequently passed in 0.1.3; manual terminal coverage remains deferred.

Fixed deep/wide generation, the aggregate consumer and opt-in observation tools are recorded in [performance tooling checks](performance-2026-11-19.md). Actual candidate scaling records are in 0.1.3's hosted archives; separate live observations retain their aggregate-only status and do not establish correctness/platform acceptance.

Twelve actual readonly queries on the development machine are recorded in [development live observations](live-development-2026-11-19.md). All were incomplete, with recorded exit 2; no raw registry contents were retained.

Initial user/test ZIP construction and third-party notices are recorded in [release asset tooling checks](release-assets-2026-11-19.md). The actual frozen 0.1.3 assets and notices subsequently passed formal acceptance and were published unchanged.

Initial tag/candidate/evidence/OIDC/recovery tooling and synthetic state tests are recorded in [release orchestration checks](release-pipeline-2026-11-20.md). Repository setup uses the existing local gh identity; CI verified actual immutable 0.1.3 publication without an App.

The first actual hosted x64/ARM64 execution, its integration failures/fixes and the tag-only release environment are recorded in [remote integration checks](integration-2026-11-20.md). Subsequent loaded standard-user profiles, actual fixture suites and independent source installations are recorded in [hosted ordinary-user checks](hosted-acceptance-2026-11-20.md). [Merged main CI](https://github.com/inaku-Gyan/RegQry/actions/runs/44592042469) passed all six jobs.

| Requirement | Current status |
| --- | --- |
| Native x64 and ARM64 hosted checks | Both native jobs passed Clippy, 47 ordinary tests, packaging/source install, static-CRT assets and rejection probes; dedicated standard-user jobs also passed |
| x64 Windows 10 22H2 ordinary user and clean system | Unexecuted compatibility target; deferred outside first-release gates |
| Representative x64 Windows 11 client | Unexecuted compatibility target; deferred outside first-release gates |
| Native ARM64 Windows 11 minimum 24H2 and clean system | Later native hosted Win11 build executed; exact minimum/clean client remains unexecuted and deferred |
| Actual 32/64 view, ACL, links, long/malformed values | Owned ROOT/view/ACL/link suite passed as a standard user on both hosted architectures, using both bundled and independently source-installed CLIs; native long/malformed application-hive tests also passed |
| Three actual shells and automatic UTF-8/output/exit checks | Passed for actual fixture queries on both native hosts and both executable origins; each frozen candidate must repeat them |
| Visible terminals at 80/120 columns and physical keyboard Ctrl+C | Not run; deferred outside first-release gates |
| Actual CLI Ctrl+C, closed pipeline and generated streaming baseline | Actual owned-fixture CLI process case passed on both native hosts and both executable origins; generated real console event establishes automated cancellation, not physical input |
| Deep/wide scaling and representative live-query baselines | Actual fixed owned-fixture scaling passed on both native hosts and both origins; twelve separate development live observations remain incomplete and are not correctness evidence |
| Portable candidate test bundles and DLL checks | Frozen 0.1.3 bundles passed native import/relocation/inventory and actual standard-user checks; minimum/clean systems deferred |
| Production/test distribution materials and user ZIPs | Frozen 0.1.3 production/test notices, inventories and distribution checks passed; original ZIP bytes are public |
| Candidate source/ZIP hashes and repeatable Cargo archive | 0.1.3 strict native repackaging, uploaded registry archive and five frozen core asset identities all match |
| First local crates.io initialization, Trusted Publisher, registry installs and immutable release | 0.1.3 local bootstrap, actual official OIDC/recovery, both hosted registry installs, immutable publication and eleven anonymous asset checks passed; bootstrap credential cleanup completed |

Later versioned records must identify commit/candidate, actual OS build and host/process/target architecture, compiler/SDK, user token/setup privileges, input fixture ownership, exact commands/output/exit/cleanup, and CLI/source/ZIP/test-bundle hashes. An unexecuted or missing case is never pass. Keep raw/structured evidence and test bundles with the final Release, with stable pointers here; Actions artifacts alone are temporary.

## Unreleased development checks

On 2026-12-10, `--hide-item-errors` passed rustfmt, Clippy, all 47 ordinary tests, and offline package and independent source-install verification on x64 Windows build 26300 with Rust 1.100.0. A read-only comparison of `regqry --key-root HKLM\SOFTWARE --view 64 --key '^Microsoft$'` with and without the flag yielded one matching key, 107 counted errors, and exit 2 in both runs. The flag reduced individual diagnostics from 107 to zero.

The local no-query shell probe passed for cmd, Windows PowerShell 5.1, and PowerShell 7.7.1. The PowerShell 7 rerun ran outside the sandbox with `REGQRY_TEST_PWSH` set to the executable path reported by `pwsh`. Hosted release acceptance for this change remains pending.
