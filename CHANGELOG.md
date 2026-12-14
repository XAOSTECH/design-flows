
## [0.1.1] - 2026-12-14 (re-release)

### Added
- add terminal and shell theme generation flow
- add palette & design-token exporter flow
- auto-install generated themes to user/system paths
- add multi-target UI theme dispatcher

### Fixed
- apply ShellCheck, shfmt and CodeQL remediation
- honour --dry-run in GTK and GNOME Shell dir helpers
- replace ((generated++)) with safe arithmetic
- improve _require_arg error hint
- guard against missing/unquoted arguments

### Changed
- chore(dc-init): load workflows,actions,docs
- chore: humanise hard-wrapped comments and prose
- chore(dc-init): update workflows,actions,docs
- chore: convert American spellings to British English
- docs(README): document tuiGen flow and uiGen delegation
- refactor(uiGen): delegate terminal and shell targets to tuiGen
- chore(dc-init): recover interrupted update
- chore: file ops + path correct + vsGen
- refactor: extract shared libs and scaffold uiGen
- chore(dc-init): load workflows,actions
- chore(dc-init): update workflows

## [0.1.1] - 2026-10-19 (re-release)

### Added
- add palette & design-token exporter flow
- auto-install generated themes to user/system paths
- add multi-target UI theme dispatcher

### Fixed
- replace ((generated++)) with safe arithmetic
- improve _require_arg error hint
- guard against missing/unquoted arguments

### Changed
- chore: humanise hard-wrapped comments and prose
- chore(dc-init): recover interrupted update
- chore: convert American spellings to British English
- chore: file ops + path correct + vsGen
- refactor: extract shared libs and scaffold uiGen
- chore(dc-init): load workflows,actions
- chore(dc-init): update workflows

## [0.1.1] - 2026-09-21 (re-release)

### Added
- add palette & design-token exporter flow

### Fixed
- replace ((generated++)) with safe arithmetic

### Changed
- chore: update git tree visualisation
- chore: update git tree visualisation

## [Unreleased]

### Added
- add palGen flow — palette & design-token exporter (css, scss, tailwind, json, gpl, svg, android)

## [0.1.0] - 2026-03-21

### Added
- add comprehensive VS Code colour keys
- add --invert flag to flip generated themes

### Fixed
- correct repo URL in generated theme comment
- remove duplicate editorBracketPairGuide.activeBackground keys
- use hue-lifted variants for near-black colour operations
- ensure badge readability + add missing SCM colour keys

### Changed
- chore(dc-init): update workflows
- chore(dc-init): update workflows + action

## [0.0.1] - 2026-03-09 (re-release)

### Added
- add automatic versioning for incremental theme generations
- add deps.sh --build manual mode for monorepo pastel
- add --export/-e flag with symlink support
- improve variation and bg-lightness parameters
- auto-install pastel + UK English (COLOUR→COLOUR)
- add colour presets, --list-presets, and config summary
- expand palette with analogous, triadic, split-complementary & cross-blends
- add WCAG contrast ratio guard for font readability

### Fixed
- support temporary rustup toolchain for modern pastel builds
- anglicise description + americanise function
- pass -- to pastel rotate for negative degree values

### Changed
- chore: dc-init2
- chore: gitkeep out + README del ref
- chore(json-gen): adapt info
- chore: update CHANGELOG for v0.0.1
- dc-init
- refactor: extract libraries from monolithic vsGen script
- restructure folders

### Documentation
- fill README placeholders

## [0.0.1] - 2026-02-23

### Added
- auto-install pastel + UK English (COLOUR→COLOUR)
- add colour presets, --list-presets, and config summary
- expand palette with analogous, triadic, split-complementary & cross-blends
- add WCAG contrast ratio guard for font readability

### Fixed
- anglicise description + americanise function
- pass -- to pastel rotate for negative degree values

### Changed
- dc-init
- refactor: extract libraries from monolithic vsGen script
- restructure folders

