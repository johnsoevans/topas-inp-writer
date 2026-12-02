# 33 — topas-editor (VS Code extension)

This summarises how the **topas-editor** (VS Code extension by johnsoevans) works.  When a user says "the menus", "right-click", "ctrl-t…", "Send to TOPAS" or "Run TC", they probably mean topas-editor. They don't mean the Bruker TOPAS GUI or the old jEdit macros. Answer from this file and don't invent menu names. The menus are long and are not listed here. For detail, point to the extension README (Extensions panel → TOPAS Editor), the "Topas-editor help" menu entry, or https://topas.webspace.durham.ac.uk/.

**Cite** (topas-editor and TopasAId (formerly TOPilot)/this skill): Evans, J. S. O., Wagstaff, O. J., Evans, I. R., Kern, A. & Coelho, A. A. (2026). *topas-editor and TOPilot: tools for AI-driven analysis of diffraction and total scattering data.* arXiv:2610.23512, https://arxiv.org/abs/2610.23512.

## Install and setup
- Install "topas-editor" from the VS Code Marketplace. It auto-installs **Commands** (usernamehw.commands, which draws the menu tree under the "triangle in circle" sidebar icon), align-columns, Rylogic Text Aligner and Edit with Shell Command. Setup guide: https://topas.webspace.durham.ac.uk/vscode_setup/.
- First-run prompts:
  1. Choose a theme: Topas light, dark or techref.
  2. Install the menus. This writes only the `commands.*`, `topas-editor.*`, `editWithShell.*` and `textaligner.*` keys into the user `settings.json` and keeps a backup.
  3. Pick the TOPAS directory. This sets the `topas.directory` setting, and on Windows also runs `setx TOPAS_DIR` so agents can find TOPAS.
  4. If the directory has Bruker `topas.exe` but no `test_examples`, it offers to download them.
  5. It offers to install the TopasAId skill: the latest GitHub release is copied to `~/.claude/skills/topas-inp-writer`, overwriting what's there.
- To redo setup: ctrl-tu (menu setup), or "Topas-editor setup → Set TOPAS directory". Menus don't update with the extension; the user is prompted Update/Later/Never. If the sidebar icon disappears, run "View: Reset View Locations".
- Commands with a snake icon need Python ≥3.6. The extension uses the `topas-editor.pythonPath` setting, otherwise the first of `py -3`, `py`, `python`, `python3` that works.

## Menu folders (overview)
- **Top level:** Topas-editor help, Send INP to TOPAS, Run TOPAS Academic, Run Bruker TOPAS, Run TC on INP, Archive INP file.
- **Help/General/Links:**
  - the manual (`technical_reference.html`), the schemas (keyword tree, macro browser, kernel tree) and the space-group list;
  - `topas.inc`, `local.inc`, `topas.log`, `tc.log`;
  - links to the wiki, tutorials and YouTube.
- **TOPAS_Durham:**
  - the guided *Rietveld or Pawley INP file* builder (below);
  - template folders: Neutron tof, Peak fitting, Single crystal, PDF fitting, Indexing, Prewritten templates;
  - *Simulate pattern from CIF*;
  - *TOPAS Examples*: text search plus a browser for the `test_examples` subfolders;
  - *Miscellaneous useful commands*: insert CIF or wavelength, `#list` block, auto output lines from the correlation matrix, column headings from `Out` lines, Gaussian .gzmat → Z-matrix, molecular CIF (Fabio), Cu Kβ/W Kα contamination, bond/restraint/`do_errors` snippets, shell command on selection, column numbering.
- **TOPAS_v9_Menus:** clickable keyword snippets grouped by INP scope (top level, xdd, str, hkl_Is, xo_Is/d_Is, TOF, single crystal, indexing, charge flipping, advanced). This replaces the old jEdit menus.
- **TOPAS_Bruker:** Bruker web page, tutorial INPs, PDF manuals.
- **TOpyAS:**
  - plot `results.txt` (`plot_all.py`), live plot;
  - check syntax and set indentation (this skill's scripts);
  - pdCIFplotter, MOL → INP;
  - a `system_after_save_OUT` snippet.
- **Topas-editor commands:** theme, remove esds and backticks, `/* */` toggle, folding, save, update menus.
- **Topas-editor setup:** set directory, update menus, add my menus, install macro libraries (WPPM, cif, …, `#include`d via `local.inc`), show paths and settings, toggle hover help or decorations.
- **TopasAId AI interface:**
  - help/disclaimer;
  - install/update this skill;
  - prewritten Claude/Copilot/Codex requests, read from `references/topasaid_prewritten_prompts.md` plus the user's `~/.claude/skills/topasaid_my_prompts.md`.
- **My Menus:** the user's own entries. A menu update overwrites them, so keep them in a `.json` file and run "Add my menus" afterwards.

## Creating an INP from scratch via the menus
Go to TOPAS_Durham → *Rietveld or Pawley INP file* and click through the numbered folders top to bottom. An orange icon means choose one entry in that folder.
1. **Select data file and create INP.** Writes `<data>_fit_01.inp` next to the data, containing:
   - an `r_wp … gof` line, `iters 1000`, `chi2_convergence_criteria 0.001`, `'do_errors`;
   - the `xdd` line, `x_calculation_step = Yobs_dx_at(Xo); convolution_step 4`;
   - a 6-term `bkg @`, `Simple_Axial_Model(axial, 9)`.

   The cursor is left at the end of the file.
2. **Instrument (pick one).** Lab Bragg–Brentano Cu Kα1/2 (graphite mono or PSD), Cu Kα1 Ge(111), capillary Mo Kα1, synchrotron, or CW neutron. The synchrotron and neutron options prompt for λ. Inserts `LP_Factor` plus the emission profile or `lam`.
3. **Corrections (optional).** `Variable_Divergence_Intensity`, `Zero_Error`, `Specimen_Displacement`. On lab Bragg–Brentano data refine zero error *or* height, not both.
4. **Rietveld or Pawley (one route per phase; repeat for more phases).** Options:
   - *Structure from CIF* (TOPAS `cif1.exe`);
   - *…or Symmetrized from CIF* (this skill's `cif_to_str.py` + `symmetrize_str.py`; symmetry-correct, reads anisotropic ADPs; preferred);
   - from a `.str`/ISODISTORT file;
   - *by hand* (prompts for `SG a b c al be ga`);
   - *Pawley phase* (`hkl_Is`, same prompt).

   The CIF routes add a `str` with `scale`, `r_bragg`, `Phase_Density_g_on_cm3`, `phase_name` and commented size/strain macros. They also add one shared `for strs { TCHZ_Peak_Type(…) }` block, which later CIFs reuse, and a commented `Out_pdCIF`.
5. **Miscellaneous for str.**
   - *Symmetrize selection* (ctrl-tw): fixes the cell and sites to the space-group symmetry. *…and refine* also flags the free parameters to refine.
   - *Refine sites with min/max* (best run after *…and refine*).
   - *Refine beq by site type*.
   - Preferred orientation (March–Dollase or spherical harmonics), `view_structure`.

Then *Send INP to TOPAS* and run TA/Bruker, or *Run TC*. Step-by-step tutorial: https://topas.webspace.durham.ac.uk/vscode_riet_pawley/. Its end results are `example_inp_files/tio2_lab_bragg_brentano_pawley.inp` and `…_rietveld.inp`.

Other starting points:
- *Prewritten templates* (ctrl-tt): save the file under a new name outside the templates folder, then replace every purple `->` placeholder.
- *Simulate pattern from CIF*: writes `<cif>_sim_01.inp` with `iters 0` and a `dummy.xy`; see `example_inp_files/rutile_sim_01.inp`.
- Copying a test example.
- Typing `/topasaid-wizard` in Claude Code.

## Running TOPAS from the editor
- **Send INP (ctrl-ts):** saves, writes `<base>.backup`, then writes the quoted INP path to `TOPAS_DIR/launch_file.txt`, which TA/topas.exe reads.
- **Run TA / Bruker (ctrl-ta / ctrl-tb, also status-bar buttons):** starts `ta.exe` or `topas.exe` at high priority. A Claude CLI left running in a VS Code terminal can stop these buttons working; `/exit` it.
- **Run TC (ctrl-tc):**
  1. Saves the INP and writes `.backup`.
  2. Deletes any old `.out`.
  3. Runs `tc.exe` in a cmd terminal in the INP's folder.
  4. When it finishes, copies `.out` over `.inp` and reopens it.

  The notification's Cancel is a soft stop: tc finishes the cycle, writes `.out`, and the INP is still updated. Ctrl-C in the terminal aborts without updating.

## Editing aids
- **Language:** `topas` covers `.inp .inc .out .str .lam .log .inp0 .binp`. In the Topas themes, keywords are bold blue, refined numbers red, fixed numbers and esds blue, comments green. **Uncoloured text usually means a typo.**
- **Hover help** (ctrl-th): a short text tip, plus links that open `technical_reference.html` or `macro_browser.html` at the keyword or macro.
- **Decorations** (ctrl-td): a solid line above each `xdd` and a dashed line above `str`/`hkl_Is`/`xo_Is`. Also flags `0.333`/`0.666` coordinates (should be `=1/3;`), unknown space-group names and unknown `occ` atom types.
- **Folding:** on `'{{{`…`'}}}`, `#ifdef`…`#endif` and single-`{}` macros.
- **Right-click → topas-editor commands:** send, archive, import CIF, output lines, column headings, site min/max, beq by type, number column, symmetrize (with or without refine), remove esds/backticks, comment block, shell command.
- **Shortcuts:** ctrl-t then a letter:
  - running: a TA, b Bruker, c TC, s send, o open `.out`;
  - display: d decorations, h hover help, l theme;
  - editing: e remove esds, r remove backticks, i insert CIF, n number column, w symmetrize, / comment block, x archive;
  - finding: f search INPs for text, g space groups, t template;
  - setup: u menu setup.

  Also shift-ctrl-f for a jEdit-style hypersearch, and Command Palette → "Topas…" for every command.

## Skill files the extension calls directly
These are run from `~/.claude/skills/topas-inp-writer/scripts` with `TOPAS_DIR` inherited. **Keep their command lines and JSON output stable:**
- `symmetrize_str.py` (`--lines`, `--json`, `--refineall`)
- `cif_to_str.py` (`--tolerance`)
- `check_inp_syntax.py`
- `format_inp_hierarchy.py` (`-o`, `--no-open`)
- `topasaid_wizard.py`, which reads `topas-editor/assets/hovertext_help.md` when present

The extension also reads `references/topasaid_prewritten_prompts.md` (prompt format) and `version.txt`.
