---
layout: page
permalink: /research/
title: Research
description: Research, Publications and Teaching
nav: true
nav_order: 2
---

## Research

#### Postdoctoral: Data-Driven Research in Youth Mental Health

_Orygen, Centre for Youth Mental Health, The University of Melbourne, February 2023 - December 2026_

Understanding the mental health needs of young people, and how services can better support them, requires evidence from large and complex data sources. This research uses large-scale clinical, survey and linked data to study youth mental health in Australia, in collaboration with clinicians, researchers and policy makers. The findings contribute to research papers, reports and policy briefings.

**Statistical Analysis**

Social and economic circumstances are closely related to young people's mental health, and these relationships can change over time. This work applies statistical analysis to examine these changes, including differences in psychological distress between tertiary students and their working peers, inequities in access to support in education, and recovery among young people using early psychosis services. It also contributes to the use of linked population data for understanding how young people use health services.

**Machine Learning**

Young people seek help for a wide range of reasons, and their needs are difficult to capture with a single measure. This work applies machine learning to large-scale mental health data, using data-driven approaches to describe the clinical complexity of young people seeking help, and combining multiple data sources to predict outcomes. It also includes practical guidance on clustering methods for researchers.

**Natural Language Processing and AI**

Much of the information in mental health research is recorded as free text, such as clinical notes, survey responses and published papers, which is time-consuming to analyse manually. This work develops natural language processing and large language model methods to turn text into usable evidence. Applications include deriving information from free text for predictive modelling, identifying themes in open-ended survey responses, and extracting and synthesising evidence from clinical trial literature. The focus is on protecting privacy and validating the results against existing reference data.

<br>

#### PhD: Signal Analysis Techniques for Resting State Functional Near-Infrared Spectroscopy

_The University of Melbourne, April 2017 - December 2022_

[Functional Near-InfraRed Spectroscopy (fNIRS)](https://en.wikipedia.org/wiki/Functional_near-infrared_spectroscopy) has widespread acceptance as a non-invasive neuroimaging modality of monitoring cerebral perfusion and brain functional activities. It offers advantages such as safety, affordability and portability. FNIRS uses light in near infra-red spectrum (600-900nm) to penetrate human brain tissue and estimates the oxygenation condition based on the proportion of light absorbed. The focus for the research is signal processing methods used in fNIRS.

**Motion Artefact Removal**

Artefacts and noise need to be separated from fNIRS physiological signals. This project focuses on removing motion-related artefacts. [A new motion artefact removal algorithm](https://github.com/mengmwang/FNIRS-MAR) based on robust parameter estimation is proposed. Results illustrate that the proposed algorithm can outperform the state-of-art algorithms in removing motion artefacts. Moreover, the proposed algorithm is robust in estimating the parameters under different interference conditions.

**Violation of the Whiteness Assumption in fNIRS RSFC**

Resting-state functional connectivity (FC) methods applied to fNIRS data assume that the signals are white. If this assumption is violated, statistical tests are invalid and connectivity may be artificially recorded. Temporal filtering is known to cause a violation of the whiteness assumption, and corrections to statistical tests of connectivity have been proposed for fMRI data. However, such corrections assume that unfiltered signals are white. It is known that fNIRS signals are typically not white prior to preprocessing. We propose [a correction to statistical tests of functional connectivity](https://github.com/mengmwang/FNIRS-RSFC), that accounts for both non-white fNIRS data and the further effects of filtering.

**Violation of the Stationarity Assumption in fNIRS RSFC**

Functional Near-Infrared Spectroscopy (fNIRS) signals are contaminated by various sources of noise, including physiological noise and motion artefacts, both of which can change over time. We empirically establish the non-stationarity of fNIRS signals, identifying the distribution of the time-varying signal power. Non-stationarity of fNIRS signals violates the stationarity assumption imposed by resting-state functional connectivity (RSFC) measures, invalidating statistical significance tests. We propose [a simple correction for the time-varying signal power of fNIRS signals](https://github.com/mengmwang/FNIRS-RSFC) that restores the integrity of RSFC analyses. The correction is drawn from a similar method proposed for non-stationary functional Magnetic Resonance Imaging (fMRI) data, that was analytically established to restore the validity of RSFC tests.

<br>

<!-- _pages/publications.md -->

## Publications

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>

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
