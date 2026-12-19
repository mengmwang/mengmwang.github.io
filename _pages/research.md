---
layout: page
permalink: /research/
title: Research
description: Publications, Research and Teaching
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

## Publications

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>

<br>

## Research

#### Signal Analysis Techniques for Resting State Functional Near-Infrared Spectroscopy

_April 2017 - December 2022_

[Functional Near-InfraRed Spectroscopy (fNIRS)](https://en.wikipedia.org/wiki/Functional_near-infrared_spectroscopy) has widespread acceptance as a non-invasive neuroimaging modality of monitoring cerebral perfusion and brain functional activities. It offers advantages such as safety, affordability and portability. FNIRS uses light in near infra-red spectrum (600-900nm) to penetrate human brain tissue and estimates the oxygenation condition based on the proportion of light absorbed. The focus for the research is signal processing methods used in fNIRS.

**Motion Artefact Removal**

Artefacts and noise need to be separated from fNIRS physiological signals. This project focuses on removing motion-related artefacts. [A new motion artefact removal algorithm](https://github.com/mengmwang/FNIRS-MAR) based on robust parameter estimation is proposed. Results illustrate that the proposed algorithm can outperform the state-of-art algorithms in removing motion artefacts. Moreover, the proposed algorithm is robust in estimating the parameters under different interference conditions.

**Violation of the Whiteness Assumption in fNIRS RSFC**

Resting-state functional connectivity (FC) methods applied to fNIRS data assume that the signals are white. If this assumption is violated, statistical tests are invalid and connectivity may be artificially recorded. Temporal filtering is known to cause a violation of the whiteness assumption, and corrections to statistical tests of connectivity have been proposed for fMRI data. However, such corrections assume that unfiltered signals are white. It is known that fNIRS signals are typically not white prior to preprocessing. We propose [a correction to statistical tests of functional connectivity](https://github.com/mengmwang/FNIRS-RSFC), that accounts for both non-white fNIRS data and the further effects of filtering.

**Violation of the Stationarity Assumption in fNIRS RSFC**

Functional Near-Infrared Spectroscopy (fNIRS) signals are contaminated by various sources of noise, including physiological noise and motion artefacts, both of which can change over time. We empirically establish the non-stationarity of fNIRS signals, identifying the distribution of the time-varying signal power. Non-stationarity of fNIRS signals violates the stationarity assumption imposed by resting-state functional connectivity (RSFC) measures, invalidating statistical significance tests. We propose [a simple correction for the time-varying signal power of fNIRS signals](https://github.com/mengmwang/FNIRS-RSFC) that restores the integrity of RSFC analyses. The correction is drawn from a similar method proposed for non-stationary functional Magnetic Resonance Imaging (fMRI) data, that was analytically established to restore the validity of RSFC tests.

<br>

#### A Very Low Complexity Reduced Reference Video Quality Metric

_June 2014 - December 2014_

This paper presents a reduced reference video quality metric that exploits contrast and motion sensitivity characteristics of the HVS to perform a spatio-temporal selection of reference data. Spatio-temporal selection is realised through mapping of wavelet subbands to contrast sensitivity and through motion analysis. The proposed method is integrated with a modified SSIM-based framework to produce STIS-SSIM, a very low complexity reduced reference metric. The metric is shown to offer significant performance improvement over many existing full reference and reduced reference video quality metrics when tested on the LIVE video database.

<br>

## Teaching

#### Presentations

Here is a list of conference presentations and invited talks.

- Two oral presentations at [SMHR2026](https://www.smhrconference.com.au/) on 25-27 November 2026
- Invited talk at [the Bionics Institute of Australia](https://www.bionicsinstitute.org/) on 25 May 2021
- Poster presentation at fNIRS2021 on 18-20 October 2021
- Poster presentation at [OHBM2021](https://www.humanbrainmapping.org/i4a/pages/index.cfm?pageid=4041) on 21-25 June 2021
- Poster presentation at [ICASSP2019](https://www.2019.ieeeicassp.org/2019.ieeeicassp.org/index.html) on 12-17 May 2019
- Poster presentation at [ICIP2015](https://www.icip2015.org/) on 27-30 September 2015

#### Teaching

Here is a list of courses that I tutored as a Data Science and Machine Learning Tutor at the University of Melbourne.

- COMP20008 Elements of Data Processing
- COMP30027 Machine Learning
- ELEN30012 Signals and Systems

#### Volunteering

- Graeme Clark Institute EMCR-Student Mentoring Program
- Girl Power Mentoring Program
