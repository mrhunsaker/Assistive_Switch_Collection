# Assistive Switch Collection

A curated catalog of open-source assistive switches, switch interfaces, and switch-controlled devices. The repository aggregates upstream projects as Git submodules and indexes them with structured metadata so clinicians, assistive-technology professionals, educators, and makers can discover and compare designs.

[Browse the collection](https://github.com/mrhunsaker/Assistive_Switch_Collection)

## Repository organization

- `switches/` — physical switch projects, organized by source or collection.
- `interfaces/` — switch-interface projects.
- `devices/` — projects in which a switch controls another device, where present.
- Git submodule entries — references to upstream repositories; the upstream maintainers remain the source of truth for each design.
- Project index data — metadata describing project name, upstream URL, type, input count, I/O mode, license, availability of 3D files, and notes.

The exact folder and index layout may evolve as projects are added. Use the repository tree and the generated submodule listing for the current inventory.

## Initialize the submodules

A normal Git clone does not automatically populate the contents of every submodule. To retrieve the referenced upstream repositories:

```bash
git clone https://github.com/mrhunsaker/Assistive_Switch_Collection.git
cd Assistive_Switch_Collection
git submodule update --init --recursive
```

To update submodules to the commits recorded by this collection, run the same update command. Do not use `git submodule update --remote` unless you intentionally want to move beyond the pinned commits and review the resulting changes.

## Comparing projects

The collection's metadata is intended to support practical comparison:

- **Type:** physical switch, interface, or switch-controlled device.
- **Inputs:** approximate number and type of available inputs.
- **I/O mode:** for example USB HID, Bluetooth HID, relay, network-to-servo, or contact closure.
- **License:** check the upstream license, especially for commercial use and redistribution.
- **3D files:** whether printable or editable mechanical files are available.
- **Notes:** hardware dependencies, special features, and known caveats.

A catalog entry is not a substitute for reviewing the upstream design. Confirm the current bill of materials, wiring, firmware, safety considerations, and license at the original project before building or deploying a device.

## Adding or maintaining an entry

Add the upstream project as a submodule in the appropriate category, then update the structured project index and generated listings using the repository's maintenance scripts. Preserve the upstream URL and license information accurately. If the index or submodule listing is generated, edit its source data rather than the generated block.

## Important considerations

These are community hardware projects with varying maturity, documentation quality, and licensing. Validate electrical compatibility and physical suitability for the intended user. A device that is appropriate for one person may not be appropriate for another; involve the user and relevant assistive-technology professionals in selection and testing.

## Maintaining and evaluating the catalog

- [Catalog maintenance guide](catalog-maintenance.md)
- [Generated submodule inventory](https://github.com/mrhunsaker/Assistive_Switch_Collection/blob/main/README.md#submodules)
- [Git submodule configuration](https://github.com/mrhunsaker/Assistive_Switch_Collection/blob/main/.gitmodules)


## Maintaining and evaluating the catalog

- [Catalog maintenance guide](catalog-maintenance.md)
- [Generated submodule inventory](https://github.com/mrhunsaker/Assistive_Switch_Collection/blob/main/README.md#submodules)
- [Git submodule configuration](https://github.com/mrhunsaker/Assistive_Switch_Collection/blob/main/.gitmodules)
