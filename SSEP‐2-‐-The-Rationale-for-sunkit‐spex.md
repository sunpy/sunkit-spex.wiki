# SSEP-2 - The Rationale for sunkit-spex 

| SSEP          | 2                                                   |
|---------------|-----------------------------------------------------|
| Title         | The Rationale for sunkit-spex                        |
| Author(s)     | [First Last](https://orcid.org/0000-0000-0000-0000) |
| Contact Email | <me@myemail.org>                                    |
| Date-created  | YYYY-MM-DD                                          |
| Date-updated  | YYYY-MM-SS                                          |
| Type          | Informational                                       |
| Discussion    | link to discussion if available                     |
| Status        | < Discussiom \| Accepted \| Rejected >              |

## Introduction

A number of factors have led to the need for a modern, open, and extensible package to support the analysis of current and future solar X-ray and related spectral data. While the initial focus of Sunkit-SPEX is solar X-ray spectroscopy, the long-term vision includes support for broader heliophysics and astrophysical applications.

There are now multiple X-ray spectrometers observing the Sun from various vantage points in the heliosphere. This undermines the validity of Earth-centric assumptions used in older tools. Each instrument also comes with unique capabilities—energy ranges, time resolutions, spectral sensitivities—and requires flexible tools to support comparative and joint analyses. Multi-point observations allow new diagnostics, such as directivity and anisotropy, that legacy tools were not designed to handle.

Simultaneously, the scientific community is transitioning away from closed-source software and commercial languages such as IDL, in favor of open development ecosystems. Python, in particular, has become the dominant language for scientific computing, offering a rich ecosystem of packages, community engagement, and lower entry barriers.

## Detailed Description

The following high-level goals and requirements have been identified as central to the development of Sunkit-SPEX:

* **Open Development**: Community-driven development with open code reviews, issue tracking, and design discussions.
* **Open Source**: Fully open-licensed code base enabling transparency, reuse, and extensibility.
* **Python-First**: Native Python design with integration into common scientific packages like Astropy, NumPy, and SciPy.

* **Interactive Analysis**: Support interactive analysis such as adjusting time/energy bins, models, and visualisation of fit results.

* **Flexible Spectral Data Containers**: Support for multi-dimensional, multi-instrument, and multi-observation spectral datasets with standard APIs.

* **Joint Fitting Framework**: Enable complex joint fitting across instruments and time, supporting heterogeneous statistical assumptions per observation.

* **Large-Scale Analysis**: Facilitate batch processing and statistical exploration of thousands of spectra across solar events.

* **User-Defined Models**: Allow users to plug in custom physical models and explore alternative formulations.

* **Solar-Specific Models**: Include canonical solar models such as thick/thin target bremsstrahlung, albedo and extensions such as directivity and polarisation.

* **Support for Future Instruments**: Enable imaging spectroscopy, polarimetry, and data from focusing optics instruments.

### Existing Packages and Libaries
| Library                                  | OSPEX | SHERPA | XSPEC | SPEX |
|------------------------------------------|-------|--------|-------|------|
| Open Development                         | 🟠    | 🟠     | 🟠   | |
| Open Source                              | 🔴    | 🟢     | 🟢   | |
| Pythonic                                 | 🔴    | 🟡     | 🟡   | |
| Interactive Analysis                     | 🟢    |        | 🟠   | |
| Data Container                           | 🟢    | 🟡     | 🟠   | |
| Joint Fitting <br> (individual statistics) | 🔴    | 🟠     | 🟠   | |
| Support large numbers of spectra         | 🟢    |        |      | |
| User defined models                      | 🟠    | 🟢     | 🟢   | |
| Solar Specific models                    |  🟢    |        |       | |

🟢Good, 🟡Ok,🟠 Not great,🔴 Bad  

#### [OSPEX](https://hesperia.gsfc.nasa.gov/ssw/packages/spex/doc/ospex_explanation.htm#OSPEX%20vs%20SPEX)
OSPEX (Object Spectral Executive) is an object-oriented interface for X-ray spectral analysis of solar data and the next
generation of SPEX (Spectral Executive). OSPEX is a defacto standard in solar X-ray analysis. OSPEX is written in IDL a
proprietary and commercially licenced language. While the OSPEX source code is available and changes can be requested it
doesn't follow modern open development practices. The commerial liceanse and development pratices can cause issue with
open science mandates. OSPEX provides access to specific solar model e.g. the thick and thin target hard X-ray models 
and their deriviaties. OSPEX provides and GUI and scripting interface and support the analysis of many spectra.

#### [SHERPA](https://cxc.cfa.harvard.edu/sherpa/)
SHERPA is an open-source modeling and fitting library developed by the Chandra X-ray Center. It supports complex fitting workflows and user-defined models, but its solar-specific support is minimal. Python integration exists but is not fully native or interactive for exploratory use cases.

#### [XSPEC](https://heasarc.gsfc.nasa.gov/xanadu/xspec/) 
XSPEC is widely used in astrophysics and supports powerful statistical modeling. However, its Python interface is secondary, and it lacks interactive capabilities and support for solar-specific physics. It also assumes centralized observations and is not optimized for heliospheric variability.

## The need and vision for sunkit-spex

Sunkit-SPEX is envisioned as a next-generation tool that addresses the following unmet needs:

* Modern, community-led development with transparency and collaboration at its core.
* Python-first design, ensuring accessibility and integration with the scientific Python stack.
* Purpose-built for solar spectroscopy, but extensible to other domains.
* Full support for existing and upcoming mission data, including multi-vantage, polarized, and imaging spectroscopy.
* Native support for joint fitting with flexible statistical modeling.
* Scalability for high-volume data from long-duration events or high-cadence instruments.
* Emphasis on user experience with interactive tools and modular APIs.


## Decision Rationale
Sunkit-SPEX represents a foundational shift toward a modern, open, and extensible ecosystem for solar X-ray and spectral data analysis. It fills a critical gap in current capabilities and aligns with the scientific community's values of openness, reproducibility, and collaboration. This proposal provides the rationale for its continued development and adoption.