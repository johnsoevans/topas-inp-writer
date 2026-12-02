# Changelog

## 1.3.0 - 2026-12-02
- added a 33-topas-editor.md summarising topas-editor
- new neutron rules in 27-rietveld-workflow-conventions.md: GSAS log-binned TOF data, preferred orientation with neutrons, fixing difc
- renamed TOPilot to TopasAId: scripts/topasaid_wizard.py, scripts/topasaid.pyw, /topasaid-wizard, /topasaid-build, references/topasaid_prewritten_prompts.md
- needs topas-editor 2.1.0 or later for the menu wizard and prompt lists

## 1.2.0 - 2026-10-18
- changes to control infinite continue_after_convergence
- minor rule inconsistencies corrected
- simple PDF fitting rules and examples

## 1.1.3 - 2026-10-17
- SKILL.md slimmed; full script usage moved to references/scripts.md
- new rigid_body_builder.py and 28-z-matrix-rigid-body-conventions.md; wizard option to generate rigid bodies
- new group_cells.py; 29-indexing-workflow-conventions.md rewritten
- scripts put TOPAS_DIR on PATH when running tc.exe (fixes sgcom6 / missing .sg failures)
- wizard never generates .inp names containing dots (TOPAS truncates output names at the first dot)
- 27 header simplified; console-output-and-errors.md condensed
- system-files-index and vscode-integration no longer refer to bundled system files
- new test examples: pdf_data, variable_temperature/indexing, incommensurate, pigments, zrw2o8_index_solve_refine
- consistency fixes across script help text and docstrings

## 1.1.2 - 2026-10-02
- sped up file open in several py routines (no wait for complete)
- updated find_example.py so doesn't rely on old prewritten list 
- added Cu Kbeta and W Lalpha to indexing knowledge
- added draft 29-indexing-workflow-conventions.md for peak searching, fitting and indexing
- added topilot_wizard.py and TOPilot.pyw launcher for CLI
- new references for modulated structures and electron diffraction in v9

## 1.1.1 - 2026-08-12
- specific rules for handling mixed sites and split sites and prompting user

## 1.1.0 - 2026-08-07
- First public release

## 1.0.27 - 2026-08-07
- last changes before full release (as 1.1.0)
- changes to 27-rietveld-workflow-conventions.md for quant
- changes to skill.md how to find python to make universal
- moved how to update to maintenance
- checked all for consistency and errors
- moved prewritten topas-editor prompts to the skill so they can be updated

## 1.0.25 - 2026-08-06
- updates to rietveld strategy and skill
- new examples
- checked synch between skill and maste

## 1.0.23 - 2026-08-05
- add the double voigt skill and examples
- added a spherical harmonic plotter

## 1.0.22 - 2026-08-05
- update skills

## 1.0.21 - 2026-08-04
- dummy update to check installation

## 1.0.20 - 2026-08-01
- minor changes to symmetrize_str.py and skills

## 1.0.19 - 2026-07-31
- Opus refactor found minor inconsistency between symmetry_utils and symmetrize_str.py

## 1.0.18 - 2026-07-30
- Added word report writing and matplotlib script to make a png file

## 1.0.17 - 2026-07-29
- More bugs around rhombohedral r/h space groups found by symmetrize_str.py

## 1.0.16 - 2026-07-27
- Fixed a bug that stopped readme.md in subfolders being packaged

## 1.0.15 - 2026-07-27
- Applied Alan's changes-for-john-1.md requests where possible
- This deletes Alans html generating scripts
- Updated formatting py scripts to be 3 spaces by default (Alan) or 4 as an option
- Added keyword-descriptions.json to references

## 1.0.14 - 2026-07-26
- Added test_examples folder

## 1.0.13 - 2026-07-23
- Updates to cif_to_str.py and  27-rietveld-workflow-conventions.md

## 1.0.12 - 2026-07-22
- Oliver's cif_to_str.py update
- Added quant skills to  27-rietveld-workflow-conventions.md

## 1.0.11 - 2026-07-22
- Changes to all symmetry related scripts to read COD/CSD/ICSD sets

## 1.0.9 - 2026-07-21
- Minor changes to cif_to_str.py to read in num_posns from cif if possible and set to 0 if not

## 1.0.8 - 2026-07-21
- Changes to cif_to_str.py and symmetery_utils.py to fix a bug in trigonal/hexagonal space groups with x,2x type positions
- Fully updated documentation across the four relevant py scripts
- Also changed snap to special rules so that a 0.66667 y z type site remains general

## 1.0.7 - 2026-07-20
- Changes to skills.md
- Added 27-rietveld-workflow-conventions.md
- Changed my local directory to topas-inp-writer-master to avoid confusion

## 1.0.6 — 2026-07-19
- Added example_inp_files with z matrices, restrained organic molecules
- Added tio2 lab rietveld and pawley examples from tutorials
- Added a reference skill on bond distance and angle restraints and how to generate: restraints-and-penalties.md

## 1.0.5 — 2026-07-18
- Add references/space_group_symbols.html: browsable, searchable reference of
  every space group symbol TOPAS's space_group keyword accepts, click-to-copy.

## 1.0.4 — 2026-07-17
- Compressed skill.md significantly
- New example_inp_file readme
- New symmetrize_str.py for topas-editor use

## 1.0.3 — 2026-07-17
- Updates from Alan

## 1.0.2 — 2026-07-16
- Exclude README.md and CHANGELOG.md from the release zip — skill installs
no longer include repo-maintenance docs, only the actual skill payload.

## 1.0.1 — 2026-07-16
- Add automated release workflow (GitHub Actions tags + releases on VERSION bump).

## 1.0.0 — 2026-07-16
- Initial public release.
