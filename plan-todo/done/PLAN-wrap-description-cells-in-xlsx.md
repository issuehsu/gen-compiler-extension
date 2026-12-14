# Wrap and center Description cells in compiler extension workbooks

## Status

- Implementation and review complete. The plan is archived.
- Validation: `git diff --check` passed. No tests or workbook generation were run.

## Objective

Wrap the text and center it horizontally and vertically in populated Description
cells in generated compiler extension workbooks.

## Implementation

- Add the body cell formatting in `gen_csv2xlsx.py` within `format_worksheet()`.
  Find the column whose row 1 header is exactly `Description`. The default
  `Sheet1` and the `All Extensions` sheet preserve CSV column order, while
  `GCC Extensions` and `Clang Extensions` build their own column lists.
- For populated cells in that column from row 2 through the last data row, set
  `Alignment(wrap_text=True, horizontal="center", vertical="center")` using
  the existing `openpyxl.styles.Alignment` import. Skip cells whose value is
  `None` or an empty string.
- Scope the change to cell alignment. Keep the existing header style, column
  widths, row height settings, freeze panes, conditional formatting, and data.

## Acceptance criteria

- The alignment applies to populated Description body cells in `Sheet1` and
  in every sheet produced by `--separate-sheets`. The GCC and Clang sheets
  are present when the CSV has columns for the corresponding compiler.
- The body formatting skips sheets without a Description header, including
  output from `gen_compiler_ext.sh --no-description`. A header-only worksheet
  has no body cells to format.
- A Description column outside column C receives the same body alignment.
  Widths, freeze panes, and conditional formatting retain their existing
  position rules.

## Review before completion

- Trace the default path in `main()` and the path in `create_separate_sheets()`
  to confirm both reach the shared formatter after writing their worksheet data.
- Inspect the diff for the Description header lookup, body row bounds, and
  handling of blank cells and worksheets without Description. Confirm that the
  change is confined to `gen_csv2xlsx.py` and uses existing dependencies.
- Preserve the checked-in workbook and CSV artifacts. Run workbook checks only
  if requested, using temporary outputs.

## Checklist

- [x] Identify the shared formatter, its callers, and the supported sheet layouts.
- [x] Apply the Description body cell alignment after plan approval.
- [x] Review the output paths and diff against the acceptance criteria.
- [x] Archive this plan and save the completed session context.

## Context Snapshot

- Current progress: Complete and archived.
- Previous phase output: `format_worksheet()` aligns populated Description body cells with wrapping and horizontal and vertical centering.
- Known issues and blockers: No workbook generation or tests were requested or run.
- Key files: `gen_csv2xlsx.py`; this archived plan.
- Verification: `git diff --check` passed. Verified tracked-tree hash: `f5055d151b21221bbcac69ee12c40be671276906`. The prescribed `git stash create` snapshot excludes the untracked archived plan.
