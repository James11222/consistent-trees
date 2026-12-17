# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Consistent Trees (v1.01, `src/version.h`): Peter Behroozi's merger-tree code (arXiv:1110.4370). C99 + OpenMP for the pipeline stages, Perl for orchestration and post-processing. Full user docs: `README.md` (generated from `readme_source/README.tex` via `readme_source/to_md.pl`; `README.pdf` is the same content).

## Build

```bash
make              # builds src/ with -O3, then reruns as `make no-periodic`
make debug        # -g -O
make prof         # -pg
make clean        # note: does not remove every binary (e.g. convert_format, gen_sussing_forests, sort_halo_catalogs)
```

- Requires gcc with OpenMP, 64-bit only (`-m64`). Override compiler with `make CC=...`.
- Binaries are written to the **repo root**, not `src/`. `make no-periodic` builds `*_no_periodic` variants (compiled with `-DNO_PERIODIC`) of `gravitational_consistency`, `find_parents_and_cleanup`, `halo_evolve`, `tidal`, `recalc_tidal_forces`.
- Each binary is a single `main` .c file linked against a shared support set; see the `reg:` target in `src/Makefile` for per-binary source lists. Adding a new support file means adding it to `SUPPORT`/`EXTRA_SUPPORT` or the specific line.
- Separate, independent Makefiles: `read_tree/` (example tree reader, builds `read_tree/read_tree`), `diagnostics/`, `conversions/AHF/` (`get_descendants`).
- No test suite or linter. Validate changes by running the pipeline on a small set of halo catalogs and diffing outputs/statistics.

## Running

All Perl scripts must be run **from the repo root**: they `use lib qw(src)` and invoke binaries as `./name`.

```bash
perl do_merger_tree.pl my.cfg       # periodic box
perl do_merger_tree_np.pl my.cfg    # non-periodic box
perl halo_trees_to_catalog.pl my.cfg  # after trees: builds hlist_<scale>.list catalogs
perl sort_halo_catalogs.pl my.cfg   # optional: sort hlists (calls ./sort_halo_catalogs)
./gen_sussing_forests my.cfg        # optional: Sussing Merger Trees format
./convert_format my.cfg out_*.list  # ASCII <-> binary inputs (for INPUT_FORMAT = BINARY)
```

A single stage can be run directly, e.g. `./gravitational_consistency my.cfg [restart_snapshot_num]` (the optional second arg restarts from that snapshot).

On the Princeton cluster, full pipeline runs belong in Slurm jobs; compile on a login/vis node.

## Pipeline architecture

`do_merger_tree*.pl` runs four stages in order; each reads the previous stage's files from `OUTBASE`:

1. **`gravitational_consistency`** — iterates snapshots **backwards in time** (last to first). For each step it gravitationally evolves halos from a2 to a1 (`halo_evolve_lib.c`, tidal forces from `tidal_lib.c`, spatial lookups via `fast3tree.c`), compares to the actual catalog `INBASE/out_<N>.list[.bin]`, breaks inconsistent links, and creates phantom halos. Writes `consistent_<N>.list`, `dead_<N>.list`, `logfile_<N>.list`, `evolved_<N>.list`, plus `statistics_*` / `metric_*statistics` (`gravitational_statistics.c`). Also writes the fully resolved config to `OUTBASE/grav_consistency.cfg`.
2. **`find_parents_and_cleanup`** — iterates **forwards in time**. Removes excess phantoms and short tracks, assigns parent/host IDs (pid/upid), finds new descendants. Writes `really_consistent_<N>.list`, `really_dead_<N>.list`, `really_deleted_tracks_<N>.list`, `cleanup_logfile_*`, `cleanup_statistics_*` (`cleanup_statistics.c`).
3. **`resort_outputs`** — reorders halos into forests; writes `TREE_OUTBASE/forests.list`.
4. **`assemble_halo_trees`** — writes `TREE_OUTBASE/tree_<x>_<y>_<z>.dat` (box split into `BOX_DIVISIONS^3` files) and `locations.dat`, using `cached_io.c` to keep many output files open.

`halo_trees_to_catalog.pl` then re-reads the tree files and computes derived quantities (Mpeak, Vpeak, accretion rates, etc.) in Perl, forking workers via `src/MultiThread.pm`.

Stages fork child processes to write output files in the background (`fork_and_print_halos`, `gzip_file` in `halo_io.c` shells out to `gzip`); `LIMITED_MEMORY=1` disables gzipping and some of this parallelism.

## Configuration system

- `src/config.template.h` is the single source of truth for config options. It is an X-macro list (`string(name, default)`, `real(...)`, `integer(...)`) included multiple times with different macro definitions: in `gravitational_consistency_vars.h` (variable definitions), `gravitational_consistency.h` (extern decls), and `grav_config.c` (parse from file via `read_config.c`, and dump to `grav_consistency.cfg`). **To add an option, add one line to `config.template.h`**; all three uses pick it up automatically.
- Perl scripts parse the same `.cfg` files via `src/ReadConfig.pm`; options needed there must be read separately in Perl.
- `UNPHYSICAL` is overwritten in `grav_config()` as `3*METRIC_LIMIT+1`.
- Example configs: `bolshoi.cfg`, `coarse_bolshoi.cfg`, `consuelo.cfg` (paths are from the original author's machine).

## Data structures and formats

- Core in-memory halo: `struct tree_halo` in `src/tree_halo.h` (`merger_halo.h` for another variant). `EXTRA_PARAMS` columns are stored in `extra_params[MAX_EXTRA_PARAMS]` (raised locally from 30 to 40 for rockstar-exclusive, which writes 35 extras); raising the limit requires editing `MAX_EXTRA_PARAMS` and recompiling. Input parsing column count is `30+MAX_EXTRA_PARAMS` in `halo_io.c` and `assemble_halo_trees.c`.
- Input catalogs: `out_<N>.list`, ASCII, one halo per line: `ID DescID Mass Vmax Vrms Radius Rs Np X Y Z VX VY VZ JX JY JZ Spin [extra...]`. Units: mass Msun/h, radii kpc/h, positions Mpc/h, velocities physical km/s. Rockstar `out_*.list` files work as-is; AHF needs `conversions/AHF/`.
- Scale file (`SCALEFILE`): `<snapshot_num> <scale_factor>` per line, sorted by increasing scale factor.
- Periodic vs non-periodic is a **compile-time** switch (`NO_PERIODIC`, used via `IF_PERIODIC` in `gravitational_consistency.h` and `#ifndef NO_PERIODIC` in `halo_evolve_lib.c`/`tidal_lib.c`), not a config option.
- `read_tree/` is a standalone reader for `tree_*.dat` (`read_tree.h` defines `halo_tree`/`all_halos`); keep it consistent if the tree output columns change.

## Local changes for rockstar-exclusive (uncommitted on `main`)

- `MAX_EXTRA_PARAMS` 30 -> 40 (`src/tree_halo.h`); rockstar-exclusive `out_*.list` has 35 extra columns, set by its `scripts/gen_merger_cfg.pl`.
- Line buffers raised so long lines are never split into fake halos or cut cfg values: halo-line readers in `src/halo_io.c`, `src/assemble_halo_trees.c`, `read_tree/read_tree.c` (4096), and `src/read_config.c` (8192; the generated `EXTRA_PARAM_DESCRIPTIONS` line is ~1260 chars).
- `src/Universe/Time.pm` and `src/MassConversions.pm` no longer `use Math::Trig` (the `perl-Math-Complex` RPM is missing on the cluster's compute nodes); they define `sinh` and `pi` locally with identical values.
- Verified on a 3-snapshot rockstar-exclusive run (`../rockstar_ramses_test/ctrees_smoke`): all 35 extra columns in `hlist_*.list` match `out_*.list` for every non-phantom halo, `FOF_ID` exactly. Extra columns of phantom halos are interpolated (`EXTRA_PARAM_INTERPOLATIONS`), so `FOF_ID` is meaningless for them.

## Common failure

`Error: too few halos at scale factor 0.XYZ to calculate consistency metric.` Fix by removing that and all earlier snapshots from the scale file and rerunning.
