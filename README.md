# Cathode Degradation of a PEM Fuel Cell

Modelling, optimization and control study of a proton-exchange-membrane fuel cell (PEMFC) cathode as it ages, built on a published long-term durability dataset. The work is split across two Simon Fraser University courses that share this repository:

- **MSE 422: Fuel cell design project.** From the raw measurements, fit a semi-empirical cell-voltage / degradation model and find the operating point that maximizes net power at each load and stack age.
- **MSE 426: Design optimization project.** Wrap the fitted model in a fuel-cell power generator and design an adaptive-MPC control system that regulates battery state of charge (and, in the extended case, cell temperature and degradation rate) over a load cycle.

The guiding question is how the cathode polarization curve and the temperature-efficiency curve shift with the controlled variables (pressure, cathode stoichiometry, coolant temperature, humidity, power draw) as the stack degrades, and whether closed-loop control can recover efficiency that a fixed setpoint leaves on the table.

## Dataset

The measurements come from a long-term automotive PEMFC durability test (10-cell stack, 280 $cm^2$ active area, aged to $\approx 2300 h$) with companion beginning-of-life (BoL) studies on short stacks. Three groups of data are used:

- **Polarization curves**: nominal voltage–current sweeps at 9+ stack ages (BoL $\rightarrow$ 2300 h).
- **Partial sensitivity sweeps**: single-variable sweeps of temperature, relative humidity, pressure and stoichiometry, at BoL and at 2300 h.
- **Electrochemical impedance spectroscopy (EIS)**: Zahner Zennium galvanostatic spectra, both single-cell and **spatially resolved** across 16 zones of the active area, used to separate membrane (ohmic), ORR charge-transfer and mass-transport resistances and to track where on the plate each loss grows with age.
- **Load-cycle log**: the raw durability-test time series (used for the control-side load profile).

Naming conventions for the EIS files (e.g. `50A_25-2A_ampl_454A_tst`) are documented in [`docs/ReadMe_EIS_measurements.txt`](docs/ReadMe_EIS_measurements.txt), [`EIS Cell/README.md`](EIS%20Cell/README.md) and [`EIS Spatially Resolved/README.md`](EIS%20Spatially%20Resolved/README.md).

> **Data availability.** The raw measurement folders (`EIS Cell/`, `EIS Spatially Resolved/`, `Load Cycle/`, the sensitivity/polarization raw folders) and the built SQLite database are **not tracked in git** (see `.gitignore`); they are distributed separately as `compressed_data.zip`. Unpack it into the project root before running the pipeline.

## Repository layout

| Path | Contents |
|---|---|
| `Notebooks/` | Python parsers + Jupyter notebooks: build the database, clean the data, do the EIS analysis, fit the thermal model, and export the model inputs for MATLAB. See [`Notebooks/README.md`](Notebooks/README.md). |
| `degradation_func.m` | Semi-empirical cell-voltage / degradation model (single-call version of the fit). |
| `fc_stack.m` | Stack voltage/power plus balance-of-plant (compressor + coolant pump) at an operating point. |
| `optimize_operating_point.m` | MSE 422 optimization: maximize net power over pressure, stoichiometry, coolant temperature and humidity (`fmincon` multistart, cross-checked). |
| `data/` | Generated model-input CSVs (`holds.csv`, `hfr_anchor.csv`, `thermal_params.csv`) and bootstrap samples. |
| `results/` | Optimization outputs: `opt_map.csv`, `voltage_model.mat`, and figures. |
| `optim_runs.csv` | Logged optimizer runs (`fmincon` vs GA) at ages 0 / 1150 / 2300 h. |
| `MISO_simulation/` | MSE 426 single-output control: adaptive MPC regulating battery SoC over day/load cycles (`controller_setup.m` + Simulink models). |
| `MIMO_simulation/` | Extended control: MPC regulating SoC, cell temperature and voltage-loss (degradation) rate (`controller_setup_V2.m` + Simulink models). |
| `report/` | Final reports (MSE 422 and MSE 426, PDF + DOCX). |
| `docs/` | Dataset notes and the annotated source paper. |
| `environment.yml` | Conda environment for the Python side (NumPy, pandas, SciPy, scikit-learn, Matplotlib, OPEM, SQLite). |

## Pipeline

```mermaid
flowchart TD
    RAW[("raw measurements<br/>compressed_data.zip")]

    subgraph PY["Python (Notebooks/)"]
        direction TB
        LD["load_data.py<br/>> SQLite: polarization_raw, sensitivity_raw, load_cycle_raw"]
        EP["eis_parser.py<br/>> SQLite: eis_raw"]
        ET["eis_tier1.py<br/>> SQLite: eis_tier1<br/><i>fit-free HFR / ORR / mass-transport from Nyquist intercepts</i>"]
        ES["eis_sensitivity.py<br/>> SQLite: eis_sensitivity, steady_state_eis"]
        CN["cleaning notebooks<br/>> steady_state table of operating holds"]
        TM["temperature_model.ipynb<br/>> data/thermal_params.csv<br/><i>mean-cell-temperature model</i>"]
        EX["export_matlab.py<br/>> holds.csv, hfr_anchor.csv"]
        LD --> EP --> ET --> ES --> CN --> TM --> EX
    end

    subgraph ML["MATLAB"]
        direction TB
        DF["degradation_func.m<br/><i>voltage model</i>"]
        FS["fc_stack.m<br/><i>stack + BoP</i>"]
        OPT["optimize_operating_point.m"]
        RES[("results/<br/>opt_map.csv, voltage_model.mat, figures")]
        DF --> OPT
        FS -.-> OPT
        OPT --> RES
    end

    subgraph SL["Simulink (MATLAB)"]
        MPC["MISO_simulation/ , MIMO_simulation/<br/>adaptive-MPC control over a load cycle"]
    end

    RAW --> PY
    PY --> ML
    ML --> SL
```

### The model

`degradation_func.m` returns cell voltage and its loss breakdown (Nernst, activation, ohmic, mass-transport) for a given current density and stack age at any setpoint. Aging enters through a fast break-in term $1 - exp(-t/\tau)$ ($\tau \approx 300 h$) and a slow linear wear term `t/1000`, acting on the ORR exchange current, the membrane resistance (HFR, slope imposed from the Tier-1 EIS) and the mass-transport amplitude. The condition slopes are trusted only inside the tested range:
- cathode pressure 50–200 kPaG, 
- stoichiometry 1.6-2.1, 
- temperature 55-75 $^\circ C$, 
- RH 0.30-0.90, and
- current density up to $\approx 2.3 A/cm^2$.

### Optimization

Because only the air supply costs power in this model, the optimizer pushes stoichiometry to its lower bound and coolant temperature / humidity to their upper bounds (the edges of the tested range), not necessarily physical optima. **Pressure** is the one variable with a genuine trade-off (stack-voltage gain vs compressor work), and its optimum shifts with load and age.

### Control

The Simulink studies pair the fuel cell with a battery and an adaptive MPC (recursive-ARX plant model). The MISO case regulates battery state of charge to a 0.92 target over a load cycle; the MIMO case adds cell-temperature regulation and a degradation-rate (voltage-loss) penalty so the controller can trade a little performance for slower aging.

## Running it

Python side:

```bash
conda env create -f environment.yml
conda activate femboy
cd Notebooks
python load_data.py            # build the database (add --datasets load_cycle for the full log)
python eis_parser.py
python eis_tier1.py
python eis_sensitivity.py
python export_matlab.py        # writes the model-input CSVs
```

Then run the notebooks (`clean_*.ipynb`, `eis_analysis.ipynb`, `temperature_model.ipynb`) for the cleaning, analysis and thermal fit.

MATLAB side (requires the Optimization Toolbox; the control studies require Simulink + Model Predictive Control Toolbox): run `optimize_operating_point.m` to produce the optimization results, then open the Simulink models in `MISO_simulation/` and `MIMO_simulation/` after running their `controller_setup*.m`.

## Reports

- `report/MSE 422 Project Report.pdf`: fuel-cell design and operating-point optimization.
- `report/MSE 426 Project Report.pdf` and `report/Fuel Cell Power Generator with Adaptive MPC.pdf`: the design-optimization / control write-up (DOCX source alongside).

## Acknowledgement

The underlying measurements are a third-party PEMFC long-term durability dataset (single-cell and spatially resolved EIS, polarization and sensitivity data), used here with the professor's approval for a course project. See `docs/` for the annotated source paper and measurement notes.
