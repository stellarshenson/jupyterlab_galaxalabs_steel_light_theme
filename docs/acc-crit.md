# Acceptance Criteria - jupyterlab_galaxalabs_steel_light_theme

GalaxaLabs Steel Light theme for JupyterLab: the rendered colours, borders and surfaces of the theme.

## Authors

- `@kj` Konrad Jelen

## Menu `MENU`

Menu surfaces and group dividers

- log: 2026-12-03T16:18:26Z @kj category created

- [x] `ACC-MENU-1-DIVIDERS` **Menu group dividers** - MEDIUM; Menu group dividers render as a subtle theme rule, not black lines
  - evidence: /home/lab/workspace/private/jupyterlab/tmp/workflows/theme-dividers/screens/steel-light.png: separator sampled rgb(154, 162, 172), 9/9 rows match, menu background rgb(205, 208, 214), no black line
  - mechanism: 2026-12-03T16:18:48Z @kj separator ::after gets border-top var(--jp-border-width) solid var(--jp-border-color2) and mix-blend-mode normal, so the rule resolves to --jp-layout-color3 rgb(154, 162, 172) instead of the multiplied rgb(140, 147, 158)
  - test: screenshot a menu with group dividers open, assert each divider is the subtle theme rule and no black line is visible
  - test-tags: MANUAL
  - log: 2026-12-03T16:18:26Z @kj added
  - log: 2026-12-03T16:40:37Z @kj closed
