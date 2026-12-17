# Catalog maintenance and project evaluation

The collection tracks upstream hardware projects as Git submodules. The current source list is `submodules.csv`; `.gitmodules` stores registered paths and URLs; the generated README section provides a browsable inventory. The upstream repository remains authoritative for each design's current source, bill of materials, firmware, and license.

## Initialize and update

```bash
git clone https://github.com/mrhunsaker/Assistive_Switch_Collection.git
cd Assistive_Switch_Collection
git submodule update --init --recursive
```

This checks out the submodule commits recorded by the superproject. Avoid `git submodule update --remote` unless you intentionally want to advance upstream revisions and review the changed gitlinks.

## Source-list format

The checked-in `submodules.csv` uses one data row per submodule:

```text
https://github.com/owner/repository.git,switches/category/repository
```

The script also accepts an optional third field for a description. Comment lines beginning with `#` are interpreted as section headings in the generated README; blank lines are ignored. Keep the local path unique and consistent with the folder/category taxonomy.

## Add or regenerate entries

The repository script supports these commands:

```bash
./add_submodules.sh --help
./add_submodules.sh submodules.csv --dry-run
./add_submodules.sh submodules.csv
./add_submodules.sh submodules.csv --update
```

- `--dry-run` previews the operations and generated README section.
- `--update` runs `git submodule update --init --recursive` after new submodules have been added.
- `--no-readme` skips the generated README update.
- `--readme FILE` writes the generated section to another file.
- `GITHUB_TOKEN` can be set to reduce unauthenticated GitHub API rate-limit pressure when descriptions are fetched.

The script checks for already-registered paths and existing Git repositories before adding submodules. Review the dry-run output and the resulting `.gitmodules`, README, and Git status before committing. The script writes a temporary file under `/tmp`, so it assumes a Unix-like shell environment.

Do not manually edit the generated README section between its `SUBMODULES:START` and `SUBMODULES:END` markers. Change `submodules.csv` or the generator and regenerate it instead.

## Metadata and project evaluation

The source list currently records upstream URL and local path. The generated inventory may additionally include descriptions fetched from GitHub. It does not provide a complete normalized technical specification for every project.

Before recommending or building a design, verify activation force/travel, mounting options, connector and electrical compatibility, firmware and host support, cleaning/maintenance, repairability, and license. Check the upstream license directly, including separate CAD, firmware, documentation, and dependency licenses. Catalog metadata is discovery information, not a clinical suitability determination.

See the [evaluation worksheet](evaluation-worksheet.md) for a structured comparison and test record.
