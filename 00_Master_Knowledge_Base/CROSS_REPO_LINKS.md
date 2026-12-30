# Cross-Repository Links — Advisory Metadata Only

**Repository:** `turtle-island-ca-on-qc-haudenosaunee-master-litigation`
**Updated:** 2026-12-30
**Status:** advisory metadata. This is the ONLY place in this repository where other
repositories are named. There are no load-bearing cross-repo imports, symlinks, or submodules:
standalone validation never reads another repository.

| Relationship | Repository | Registry track | Notes |
| :--- | :--- | :--- | :--- |
| Template baseline (quality bar) | `latam-us-cu-cuba-master-litigation` | `hist` | Cuba Baseline exemplar; vendored standard. |
| Same nation - Quebec | `turtle-island-ca-qc-kanienkehaka-master-litigation` | `hist` | Kanien'kehá:ka (QC jurisdiction scope). |
| Same nation - US side | `turtle-island-us-ny-haudenosaunee-akwesasne-master-litigation` | `hist` | Akwesasne Mohawk Nation (US). |
| Neighbouring campaign | `turtle-island-ca-nu-nunavut-inuit-master-litigation` | `hist` | Inuit of Nunavut campaign; distinct nation. |

## Scope boundary

This repository covers Canada-side Haudenosaunee (ON/QC). Naming deviation: the name carries the combined province slot `on-qc` because communities span Ontario and Quebec; the local directory and registry entry were renamed from `turtle-island-ca-haudenosaunee-master-litigation` on 2026-12-30 (direct user approval; remote rename user-gated; registry rename log records the change).

## Registry

`ops-meta-repo-registry` is the single source of truth for the organization inventory, naming
contract, tracks, and rename log. This repository does not vendor the registry; the table above
is a point-in-time advisory snapshot for reader orientation only.
