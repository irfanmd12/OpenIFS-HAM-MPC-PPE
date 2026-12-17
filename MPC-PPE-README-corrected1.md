# OpenIFS–HAM MPC-PPE

> **Status:** Initial working draft  
> **Last updated:** 17 December 2026  
> **Scope:** Mixed-phase clouds (MPCs), aerosol–cloud interactions (ACI), and aerosol–ice interactions.

## 1. Overview

This repository documents the design, implementation, and analysis of a proposed perturbed-parameter ensemble (PPE) using OpenIFS–HAM. The focus is mixed-phase clouds and the aerosol, microphysical, and dynamical processes that influence them.

The MPC-PPE builds on the experience of the earlier AeroCom MMPPE but aims for a more targeted parameter set. The intention is to retain a consistent overall model configuration where possible while reducing the number of perturbed parameters to those most relevant to MPCs.

This is a working design. Parameter inclusion, implementation status, parameter ranges, diagnostics, and the final schedule remain subject to agreement and testing.

## 2. Scientific objectives

1. Quantify the sensitivity of mixed-phase cloud properties to uncertainties in aerosol and cloud processes.
2. Assess how aerosol formation and emissions affect aerosol number, CCN availability, and cloud droplet activation.
3. Investigate uncertainty in primary ice formation through INP-mediated nucleation.
4. Assess the influence of secondary ice production (SIP).
5. Quantify the roles of updrafts, cloud microphysics, precipitation formation, and relevant convective processes.
6. Identify the parameters and processes that dominate uncertainty in selected MPC and aerosol diagnostics.
7. Compare process sensitivities across participating models, using a consistent experimental design where feasible.

## 3. Experimental design

### 3.1 Three-stage design

| Stage | Simulation | Duration | Purpose |
|---|---|---:|---|
| 1 | Shared CTL | 3 months | Establish a common initial atmospheric and aerosol state using default model parameters. |
| 2 | Individual CTL+PPE members | 3 months per member | Branch each member from the shared CTL restart and allow its perturbed parameters to adjust the model state. |
| 3 | Individual CTL+PPE production | 1 year per member | Produce the data used for the main PPE analysis. |

**Calendar dates are not confirmed.** An earlier planning example used July–September 2024 for the shared CTL spin-up, October–December 2024 for member spin-ups, and calendar year 2025 for production. These dates are now in the past and must be replaced with the agreed simulation period before launch.

### 3.2 Restart and branching procedure

1. Run one CTL simulation with default parameter settings for the agreed shared spin-up period.
2. Save all restart files required by OpenIFS and HAM at the end of the CTL spin-up.
3. Initialise each PPE member from the same shared CTL restart.
4. Apply that member's perturbed parameter values before its member-specific spin-up.
5. Run the member-specific spin-up and save a complete restart at its end.
6. Continue each member from its own restart into production, keeping its parameter values unchanged.

Test that all required atmospheric, land-surface, and aerosol state information is preserved and that there are no gaps or duplicated timesteps between stages.

### 3.3 Paired PI/PD experiments

If paired pre-industrial (PI) and present-day (PD) experiments are retained:

- PI and PD should use the same parameter combination for each ensemble member.
- Define explicitly the intended difference between the paired experiments (for example, prescribed anthropogenic and biomass-burning emissions).
- Agree whether the PI and PD experiments branch from the same CTL restart or require separate control states.
- Keep parameter values, nudging configuration, model version, and simulation periods consistent apart from the intended PI/PD differences.
- Document the pairing and radiative-effect calculations explicitly.

### 3.4 Sampling and ensemble size

The sampling method is intended to be Latin hypercube sampling. The final ensemble size should be informed by the number of retained parameters, parameter ranges, expected emulator performance, diagnostics of interest, and available computing allocation.

## 4. Candidate perturbed-parameter register

The following is a consolidated candidate inventory. It is not an approved final list. Exact input names, implementation, default values, units, and ranges must be verified against the selected OpenIFS–HAM source branch. “Priority” is provisional and should be revisited after considering the MMPPE results and emulator sensitivity analysis.

| Sl. No. | Process group | Candidate parameter / scheme | Code variable or implementation | Relevance | Initial priority | Status / questions |
|---:|---|---|---|---|---|---|
| 1 | New particle formation | `scale_nuc_bin` | `zsnrate(jl,jk)` | Binary H₂SO₄–H₂O nucleation | Mandatory | Verify active pathway and valid range. |
| 2 | New particle formation | `scale_nuc_org` | `zonrate(jl,jk)` | Organic nucleation | Mandatory | Interpretation may change if SOA and Riccobono et al. (2014) are enabled. |
| 3 | New particle formation | `scale_nuc_clust` | `znhrate(jl,jk)` | NH₃–H₂SO₄ cluster nucleation | Mandatory | Verify active pathway and valid range. |
| 4 | Aerosol emissions | `Scale_emi_du` | HAM dust-emission control | Dust emissions; potentially important for mineral-dust INP | Mandatory | Verify exact dust-emission control and connection to the selected INP scheme. |
| 5 | Aerosol emissions | `Scale_emi_so2_anth` | HAM SO₂-emission control | Anthropogenic SO₂ emissions and sulphate formation | Mandatory | Check overlap with other sulphur-related perturbations. |
| 6 | Aerosol emissions | `Scale_emi_dms` | HAM DMS-emission control | Marine DMS emissions and sulphate aerosol formation | Mandatory | Relevant to marine aerosol and ACI uncertainty; first PPE results identified DMS emissions as important for ACI uncertainty. |
| 7 | Aerosol properties | `Scale_kappa_so4` | HAM sulphate hygroscopicity control | Sulphate hygroscopicity and aerosol activation | Mandatory | Verify implementation and parameter meaning. |
| 8 | Aerosol removal | `Scale_wetdep_in-cloud` | HAM in-cloud wet-deposition control | In-cloud aerosol wet removal | Mandatory | Verify which aerosol species and processes it affects. |
| 9 | Aerosol emissions | `Scale_emi_ss` | HAM sea-salt emission control | Sea-salt emissions | Mandatory | Clarify whether fine/accumulation mode only or multiple modes are affected. |
| 10 | Carbonaceous aerosol emissions | `Scale_emi_cmr_bb` | HAM carbonaceous-emission control | Biomass-burning carbonaceous aerosol emissions | Mandatory | Check relationship to `Scale_emi_bb`; avoid duplicate controls. |
| 11 | Carbonaceous aerosol emissions | `Scale_emi_cmr_anth` | HAM carbonaceous-emission control | Anthropogenic carbonaceous aerosol emissions | Mandatory | Check relationship to `Scale_emi_anth`; avoid duplicate controls. |
| 12 | Carbonaceous aerosol emissions | `Scale_emi_bb` | HAM OC and BC emission control | Biomass-burning OC and BC emissions | Mandatory | Check overlap with `Scale_emi_cmr_bb`. |
| 13 | Carbonaceous aerosol emissions | `Scale_emi_anth` | HAM OC and BC emission control | Anthropogenic OC and BC emissions | Mandatory | Check overlap with `Scale_emi_cmr_anth`. |
| 14 | Primary ice nucleation | Gao et al. INP parameterisation | Separate development branch | Alternative aerosol-dependent primary ice nucleation | Mandatory | Implemented in a separate branch by Carl. |
| 15 | Cloud activation | 'activ_aero' | Activated-droplet scling factor | Aerosol activation and cloud droplet number | Mandatory | Identify the exact model parameter; avoid duplicating uncertainty represented by CCN and updraft parameters. |
| 16 | Cloud microphysics | `ccraut` | OpenIFS cloud-microphysics parameter | Autoconversion of cloud droplets to rain in stratiform clouds | Mandatory | Verify code mapping and interaction with any exponent parameters. |
| 17 | Cloud microphysics | `ccsaut` | OpenIFS cloud-microphysics parameter | Autoconversion of cloud ice to snow | Mandatory | Verify code mapping, default, and range. |
| 18 | Cloud microphysics | `RSNOWLIN1` | OpenIFS cloud-microphysics parameter | Ice aggregation | Mandatory | Confirm interpretation and default in the selected source. |
| 19 | Cloud microphysics | `RVICE` | OpenIFS cloud-microphysics parameter | Ice-particle fall speed | Mandatory | Confirm interpretation and default in the selected source. |
| 20 | Cloud microphysics / dynamics | `Wb` / Wnet-related control | Wnet scheme; exact perturbation control to be defined | Updraft variability and aerosol activation | Mandatory | Define a physically defensible perturbation. Do not assume the diagnostic `wb` itself is an independent parameter. |
| 21 | Cloud microphysics | `micro_ccraut_cdnc_expo` | Microphysics parameter | CDNC dependence in autoconversion formulation | Mandatory | Default and provisional range discussed: −1.79; [−2.0, −0.8]. |
| 22 | Cloud microphysics | `micro_ccraut_lwp_expo` | Microphysics parameter | LWP dependence in autoconversion formulation | Mandatory | Default and provisional range discussed: 2.47; [2.1, 3.3]. Check scheme and overlap with `ccraut`. |
| 23 | Cloud microphysics | `ZEAUT` | OpenIFS cloud-microphysics parameter | Autoconversion | Mandatory | Verify relationship to the `micro_ccraut` formulation before including. |
| 24 | Cloud cover | `cld_cov_crt` | OpenIFS cloud-cover parameter | Convective cloud-cover representation | Mandatory | Verify exact physical meaning and sensitivity. |

### 4.1 NPF implementation note

Proposed rate scaling in OpenIFS:

```fortran
zsnrate(jl,jk) = zsnrate(jl,jk) * scale_nuc_bin
zonrate(jl,jk) = zonrate(jl,jk) * scale_nuc_org
znhrate(jl,jk) = znhrate(jl,jk) * scale_nuc_clust
```

If SOA is enabled and organic nucleation switches to Riccobono et al. (2014), establish whether `scale_nuc_org` remains an appropriate independent perturbation.

### 4.2 Primary and secondary ice processes

INPs are particles that initiate ice formation; primary ice nucleation is the process. RaFSIP in OpenIFS represents secondary ice production and is distinct from primary INP-mediated ice nucleation. The processes are coupled through the initial ice population and subsequent cloud evolution.

Ullrich and Gao as alternative primary-ice configurations. 

| Sl. No. | Process group | Candidate parameter / scheme | Code variable or implementation | Relevance | Initial priority | Status / questions |
|---:|---|---|---|---|---|---|
| 1 | RaFSIP | RaFSIP scheme | RaFSIP implementation and configuration | Secondary ice production through rime-splintering (Hallett–Mossop), droplet-shattering, and collisional break-up | High process priority | Integration into the PPE branch and validation required. |
| 2 | RaFSIP | RaFSIP scaling parameter | Not established as an existing PPE input | Potential uncertainty in secondary ice production | Do not include initially | Prefer treating RaFSIP as a process scheme rather than scaling ice number production alone, because the scheme calculates associated number and mass transfers. Revisit only if a physically consistent parameter is identified. |

| Sl. No. | Process group | Candidate parameter / scheme | Code variable or implementation | Relevance | Initial priority | Status / questions |
|---:|---|---|---|---|---|---|
| 3 | Convection | `conv_entrpen` | OpenIFS convection parameter | Convective entrainment and penetrative convection | Optional | Include if sensitivity analysis indicates an influence on MPC properties, cloud condensate or precipitation. |
| 4 | Convection | `conv_entrscv` | OpenIFS convection parameter | Shallow-convective entrainment and boundary-layer cloud development | Optional | Potentially relevant to low-level mixed-phase clouds; assess its sensitivity before inclusion. |
| 5 | Convection | `conv_cprcon` | OpenIFS convection parameter | Convective precipitation conversion and condensate partitioning | Optional / medium priority | Include if sensitivity analysis indicates an influence on precipitation, cloud condensate or mixed-phase cloud properties. |
## 5. Output and diagnostic requirements

### 5.1 Existing MMPPE output list

**Retain the complete MMPPE output list unchanged** for the MPC-PPE. This includes the existing aerosol, CCN, cloud, precipitation, meteorological, radiation, PI-subset, optional MODIS, and optional mode-specific AOD diagnostics. In particular, the MMPPE list already contains variables such as `nmricnc`, `nmrcdnc`, `icncvi`, `cdncvi`, `wa`, `wb`, `lwp`, `clivi`, `clw`, and `cli`. These should not be listed again as new variables.

The additions below are intended to capture process-level information that is not in the existing MMPPE list. Proposed names are descriptive placeholders, not confirmed GRIB short names or existing output fields.

### 5.2 Additional diagnostics proposed for MPC-PPE

| Diagnostic (proposed name) | What it represents | Dimensions / frequency | Units | Status / implementation check |
|---|---|---|---|---|
| `inp` | INP number concentration | 3D; 6-hourly and monthly | m⁻³ | New diagnostic ? |
| `pr_ice_nuc` | Primary ice-nucleation rate | 3D; 6-hourly and monthly | m⁻³ s⁻¹ (?) | New diagnostic ? |
| `nuc_bin` | Binary H₂SO₄–H₂O nucleation rate (`zsnrate`) | 3D; 6-hourly and monthly | Verify in code | ? |
| `nuc_org` | Organic nucleation rate (`zonrate`) | 3D; 6-hourly and monthly | Verify in code | ? |
| `nuc_clust` | NH₃–H₂SO₄ cluster nucleation rate (`znhrate`) | 3D; 6-hourly and monthly | Verify in code | ? |
| `sip_rate` | Total secondary ice production | 3D; 6-hourly and monthly | Verify in code | Identify the exact `SIP` field and establish whether it is a tendency per timestep or a rate per second before assigning units. |
| `sip_br` | SIP contribution from collisional break-up | 3D; 6-hourly and monthly | Verify in code | Need to implement! |
| `sip_ds` | SIP contribution from droplet shattering | 3D; 6-hourly and monthly | Verify in code | Need to implement! |
| `sip_hm` | SIP contribution from Hallett–Mossop rime-splintering | 3D; 6-hourly and monthly | Verify in code | ANeed to implement! |
| `qirsip` | RaFSIP ice-mass transfer/tendency diagnostic | 3D; 6-hourly and monthly | Verify in code | Based on the RaFSIP `QIRSIP` field. Need to implement! |
| `qicsip` | RaFSIP cloud-ice-mass transfer/tendency diagnostic | 3D; 6-hourly and monthly | Verify in code | Based on the RaFSIP `QICSIP` field. Need to implement!. |
| `riming_rate` | Riming process rate | 3D; 6-hourly and monthly | Verify in code | Optional. Add only if a suitable process-rate field is available and its definition is clear. |
| `rimed_ice_mass` | Mass of rimed ice / rimed-ice diagnostic | 3D; 6-hourly and monthly | Verify in code | Optional. Confirm that the model carries or diagnoses this quantity distinctly. |

The first priority additions are `inp`, `pr_ice_nuc`, `sip_rate`, `qirsip`, and `qicsip`, subject to confirming that the corresponding fields exist and their definitions are suitable. The NPF rates should also be added if the NPF scaling parameters are retained. Mechanism-specific SIP rates and riming diagnostics are useful extensions if separately available.


### 5.3 Frequency and vertical sampling

The existing MMPPE variables and their output frequencies should remain unchanged. For process evaluation, consider adding 6-hourly 3D profiles for the new process diagnostics above. Where storage permits, also consider increasing the temporal frequency or retaining selected vertical levels for existing variables such as `wa`, `clw`, `cli`, `nmrcdnc` and `nmricnc`. This is a frequency/sampling extension, not a request to add duplicate variables.

#### Highly Recommended: 6H outputs of wa`, `clw`, `cli`, `nmrcdnc` and `nmricnc`

### 5.4 Radiative diagnostics

Retain the existing MMPPE radiation output list. Aerosol-free radiative diagnostics and ACI/ARI separation depend on the availability and validation of the double-call radiation implementation. Do not assume that aerosol-free diagnostics are available until the implementation is confirmed in the production branch.

## 6. Model developments and dependencies

| Development | Relevance | Current working status / dependency |
|---|---|---|
| Wnet / updraft scheme | Updraft variability and aerosol activation | Implemented in the PPE work branch |
| Ullrich primary INP scheme | Aerosol-dependent primary ice nucleation | Present in the current branch according to the source review |
| Gao INP scheme | Alternative primary ice nucleation | Separate branch by Carl. |
| RaFSIP | Secondary ice production | Integrated into the PPE branch. |
| Double-call radiation | Separate aerosol/cloud radiative effects | Follow up with the KNMI team. |
| NPF | New particle formation | Three parameter rate scalings proposed. |
| SOA | Organic aerosol formation and growth | Pending implementation improvements and expert review; follow the relevant pull request. |
| Marine primary organic aerosol (MPOA) | Marine organic aerosol, potentially relevant to marine CCN and INP | Clarify whether effects enter online activation and ice nucleation or are estimated offline; obtain code and integration details. |


## 7. Outstanding decisions

### Scientific design

- [ ] Confirm the main MPC research questions and evaluation diagnostics.
- [ ] Agree the final PI/PD experiment definition and pairing.
- [ ] Agree the target simulation period and calendar dates.
- [ ] Confirm whether the same overall configuration can be maintained across participating models.

### Parameter shortlist

- [ ] Decide whether to retain all three NPF rate scalings.
- [ ] Confirm organic nucleation treatment with and without SOA.
- [ ] Select the primary INP scheme: Ullrich or Gao.
- [ ] Confirm the dust-emission parameter appropriate for the INP configuration.
- [ ] Screen SO₂, DMS, sea-salt, carbonaceous aerosol, hygroscopicity, and wet-deposition parameters using MMPPE results.
- [ ] Identify the exact activated-droplet parameter.
- [ ] Screen convection and turbulence parameters.
- [ ] Decide whether any RaFSIP parameter can be perturbed consistently.

### Diagnostics and model implementation

- [ ] Preserve the full MMPPE output list.
- [ ] Identify and implement the additional INP and primary ice-nucleation diagnostics.
- [ ] Identify and implement total SIP and the `QIRSIP` / `QICSIP` diagnostics.
- [ ] Verify units, dimensions, sign conventions, and output frequencies for every new diagnostic.
- [ ] Add NPF pathway rates if the corresponding parameters are retained.
- [ ] Complete and test RaFSIP integration.
- [ ] Confirm double-call radiation availability.
- [ ] Follow SOA implementation and expert review.
- [ ] Clarify MPOA online coupling and code availability.
- [ ] Confirm whether COSP is excluded from initial production.
- [ ] Record exact source branches/commits and namelist settings.

### Ensemble and resources

- [ ] Set default values and parameter ranges.
- [ ] Choose sampling method and ensemble size.
- [ ] Estimate compute cost, including shared CTL spin-up, member spin-ups, and production.
- [ ] Confirm resource allocation.
- [ ] Prepare automated experiment generation, restart handling, and post-processing.



## 8. Suggested repository structure

```text
MPC-PPE/
├── README.md
├── docs/
│   ├── parameter_register.md
│   ├── experimental_design.md
│   ├── output_requirements.md
│   ├── model_developments.md
│   └── decisions_and_meetings.md
├── config/
│   └── README.md
├── scripts/
│   └── README.md
└── analysis/
    └── README.md
```

The README is the project overview and decision register. Detailed parameter ranges, model configuration instructions, and analysis methods can be moved into the corresponding files as the project develops.

## 10. References and implementation links

Add verified references and links here as the design is finalised. Candidate references include:

- Riccobono et al. (2014), for the organic nucleation treatment mentioned in the SOA implementation discussion.
- Ullrich et al. (2017), for the immersion-freezing parameterisation.
- Gao et al. (2024), for the alternative INP parameterisation discussed for the separate development branch.
- RaFSIP / RaFSIPv2 documentation and implementation repository.
- The SOA implementation pull request and MPOA implementation documentation.

---

## Change log

| Date | Change |
|---|---|
| 17 December 2026 | Initial working README drafted from MPC-PPE planning discussions. |
| 17 December 2026 | Reformatted Markdown tables; consolidated candidate parameters into one register; added process-level diagnostic requirements while retaining the existing MMPPE output list. |
