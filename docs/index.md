# Assistive Switch Collection

A curated catalog of open-source assistive switches, switch interfaces, and switch-controlled devices. The repository aggregates upstream projects as Git submodules and indexes them so clinicians, assistive-technology professionals, educators, and makers can discover and compare designs.

[Browse the collection](https://github.com/mrhunsaker/Assistive_Switch_Collection)

## Repository organization

- `switches/` — upstream switch and interface projects grouped by source/category.
- `submodules.csv` — source list containing upstream repository URLs and local submodule paths.
- `.gitmodules` — Git's registered submodule configuration.
- `README.md` — generated inventory of submodules and their descriptions.
- `add_submodules.sh` — script to add missing submodules and regenerate the README inventory.

The current `submodules.csv` uses two fields per data row: upstream URL and local path. The maintenance script also supports an optional description column, but the checked-in CSV does not currently provide one.

## Initialize the collection

```bash
git clone https://github.com/mrhunsaker/Assistive_Switch_Collection.git
cd Assistive_Switch_Collection
git submodule update --init --recursive
```

The superproject pins each submodule to a specific commit. Running the command above checks out those recorded commits. Avoid `git submodule update --remote` unless you intend to advance upstream revisions and review the changed references.

## Project comparison

Review each upstream design for input type, number of inputs, output mode, mounting, required electronics, firmware, bill of materials, and license. The generated README provides a useful directory, but upstream documentation is authoritative and can change independently of this catalog.

## Maintaining the catalog

- [Catalog maintenance guide](catalog-maintenance.md)
- [Assistive switch evaluation worksheet](evaluation-worksheet.md)
- [Submodule source list](https://github.com/mrhunsaker/Assistive_Switch_Collection/blob/main/submodules.csv)
- [Submodule registration](https://github.com/mrhunsaker/Assistive_Switch_Collection/blob/main/.gitmodules)
- [Generated project inventory](https://github.com/mrhunsaker/Assistive_Switch_Collection/blob/main/README.md#submodules)

## Repository housekeeping

Files at the repository root that are not part of the submodule inventory should be reviewed periodically. In particular, CAD backups or unnamed design files should be identified, moved into a clearly named project folder, or removed if they are accidental duplicates. Do not mistake those loose files for a maintained switch project.
