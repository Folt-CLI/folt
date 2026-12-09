# Folt glossary

## How to use this file

Read this file before analysis or implementation. Terms are exact: use each only in its defined sense, and add a term in the change that introduces it. `Status: open: #N` means the named Question has not settled the stated meaning.

## A-Z index

- [abort](#abort)
- [alias](#alias)
- [analysis agent](#analysis-agent)
- [ancestor](#ancestor)
- [base](#base)
- [behind](#behind)
- [blob](#blob)
- [branch](#branch)
- [checkout](#checkout)
- [child](#child)
- [commit](#commit)
- [conflict marker](#conflict-marker)
- [conflict state](#conflict-state)
- [continue](#continue)
- [copy](#copy)
- [directory Folio](#directory-folio)
- [Disposition](#disposition)
- [drift](#drift)
- [Environment](#environment)
- [Epic](#epic)
- [explicit key](#explicit-key)
- [facts](#facts)
- [FileSettings](#filesettings)
- [Folio](#folio)
- [Folio directory](#folio-directory)
- [Folio format](#folio-format)
- [Folio id](#folio-id)
- [folio-name](#folio-name)
- [front matter](#front-matter)
- [fsx](#fsx)
- [Fugue agent](#fugue-agent)
- [gate](#gate)
- [home](#home)
- [home lock](#home-lock)
- [implementation agent](#implementation-agent)
- [implementation scope](#implementation-scope)
- [incident](#incident)
- [internal row](#internal-row)
- [issue type](#issue-type)
- [link](#link)
- [marker](#marker)
- [merge](#merge)
- [merge base](#merge-base)
- [merge commit](#merge-commit)
- [milestone](#milestone)
- [Node (syntax tree node)](#node-syntax-tree-node)
- [object](#object)
- [object store](#object-store)
- [observation](#observation)
- [ops](#ops)
- [orchestrator](#orchestrator)
- [owned key](#owned-key)
- [parent](#parent)
- [pin (reference field)](#pin-reference-field)
- [pin (retention ref)](#pin-retention-ref)
- [placement](#placement)
- [placement path](#placement-path)
- [plan and apply](#plan-and-apply)
- [policy selection](#policy-selection)
- [prune](#prune)
- [publish](#publish)
- [Question](#question)
- [rebase](#rebase)
- [ref name](#ref-name)
- [reference](#reference)
- [refs table](#refs-table)
- [refusal](#refusal)
- [register](#register)
- [registry](#registry)
- [rename](#rename)
- [replay](#replay)
- [review agent](#review-agent)
- [role file](#role-file)
- [Rollback](#rollback)
- [scan](#scan)
- [scan limit](#scan-limit)
- [scoping](#scoping)
- [Settings](#settings)
- [signature](#signature)
- [size](#size)
- [stage](#stage)
- [StepHook](#stephook)
- [stopped rebase](#stopped-rebase)
- [tag](#tag)
- [TempFile](#tempfile)
- [test_support](#test_support)
- [three-way merge](#three-way-merge)
- [tip](#tip)
- [tree](#tree)
- [trigger](#trigger)
- [unresolved reference](#unresolved-reference)
- [unstage](#unstage)
- [virtual base](#virtual-base)
- [work item](#work-item)
- [worktree](#worktree)

## Storage and identity

### home

- **Layer:** Storage and identity
- **Definition:** The Folt home is the directory holding the registry, Folio directories, configuration, lock and temporary files. It defaults to `.folt` in the OS home directory; `FOLT_HOME` overrides that path.
- **Code:** `crates/folt-core/src/home/mod.rs:27` (`Home`); `crates/folt-core/src/home/locate.rs:9` (`resolve_home`)
- **Related:** [registry](#registry), [Folio directory](#folio-directory), [home lock](#home-lock).
- **Not:** The OS home directory or a workspace marker; portability and multi-user rules remain open in [#17](https://github.com/Folt-CLI/folt/issues/17).
- **Status:** decided

### registry

- **Layer:** Storage and identity
- **Definition:** The SQLite database `registry.db` in the home records Folio existence, names, placements, cached references and stopped rebase progress. Its tables are `folios`, `placements`, `refs`, `stopped_rebases` and `folt_metadata`.
- **Code:** `crates/folt-core/src/registry/mod.rs:27` (`Registry`)
- **Related:** [home](#home), [Folio](#folio), [placement](#placement), [refs table](#refs-table).
- **Not:** Just the placements table, a tracked-roots list or the on-disk history refs.
- **Status:** decided

### Folio

- **Layer:** Storage and identity
- **Definition:** A document managed by Folt, identified by its own registry row rather than by a path. Explicit registration supports files with arbitrary bytes and directories anchored at a marker.
- **Code:** `crates/folt-core/src/folio/row.rs:11` (`FolioRow`); `crates/folt-core/src/registry/lookup.rs:27` (`folio_exists`)
- **Related:** [Folio id](#folio-id), [folio-name](#folio-name), [placement](#placement), [directory Folio](#directory-folio).
- **Not:** A placement or an automatically discovered Markdown file; missing, moved and deleted Folio lifecycle rules remain open in [#15](https://github.com/Folt-CLI/folt/issues/15).
- **Status:** decided

### Folio id

- **Layer:** Storage and identity
- **Definition:** The identity assigned to a Folio, generated as a random version 4 UUID and displayed in lowercase hyphenated form. It names the Folio directory in the home.
- **Code:** `crates/folt-core/src/id/folio.rs:7` (`FolioId`); `crates/folt-core/src/folio/dir/path.rs:8` (`content_path`)
- **Related:** [Folio](#folio), [folio-name](#folio-name), [owned key](#owned-key).
- **Not:** A content hash or a readable name; `folio-id` is an owned front matter key that Folt does not write today.
- **Status:** decided

### folio-name

- **Layer:** Storage and identity
- **Definition:** The readable, unique Folio label: 1 to 64 ASCII letters, digits, dots, underscores or hyphens, with no leading or trailing dot or hyphen and no 64-digit hexadecimal value. The code accepts upper case, preserves case when slugging and indexes names with binary collation; Markdown content carries the `folio-name` key.
- **Code:** `crates/folt-core/src/folio/name.rs:9` (`FolioName`); `crates/folt-core/src/folio/name.rs:46` (`parse`); `crates/folt-core/src/registry/schema.rs:36` (`folios_name`)
- **Related:** [Folio id](#folio-id), [front matter](#front-matter), [rename](#rename).
- **Not:** A file name, title, branch name or cached child label; the lowercase-only wording in [#47](https://github.com/Folt-CLI/folt/issues/47) is unconfirmed.
- **Status:** open: #47

### Folio format

- **Layer:** Storage and identity
- **Definition:** The layout version and hash algorithm of one Folio, recorded in the registry as `layout` and `algorithm`.
- **Code:** `crates/folt-core/src/folio/format.rs:8` (`FolioFormat`)
- **Related:** [Folio](#folio), [registry](#registry), [Folio directory](#folio-directory), [object store](#object-store).
- **Not:** The home format version (`format_version` in `folt_metadata`) or the retired home format marker.
- **Status:** decided

### Folio directory

- **Layer:** Storage and identity
- **Definition:** The directory `<home>/folios/<Folio id>/` that holds one Folio’s `folio.main`, `blobs/` and `refs/`. Its identity and layout information are read from the registry.
- **Code:** `crates/folt-core/src/folio/dir/mod.rs:32` (`FolioDir`)
- **Related:** [home](#home), [Folio id](#folio-id), [object store](#object-store), [internal row](#internal-row).
- **Not:** A directory Folio in the user’s files.
- **Status:** decided

### directory Folio

- **Layer:** Storage and identity
- **Definition:** A user directory registered as one Folio through its `__folio__.md` marker. Registration creates an empty marker when missing and then gives it a folio-name.
- **Code:** `crates/folt-core/src/config/names.rs:40` (`MARKER_FILE`); `crates/folt-core/src/ops/register/refusal.rs:25` (`InsideDirectoryFolio`)
- **Related:** [Folio](#folio), [marker](#marker), [register](#register).
- **Not:** The Folio directory in the home, or a recursive registration of every child path.
- **Status:** decided

### object store

- **Layer:** Storage and identity
- **Definition:** The per-Folio store of immutable objects beneath the Folio directory’s `blobs/`. Object files use an object id followed by `.blob`, regardless of object kind.
- **Code:** `crates/folt-core/src/store/mod.rs:22` (`ObjectStore`)
- **Related:** [Folio directory](#folio-directory), [object](#object), [blob](#blob).
- **Not:** One global shared store or a directory containing only content blobs.
- **Status:** decided

## History

### object

- **Layer:** History
- **Definition:** An immutable blob, commit or tag with an id computed from the SHA-256 of its canonical encoding. The object kind is part of that encoding.
- **Code:** `crates/folt-core/src/id/object.rs:7` (`ObjectId`); `crates/folt-core/src/object/kind.rs:5` (`ObjectKind`)
- **Related:** [object store](#object-store), [blob](#blob), [commit](#commit), [tag](#tag).
- **Not:** A Folio id, mutable working file or ref file; object kind means the object kind enum, not a placement or ref kind.
- **Status:** decided

### blob

- **Layer:** History
- **Definition:** An object whose body is the exact captured content bytes. Staging stores working content as a blob for a later commit.
- **Code:** `crates/folt-core/src/object/kind.rs:6` (`Blob`); `crates/folt-core/src/ops/stage/mod.rs:14` (`stage`)
- **Related:** [object](#object), [stage](#stage), [commit](#commit).
- **Not:** Every file ending in `.blob`: commit and tag objects use that extension too.
- **Status:** decided

### commit

- **Layer:** History
- **Definition:** An immutable history object recording a required content blob id, parents, author, time, message, optional body and optional group. The commit operation publishes the object, advances the branch ref and updates the affected working state.
- **Code:** `crates/folt-core/src/object/commit.rs:10` (`Commit`); `crates/folt-core/src/ops/history/commit/apply.rs:31` (`apply_commit`)
- **Related:** [blob](#blob), [branch](#branch), [stage](#stage), [tip](#tip).
- **Not:** A Git commit of this repository or a placement’s recorded starting commit id.
- **Status:** decided

### ancestor

- **Layer:** History
- **Definition:** A commit reachable from another commit by following zero or more ids in `Commit::parents`, through every parent. A commit is its own ancestor.
- **Code:** `crates/folt-core/src/history/ancestry.rs:25` (`is_ancestor`)
- **Related:** [commit](#commit), [merge base](#merge-base).
- **Not:** A comparison of a placement’s recorded commit with its branch tip, or an issue parent.
- **Status:** decided

### merge

- **Layer:** History
- **Definition:** To combine the tip of another branch into the target branch from one clean copy on it: a three-way merge from the merge base, a check of the merged result, then a merge commit. Several merge bases are folded into a virtual base first. A text conflict on a copy writes conflict markers and a conflict state instead of a merge commit; that state ends by abort or continue. Binary conflicts and non-copy conflicts are refused; a binary conflict between merge base ancestors, no merge base or an already merged branch writes nothing.
- **Code:** `crates/folt-core/src/ops/history/merge/apply.rs` (`merge_branch`)
- **Related:** [merge base](#merge-base), [three-way merge](#three-way-merge), [merge commit](#merge-commit).
- **Status:** decided

### abort

- **Layer:** History
- **Definition:** To end the merge of a copy with conflict state by restoring its pre-merge bytes and clearing its stage and conflict state, without moving the branch ref or removing the pre-merge blob.
- **Code:** `crates/folt-core/src/ops/history/merge/abort.rs` (`abort_merge`)
- **Related:** [merge](#merge), [conflict state](#conflict-state), [continue](#continue).
- **Not:** Rebase continue or abort.
- **Status:** decided

### continue

- **Layer:** History
- **Definition:** To end the merge of a copy with conflict state by committing its staged resolution with the recorded target commit first and the other commit second as parents, clearing its stage and conflict state together with recording the merge commit.
- **Code:** `crates/folt-core/src/ops/history/merge/continue_merge.rs` (`continue_merge`)
- **Related:** [merge](#merge), [conflict state](#conflict-state), [abort](#abort).
- **Not:** Rebase continue or abort.
- **Status:** decided

### merge commit

- **Layer:** History
- **Definition:** A commit with two parents, the target tip first and the other branch tip second, written by a merge.
- **Code:** `crates/folt-core/src/ops/history/merge/apply.rs` (`merge_branch`)
- **Related:** [merge](#merge), [commit](#commit), [parent](#parent).
- **Status:** decided

### merge base

- **Layer:** History
- **Definition:** A best common ancestor of two commits: a common ancestor that is not a proper ancestor of another common ancestor. There may be none, one or several; several are returned in object id byte order and folded into a virtual base by the merge.
- **Code:** `crates/folt-core/src/history/ancestry.rs:10` (`MergeBase`); `crates/folt-core/src/history/ancestry.rs:40` (`merge_base`)
- **Related:** [ancestor](#ancestor), [commit](#commit), [base](#base).
- **Not:** The placement base, which records a content hash and file signature, or a merge operation.
- **Status:** decided

### virtual base

- **Layer:** History
- **Definition:** In-memory content produced by folding several best common ancestors from left to right in object id byte order for a merge. Each pair uses its merge base content, recursively folding several merge bases and using empty bytes when there is none. Text conflicts remain as conflict marker lines in these bytes; a binary conflict between the ancestors refuses the merge. No object is stored for the virtual base.
- **Code:** `crates/folt-core/src/ops/history/merge/virtual_base.rs` (`fold`)
- **Related:** [merge](#merge), [merge base](#merge-base), [three-way merge](#three-way-merge), [conflict marker](#conflict-marker).
- **Not:** A stored commit or blob, a placement base, or conflict markers written into a working file.
- **Status:** decided

### ref name

- **Layer:** History
- **Definition:** A portable name for a history ref. Branch and tag names are validated by `RefName::parse`; retention pin names are constructed separately by `pin_name` from the reference parent’s Folio id and the commit id.
- **Code:** `crates/folt-core/src/ref_name/name.rs:12` (`RefName`); `crates/folt-core/src/ref_name/name.rs:62` (`pin_name`)
- **Related:** [branch](#branch), [tag](#tag), [pin (retention ref)](#pin-retention-ref), [Folio id](#folio-id).
- **Not:** A folio-name, declared reference alias or object id.
- **Status:** decided

### branch

- **Layer:** History
- **Definition:** A named ref under `refs/heads/` pointing to a commit of one Folio. The fixed default branch is `main`, and a placement’s `head` stores the branch name it follows.
- **Code:** `crates/folt-core/src/ref_name/kind.rs:6` (`RefKind`); `crates/folt-core/src/config/names.rs:76` (`DEFAULT_BRANCH`)
- **Related:** [commit](#commit), [tip](#tip), [placement](#placement), [checkout](#checkout).
- **Not:** The working file `folio.main` or a Git branch of this repository; ref kind means the ref kind enum, not the object or placement kind enums.
- **Status:** decided

### tag

- **Layer:** History
- **Definition:** A named ref under `refs/tags/` that can point to a commit directly or to a tag object carrying a target, name, tagger, time and message.
- **Code:** `crates/folt-core/src/ref_name/kind.rs:6` (`RefKind`); `crates/folt-core/src/object/tag.rs:9` (`Tag`)
- **Related:** [branch](#branch), [commit](#commit), [object](#object).
- **Not:** A branch that advances with commits or a pin reference field.
- **Status:** decided

### pin (retention ref)

- **Layer:** History
- **Definition:** A ref under `refs/pins/` that retains a commit in the child Folio’s history. Its name combines the referring parent’s Folio id and the commit id.
- **Code:** `crates/folt-core/src/ref_name/name.rs:62` (`pin_name`); `crates/folt-core/src/ref_name/kind.rs:6` (`RefKind`)
- **Related:** [commit](#commit), [pin (reference field)](#pin-reference-field), [reference](#reference).
- **Not:** The optional text field of a declared reference.
- **Status:** decided

### tip

- **Layer:** History
- **Definition:** The commit id currently held by a branch ref. A placement records its own starting commit separately, so it can differ from the tip.
- **Code:** `crates/folt-core/src/ops/working.rs:11` (`gather`); `crates/folt-core/src/ops/facts.rs:28` (`Behind`)
- **Related:** [branch](#branch), [commit](#commit), [behind](#behind).
- **Not:** The branch name stored in `head`, a content blob id or an ancestry comparison.
- **Status:** decided

### three-way merge

- **Layer:** History
- **Definition:** A pure combination of supplied merge base, ours and theirs content bytes. Whole-file equality rules run first, then a NUL in the first 8,000 bytes of any input causes a binary conflict with no merged bytes; otherwise line changes combine or produce text containing recorded conflict marker lines.
- **Code:** `crates/folt-core/src/merge/mod.rs` (`merge3`, `MergeResult`)
- **Related:** [conflict marker](#conflict-marker), [blob](#blob).
- **Not:** History traversal, merge base search, a placement base, validation for stage or a commit operation.
- **Status:** decided

### conflict marker

- **Layer:** History
- **Definition:** One of the exact `<<<<<<<`, `=======` and `>>>>>>>` lines written around conflicting text by a three-way merge, with an LF terminator. The result records these lines as bytes in file order; binary conflicts have none.
- **Code:** `crates/folt-core/src/merge/render.rs` (`Render`); `crates/folt-core/src/merge/mod.rs` (`MergeResult`)
- **Related:** [three-way merge](#three-way-merge), [marker](#marker).
- **Not:** A directory Folio marker, object codec byte or registry conflict state.
- **Status:** decided

## Placements and working state

### conflict state

- **Layer:** Placements and working state
- **Definition:** A nullable state on a copy's placement row holding the operation (merge or rebase), the other commit (the other branch tip for a merge or the commit being replayed for a rebase), the exact conflict marker lines and the file blob id before the merge or rebase. Merge conflict state ends by abort or continue; rebase conflict state ends when the stopped rebase finishes or is aborted.
- **Code:** `crates/folt-core/src/placement.rs` (`ConflictState`)
- **Related:** [copy](#copy), [placement](#placement), [conflict marker](#conflict-marker), [merge](#merge).
- **Not:** A conflict marker, a link row field, or recoverable by registry rebuild.
- **Status:** decided

### placement

- **Layer:** Placements and working state
- **Definition:** A registry row identifying where a Folio appears, with a [placement path](#placement-path), Folio id, kind, branch, recorded commit, optional base, optional stage and optional conflict state. The path is the key, and the kind is link, copy or internal.
- **Code:** `crates/folt-core/src/registry/rows.rs:13` (`Placement`); `crates/folt-core/src/placement.rs:9` (`PlacementKind`); `crates/folt-core/src/placement.rs:57` (`PlacementSpec`)
- **Related:** [link](#link), [copy](#copy), [internal row](#internal-row), [base](#base), [stage](#stage).
- **Not:** The file itself or `PlacementSpec`, the in-memory record the file-system layer reads, which has no Folio id or stage.
- **Status:** decided

### placement path

- **Layer:** Placements and working state
- **Definition:** A path whose filesystem spelling is resolved before registry access. Resolution produces an absolute key, canonicalizes the parent and resolves the final component’s on-disk spelling without following that component. A directory Folio resolves to its marker. “Resolved path” means the same.
- **Code:** `crates/folt-core/src/placement_path.rs:17` (`PlacementPath`); `crates/folt-core/src/placement_path.rs:115` (`resolve`)
- **Related:** [placement](#placement), [registry](#registry), [directory Folio](#directory-folio), [marker](#marker).
- **Not:** An unresolved input spelling or the target obtained by following the final symbolic link.
- **Status:** decided

### link

- **Layer:** Placements and working state
- **Definition:** A placement whose path is a symbolic link to `folio.main`, always on `main` and without a base, recorded commit or stage of its own. Working operations through an intact link use the internal row.
- **Code:** `crates/folt-core/src/placement.rs:11` (`Link`); `crates/folt-core/src/ops/working.rs:37` (`resolve_working`); `crates/folt-core/src/placement_fs.rs:199` (`link_target`)
- **Related:** [placement](#placement), [internal row](#internal-row), [copy](#copy), [drift](#drift).
- **Not:** A Markdown link, hard link or declared reference.
- **Status:** decided

### copy

- **Layer:** Placements and working state
- **Definition:** A placement whose path holds a regular file with its own bytes and working state. It is the default user placement kind and can follow a branch independently of other copies.
- **Code:** `crates/folt-core/src/placement.rs:11` (`Copy`); `crates/folt-core/src/placement.rs:17` (`DEFAULT`)
- **Related:** [placement](#placement), [base](#base), [stage](#stage), [behind](#behind).
- **Not:** A definition of duplicating a Folio’s identity; that remains open in [#16](https://github.com/Folt-CLI/folt/issues/16).
- **Status:** decided

### internal row

- **Layer:** Placements and working state
- **Definition:** The registry placement of kind internal for `<home>/folios/<Folio id>/folio.main`, constrained to branch `main`. It holds that file’s working state, shared by links, and is never a user-selected placement kind.
- **Code:** `crates/folt-core/src/registry/rows.rs:53` (`internal_placement`); `crates/folt-core/src/placement.rs:12` (`Internal`)
- **Related:** [placement](#placement), [link](#link), [branch](#branch), [Folio directory](#folio-directory).
- **Not:** The file itself: call the file `folio.main` and the row the internal row on `main`.
- **Status:** decided

### base

- **Layer:** Placements and working state
- **Definition:** The content hash and file signature captured when a copy or internal working file is created or refreshed. The signature contains size, modification time, change time and inode, with unavailable metadata represented as absent.
- **Code:** `crates/folt-core/src/placement.rs:86` (`PlacementBase`); `crates/folt-core/src/fsx/signature.rs:5` (`Signature`)
- **Related:** [copy](#copy), [internal row](#internal-row), [drift](#drift), [stage](#stage).
- **Not:** A merge base, PR base branch or name prefix before a numeric suffix; links have no base.
- **Status:** decided

### observation

- **Layer:** Placements and working state
- **Definition:** The caller-supplied description of what was found at a placement path: Missing, IntactLink, OtherLink (with its target), File (with its signature), Directory or NotAFile.
- **Code:** `crates/folt-core/src/placement.rs:67` (`Observation`)
- **Related:** [placement path](#placement-path), [signature](#signature), [facts](#facts), [drift](#drift).
- **Not:** A drift decision, content hash or registry placement kind.
- **Status:** decided

### signature

- **Layer:** Placements and working state
- **Definition:** File metadata captured with a base and checked before applying a move: size, modification time, change time and inode. Unavailable metadata is represented as absent.
- **Code:** `crates/folt-core/src/fsx/signature.rs:5` (`Signature`)
- **Related:** [base](#base), [observation](#observation), [copy](#copy).
- **Not:** A content hash or cryptographic signature.
- **Status:** decided

### drift

- **Layer:** Placements and working state
- **Definition:** The result of comparing a copy or internal working file with its base, or observing a link. The states are InSync, PlacementEdited, Gone, Detached and Unusable.
- **Code:** `crates/folt-core/src/placement.rs:78` (`Drift`); `crates/folt-core/src/placement.rs:114` (`classify`)
- **Related:** [base](#base), [link](#link), [copy](#copy), [behind](#behind).
- **Not:** Whether a branch tip moved; the working-status edit enum in `ops::status` means Clean or Edited, while the front matter edit type represents a byte-span replacement.
- **Status:** decided

### stage

- **Layer:** Placements and working state
- **Definition:** To capture working bytes as a blob, record its hash and size for the next commit, and rebuild that Folio branch’s cached declared references. Bytes equal to the base clear the stage; later changes to staged bytes show StagedThenModified.
- **Code:** `crates/folt-core/src/ops/stage/mod.rs:14` (`stage`); `crates/folt-core/src/placement.rs:93` (`StagedBlob`); `crates/folt-core/src/ops/status.rs:20` (`Staged`)
- **Related:** [blob](#blob), [commit](#commit), [unstage](#unstage), [refs table](#refs-table).
- **Not:** Git staging or a development workflow stage; staging does not change the base.
- **Status:** decided

### unstage

- **Layer:** Placements and working state
- **Definition:** To clear a placement’s recorded stage without reading or changing the working file. This operation does not rebuild the cached references.
- **Code:** `crates/folt-core/src/ops/stage/mod.rs:62` (`unstage`)
- **Related:** [stage](#stage), [placement](#placement), [refs table](#refs-table).
- **Not:** Discarding file edits, deleting a blob or resetting the branch.
- **Status:** decided

### behind

- **Layer:** Placements and working state
- **Definition:** A comparison between a placement’s recorded commit and its branch tip. Behind means both exist and differ; the other results are UpToDate, NoHistory, Unrecorded and MissingTip.
- **Code:** `crates/folt-core/src/ops/facts.rs:28` (`Behind`); `crates/folt-core/src/ops/status.rs:34` (`judge_working`)
- **Related:** [tip](#tip), [branch](#branch), [drift](#drift), [checkout](#checkout).
- **Not:** Proof that one commit is an ancestor of another; the current comparison does not walk history.
- **Status:** decided

### checkout

- **Layer:** Placements and working state
- **Definition:** To move a copy or internal row to a branch tip through the placement move rules, resolving an intact link to its internal row first. Internal rows can only check out `main`; an edited working file requires explicit discard permission only when its content differs from the target commit’s content, and can be checked out without discard when it already matches.
- **Code:** `crates/folt-core/src/ops/checkout.rs:44` (`checkout_placement`); `crates/folt-core/src/ops/checkout.rs:24` (`resolve`); `crates/folt-core/src/ops/placement/move_.rs:38` (`judge_move`)
- **Related:** [branch](#branch), [tip](#tip), [copy](#copy), [internal row](#internal-row).
- **Not:** Checking out a tag or detached commit id, or moving the branch ref itself.
- **Status:** decided

## Front matter and references

### front matter

- **Layer:** Front matter and references
- **Definition:** The optional YAML-subset block at the start of Markdown content, after an optional UTF-8 BOM, opens with a `---` line and closes with a `---` or `...` line. Its closing delimiter must start before byte 65536; Folt edits owned keys while preserving foreign content.
- **Code:** `crates/folt-core/src/front_matter/locate.rs:10` (`locate`); `crates/folt-core/src/config/limits.rs:4` (`SCAN_LIMIT`)
- **Related:** [owned key](#owned-key), [folio-name](#folio-name), [reference](#reference), [marker](#marker).
- **Not:** General YAML support or a separate metadata file.
- **Status:** decided

### scan

- **Layer:** Front matter and references
- **Definition:** The private `front_matter::scan` module containing line, whitespace, punctuation and flow-boundary helpers used to inspect front matter bytes without building nodes.
- **Code:** `crates/folt-core/src/front_matter/scan.rs:2` (`Line`)
- **Related:** [front matter](#front-matter), [scan limit](#scan-limit), [tree](#tree), [explicit key](#explicit-key).
- **Not:** The scan limit or a general YAML parser.
- **Status:** decided

### tree

- **Layer:** Front matter and references
- **Definition:** The private `front_matter::tree` module containing `Block`, `Node` and `build`, which builds the front matter syntax tree from scan helpers while retaining original byte spans and resolving explicit keys.
- **Code:** `crates/folt-core/src/front_matter/tree.rs:42` (`build`)
- **Related:** [front matter](#front-matter), [scan](#scan), [Node (syntax tree node)](#node-syntax-tree-node).
- **Not:** A general YAML representation, a directory hierarchy or a history object.
- **Status:** decided

### Node (syntax tree node)

- **Layer:** Front matter and references
- **Definition:** A top-level front matter syntax tree node carrying its decoded key, ambiguity flag and original byte ranges for the key spelling, value, comment, continuation and entire node. All ranges are offsets into the input within the block body; foreign values remain opaque.
- **Code:** `crates/folt-core/src/front_matter/tree.rs:14` (`Node`)
- **Related:** [front matter](#front-matter), [tree](#tree), [owned key](#owned-key), [explicit key](#explicit-key).
- **Not:** A Folio, a declared reference entry or a decoded general YAML value.
- **Status:** decided

### scan limit

- **Layer:** Front matter and references
- **Definition:** The number of leading bytes scanned for a front matter block: 65,536 (`64 * 1024`). The closing delimiter must start before this boundary; readers can take eight extra bytes to recognize a delimiter crossing it.
- **Code:** `crates/folt-core/src/config/limits.rs:4` (`SCAN_LIMIT`); `crates/folt-core/src/front_matter/locate.rs:10` (`locate`)
- **Related:** [front matter](#front-matter), [Folio](#folio).
- **Not:** A size limit on a Folio.
- **Status:** decided

### marker

- **Layer:** Front matter and references
- **Definition:** The `__folio__.md` file anchoring a directory Folio and carrying its Markdown content and front matter. Registration creates it when missing and can insert a missing folio-name into an existing marker.
- **Code:** `crates/folt-core/src/config/names.rs:40` (`MARKER_FILE`); `crates/folt-core/src/ops/register/plan.rs:51` (`creates_marker`)
- **Related:** [directory Folio](#directory-folio), [front matter](#front-matter), [register](#register).
- **Not:** A workspace `.folt/`, home format file, object codec byte, conflict marker or build-skip marker.
- **Status:** decided

### owned key

- **Layer:** Front matter and references
- **Definition:** A front matter key reserved for Folt: `folio-id`, `folio-name` or `folio-references`. Folt validates these keys and rejects spellings or structures that could hide one; it does not write `folio-id` today.
- **Code:** `crates/folt-core/src/config/names.rs:97` (`OWNED`)
- **Related:** [front matter](#front-matter), [Folio id](#folio-id), [folio-name](#folio-name), [reference](#reference).
- **Not:** A foreign key, or the older `references` spelling of `folio-references`.
- **Status:** decided

### explicit key

- **Layer:** Front matter and references
- **Definition:** A YAML key introduced by the `? key` syntax, with `?` followed by a space, a tab or the end of the line. The front matter parser recognizes this syntax separately from an ordinary key.
- **Code:** `crates/folt-core/src/front_matter/keys.rs:10` (`explicit_key`)
- **Related:** [front matter](#front-matter), [owned key](#owned-key).
- **Not:** A user-given name (explicit name) or registration confirmation (explicit confirmation).
- **Status:** decided

### reference

- **Layer:** Front matter and references
- **Definition:** A declared relationship from one Folio to another under `folio-references`, keyed by an alias and naming exactly one target name or id, with an optional pin field. Staging caches declared references per parent Folio and branch.
- **Code:** `crates/folt-core/src/front_matter/reference/mod.rs:20` (`Reference`); `crates/folt-core/src/registry/tx/references.rs:53` (`rebuild_references`)
- **Related:** [alias](#alias), [pin (reference field)](#pin-reference-field), [unresolved reference](#unresolved-reference), [refs table](#refs-table).
- **Not:** An on-disk history ref or a computed Markdown-body link; local path selection remains open in [#28](https://github.com/Folt-CLI/folt/issues/28).
- **Status:** decided

### alias

- **Layer:** Front matter and references
- **Definition:** The key assigned to a declared reference inside one parent’s `folio-references` block. It is unique within that block and is stored as the reference row’s key.
- **Code:** `crates/folt-core/src/front_matter/reference/mod.rs:21` (`alias`); `crates/folt-core/src/registry/references.rs:22` (`key`)
- **Related:** [reference](#reference), [refs table](#refs-table), [folio-name](#folio-name).
- **Not:** A Folio name, symbolic link or the older local-path alias concept.
- **Status:** decided

### pin (reference field)

- **Layer:** Front matter and references
- **Definition:** The optional pin text attached to a declared reference. The parser and registry currently preserve it as opaque text; resolving tags and storing validated commit hashes is pending work.
- **Code:** `crates/folt-core/src/front_matter/reference/mod.rs:24` (`pin`); `crates/folt-core/src/registry/references.rs:26` (`pin`)
- **Related:** [reference](#reference), [pin (retention ref)](#pin-retention-ref), [commit](#commit).
- **Not:** A retention ref or a commit hash already validated by the current stage operation; [#13](https://github.com/Folt-CLI/folt/issues/13) supplies the intended model and [#152](https://github.com/Folt-CLI/folt/issues/152) owns its implementation.
- **Status:** decided

### unresolved reference

- **Layer:** Front matter and references
- **Definition:** A cached reference whose name does not resolve to a registered Folio. Its row keeps the target name in child_label and an empty child id; edge is an informal synonym for reference.
- **Code:** `crates/folt-core/src/registry/references.rs:21` (`ReferenceRow`); `crates/folt-core/src/registry/tx/references.rs:53` (`rebuild_references`)
- **Related:** [reference](#reference), [alias](#alias), [refs table](#refs-table).
- **Not:** An undecodable front matter key, which the parser calls an unresolved key.
- **Status:** decided

### refs table

- **Layer:** Front matter and references
- **Definition:** The registry table caching declared references, keyed by parent Folio id, branch and alias key. Staging replaces that branch’s rows with parsed targets, labels and optional pin text.
- **Code:** `crates/folt-core/src/registry/schema.rs:39` (`refs`); `crates/folt-core/src/registry/tx/references.rs:53` (`rebuild_references`)
- **Related:** [registry](#registry), [reference](#reference), [stage](#stage), [unresolved reference](#unresolved-reference).
- **Not:** The `refs/` directory or the history ref store of branches, tags and retention pins.
- **Status:** decided

## Operations

### register

- **Layer:** Operations
- **Definition:** To start managing explicit paths by creating Folio identities, names, stored content and initial copy and internal rows in one registry transaction. Markdown paths receive a missing folio-name; one refused path blocks the batch, and registration creates no initial commit or ref.
- **Code:** `crates/folt-core/src/ops/register/plan.rs:88` (`plan_register`); `crates/folt-core/src/ops/register/apply/mod.rs:15` (`apply_register`)
- **Related:** [Folio](#folio), [folio-name](#folio-name), [placement](#placement), [marker](#marker), [plan and apply](#plan-and-apply).
- **Not:** Recursive discovery, a Git add or an initial history commit.
- **Status:** decided

### plan and apply

- **Layer:** Operations
- **Definition:** The operation pattern in which facts are read, judged into an allowed plan or refusal, then rechecked before writes. Callers hold the home lock across gathering, judging and applying history and placement changes; registration apply takes the lock and replans.
- **Code:** `crates/folt-core/src/ops/history/commit/gather.rs:21` (`gather_commit`); `crates/folt-core/src/ops/history/commit/judge.rs:10` (`judge_commit`); `crates/folt-core/src/ops/history/commit/apply.rs:31` (`apply_commit`); `crates/folt-core/src/ops/register/apply/mod.rs:15` (`apply_register`)
- **Related:** [refusal](#refusal), [home lock](#home-lock), [register](#register), [prune](#prune).
- **Not:** The CI plan job, a promise that every apply acquires its own lock, or an Implementation plan issue section.
- **Status:** decided

### facts

- **Layer:** Operations
- **Definition:** The caller-gathered inputs to a judge function, represented by `PlacementFacts`, `CommitFacts`, `PruneFacts` or `ResetFacts`. They carry the observations, registry rows, hashes and history information required by the particular decision.
- **Code:** `crates/folt-core/src/ops/facts.rs:13` (`PlacementFacts`); `crates/folt-core/src/ops/history/commit/gather.rs:11` (`CommitFacts`); `crates/folt-core/src/ops/prune/model.rs:14` (`PruneFacts`); `crates/folt-core/src/ops/history/reset.rs:14` (`ResetFacts`)
- **Related:** [plan and apply](#plan-and-apply), [observation](#observation), [placement](#placement), [refusal](#refusal).
- **Not:** The resulting plan or refusal, or writes performed by apply.
- **Status:** decided

### refusal

- **Layer:** Operations
- **Definition:** A domain decision that a requested operation is not allowed under the observed [facts](#facts). Placement rules represent it as a path plus a reason; history and registration have their own refusal types.
- **Code:** `crates/folt-core/src/ops/refusal.rs:31` (`PlacementRefusal`); `crates/folt-core/src/ops/refusal.rs:6` (`RefusalReason`); `crates/folt-core/src/ops/history/refusal.rs:6` (`HistoryRefusal`); `crates/folt-core/src/ops/register/refusal.rs:18` (`RegisterRefusalReason`)
- **Related:** [plan and apply](#plan-and-apply), [placement](#placement), [register](#register).
- **Not:** One shared error type: placement rules use `PlacementRefusal` and history uses `HistoryRefusal`.
- **Status:** decided

### rename

- **Layer:** Operations
- **Definition:** To change a Folio’s registered name and, when its internal content has a name to replace, update that content and commit on `main`. Copies retain their bytes and bases, and apply checks referrers before changing the name.
- **Code:** `crates/folt-core/src/ops/rename/plan.rs:16` (`RenamePlan`); `crates/folt-core/src/ops/rename/plan.rs:47` (`plan_rename`); `crates/folt-core/src/ops/rename/apply.rs:17` (`apply_rename`)
- **Related:** [folio-name](#folio-name), [internal row](#internal-row), [commit](#commit), [reference](#reference).
- **Not:** Moving a path, rewriting parent files or changing the Folio id.
- **Status:** decided

### prune

- **Layer:** Operations
- **Definition:** To report or drop absent external placement rows whose parent directories exist, keeping internal rows and leaving files and objects untouched. It defaults to a dry run, rechecks before deletion and requires confirmation for mass deletion.
- **Code:** `crates/folt-core/src/ops/prune/judge.rs:7` (`judge`); `crates/folt-core/src/ops/prune/apply.rs:65` (`prune_placements`)
- **Related:** [placement](#placement), [internal row](#internal-row), [stage](#stage), [home lock](#home-lock).
- **Not:** Object garbage collection or Folio deletion; a missing path alone does not settle the lifecycle rules in [#15](https://github.com/Folt-CLI/folt/issues/15).
- **Status:** decided

### rebase

- **Layer:** Operations
- **Definition:** A plan and apply operation for one Folio and branch that replays commits reachable from its tip but not from a chosen destination commit, drops merge commits and uses reset to advance the branch and move its placements once. Tags and retention pins stay on the original commits and are reported. A parentless commit in the range is refused. A text conflict stops a rebase run from a copy; a conflict without a copy or a binary conflict is refused.
- **Code:** `crates/folt-core/src/ops/history/rebase.rs` (`RebaseFacts`, `RebasePlan`, `LeftBehind`, `judge_rebase`)
- **Related:** [replay](#replay), [branch](#branch), [plan and apply](#plan-and-apply).
- **Status:** decided

### replay

- **Layer:** Operations
- **Definition:** Applying an ordinary commit's content change to the accumulated destination content with a three-way merge using the original parent's content. Rebase orders commits parent-first with object id byte order as the tie-break, preserves author, time, message, body and group, and chains each new commit to the previous result. A text conflict stops a rebase run from a copy at the original commit id; without a copy, or for a binary conflict, it refuses the operation with that id.
- **Code:** `crates/folt-core/src/ops/history/rebase/replay.rs` (`replay`)
- **Related:** [rebase](#rebase), [three-way merge](#three-way-merge), [commit](#commit).
- **Status:** decided

### stopped rebase

- **Layer:** Operations
- **Definition:** Durable progress for one Folio whose rebase has stopped at a replay conflict from a copy. The registry table holds the branch, copy path, original tip, destination, remaining commits, current replay and new tip so far. Its copy has a rebase conflict state. Continue uses the resolved working bytes for the current replay, then replays the remaining commits and either stops again or advances the branch once and moves its placements. Abort restores the pre-rebase file blob and removes the progress and conflict state; edited conflict content requires discard. Durable progress also recovers interrupted conflict-file publication and final placement movement.
- **Code:** `crates/folt-core/src/ops/history/rebase/stopped.rs`
- **Related:** [rebase](#rebase), [replay](#replay), [conflict state](#conflict-state), [registry](#registry).
- **Status:** decided

### publish

- **Layer:** Operations
- **Definition:** To make prepared filesystem content visible at its final path. Folio directory creation renames a temporary directory to its final name; registration name writes rename a temporary file over the working file; a new copy placement is published by hard link with a copy fallback. Publication precedes the final directory sync.
- **Code:** `crates/folt-core/src/folio/dir/create.rs:47` (`build_and_publish`); `crates/folt-core/src/fsx/atomic.rs:12` (`atomic_rewrite`); `crates/folt-core/src/placement_fs.rs:105` (`copy_content`)
- **Related:** [Folio directory](#folio-directory), [register](#register), [plan and apply](#plan-and-apply).
- **Not:** Publishing this repository or a guarantee that the subsequent durability step has succeeded.
- **Status:** decided

### home lock

- **Layer:** Operations
- **Definition:** The exclusive file-lock guard coordinating Folt writers in one home. It must cover each operation’s required reads, decisions and writes, with exclusive guard access for operations that require it.
- **Code:** `crates/folt-core/src/home/lock.rs:156` (`HomeLock`)
- **Related:** [home](#home), [plan and apply](#plan-and-apply), [register](#register), [prune](#prune).
- **Not:** A filesystem lock against external editors or permission to share one implementation worktree.
- **Status:** decided

## Code structure

### StepHook

- **Layer:** Code structure
- **Definition:** The crate-private `StepHook<S, E>` trait observes an operation step through `on_step`, taking payload `S` and returning `Result<(), E>`. `NoHook` implements it for every payload and error type and always returns `Ok(())`; any `FnMut(S) -> Result<(), E>` implements it by calling the closure.
- **Code:** `crates/folt-core/src/ops/step_hook.rs`
- **Related:** [ops](#ops), [plan and apply](#plan-and-apply).
- **Not:** A change to operation step order or payloads.
- **Status:** decided

### fsx

- **Layer:** Code structure
- **Definition:** The single module that owns file-system writes (temporary files, atomic rename, directory sync and mode setting) and the `FileSystem` trait with a real and a fault-injecting implementation.
- **Code:** `crates/folt-core/src/fsx/mod.rs:22` (`FileSystem`); `crates/folt-core/src/fsx/fault.rs` (`FaultFileSystem`)
- **Related:** [publish](#publish).
- **Not:** Raw `std::fs` mutations elsewhere.
- **Status:** decided

### ops

- **Layer:** Code structure
- **Definition:** The module tree of operations, with `ops::working` gathering and resolving working files, `ops::status` judging their status, and stage, history, register, rename, checkout and prune operations following plan and apply.
- **Code:** `crates/folt-core/src/ops/mod.rs:1`; `crates/folt-core/src/ops/working.rs:11` (`gather`); `crates/folt-core/src/ops/status.rs:34` (`judge_working`)
- **Related:** [facts](#facts), [stage](#stage), [unstage](#unstage), [behind](#behind), [register](#register), [rename](#rename), [checkout](#checkout), [prune](#prune), [plan and apply](#plan-and-apply).
- **Not:** The CLI commands.
- **Status:** decided

### test_support

- **Layer:** Code structure
- **Definition:** The shared test fixtures module, enabled by the `test-support` Cargo feature of `folt-core` and by `cfg(test)`.
- **Code:** `crates/folt-core/src/test_support/mod.rs`
- **Related:** none.
- **Not:** The `tests/` crate itself.
- **Status:** decided

### Settings

- **Layer:** Code structure
- **Definition:** The typed runtime settings of Folt (for example `large_file_bytes`), with defaults and optional environment overrides read through Environment.
- **Code:** `crates/folt-core/src/config/settings.rs:26` (`Settings`)
- **Related:** none.
- **Not:** Compile-time constants, which live in `config::names`, `config::limits` and `config::formats`.
- **Status:** decided

### FileSettings

- **Layer:** Code structure
- **Definition:** The values read from the Folt home's `config.toml`, before the Environment and the defaults are applied; `Settings::resolve` turns it into Settings.
- **Code:** `crates/folt-core/src/config/settings.rs:17` (`FileSettings`)
- **Related:** [Settings](#settings), [Environment](#environment), [home](#home).
- **Not:** The resolved Settings, or the `config.toml` file itself.
- **Status:** decided

### Environment

- **Layer:** Code structure
- **Definition:** The only reader of the process environment, the OS home directory and the current directory; every other module receives values from it.
- **Code:** `crates/folt-core/src/config/env.rs:15` (`Environment`)
- **Related:** [home](#home).
- **Not:** The Folt home.
- **Status:** decided

### TempFile

- **Layer:** Code structure
- **Definition:** A guard that owns a temporary file in the home `tmp/` and removes it unless it was published.
- **Code:** `crates/folt-core/src/fsx/temp.rs` (`TempFile`)
- **Related:** [home](#home), [publish](#publish).
- **Not:** A published file.
- **Status:** decided

### Rollback

- **Layer:** Code structure
- **Definition:** A guard that restores rewritten files and removes the markers and Folio directories this call created when an operation fails before it completes.
- **Code:** `crates/folt-core/src/ops/rollback.rs` (`Rollback`)
- **Related:** none.
- **Not:** Rollback names the guard; restore names the action it performs. See the conflict row for rollback in Terms in conflict.
- **Status:** decided

## Process

### Question

- **Layer:** Process
- **Definition:** An issue whose outcome is a decision and whose derived work belongs in child issues. An L is always a Question and is analysed with the developer; an M Question is analysed automatically, its decision is selected by policy unless a trigger fires, and its children are created without a further request. A Question can be Done with Disposition Answered before its children close, but cannot itself close until they all close.
- **Code:** none (process term; see [issues/rules.md](docs/dev/issues/rules.md))
- **Related:** [work item](#work-item), [child](#child), [Disposition](#disposition), [size](#size).
- **Not:** An unselected agent recommendation or permission to close a parent with open children.
- **Status:** decided

### work item

- **Layer:** Process
- **Definition:** An issue for bounded work, with exactly Summary, Scope, Analysis, Solution and Details. Summary and Scope are filled at creation; the size template determines analysis, review and solution readiness.
- **Code:** none (process term; see [issues/rules.md](docs/dev/issues/rules.md))
- **Related:** [size](#size), [issue type](#issue-type), [Question](#question).
- **Not:** An Epic’s Objective-only body or the incident report format.
- **Status:** decided

### Epic

- **Layer:** Process
- **Definition:** An XL release issue that groups work, titled `<version> -- Folt` with only an Objective in its body. It needs no analysis or review of its own and closes with Disposition Released after all children close.
- **Code:** none (process term; see [issues/sizes/xl-epic.md](docs/dev/issues/sizes/xl-epic.md))
- **Related:** [parent](#parent), [child](#child), [milestone](#milestone), [size](#size).
- **Not:** A directly implemented XL work item; its Status path and Component count remain unspecified in the working templates.
- **Status:** decided

### incident

- **Layer:** Process
- **Definition:** A report recording a problem, observed evidence and user impact. Investigation, mitigation and permanent fixes are separate linked work items.
- **Code:** none (process term; see [incidents.md](docs/dev/issues/incidents.md))
- **Related:** [work item](#work-item), [issue type](#issue-type).
- **Not:** The implementation ticket for the fix or an assumed root cause.
- **Status:** decided

### orchestrator

- **Layer:** Process
- **Definition:** The role that analyses work, hands findings to implementation agents, runs the gate and delivers commits and pull requests. The developer selects solutions when a trigger fires (otherwise the policy selects) and merges, unless explicitly delegating a particular merge.
- **Code:** none (process term; see [issues/rules.md](docs/dev/issues/rules.md))
- **Related:** [gate](#gate), [worktree](#worktree), [Question](#question).
- **Not:** The implementation agent, whose role is to implement and fix.
- **Status:** decided

### implementation agent

- **Layer:** Process
- **Definition:** The agent that implements an implementation scope in a worktree; it does not commit, push, run the gate or analyse.
- **Code:** none (process term; see `docs/dev/agents/`)
- **Related:** [implementation scope](#implementation-scope), [worktree](#worktree), [orchestrator](#orchestrator), [gate](#gate).
- **Not:** The orchestrator.
- **Status:** decided

### analysis agent

- **Layer:** Process
- **Definition:** The read-only agent that drafts findings, options, a recommendation with its trigger check and the scope of the selected option, and never selects a solution.
- **Code:** none (process term; see `docs/dev/agents/`)
- **Related:** [orchestrator](#orchestrator), [implementation scope](#implementation-scope), [Question](#question).
- **Not:** The orchestrator or the developer.
- **Status:** decided

### review agent

- **Layer:** Process
- **Definition:** The read-only agent that reviews a diff and reports findings and runs nothing.
- **Code:** none (process term; see `docs/dev/agents/`)
- **Related:** [orchestrator](#orchestrator), [implementation agent](#implementation-agent), [gate](#gate).
- **Not:** The developer's review decision.
- **Status:** decided

### implementation scope

- **Layer:** Process
- **Definition:** The executable scope of one ticket: the allowed files with their test files, numbered scenarios, what not to change and the verification. For M and Questions it is the scope of the selected option, attached as `<N>-solution.md`; for S it is derived by scoping and not attached.
- **Code:** none (process term; see `docs/dev/agents/`)
- **Related:** [implementation agent](#implementation-agent), [analysis agent](#analysis-agent), [work item](#work-item).
- **Not:** The Scope section of a ticket or the scope of an option nobody selected.
- **Status:** decided

### Fugue agent

- **Layer:** Process
- **Definition:** An agent that Fugue starts for one step of its flow, such as planning, implementing or reviewing a ticket. It follows its Fugue prompt instead of a role file; one that commits runs the checks listed in `AGENTS.md` before each commit.
- **Code:** none (process term; see [AGENTS.md](AGENTS.md#agents-started-by-fugue))
- **Related:** [role file](#role-file), [orchestrator](#orchestrator).
- **Not:** The implementation agent, analysis agent or review agent of a role file.
- **Status:** decided

### role file

- **Layer:** Process
- **Definition:** A file under `docs/dev/agents/` holding the guidance of one agent role.
- **Code:** none (process term; see `docs/dev/agents/`)
- **Related:** [analysis agent](#analysis-agent), [implementation agent](#implementation-agent), [review agent](#review-agent), [orchestrator](#orchestrator).
- **Not:** `AGENTS.md`, which only dispatches.
- **Status:** decided

### scoping

- **Layer:** Process
- **Definition:** The short analysis of an S ticket at the start of its run. It decides nothing: it reads the ticket, the parent Question's findings and the current code, and returns the allowed files, the scenarios and the verification. It stops and re-sizes the ticket to M when the ticket does not fit the code or leaves a design question open.
- **Code:** none (process term; see [issues/rules.md](docs/dev/issues/rules.md))
- **Related:** [size](#size), [implementation scope](#implementation-scope), [trigger](#trigger), [policy selection](#policy-selection).
- **Not:** The Scope section of a ticket or the full analysis of an M, which recommends a solution.
- **Status:** decided

### trigger

- **Layer:** Process
- **Definition:** One of four observable reasons to ask the developer during analysis: materially ambiguous requirements, meaningfully different user-visible behaviour, a significant architectural commitment, or a destructive or hard-to-reverse change. The analysis records for each whether it fired, with one line of evidence.
- **Code:** none (process term; see [issues/rules.md](docs/dev/issues/rules.md))
- **Related:** [policy selection](#policy-selection), [scoping](#scoping), [size](#size).
- **Not:** A confidence score reported by an agent, a CI trigger or a workflow event.
- **Status:** decided

### policy selection

- **Layer:** Process
- **Definition:** The recording of an analysis recommendation as the selected solution when no trigger fired, with the reason, as made by policy and not by an agent.
- **Code:** none (process term; see [issues/rules.md](docs/dev/issues/rules.md))
- **Related:** [trigger](#trigger), [Question](#question), [analysis agent](#analysis-agent).
- **Not:** The developer's selection or an agent choosing a solution.
- **Status:** decided

### worktree

- **Layer:** Process
- **Definition:** A dedicated Git working directory for one issue branch where implementation takes place. Concurrent issue work uses separate worktrees.
- **Code:** none (process term; see [workflow.md](docs/dev/delivery/workflow.md))
- **Related:** [work item](#work-item), [orchestrator](#orchestrator), [gate](#gate).
- **Not:** The primary checkout or the external files Folt manages as placements.
- **Status:** decided

### gate

- **Layer:** Process
- **Definition:** The required local verification the orchestrator runs before a push, with every required command passing. The CI gate separately requires a successful plan and successful or explicitly planned skipped checks.
- **Code:** none (process term; see [testing.md](docs/dev/delivery/testing.md))
- **Related:** [orchestrator](#orchestrator), [worktree](#worktree).
- **Not:** A read-only review or an unperformed checklist; the Testing guide defines the commands.
- **Status:** decided

### size

- **Layer:** Process
- **Definition:** The ticket’s scope category: XS is self-descriptive, S has its decision made and is scoped, M needs full analysis and review, L is a Question split into children, and XL is an Epic. XS has no analysis and no review; S has scoping and no review; M has full analysis and review; L is analysed interactively and has no review of its own.
- **Code:** none (process term; see [issues/rules.md](docs/dev/issues/rules.md))
- **Related:** [work item](#work-item), [Question](#question), [Epic](#epic).
- **Not:** A time estimate or permission to implement L or XL as one change; use the working templates’ current statuses, not the older guide values.
- **Status:** decided

### issue type

- **Layer:** Process
- **Definition:** The issue’s kind of work: Task, Bug, Feature, Question, Epic, Maintenance, Documentation, Incident or Test. Native issue types replace Type labels, and the exact type is used in commit subjects.
- **Code:** none (process term; see [issues/rules.md](docs/dev/issues/rules.md))
- **Related:** [work item](#work-item), [Question](#question), [Epic](#epic), [incident](#incident).
- **Not:** A Component field, priority or size.
- **Status:** decided

### Disposition

- **Layer:** Process
- **Definition:** The issue field recording the outcome before closure, replacing the older Disposition label. A parent may have its Disposition and be Done before closure while children remain open.
- **Code:** none (process term; see [issues/rules.md](docs/dev/issues/rules.md))
- **Related:** [Question](#question), [Epic](#epic), [parent](#parent), [child](#child).
- **Not:** The Status field; current Status values are S0: To Do, S1: In Analysis, S3: Ready For Implementation, S4: In Implementation and S5: Done.
- **Status:** decided

### milestone

- **Layer:** Process
- **Definition:** The release assignment required on every ticket and pull request. Use the release milestone for the work, currently `0.1.0`, or `Backlog` otherwise.
- **Code:** none (process term; see [issues/rules.md](docs/dev/issues/rules.md))
- **Related:** [Epic](#epic), [work item](#work-item).
- **Not:** A parent relationship, priority or Status.
- **Status:** decided

### parent

- **Layer:** Process
- **Definition:** The issue that groups another issue through a native parent relationship. Derived work belongs under its Question; otherwise use an existing delivery group or release Epic unless instructed otherwise.
- **Code:** none (process term; see [issues/rules.md](docs/dev/issues/rules.md))
- **Related:** [child](#child), [Question](#question), [Epic](#epic).
- **Not:** A dependency ordering or the parent Folio of a declared reference; qualify that as reference parent.
- **Status:** decided

### child

- **Layer:** Process
- **Definition:** An issue grouped under a parent through the native child relationship. A parent cannot close until all children close, and actual prerequisites use separate dependency links.
- **Code:** none (process term; see [issues/rules.md](docs/dev/issues/rules.md))
- **Related:** [parent](#parent), [work item](#work-item), [Question](#question).
- **Not:** A reference target Folio; qualify that as reference child.
- **Status:** decided

## Terms in conflict

These rows distinguish existing meanings and link to defined terms without selecting future behavior. Issue links refer to Folt-CLI/folt, including tickets originally linked under Bojan-Ivanovski/folt in the findings. Type renames belong to [#178](https://github.com/Folt-CLI/folt/issues/178).

| Term | Meanings found | Decided meaning, or open Question |
| --- | --- | --- |
| destination | Path a Folio is placed at in register; target of a write elsewhere | Qualify destination as the path a Folio is placed at in [register](#register); otherwise say target. |
| explicit | YAML `? key` syntax; user-given name; registration confirmation | [Explicit key](#explicit-key) means the YAML syntax; explicit name means a user-given name; explicit confirmation means registration confirmation. |
| rollback | Test wording for undoing writes; restore in registration code | Say restore, the word used in the code. |
| internal row | Registry row; internal placement; internal file; internal main file; `folio.main` | Internal row means the registry row; `folio.main` means the file. Say the internal row on `main`. |
| stale | Failed ref compare-and-swap; differing branch tip; old child label; reference cache older than edits; obsolete path | Say failed ref update, behind, cached child label or references from the last stage. Merge is implemented here. Rebase has a selected solution in [#74](https://github.com/Folt-CLI/folt/issues/74), but is not implemented here; local path resolution is open: [#28](https://github.com/Folt-CLI/folt/issues/28). |
| name | Folio label; path-derived label; reference target name; child_label; ref name; object hash; path holding a reserved label | Use folio-name for the Folio label, ref name for history refs, and object id for the hash. Upper case works today; lowercase-only policy is open: [#47](https://github.com/Folt-CLI/folt/issues/47). |
| link | Symbolic-link placement; link row; Markdown link; hard link | Link means the symbolic-link placement; qualify Markdown links and hard links. The row records the expected kind even if the filesystem entry changes. |
| copy | Regular-file placement; duplicated Folio or directory; ordinary copying action | Copy means the regular-file placement. Identity after duplication is open: [#16](https://github.com/Folt-CLI/folt/issues/16). |
| main | Folio default branch; `folio.main`; repository release branch | Qualify Folio branch `main`, file `folio.main` and Git branch `main`. |
| stage and staged | Capturing a blob; recorded hash and size; Staged enum; refreshing cached references; issue workflow stage; Git staging | Stage means the Folt working-state operation and its recorded blob; qualify workflow stages and Git staging. |
| base | Placement hash and signature; merge base; PR base branch; name prefix before a suffix | Base means placement content and signature; qualify merge base, PR base branch and name prefix. |
| home | Folt home; OS home; former home after a move; retired workspace marker | Home means the Folt storage directory; qualify OS home and former home. Portability, restore and multi-user rules are open: [#17](https://github.com/Folt-CLI/folt/issues/17). |
| Folio directory and directory Folio | Storage directory in the home; registered user directory | Folio directory means storage; directory Folio means the user directory anchored at a marker. |
| placement and same-named types | Registry Placement and PlacementSpec; working-state and front-matter Edit; `HistoryRefusal` and `PlacementRefusal` and RefusalReason and registration RegisterRefusalReason; RefKind, ObjectKind and PlacementKind | Placement means the registry row; the in-memory record is `PlacementSpec`. Working-state Edit means Clean/Edited; front-matter Edit means a byte-span replacement. Refusal types use `HistoryRefusal` and `PlacementRefusal`; kind enums require module or domain qualification and their renames wait for [#178](https://github.com/Folt-CLI/folt/issues/178). |
| ref, refs, reference, edge, pin | History pointers; registry reference rows; declared relationships; informal edge; retention pin; reference pin field | Reference is the declared relationship, with edge an informal synonym. Distinguish the refs table from history refs and retention pins from opaque reference pin fields; [#152](https://github.com/Folt-CLI/folt/issues/152) implements commit-hash pins. |
| unresolved | Unknown reference target; undecodable front matter key | Use unresolved reference for the cached unknown target, and unresolved key for parser ambiguity. |
| marker | `__folio__.md`; workspace `.folt/`; home format file; codec marker; [conflict markers](#conflict-marker); build-skip marker | Marker means `__folio__.md`; qualify codec and build-skip markers and use [conflict marker](#conflict-marker) for three-way merge output. Workspace and home format markers are retired below. |
| plan and apply | Judged operation plan; dry-run report; CI plan job; forbidden Implementation plan issue section | Plan and apply means the operation pattern; qualify a CI plan. Registration and prune expose dry-run reports; do not add an Implementation plan section to work items. |
| commit | Folt history object or operation; placement’s starting commit id; repository Git commit | Commit means Folt history in domain text; qualify Git commits and a placement’s recorded commit. |
| head, tip, branch | Placement branch name; branch’s current commit; removed Folio HEAD file; Git HEAD | Head is the placement’s branch name, tip is the ref’s commit id, branch is the named history ref. Qualify Git HEAD. |
| registry | SQLite database; retired tracked-roots registry; placement registry as the placements table | Registry means the database; say placements table for that subset. Missing, moved and deleted Folio lifecycle rules are open: [#15](https://github.com/Folt-CLI/folt/issues/15). |
| reference form | Older `references` key; implemented `folio-references` key | The owned key is `folio-references`; its alias maps to exactly one of name or id, with an optional pin. |

## Retired words

These replacements apply to Folt terminology; historical quotations retain their original wording. A Git HEAD or Git index is still qualified as Git.

| Retired word | Current word or representation | Ticket that retired it |
| --- | --- | --- |
| tracked roots | Individually registered Folios and placements | [#27](https://github.com/Folt-CLI/folt/issues/27); absence of tracked roots is explicit in [#15](https://github.com/Folt-CLI/folt/issues/15). |
| `.folt/` marker | Global Folt home, defaulting to the OS home’s `.folt` directory | [#14](https://github.com/Folt-CLI/folt/issues/14). This retires the workspace-marker meaning, not the default directory name. |
| home format marker | format_version in the registry’s folt_metadata table | [#65](https://github.com/Folt-CLI/folt/issues/65). |
| `folio.toml` | Markdown front matter; non-Markdown Folios have no metadata today | [#72](https://github.com/Folt-CLI/folt/issues/72). |
| `record` | Registry Folio format and placement base fields | [#63](https://github.com/Folt-CLI/folt/issues/63) and [#64](https://github.com/Folt-CLI/folt/issues/64). |
| `index` | Placement row’s staged blob hash and size | [#42](https://github.com/Folt-CLI/folt/issues/42). |
| `HEAD` | Placement row’s head branch and recorded commit | [#73](https://github.com/Folt-CLI/folt/issues/73). |
| main side | The internal row on `main` | Wording standardized by [#179](https://github.com/Folt-CLI/folt/issues/179); no earlier code meaning was found. |
