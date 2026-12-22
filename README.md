# Encyclopedia of Medical Implants

**Principles, Types, Applications and Clinical Outcomes**

This repository contains a LaTeX book introducing medical implants across 22 clinical specialty **Parts**, with a dedicated standalone **Chapter** for each of 172 representative passive, active, temporary, permanent, biologic, drug-delivery, and investigational devices. Each implant chapter covers expected benefits, risks and trade-offs, typical service life, recovery and daily life, MRI considerations, safety and checkups, and practical questions for clinicians. A master classification table appears in **Appendix A**.

## Contents

- [`med_implants.tex`](med_implants.tex) — main LaTeX book file (compile locally with `pdflatex` to generate `med_implants.pdf`; PDFs are excluded from version control).
- [`chapters/`](chapters/) — 172 individual `.tex` files, one standalone chapter per implant (included via `\input{...}`).

The chapters cover orthopaedic, spinal, cardiovascular, vascular, neurosurgical, ophthalmic, hearing, dental, maxillofacial, respiratory, gastrointestinal, abdominal, urological, gynaecological, breast, plastic, ENT, endocrine, drug-delivery, oncology, soft-tissue, and emerging implants.

## Build

The source uses standard LaTeX packages. Build the PDF from this directory using only `pdflatex` (run twice so the table of contents and cross-references resolve):

```sh
pdflatex -interaction=nonstopmode -halt-on-error med_implants.tex
pdflatex -interaction=nonstopmode -halt-on-error med_implants.tex
```

To remove auxiliary build files while retaining the PDF:

```sh
rm -f med_implants.aux med_implants.log med_implants.out med_implants.toc
```

## Clinical and safety notes

This is an educational overview, not a treatment guideline or a substitute for advice from qualified clinicians. The 22-part classification is editorial rather than regulatory. Devices grouped under one heading can have different designs, indications, risks, regulatory status, and evidence; some are temporary, experimental, restricted, or no longer routinely used.

The device profiles are general summaries. They do not establish the lifespan, MRI status, follow-up interval, or emergency plan for a particular product. Lifespan varies with device design, patient factors, use, healing, and complications. For a specific implant, consult its current instructions for use, implant card, treating team, and relevant local regulator.

Metal alone does not determine MRI suitability. Before an MRI, identify the exact implant and components and have the MR safety team check current manufacturer labeling and all scan conditions. MR Conditional devices may be scanned only when their specified conditions are met. Do not infer MRI safety from a material name, device category, or previous scan.

The source includes links to general FDA and American College of Radiology MRI guidance. These references support the general safety discussion; they do not clear any individual implant for MRI.

## Images

The [`images/`](images/) directory contains a pilot set of 10 schematic medical illustrations (JPEG) embedded into major chapters: total hip replacement, total knee replacement, cardiac pacemaker, coronary artery stent, deep brain stimulator, intraocular lens, cochlear implant, endosteal dental implant, breast implant, and chemotherapy port. Illustrations for the remaining chapters can be added progressively using the `\implantfigure{...}{...}` macro.

## Scope and contributions

This book is a multidisciplinary starting point and is not a comprehensive device database. Corrections, suggestions for authoritative sources, and improvements to device-specific coverage are welcome through GitHub issues or pull requests.
