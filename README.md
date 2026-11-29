# CDR Optimizer System — Code Evidence

This repository is a curated technical evidence package for the CDR Optimizer System, a data-processing and dial-peer optimization tool developed and used in the working telecommunications environment of a small operator.

## Project overview

The system processed Call Detail Record (CDR) exports supplied as CSV files. According to the developer's operational account, input files typically ranged from **0.2 GB to 2.0 GB**. The workflow parsed, normalized, transformed and analyzed call records, then produced structured, ordered groups of phone numbers with priorities for a **semi-automated, human-supervised** update workflow in the operator's telecommunications environment.

The implementation is a modular C#/.NET Framework 4.8 solution. The supplied source archive contains a CDR domain library, an application layer and separate executable entry points for analysis, dial-peer optimization, whitelist generation, and daily/weekly reporting.

## What the source demonstrates

- File-based CDR ingestion and source-specific parsing rules.
- Normalization of phone numbers, timestamps, durations and call-result codes.
- Aggregation of call attempts into phone-level records.
- Call-traffic analytics, including ASR and ACD calculations and activity/regularity analysis.
- Dial-peer comparison and optimization routines.
- Number classification and automated grouping/marking workflows.
- CSV report generation and separate operational utilities.
- Parallel processing of input lines using PLINQ with a processor-count-based degree of parallelism.

## Repository contents

- [IMPLEMENTATION-REVIEW.md](IMPLEMENTATION-REVIEW.md) — source-grounded architecture and code walkthrough.
- [SOURCE-PROVENANCE.md](SOURCE-PROVENANCE.md) — archive provenance and evidence boundaries.
- [BUILD-ARTIFACTS-VERIFICATION.md](BUILD-ARTIFACTS-VERIFICATION.md) — project/build inventory, PDB presence and hash fingerprints.
- [LIMITATIONS.md](LIMITATIONS.md) — evidence boundaries and claims not established by the archives.
- [evidence/SOURCE-EXCERPTS.md](evidence/SOURCE-EXCERPTS.md) — selected source excerpts and implementation references.

## Applicant's role

**Software Developer / Data Integration Specialist (Sole Developer).**

The applicant independently conceived, designed, implemented and maintained the system's software components and end-to-end data workflow. Responsibilities covered both building the analytical tool and personally carrying out the operational data analysis. This included ingesting CDR datasets, parsing and normalizing source records, analyzing call-traffic data, examining metrics such as ASR and ACD and caller activity patterns, interpreting analytical reports, reviewing dial-peer optimization results, and preparing prioritized groups of phone numbers for the operator's workflow.

The applicant therefore performed both sides of the work: developing the system used to process and analyze the data, and directly analyzing the actual CDR data to produce and interpret operational results. The project was used in a small telecommunications operator's working environment. Results were returned through a semi-automated process under the developer's supervision; the system did not autonomously apply production routing changes without human oversight.

This role and operational context are applicant-provided. The archives provide technical evidence of source structure and implementation, not independent proof of employment or authorship.

## Technology

C#, .NET Framework 4.8, PLINQ, CSV/text processing, XML/JSON utility libraries and logging utilities.

## Evidence and confidentiality

This repository intentionally does not publish raw CDR records, phone numbers, customer data, production exports, credentials, or the original binary build outputs. The original source and build archives are retained by the developer and can be made available for private technical verification upon reasonable request, subject to confidentiality and third-party licensing restrictions.

Operational file sizes, production use and the supervised semi-automated workflow are based on the developer's account and are distinguished from code-derived observations in the detailed reports.
