# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.0] - 2026-12-19

### BREAKING CHANGES
- The `axios` peer dependency now requires `^1.20.0` (previously `^1.8.2`). Axios versions below 1.20.0 are affected by known security advisories, all of which are fixed in 1.20.0. Projects that cannot upgrade Axios yet can stay on react-axios-provider 1.x (1.4.0), which keeps `axios ^1.8.2`.

### Migration
- No API changes. Update `axios` to 1.20.0 or newer, then upgrade react-axios-provider to 2.0.0.

### Changed
- README: Axios requirement updated and compatibility table for 1.x and 2.x added

## [1.4.0] - 2026-12-18

### Changed
- tsup 8.5.1 → 9.0.0
- Vitest 4.1.7 → 5.1.2, jsdom 29.1.1 → 31.3.0, @testing-library/jest-dom 6.9.1 → 8.0.0
- release-it 20.0.1 → 21.3.0, lint-staged 16.2 → 17.7.0, lefthook 2.1.8 → 2.3.3
- ESLint 10.4 → 10.17, typescript-eslint 8.60 → 8.76, @eslint-react/eslint-plugin 5.8.6 → 5.30.9
- React 19.2.6 → 19.3.1, Axios 1.16.1 → 1.22.0, Vite 8.0.14 → 8.4.4, prettier 3.8.3 → 3.10.3
- @types/node 25.9.1 → 24.19.5 (aligned with the Node version used for development)
- Development toolchain requires Node.js ^22.22.2 or >=24.15 (`.nvmrc` pins Node 24); requirements for consumers are unchanged
- Removed `ignoreDeprecations` from tsconfig.json (no longer needed with tsup 9)

### Added
- @testing-library/dom as explicit dev dependency (required peer dependency of jest-dom 7+)
- `.nvmrc` for the development Node.js version

### Removed
- Unused dev dependencies: husky, concurrently, ts-node, tsconfig-paths, tsx, axios-mock-adapter, @types/react-test-renderer
- Stale `.husky` directory (git hooks are managed by lefthook)

### Security
- Resolved all critical and high `pnpm audit` findings in the development toolchain (190 findings → 1 moderate). The published package has no runtime dependencies and is not affected.

## [1.3.0] - 2026-05-27

### Changed
- TypeScript 5.9 → 6.0.3
- ESLint 9 → 10.4 with @eslint-react/eslint-plugin (replaces eslint-plugin-react)
- Vitest 3 → 4.1.7 with Vite 8 as peer dependency
- jsdom 26 → 29.1.1, lefthook 1 → 2.1.8, release-it 19 → 20.0.1
- @types/node 24 → 25.9.1, React 19.1 → 19.2.6, Axios 1.12 → 1.16.1
- tsup 8.5.0 → 8.5.1, prettier 3.6 → 3.8.3, tsx 4.20 → 4.22.3

### Removed
- eslint-plugin-react (incompatible with ESLint 10)
- prop-types (unused)
- package-lock.json (project uses pnpm)

## [1.2.2] - 2025-01-25

### Changed
- Updated development dependencies to latest versions:
  - @eslint/js: 9.33.0 → 9.36.0
  - @types/node: 24.3.0 → 24.5.2
  - @types/react: 19.1.10 → 19.1.13
  - @types/react-dom: 19.1.7 → 19.1.9
  - axios: 1.11.0 → 1.12.2
  - concurrently: 9.2.0 → 9.2.1
  - eslint: 9.33.0 → 9.36.0
  - globals: 16.3.0 → 16.4.0
  - lefthook: 1.12.3 → 1.13.4
  - lint-staged: 16.1.5 → 16.2.0
  - release-it: 19.0.4 → 19.0.5
  - tsx: 4.20.4 → 4.20.5
  - typescript-eslint: 8.40.0 → 8.44.1
- Updated React peerDependencies from `>=17` to `>=18` for better ecosystem compatibility

### Fixed
- Improved React 18 and 19 compatibility
- Enhanced security with latest dependency versions
- Better TypeScript type definitions

## [1.2.1] - 2025-01-25

### Changed
- Updated all development dependencies to latest versions
- Improved build configuration and development tooling
- Enhanced linting and testing setup

## [1.1.5] - 2025-01-12

### Security
- Updated axios peer dependency from ^1.5.1 to ^1.8.2 to fix critical SSRF vulnerability

### Changed
- Updated TypeScript configuration for better modern JavaScript support
  - Added `target: "ES2022"`
  - Updated lib to use `["ES2022", "DOM", "DOM.Iterable"]`
  - Added `forceConsistentCasingInFileNames`, `resolveJsonModule`, and `isolatedModules`
- Fixed TypeScript exports to use separate type exports for `isolatedModules` compatibility
- Updated development dependencies to latest minor versions:
  - @eslint/js: 9.20.0 → 9.31.0
  - @testing-library/react: 16.2.0 → 16.3.0
  - eslint: 9.20.0 → 9.31.0
  - eslint-plugin-react: 7.37.4 → 7.37.5
  - prettier: 3.5.0 → 3.6.2
  - typescript-eslint: 8.24.0 → 8.36.0

### Added
- CHANGELOG.md for tracking version history
- Requirements section to README.md
- pnpm installation instructions in README.md

## [1.1.1] - Earlier Release

### Features
- Provides a shared Axios instance via React Context
- Allows dynamic updates to the Axios instance at runtime
- Full TypeScript support
- Simple integration with existing React applications

### Initial Implementation
- `AxiosProvider` component for wrapping React applications
- `useAxiosContext` hook for accessing the Axios instance
- TypeScript interfaces for type safety
- 100% test coverage with Vitest
- ESM and CommonJS dual package support