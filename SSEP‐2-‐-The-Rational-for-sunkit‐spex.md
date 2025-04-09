# SSEP-2 - The Rational for sunkit-spex 

| SSEP          | 2                                                   |
|---------------|-----------------------------------------------------|
| Title         | The Rational for sunkit-spex                        |
| Author(s)     | [First Last](https://orcid.org/0000-0000-0000-0000) |
| Contact Email | <me@myemail.org>                                    |
| Date-created  | YYYY-MM-DD                                          |
| Date-updated  | YYYY-MM-SS                                          |
| Type          | Informational                                       |
| Discussion    | link to discussion if available                     |
| Status        | < Discussiom \| Accepted \| Rejected >              |

## Introduction

A number of factors have lead to the need for a new package to facilitate the analysis of current and future solar 
X-ray observations and other spectral data. While the initial focus of sunkit-spex is to support solar X-ray 
observations the intent to support more types of observation and models in the future.


There are currently a number of X-ray spectrometer which observe the Sun from different positions in the Heliosphere so previously acceptable assumption of rough Earth based locations and distances are no longer valid. Additionally each instrument has their own unique capabilities (energy and temporal ranges and resolutions) and characteristics.  Further these observation from different vantage point off the possibly to study addition X-ray emission properties such  as directivity. The move towards more open, fair and reproducible science has led to a trend away from the use closed source and or commercial languages, libraries and packages. Moreover a trend toward open development and programming knowledge and skill has a towards python.

## Discussion

The discussion is perhaps best lead by stating high level goals and requirements:
* Open Development (community lead) - more than just publishing the source code
* Open Source
* Python first or at least very good python interfaces
* Interactive Analysis (easily change time and energy ranges, models, spectra)
* Data container for spectra supporting a standard API to N-dimensional spectral observations from different detectors and instruments in different locations (distances) in the Heliosphere
* Model and fit potentially complex (non-isotropic, polarisation, spatial, etc) models to sets of observations simultaneously.
   * In particular simultaneous fits which each spectra and model pair can have different statistics
* Analyse large numbers of spectra in large number of events
* Support user defined models
* Solar Specific Models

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

#### [Sherpa]()

#### [XSPEC]()


## The need and desire for sunkit-spex

Open development
Python
solar model
imaging spectroscopy
support current multi-viewpoint observation and future instruments and models (polarisation, directivity, imaging spectroscopy, focusing optics)
