# Usage

RegQry searches the local live Windows registry without modifying it. Consult the [validation status](https://github.com/inaku-Gyan/RegQry/blob/main/docs/validation/README.md) for executed environment checks and versioned release acceptance.

```text
regqry [QUERY OPTIONS]
regqry -h | --help
regqry -V | --version
```

No arguments and `-h` print short help. `--help` prints the full reference. Help and version exit 0 without querying the registry. There are no subcommands, positional patterns, separate viewing mode, pager, prompts, or stdin target lists.

Providing any query option starts a query. Defaults are `--key-root HKCU --key-root HKLM` and both supported views. A root can be any full key path; explicit roots replace the defaults. Only descendants are searched, including those descendants' values. The root itself and its own values are excluded.

PowerShell examples:

```powershell
regqry --key-root 'HKCU\Software' --key-glob '**\Acme'
regqry --key-root 'HKLM\Software\Vendor' --key '^Acme$' --name '^InstallPath$' --view 64
regqry --name 'Path' --data-i 'vendor'
regqry --name '^$'
regqry --data-not-set
regqry --type sz --type dword --not-type dword
regqry --key-root 'HKLM\Software' --hide-item-errors
```

`--name Path` is a substring regex; `--name '^Path$'` constrains the whole name. To locate a known key itself, use its parent as the root. With only root/key/time/view conditions, results are keys. A name/data/type condition selects individual values. `--name '.*'` enumerates actual values; only explicit `--data-not-set` adds missing-default states.

Each argument takes one value; repeat the option for multiple conditions. Use `--data=-legacy` for a leading hyphen and `--name=` for an empty regex. The program adds no generic escape decoding or environment expansion to arguments. Shell quoting, regex/glob syntax, and output escaping are separate; see [matching](matching.md) and [compatibility](compatibility.md).

The agreed query exit codes are 0 for complete queries with matches, 1 for complete zero matches, 2 for invalid input/incomplete execution/output failure, and 130 for cancellation. Zero matches produce no stdout or stderr. Partial failures retain prior results but still exit 2. Live traversal is not a consistent registry snapshot.

Default output streams consecutive values grouped by key/view, preserving full identity. It is fixed UTF-8 text; diagnostics use stderr. Previews are explicitly limited and marked when truncated, and do not limit matching. Extra output-format/detail controls are deferred.

Use `--hide-item-errors` to suppress individual diagnostics for descendant keys and values, such as `Access is denied`. Matches go to stdout as usual. Argument errors, failures to open or enumerate a search root, and output failures are reported. An incomplete query still prints `search incomplete (N errors)` to stderr and exits 2, counting hidden diagnostics. Using the flag by itself searches the default roots and views.
