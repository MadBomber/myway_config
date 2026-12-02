## [Unreleased]

### Fixed
- An environment variable for one key of a section (e.g. `MYAPP_DATABASE__NAME`) no longer hides the rest of that section from the XDG and project config files. The env loader returns String keys and the YAML loaders Symbol keys, so the merged hash held both `"database"` and `:database`, and the String key replaced the whole section. `Base#load_from_sources` now converts every source to Symbol keys before merging (`Base.symbolize_keys_deep`).
- Loaders now pick their environment section from the class's own `env`. A class that overrides `env` (to honor `MYAPP_ENV`, say) used to get the development section from the bundled defaults and XDG file, because those loaders read only `Anyway::Settings.current_environment`, `RAILS_ENV` and `RACK_ENV`. `Base.with_environment` sets the first while the loaders run.

## [0.1.0] - 2026-01-10

- Initial release
