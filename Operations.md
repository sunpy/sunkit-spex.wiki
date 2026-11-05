# The operations

| Operation | Axis / space | Linear? | Affects data | Affects response | Notes |
|---|---|---|---|---|---|
| Group channels, crop, mask | count | yes | ✔ | RMF/SRM count axis | Already covered; exact and automatic |
| Gain / offset (energy calibration) | count | yes in flux, nonlinear in parameters | ✗ (channels are unchanged; their energies move) | RMF/SRM | Often fitted, as XSPEC's `gain fit` does |
| Extra broadening of energy resolution | count | yes | ✗ | RMF/SRM | Convolution in channel space |
| Pile-up | count | **no** (depends on rate) | ✗ | applied after the RMF | Must run on unbinned channels **before** grouping |
| Dead time / livetime | count / time | scaling, or nonlinear if it depends on rate | ✔ (exposure) | scalar, or a node after the RMF | |
| Background (subtract or model) | count | yes | background spectrum | ✗, or its own response | The background must receive the same operations as the data |
| Systematic errors | count | — | uncertainties only | ✗ | Applies to the data only |
| Regrid / oversample photon axis | photon | yes, but needs weights | ✗ | ARF, RMF photon axis, grid | Explicit only |
| Filter / attenuator transmission, normalisation or cross-calibration constant | photon | yes (diagonal) | ✗ | ARF-like node | Often fitted |
| Albedo | photon → photon | yes (full matrix) | ✗ | node before the ARF | Already in [albedo.py](sunkit_spex/models/physical/albedo.py); depends on viewing angle |
| Combining time intervals | time | yes, weighted | ✔ sum counts | exposure-weighted average of responses | Attenuator changes within an interval give a *mixture* of SRMs |
| Summing detectors or pixels (STIX, RHESSI) | detector | yes | ✔ sum | sum of the individual responses | Each detector has its own SRM |
| Co-adding observations | observation | yes, weighted | ✔ | the `addarf` / `addrmf` equivalent | |
| Region / PSF fraction (NuSTAR) | spatial | yes (scaling) | ✔ extraction | ARF | |
 