This page documents the changes to the model which are included in a CoMorph-CASIM package branch.  This merges together various branches affecting both schemes, for testing developments towards the Unified Physics configuration.

**The CoMorph-CASIM package branch: [vn3.2_comorph_casim](https://github.com/MetOffice/lfric_apps/compare/main...MichaelWhitall:lfric_apps:vn3.2_comorph_casim)**

**Equivalent branch in the UM: [vn14.2_comorph_casim](https://github.com/MetOffice/um/compare/main...MichaelWhitall:um:vn14.2_comorph_casim)**

The following branches have been merged into these:

| Description | Issue page | lfric_apps branch | Namelist changes to switch on | Equivalent UM branch |
|-------------|------------|-------------------|-------------------------------|----------------------|
| CoMorph KGO-preserving refactoring | [#713](https://github.com/MetOffice/lfric_apps/issues/713) | [vn3.2_comorph_refact2](https://github.com/MetOffice/lfric_apps/compare/main...MichaelWhitall:lfric_apps:vn3.2_comorph_refact2?w=1) | None (but need to run branch macro) | [vn14.2_comorph_refact2](https://github.com/MichaelWhitall/um/compare/vn14.2_comorph_dev_lilf...MichaelWhitall:um:vn14.2_comorph_refact2?w=1) |
| CoMorph KGO-breaking refactoring | [#251](https://github.com/MetOffice/lfric_apps/issues/251) | [vn3.2_comorph_refact3](https://github.com/MichaelWhitall/lfric_apps/compare/vn3.2_comorph_refact2...MichaelWhitall:lfric_apps:vn3.2_comorph_refact3?w=1) | None (but need to run branch macro) | [vn14.2_comorph_refact3](https://github.com/MichaelWhitall/um/compare/vn14.2_comorph_refact2...MichaelWhitall:um:vn14.2_comorph_refact3?w=1) |
| CASIM PC2 reponse (ice-fraction increment) | [#687](https://github.com/MetOffice/lfric_apps/pull/687) | [vn3.2_casim_pc2_response](https://github.com/MetOffice/lfric_apps/compare/main...MichaelWhitall:lfric_apps:vn3.2_casim_pc2_response?w=1)<br> (also includes bug-fix; missing factor of rho in droplet number passed to radiation) | None | None (already on UM trunk) |
| CASIM coupling to prognostic precipitation fraction used with CoMorph | [#258](https://github.com/MetOffice/lfric_apps/issues/258) | [vn3.2_casim_precfrac](https://github.com/MetOffice/lfric_apps/compare/main...MichaelWhitall:lfric_apps:vn3.2_casim_precfrac?w=1) | None (but need to run branch macro) | [vn14.2_casim_precfrac](https://github.com/MichaelWhitall/um/compare/vn14.2_comorph_dev_lilf...MichaelWhitall:um:vn14.2_casim_precfrac?w=1)<br> (also includes fixes in CASIM PC2 response consistent with lfric_apps branch [vn3.2_casim_pc2_response](https://github.com/MetOffice/lfric_apps/compare/main...MichaelWhitall:lfric_apps:vn3.2_casim_pc2_response?w=1)) |
| CoMorph transport and detrainment of CASIM number concentrations | [#241](https://github.com/MetOffice/lfric_apps/issues/241) | [vn3.2_comorph_nconcs](https://github.com/MichaelWhitall/lfric_apps/compare/vn3.2_comorph_refact3...MichaelWhitall:lfric_apps:vn3.2_comorph_nconcs?w=1) | `cv_numconcs=.true.`<br> `fix_casim_tidy=.true.` | [vn14.2_comorph_nconcs](https://github.com/MichaelWhitall/um/compare/vn14.2_comorph_refact3...MichaelWhitall:um:vn14.2_comorph_nconcs?w=1) |
| CoMorph microphysics changes for CASIM 2nd ice category | [#240](https://github.com/MetOffice/lfric_apps/issues/240) | [vn3.2_comorph_snow](https://github.com/MichaelWhitall/lfric_apps/compare/vn3.2_comorph_refact3...MichaelWhitall:lfric_apps:vn3.2_comorph_snow?w=1) | `cv_snow=.true.` | [vn14.2_comorph_snow](https://github.com/MichaelWhitall/um/compare/vn14.2_comorph_refact3...MichaelWhitall:um:vn14.2_comorph_snow?w=1) |

Another branch still under testing / not merged into the package branch yet:

Account for sub-grid inhomogeneity in CASIM autoconversion and accretion:<br>
Currently documented on [casim Issue#14](https://github.com/MetOffice/casim/issues/14)<br>
lfric_apps branch: [vn3.2_casim_inhom_rain](https://github.com/MetOffice/lfric_apps/compare/main...MichaelWhitall:lfric_apps:vn3.2_casim_inhom_rain?w=1)<br>
UM branch: [vn14.2_casim_inhom_rain](https://github.com/MichaelWhitall/um/compare/vn14.2_comorph_dev_lilf...MichaelWhitall:um:vn14.2_casim_inhom_rain?w=1)<br>
CASIM branch: [vn3.2_inhom_rain](https://github.com/MetOffice/casim/compare/main...MichaelWhitall:casim:vn3.2_inhom_rain?w=1)
