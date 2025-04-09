# SSEP-3 - Data Containers

| SSEP          | 3                                                   |
|---------------|-----------------------------------------------------|
| Title         | Data Containers                                     |
| Author(s)     | [First Last](https://orcid.org/0000-0000-0000-0000) |
| Contact Email | <me@myemail.org>                                    |
| Date-created  | YYYY-MM-DD                                          |
| Date-updated  | YYYY-MM-SS                                          |
| Type          | Standard                                            |
| Discussion    | link to discussion if available                     |
| Status        | < Discussiom \| Accepted \| Rejected >              |

## Introduction

X-ray observations and associated information has different shapes, sizes, types and formats. A crucial aspect of 
sunkit-spex is the development of data containers which offer standardised access (APIs) to the spectra and associated
data required to analyse them. As there are now numerous X-ray observatories in different locations in the heliosphere
old assumption of constant location and distance to from the source can no longer me be made. Current X-ray instruments 
can produce event lists,  1D (e.g. energy), 2D (e.g. time, energy ), 3D (space, space, energy) and even 4D spectra 
(space, space, energy, time) while future instrument may also record other properties such as polarisation. It is often 
possible and necessary to transform/represent a higher dimensional spectra as a lower for example by summing over time 
in a 2D (time, energy) to obtain an 1D spectra.

> [!NOTE]
> Event-list should probablly be in a different SSEP ?

In addition to the spectra themselves a required aspect of X-ray analysis is the spectral response of the instrument. 
The spectral response information can come in similarly varied shapes, sizes, types and formats in some case the 
information is split into different files.  A key challenge is to support the same API on the SR data container and the 
spectra container, this is critical as what ever operations are carried out on the spectra the appropriate corresponding
actions must be also carried out on the spectral response. As an example take the case of summing over adjacent spectral
energy bins the same action must be performed on the response however this action can be more complex.

Further both the spectra and spectral response will both come with associated meta data which may contain important 
information necessary for analysis and fitting

Thie SSEP aims to lay out the high level API for the spectral data object/s. Event list data will delt with in separate 
SSEP. 

## Discussion

### Inspiration from Exising Data Containers
[sunpy](https://docs.sunpy.org/en/stable/) has two data containers which we can draw from namely 
[Map](https://docs.sunpy.org/en/stable/reference/map.html) and 
[TimeSeries](https://docs.sunpy.org/en/stable/reference/timeseries.html). As there position of the instrument
can no longer be fixed and assumed to be roughly earth located the maps coordinate frame and observer location 
properties provide a possible approach to incorporating this information.

[specutils](https://specutils.readthedocs.io/en/latest/) Spectrum1D, SpectrumCollection and SpectrumList are designed to
hold exactly the kind of data we need to but from a slightly different domain. The differences and some of the potential 
issues are discussed on this [XraySpectrum1D class with loaders](https://github.com/astropy/specutils/pull/427#top) now 
admittedly very old PR. Essentially the difficulties in mapping operations and information from the spectra to the 
response.  

[NDCube 2.0](https://docs.sunpy.org/projects/ndcube/en/stable/introduction.html) provides a number of high level object 
for representing multidimensional data with a particular focus on WCS and GWCS namely NDCube, NDCubeSequence and 
NDCollection. The similarity between the specutils containers and the NDCub containers is no accident specutils is based
on the NDCube objects. Further sunpy Map is in the processing of being refactored to eventually be and NDCube. Recent 
progress on sliceable metadata makes NDCube

### One Container, Two Container, 3
The question of how many high level (public API) objects is not trivial a single n-dimensional spectrum object 
The spectrometer response information can come in a number of

### What is data and what metadata
Following NDCube we can define metadata as 

### Proposal

#### **Spectrum**

#### **SpectrometerResponse**

## Decision
