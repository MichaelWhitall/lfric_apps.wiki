This page documents the changes to the model which are included in a CoMorph-CASIM package branch.  This merges together various branches affecting both schemes, for testing developments towards the Unified Physics configuration.

**The CoMorph-CASIM package branch: [vn3.2_comorph_casim](https://github.com/MetOffice/lfric_apps/compare/main...MichaelWhitall:lfric_apps:vn3.2_comorph_casim)**

**Equivalent branch in the UM: [vn14.2_comorph_casim](https://github.com/MetOffice/um/compare/main...MichaelWhitall:um:vn14.2_comorph_casim)**

**Linked CASIM branch: [vn3.2_comorph_casim](https://github.com/MetOffice/casim/compare/main...MichaelWhitall:casim:vn3.2_comorph_casim)**

To use these, modify the `dependencies.yaml` file in your workflow to include both the main package branch (lfric_apps or UM) _and_ the linked CASIM branch in the compile.

You then need to setup the workflow's namelists consistent with the package branch meta-data.  To do this, run the package branch upgrade macro on your lfric_atm app:
```
cd app/lfric_atm
rose app-upgrade -M <path-to-copy-of-vn3.2_comorph_casim_test>/rose-meta -a vn3.2_t709
```
Where `<path-to-copy-of-vn3.2_comorph_casim_test>` is a path to a copy of the branch locally, e.g. in a git clone of lfric_apps.  Note that you need to use the meta-data from a copy of the branch _in-which the apply_macros.py script has been run_.  Otherwise, the branch's changes to the meta-data and upgrade macros for the physics schemes will not have been copied to the main lfric_atm meta-data and will not be visible to the rose app-upgrade command.  The apply_macros.py script has been run for this purpose in this "test branch":

[vn3.2_comorph_casim_test](https://github.com/MichaelWhitall/lfric_apps/compare/vn3.2_comorph_casim...MichaelWhitall:lfric_apps:vn3.2_comorph_casim_test)

The following branches have been merged into the package so-far:

| Description | Issue page | lfric_apps branch | Namelist changes to switch on | Equivalent UM branch |
|-------------|------------|-------------------|-------------------------------|----------------------|
| | | | | |
| CoMorph KGO-preserving refactoring | [#713](https://github.com/MetOffice/lfric_apps/issues/713) | [vn3.2_comorph_refact2](https://github.com/MetOffice/lfric_apps/compare/main...MichaelWhitall:lfric_apps:vn3.2_comorph_refact2?w=1)<br> (lodged in vn3.3) | None (but need to run branch macro) | [vn14.2_comorph_refact2](https://github.com/MichaelWhitall/um/compare/vn14.2_comorph_dev_lilf...MichaelWhitall:um:vn14.2_comorph_refact2?w=1) |
| | | | | |
| CoMorph KGO-breaking refactoring | [#251](https://github.com/MetOffice/lfric_apps/issues/251) | [vn3.2_comorph_refact3](https://github.com/MichaelWhitall/lfric_apps/compare/vn3.2_comorph_refact2...MichaelWhitall:lfric_apps:vn3.2_comorph_refact3?w=1)<br> (lodged in vn3.3) | None (but need to run branch macro) | [vn14.2_comorph_refact3](https://github.com/MichaelWhitall/um/compare/vn14.2_comorph_refact2...MichaelWhitall:um:vn14.2_comorph_refact3?w=1) |
| | | | | |
| CASIM PC2 reponse (ice-fraction increment) | [#687](https://github.com/MetOffice/lfric_apps/pull/687) | [vn3.2_casim_pc2_response](https://github.com/MetOffice/lfric_apps/compare/main...MichaelWhitall:lfric_apps:vn3.2_casim_pc2_response?w=1)<br> (lodged in vn3.3)<br> (also includes bug-fix; missing factor of rho in droplet number passed to radiation) | None | None (already on UM trunk) |
| | | | | |
| CASIM coupling to prognostic precipitation fraction used with CoMorph | [#258](https://github.com/MetOffice/lfric_apps/issues/258) | [vn3.2_casim_precfrac](https://github.com/MetOffice/lfric_apps/compare/main...MichaelWhitall:lfric_apps:vn3.2_casim_precfrac?w=1) | None (but need to run branch macro) | [vn14.2_casim_precfrac](https://github.com/MichaelWhitall/um/compare/vn14.2_comorph_dev_lilf...MichaelWhitall:um:vn14.2_casim_precfrac?w=1)<br> (also includes fixes in CASIM PC2 response consistent with lfric_apps branch [vn3.2_casim_pc2_response](https://github.com/MetOffice/lfric_apps/compare/main...MichaelWhitall:lfric_apps:vn3.2_casim_pc2_response?w=1)) |
| | | | | |
| CoMorph transport and detrainment of CASIM number concentrations | [#241](https://github.com/MetOffice/lfric_apps/issues/241) | [vn3.2_comorph_nconcs](https://github.com/MichaelWhitall/lfric_apps/compare/vn3.2_comorph_refact3...MichaelWhitall:lfric_apps:vn3.2_comorph_nconcs?w=1) | `cv_numconcs=.true.`<br> `fix_casim_tidy=.true.` | [vn14.2_comorph_nconcs](https://github.com/MichaelWhitall/um/compare/vn14.2_comorph_refact3...MichaelWhitall:um:vn14.2_comorph_nconcs?w=1) |
| | | | | |
| CoMorph microphysics changes for CASIM 2nd ice category | [#240](https://github.com/MetOffice/lfric_apps/issues/240) | [vn3.2_comorph_snow](https://github.com/MichaelWhitall/lfric_apps/compare/vn3.2_comorph_refact3...MichaelWhitall:lfric_apps:vn3.2_comorph_snow?w=1) | `cv_snow=.true.` | [vn14.2_comorph_snow](https://github.com/MichaelWhitall/um/compare/vn14.2_comorph_refact3...MichaelWhitall:um:vn14.2_comorph_snow?w=1) |
| | | | | |
| CASIM autoconversion and accretion enhancement by sub-grid inhomogeneity | [casim Issue#14](https://github.com/MetOffice/casim/issues/14) | [vn3.2_casim_inhom_rain](https://github.com/MetOffice/lfric_apps/compare/main...MichaelWhitall:lfric_apps:vn3.2_casim_inhom_rain?w=1)<br> + linked CASIM branch [vn3.2_inhom_rain](https://github.com/MetOffice/casim/compare/main...MichaelWhitall:casim:vn3.2_inhom_rain?w=1) | `casim_inhom_rain=.true.` | [vn14.2_casim_inhom_rain](https://github.com/MichaelWhitall/um/compare/vn14.2_comorph_dev_lilf...MichaelWhitall:um:vn14.2_casim_inhom_rain?w=1) |
| | | | | |
| CoMorph convective versus large-scale precip diagnostics | [#846](https://github.com/MetOffice/lfric_apps/issues/846) | [vn3.2_comorph_conv_precip_diag](https://github.com/MetOffice/lfric_apps/compare/main...MichaelWhitall:lfric_apps:vn3.2_comorph_conv_precip_diag?w=1) | None | [vn14.2_comorph-conv_precip_diag](https://github.com/MichaelWhitall/um/compare/vn14.2_comorph_dev_lilf...MichaelWhitall:um:vn14.2_comorph_conv_precip_diag?w=1) |
| | | | | |
| Extra CASIM global fixes (CASIM-PC2 coupling, CASIM activation of droplet number) | See PRs [#687](https://github.com/MetOffice/lfric_apps/pull/687), [#709](https://github.com/MetOffice/lfric_apps/pull/709)+[casim#19](https://github.com/MetOffice/casim/pull/19), [#954](https://github.com/MetOffice/lfric_apps/pull/954) | [vn3.2_casim_pc2_ice_sublimation](https://github.com/MetOffice/lfric_apps/compare/main...MichaelWhitall:lfric_apps:vn3.2_casim_pc2_ice_sublimation?w=1)<br> + linked CASIM branch [vn3.2_activation_fix](https://github.com/MetOffice/casim/compare/main...MichaelWhitall:casim:vn3.2_activation_fix?w=1) | `casim_activation='arg'` | ??? |
| | | | | |
| Bug-fix to turbulent wind-stress update by the boundary-layer implicit solver (affects frictional heating) | [#897](https://github.com/MetOffice/lfric_apps/issues/897) | [vn3.2_implicit_stress_fix](https://github.com/MetOffice/lfric_apps/compare/main...Adrian-Lock:lfric_apps:vn3.2_implicit_stress_fix) | None (fix hard-wired) | [vn14.2_implicit_stress_fix](https://github.com/MetOffice/um/compare/main...MichaelWhitall:um:vn14.2_implicit_stress_fix) |
| | | | | |
| Fix bug when calling boundary-layer implicit solver before convection | [#980](https://github.com/MetOffice/lfric_apps/issues/980) | [vn3.2_fix_blimp_b4_conv](https://github.com/MetOffice/lfric_apps/compare/main...MichaelWhitall:lfric_apps:vn3.2_fix_blimp_b4_conv) | None | Bug not present in UM |
| | | | | |
| Prognostic entrainment in CoMorph | [#844](https://github.com/MetOffice/lfric_apps/issues/844) | [vn3.2_comorph_progent](https://github.com/MichaelWhitall/lfric_apps/compare/vn3.2_comorph_refact3...MichaelWhitall:lfric_apps:vn3.2_comorph_progent) | `prog_ent_opt='3d_qfac'`<br> `par_radius_ppn_min=0.0`<br> `par_radius_ppn_pow=1.0`<br> `tau_conv_prog_precip=10800.0` | [vn14.2_comorph_progent](https://github.com/MichaelWhitall/um/compare/vn14.2_comorph_refact3...MichaelWhitall:um:vn14.2_comorph_progent) |
