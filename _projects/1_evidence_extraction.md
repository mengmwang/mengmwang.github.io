---
layout: page
title: "Applied GenAI: Evidence Extraction & Cross-Paper Synthesis"
description: LLM-based pipeline for extracting structured data from clinical trial literature and synthesising evidence across papers.
importance: 1
category: work
---

A two-part applied GenAI system for working with clinical trial literature: one app extracts structured information from individual papers, and a companion app synthesises evidence across many papers.

**Evidence extraction**

A pipeline built on a locally hosted LLM that turns clinical trial papers into structured, searchable data, such as the condition studied, the intervention, and the main findings. Outputs were validated against existing reference data, and the results guided where to use an LLM and where a simpler, deterministic approach was more reliable.

**Cross-paper synthesis**

A companion app that answers questions spanning multiple papers rather than one at a time, such as summarising the evidence for a treatment across a set of trials. Answers are grounded in the source papers and include citations, so that each claim can be checked.

**Tech stack:** Python, FastAPI, React, local LLMs, retrieval-augmented generation
