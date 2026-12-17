# Catalog maintenance and project evaluation

The collection contains upstream hardware projects as Git submodules. The repository README describes a machine-readable project index and the generated submodule inventory. The upstream repository is the authoritative source for each design's current files, bill of materials, firmware, and license.

## Initialize and update the collection

```bash
git clone https://github.com/mrhunsaker/Assistive_Switch_Collection.git
cd Assistive_Switch_Collection
git submodule update --init --recursive
```

The clone retrieves the collection's tracked commit and submodule references. To update the collection to the commits recorded by its current superproject revision, run the update command again. Avoid `git submodule update --remote` unless you intend to advance upstream revisions and review those changes.

## Metadata fields

The project index documents these fields:

| Field | Meaning |
|---|---|
| `name` | Human-readable project name. |
| `github_repo` | Canonical upstream repository or project URL. |
| `type` | `switch`, `interface`, or `switch_controlled_device`. |
| `inputs` | Approximate number/type of inputs. |
| `io_mode` | Output or actuation mode, such as USB HID, Bluetooth HID, relay, or contact closure. |
| `license` | SPDX identifier or short license description. |
| `has_3d_files` | Whether 3D model files are available. |
| `notes` | Dependencies, caveats, or distinguishing features. |

## Adding a project

1. Identify the upstream project's canonical URL and the appropriate category.
2. Add it as a submodule under the collection's established folder structure.
3. Update the source metadata record with verified input, I/O, license, and model-file information.
4. Run the repository's submodule/index generation scripts.
5. Review the generated inventory and verify that the recorded submodule path matches the Git configuration.
6. Commit both the submodule reference and metadata changes.

Do not manually edit auto-generated README sections between their marker comments. Update their source data or generation script instead.

## Evaluation before recommending a design

Check physical activation force/travel, mounting options, connector type, electrical compatibility, firmware support, operating-system compatibility, cleaning/maintenance, and repairability. Verify the license at the upstream project, especially for commercial distribution or derivative designs. Catalog metadata is discovery information, not a clinical suitability determination.