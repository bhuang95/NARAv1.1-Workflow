# NARA v1.1 Workflow

**NARA (NOAA Aerosol ReAnalysis)** v1.1 workflow for cycling aerosol reanalysis experiments with **UFS-Aerosols**
(FV3 atmosphere + GOCART aerosols, `APP=ATMA`) and **JEDI aerosol data
assimilation** of AOD observations (e.g. VIIRS). It is built on the NOAA
global-workflow and driven by Rocoto. It runs on the NOAA RDHPCS machines
Hera, Orion and Hercules.

Earlier names of this workflow: `UFS-Aerosols-EP4_JEDI-AeroDA-Reanl`
(plus its `-Orion`, `-Hercules` and `-Hercules-20231213Model` variants).

## Experiment setup (defaults in `dr-work-mpi/config.base`)

- Resolution: C96 deterministic and C96 ensemble
- Ensemble: 40 members (`NMEM_ENS=40`)
- Cycling: every 6 h (`assim_freq=6`), with IAU for the EnKF ensemble
- Experiment types (Rocoto XMLs in `dr-work-mpi/xmlFiles/`):
  - **AeroDA**: JEDI aerosol DA with a 40-member EnKF and stochastic
    perturbations to emissions (SPE)
  - **FreeRun**: a single-member control run without DA or SPE
  - **LongFcst**: long forecasts started from the cycled analyses
  - **Diag**: diagnostics and verification runs
  - Test periods include 2018-01 and 2020-07

## Directory layout

| Directory      | Contents |
|----------------|----------|
| `dr-work-mpi/` | Experiment configs (`config.*`), Rocoto XMLs, run/status helper scripts and crontab scripts. `orion/` holds Orion-specific configs |
| `jobs/`        | J-jobs (`JGLOBAL_FORECAST`, `JGDAS_ENKF_FCST`) and Rocoto task scripts |
| `scripts/`     | Ex-scripts for the forecast, EnKF forecast, and JEDI aerosol 3DEnVar and EnKF analyses |
| `ush/`         | Shell utilities for forecast setup, namelist/config parsing, and module loading, plus `JEDI/` and `python/` helpers |
| `env/`         | Machine environment files (Hercules, Orion) |
| `modulefiles/` | Module setup, including the JEDI module base for Hera |
| `versions/`    | Build and run version files for each supported machine |
| `parm/`        | UFS model and UPP post-processing parameter files |
| `fix/`         | Fixed files from global-workflow (`am`, `chem`, `orog`, `gsi`, `lut`, ...) |
| `fix_self/`    | Project-specific fixed files (grid specs, NASA AOD look-up tables) |
| `exec/`        | Executables: UFS model builds, AOD calculation (`gocart_aod_fv3_mpi_LUTs*.x`), FV3-to-lat/lon conversion (`fv32ll*.x`), ensemble increment calculation, and stochastic chemistry/dust perturbation tools |
| `sorc/`        | Source for the UFS weather model (`ufs_model.fd`) |
| `diagplots/`   | Verification against AERONET, ACC, and time-series plotting (including METplus statistics jobs) |
| `misc/`        | Data preparation and utilities: VIIRS AOD download and processing (AWS/HPSS), VIIRS-to-AERONET matching, emission preparation, Globus/HPSS transfer, and standalone perturbation sources |

## Running an experiment

1. Edit the `config.*` files in `dr-work-mpi/` (or `dr-work-mpi/orion/`):
   set `HOMEgfs`, `ROTDIR`, `PSLOT`, `SDATE`/`EDATE` and the machine paths.
2. Choose or create a Rocoto XML in `dr-work-mpi/xmlFiles/`.
3. Advance the workflow with `rocotorun` (see `Crontab_rocorun.sh` and
   `rcmd_run.sh`), usually from a cron job.
4. Check progress with `rocotostat` (see `rcmd_stat.sh` and
   `rcmd_stat_longfcst.sh`).
