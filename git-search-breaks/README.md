# Git search break samples

Clone this repository from Bruno's Git page. The scan walks the whole clone and only treats `opencollection.yml` and `bruno.json` as collections. These folders show where that search drops a collection or lists it as skipped.

## Should be found

| Folder | Name |
| --- | --- |
| `found` | Found collection |
| `found-in-dotfolder/.hidden-collection` | Found in dot folder |

Dot folders other than `.git` are searched. This second collection is the check for that.

## Missing, and not listed as skipped

| Folder | Why |
| --- | --- |
| `wrong-extension` | The manifest is `opencollection.yaml`. The scanner accepts only `opencollection.yml`. |
| `wrong-case-yml` | The manifest is `OpenCollection.yml`. The name check is case-sensitive. |
| `wrong-case-json` | The manifest is `Bruno.json`. The name check is case-sensitive. |
| `bru-only` | The folder has `collection.bru` and no `opencollection.yml` or `bruno.json`. |
| `node_modules/vendored-api` | `node_modules` is never entered. |
| `collections-link` | Directory link to `node_modules`. The search does not walk through a directory link, so the vendored collection stays hidden. |
| `submodule-only` | Bruno clones without `--recurse-submodules`, so this directory is empty after clone. The collection is in [git-search-break-submodule](https://github.com/devsi-bruno/git-search-break-submodule). |

## Listed as skipped, not openable

| Folder | Why |
| --- | --- |
| `empty-yml-beside-json` | `opencollection.yml` is empty, so the valid `bruno.json` beside it is ignored. |
| `invalid-yml` | `opencollection.yml` is not valid YAML. |
| `lfs-pointer` | `opencollection.yml` is a Git LFS pointer, which is what a clone contains when Git LFS is not installed. |
| `broken-manifest-link` | `opencollection.yml` is a symlink to `missing-target.yml`, which is not in the repository. |

On Windows, Git may check those two links out as text files instead of symlinks. The scan still misses `collections-link` and still skips `broken-manifest-link`.

## Not in this repository

A clone that contains more than 50,000 folders stops early, and a folder the process cannot read is counted, but the Git page still says the scan succeeded. Those two cases are not committed here.