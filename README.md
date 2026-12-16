# nmrfolderfix

`nmrfolderfix` is a Bash script for renaming Bruker NMR dataset directories whose names can cause problems when copied to a case-insensitive filesystem.

It handles two situations:

- Dataset directory names that end in a period. Windows does not permit trailing periods in ordinary file and directory names.
- Sibling dataset directories whose names differ only by letter case (for example, `Spectrum` and `spectrum`). These names are distinct on many Linux filesystems but collide on typical Windows and macOS configurations.

The script is intended to run on the Linux workstation where the data are collected, before another process (such as [nmrsync](https://github.com/greenwoodad/nmrsync)) copies the data elsewhere. An optional email notification can be sent after a successful rename.

## How completion is determined

The script uses a conservative Bruker-oriented heuristic. A dataset is eligible for renaming only if it has at least one immediate experiment subdirectory and **every** immediate experiment subdirectory satisfies one of these conditions:

1. It contains a nonempty `fid` file; or
2. It contains a regular `ser` file that has not been modified in the last 30 minutes.

The `ser` idle interval is configurable near the beginning of the script (`SerIdleMinutes`). The script checks the dataset, waits 10 seconds, and checks it again before renaming. The delay is also configurable (`RecheckDelaySeconds`).

These checks reflect the Bruker workflow for which the script was developed: `fid` is absent or empty during acquisition and becomes nonempty when the spectrum is finished, while `ser` is normally updated approximately every 30 seconds during acquisition.

**These checks are a practical heuristic, not a guarantee that acquisition cannot resume.** A paused or unusually slow acquisition could leave a `ser` file unchanged for 30 minutes. The second check reduces the chance of a coincidental timing problem but cannot eliminate every possible race with TopSpin or another process.

Directories with no immediate experiment subdirectories are left alone. This includes, for example, a dataset directory recreated by TopSpin when someone modifies processed data under `pdata` after the original dataset directory has been renamed. Such a directory may contain useful processed data, so the script deliberately does not delete, merge, or rename it.

## Duplicate-name behavior

The script compares immediate sibling dataset directories under the same parent. Directories belonging to different users or different parent directories are never grouped together.

Names are compared without regard to letter case. When a group contains multiple directories with the same case-insensitive name, the script considers only the most recently modified directory.

If that newest candidate passes the completion checks, it is renamed by appending a numeric suffix, such as `(1)` or `(2)`, until an unused case-insensitive sibling name is found.

**Only the newest member of each duplicate group is considered during a run.** If it is not complete, the script leaves the entire group alone; it does not fall back to an older, apparently complete directory. If the newest member is renamed, another member may become eligible on a subsequent run.

The script also removes one trailing period from dataset directory names. If the corrected name would collide with an existing sibling name, it appends a numeric suffix.

## Performance

Duplicate discovery is designed to work efficiently on large NMR data trees.

The script uses a single filesystem discovery and sorting pipeline to identify case-insensitive duplicate groups, rather than repeatedly scanning directories or invoking `stat` separately for every dataset. Modification timestamps are supplied directly by GNU `find`, and Perl groups the results by parent directory and case-insensitive dataset name.

Only directories identified as actual rename candidates undergo the more expensive completion and stability checks.

## Requirements

- Linux.
- Bash 4.3 or later.
- GNU `find` (including `-printf`, `-maxdepth`, and null-delimited output support).
- GNU coreutils (including `sort`, `mv -T`, `mv -n`, `stat`, `sha256sum`, and `mktemp`).
- Perl.
- `flock` (normally supplied by `util-linux`).
- `sendmail`, only if email notifications are enabled.

The script has been used in CentOS and AlmaLinux environments. It has been tested primarily with Bruker data layouts; other instrument formats are not currently supported.

## Installation

Clone the repository:

```sh
git clone https://github.com/greenwoodad/nmrfolderfix.git
cd nmrfolderfix
chmod +x nmrfolderfix
```

## Usage

```sh
./nmrfolderfix [OPTIONS]... path/to/data
```

The data path can be supplied positionally or with `-p` / `--path`.

Options:

| Option | Description |
|---|---|
| `-h`, `-?`, `--help` | Show help. |
| `-p`, `--path PATH` | Specify the data path. The flag is optional if the path is the sole positional argument. |
| `-e`, `--email ADDRESS` | Send a notification after a successful rename. Email is disabled by default. |
| `-n`, `--nmr y\|n` | `y` (default): data are organized as `/<data path>/<user>/nmr/<dataset>/<experiment>`. `n`: data are organized as `/<data path>/<user>/<dataset>/<experiment>`. |

Examples:

```sh
./nmrfolderfix /data/nmr
./nmrfolderfix --path /data/nmr --nmr y
./nmrfolderfix --path /data/nmr --email nmr-manager@example.edu
./nmrfolderfix --path /data/bruker --nmr n
```

The script's default email recipient is intentionally empty. If notifications are desired, supply `--email` or edit `ManagerEmail` near the beginning of the script.

The sendmail executable is expected at `/usr/sbin/sendmail` by default; change `SendmailPath` in the script if it is elsewhere.

## Running from cron

For example, to check the data every five minutes:

```cron
*/5 * * * * /path/to/nmrfolderfix/nmrfolderfix /path/to/data
```

The script uses a lock file under:

```text
/tmp/nmrfolderfix-<UID>/
```

The lock filename includes a hash of the canonical data path. This prevents overlapping invocations by the same user operating on the same data path, while allowing separate data paths to be processed independently.

The lock directory is created with restrictive permissions and checked for ownership and symlink issues before the lock file is opened. `flock` provides nonblocking locking; if another instance already holds the same lock, the new invocation exits without processing.

The lock only coordinates instances of `nmrfolderfix`. It does not coordinate with TopSpin, other users, or unrelated programs that modify the same directories.

Cron runs with a limited environment. Use absolute paths in the crontab and ensure the cron user can read and rename the data directories and write to `/tmp`.

Successful ordinary runs are intentionally quiet. Email notifications are sent only after successful renames when an email recipient has been configured. Warnings and errors may still be reported to cron mail.

## Operational notes and limitations

- A directory may be renamed while a user still has it open in TopSpin. If that user subsequently modifies processed data, TopSpin may recreate the original directory name containing only `pdata`. This is expected: `nmrfolderfix` leaves that directory alone because it has no qualifying immediate experiment subdirectories.
- The script does not delete or merge recreated directories. This avoids risking processed data. Such directories may need occasional manual cleanup.
- The completion checks cannot guarantee that acquisition has permanently stopped. The idle-time and recheck criteria reduce the risk but cannot eliminate every possible race with TopSpin or another process.
- Only the newest member of a case-insensitive duplicate group is considered. An incomplete newest directory prevents older members of that group from being renamed during that run.
- The lock prevents overlapping copies of `nmrfolderfix` running under the same user against the same canonical data path. It cannot prevent a separate process from creating a conflicting name between the script's collision check and rename.
- Renaming a directory does not invalidate already-open file descriptors. Programs using the old pathname may nevertheless recreate directories at that pathname when they write later.
- A successful rename is not rolled back if sending the optional email notification fails.

## Contributing

Pull requests and bug reports are welcome.

## Authors

**Alex Greenwood** — [Greenwoodad](https://github.com/Greenwoodad)

## License

MIT. See [choosealicense.com](https://choosealicense.com/licenses/mit/).
