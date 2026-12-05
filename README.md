# vyges-tools/pdk-catalog

The Vyges **open-PDK catalog** — a single, quickly-readable index of the PDKs the Vyges
stack knows how to present, plus the full descriptor for each. It is to PDKs what
[`vyges-ip/vyges-ip-catalog`](https://github.com/vyges-ip/vyges-ip-catalog) is to IP: one
generated `index.json` for fast lookup, with each row pointing at the full manifest.

```
pdk-catalog/
  index.json                    # the aggregated index (quick lookup + version index)
  descriptors/<name>.vyges-pdk.json   # the full PDK descriptors (schema: vyges.com/schema/v1/vyges-pdk.schema.json)
```

## index.json

Schema `vyges-pdk-catalog/index-v1`. One row per PDK — a lightweight summary plus pointers:

| field | meaning |
|---|---|
| `name` `node` `foundry` | identity |
| `design_types` | `digital` / `analog` / `mixed-signal` / `rf` capability tags |
| `source` | `ciel` (open registry) · `local` (mirror / on-disk) · `nda` |
| `latest` / `versions[]` | the **version index** — newest known release + all known releases |
| `descriptor_url` | raw URL of the full `*.vyges-pdk.json` (the "manifest_url") |
| `mirror` | the Vyges data mirror, when one exists |
| `pin` | present when the entry tracks a **branch, not a release** — `<branch>@<sha>`. `latest`/`versions[]` are then hand-maintained, because the mirror's git tags describe something other than the tree being served |
| `content_hash` | sha256 of the descriptor (lets a client detect changes on refresh) |

`latest` + `versions[]` are what let a client show "↑ vX.Y available" **without a live
query** — the catalog *is* the version index.

## Regeneration

`scripts/gen_index.py` regenerates `index.json` from the PDK mirror repos Vyges
maintains: it refreshes `versions[]` / `latest` from each dedicated mirror's git tags,
recomputes every `content_hash`, and stamps `generated_at` / `generated_sha` (the catalog
HEAD at generation). `.github/workflows/update-index.yml` runs it **daily** (06:00 UTC,
plus `workflow_dispatch`) and commits any change — the same pattern as vyges-ip-catalog.

The shared [`open_pdks`](https://github.com/vyges-tools/open_pdks) builder is not used to
version sky130/gf180 (its tags are build-system releases, not PDK versions), so those two
stay hand-maintained.

## The PDKs

| PDK | node | foundry | source | mirror |
|---|---|---|---|---|
| `sky130a` | 130nm | SkyWater | local | [open_pdks](https://github.com/vyges-tools/open_pdks) builder |
| `gf180mcu` | 180nm | GlobalFoundries | local | [open_pdks](https://github.com/vyges-tools/open_pdks) builder |
| `ihp_sg13g2` | 130nm SiGe BiCMOS | IHP | local | [ihp-open-pdk](https://github.com/vyges-tools/ihp-open-pdk) |
| `nangate45` | 45nm | Nangate | local | [nangate45](https://github.com/vyges-tools/nangate45) |
| `asap7` | 7nm (predictive) | ASU | local | [asap7](https://github.com/vyges-tools/asap7) |
| `icsprout55` | 55nm | icsprout | local | [icsprout55](https://github.com/vyges-tools/icsprout55) |
| `gt2n` | 2nm (predictive) | Georgia Tech | local | [gt2n](https://github.com/vyges-tools/gt2n) |

### Photonic PDKs (preview)

| PDK | platform | foundry | mirror |
|---|---|---|---|
| `siepic_ebeam` | 220 nm silicon, e-beam | SiEPIC / UBC | [siepic-ebeam-pdk](https://github.com/vyges-ip/siepic-ebeam-pdk) |
| `siepicfab_shuksan` | 220 nm silicon with laser integration | SiEPICfab | [siepic-siepicfab-shuksan-pdk](https://github.com/vyges-ip/siepic-siepicfab-shuksan-pdk) |
| `ubc_ebeam` | the `siepic_ebeam` process for gdsfactory | SiEPIC / UBC | [gdsfactory-ubc](https://github.com/vyges-ip/gdsfactory-ubc) |
| `cornerstone_si220` `cornerstone_si340` `cornerstone_si500` | 220, 340 and 500 nm silicon | CORNERSTONE | [gdsfactory-cspdk](https://github.com/vyges-ip/gdsfactory-cspdk) |
| `cornerstone_sin200` `cornerstone_sin300` | 200 and 300 nm silicon nitride | CORNERSTONE | [gdsfactory-cspdk](https://github.com/vyges-ip/gdsfactory-cspdk) |
| `lxt_lnoi400` `lxt_ltoi300` | thin-film lithium niobate and tantalate | Luxtelligence | [luxtelligence-lxt-pdk-gf](https://github.com/vyges-ip/luxtelligence-lxt-pdk-gf) |
| `vtt_soi3um` | 3 um silicon | VTT | [gdsfactory-vtt](https://github.com/vyges-ip/gdsfactory-vtt) |

These carry layer tables and cells, and the two SiEPIC kits also carry KLayout DRC decks (`klayout_drc`). They have no timing
corners or standard-cell libraries. The mirrors live in `vyges-ip` and hold part of each upstream repository;
`VYGES-MIRROR.md` in each says what is left out and under which licence the files are. Each descriptor pins the
mirror's own commit, so `versions[]` is hand-maintained.

> **Preview (`status: preview`):** `gt2n` is served but flagged — the initial release characterizes a
> single corner (tt, 0.7 V, 25 C; upstream says 3 corners are under development) and ships no
> behavioral Verilog and no SRAM. Upstream carries **no git tags**, so the descriptor pins a commit
> (`main@fe179cb`) and `versions[]` stays hand-maintained — `gen_index` derives versions from a mirror's
> tags, and tags that do not exist cannot describe the tree being served.

> **Held out (`status: disabled`):** IHP SG13CMOS-5L is mirrored at
> [`vyges-tools/ihp-sg13cmos5l`](https://github.com/vyges-tools/ihp-sg13cmos5l) and present in the
> catalog, but its descriptor carries `status: disabled`, so tools (`vyges pdk-store`) do **not**
> list or resolve it. Upstream ([`IHP-GmbH/ihp-sg13cmos5l`](https://github.com/IHP-GmbH/ihp-sg13cmos5l))
> declares itself temporary dev-storage — a diff-overlay that symlinks shared collateral from a
> co-located `ihp-sg13g2` — pending IHP's build/compile migration. Flip `status` to `stable` (and
> re-run `gen_index`) once IHP ships a stable, self-contained release.

Vyges mirrors the non-Ciel open PDKs under `github.com/vyges-tools/` for reproducibility,
availability, and a consistent data home. sky130 and gf180 are built from the mirrored
[`open_pdks`](https://github.com/vyges-tools/open_pdks) builder (origin
[rtimothyedwards/open_pdks](https://github.com/rtimothyedwards/open_pdks)) and installed
under `$PDK_ROOT`.

> **`icsprout55`** — the most advanced *real-foundry* open node (55nm; ICsprout + College of IC, Zhejiang University + CAS/ECOS). The descriptor is now **fully enriched**: 3 std-cell Vt flavors (RVT/HVT/LVT, H7C) with LEF/GDS/Verilog + a **7-corner NLDM Liberty** set (tt/ss/ff × cworst/rcworst/cbest/rcbest) and the IO library — **13 corners, 4 libraries**, `verify`-clean → **place + STA-sign-off-able**. ⚠️ **Pin corrected 2026-09-17:** the mirror tracks upstream `main`, which has diverged from the `v1.10.100` tag (52 ahead, 26 behind), so the descriptor pins `main@68d89edb` instead of the tag and `versions[]` is hand-maintained; the tag remains fetchable from the mirror. The large `.lib`/`.gds` are release assets materialized by `make unzip` into `$ICSPROUT55_PDK` (the git mirror carries LEF/CDL/Verilog + the fetch mechanism). Still upstream-pending: SPICE/RC models + DRC/LVS decks, so extraction/DRC/LVS remain gated. **Loom STA smoke-test PASSED (2026-07-03):** Yosys synthesized a design to icsprout55 cells and `vyges-sta-si` timed it against the icsprout55 Liberty — real setup path, WNS MET, TNS 0. Synth/place/STA work on this PDK today; extract/DRC/LVS await the R/C + decks above.

> **`gt2n`** — the most advanced node in the catalog, predictive (2nm GAA nanosheet; Prof. Azad Naeemi's group at
> Georgia Tech, ISCAS 2026 + MLCAD 2026) and the first here with **backside power delivery**:
> `techlib/gt2_tech.lef` carries BPR + a backside stack (BPR/BV0/BM1..BM4/BRDL) over frontside M0..M6, and
> `techlib/gt2_fspdn_tech.lef` is the frontside-PDN **alternative** of the same process. Devices are 3-stack
> nanosheets (NFIN=3, Lg 14 nm) in **2 sheet widths (13/31 nm) x 5 Vt (HVT>SVT>LVT>ULVT>ELVT) = 10 std-cell
> libraries** of ~69 characterized cells on a 6-track 0.144 um row, each with LEF/GDS/CDL and a tt Liberty.
> **Gotcha:** the thermal-calibrated device model card is per **width/Vt as well as per corner**
> (`device/tt/gt2_w31_lvt_tt.sp`), so it does not fit `corners[].models` (shared across cell libraries) —
> resolve it as `device/<corner>/gt2_<w>_<vt>_<corner>.sp`; `collateral.device_models_dir` points at the tree.
> Sign-off collateral is **commercial-tool-shaped**: DRC/LVS are Synopsys IC Validator runsets, parasitics are
> StarRC (`.itf`/`.nxtgrd`) + QRC (`.ict`/`.tch`); no KLayout/Magic/Netgen deck ships, so `vyges-drc` /
> `vyges-lvs` have nothing to consume yet. The PDK ships a place-and-route run-script example. Descriptor is
> `status: preview` — see the note above.

## Consuming it

`vyges pdk-store` ships a cached snapshot of `index.json` compiled into the binary and
refreshes it from here on connectivity, so `list` works offline and stays current online.
The full descriptor for any PDK is fetched on demand via its `descriptor_url`.

---
© Vyges 2026. All Rights Reserved. PDK descriptors describe third-party PDKs; each PDK
remains under its own upstream license.
