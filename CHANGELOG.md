# Changelog

## [v0.3.0](https://github.com/runapi-ai/minimax-h3-php/releases/tag/v0.3.0) - 2026-11-30

### Added
- Add MiniMax H3 text-to-image and image editing with typed image results.


## [v0.2.1](https://github.com/runapi-ai/minimax-h3-php/releases/tag/v0.2.1) - 2026-10-15

### Changed
- Link MiniMax H3 pricing directly to the published model price table.


## [v0.2.0](https://github.com/runapi-ai/minimax-h3-php/releases/tag/v0.2.0) - 2026-09-30

### Changed
- Send request parameters to the service without local validation. Model ids and parameter values the service supports work without an SDK upgrade; static types and enum constants remain for completion.
  Migration: Invalid parameters now throw `ValidationException` built from the service's 400 response, including its status and message, instead of a `ValidationException` thrown locally before the request.


## [v0.1.0](https://github.com/runapi-ai/minimax-h3-php/releases/tag/v0.1.0) - 2026-08-07

### Added
- Add the Composer package for MiniMax H3 video generation.
