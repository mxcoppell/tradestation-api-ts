# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.3.7] - 2026-12-30

### Security

- Updated transitive development dependency **minimatch** 11.0.13 to 11.0.31 (Moderate): CVE-2026-162207. No runtime dependency changes.

## [1.3.6] - 2026-12-29

### Security

- Fixed 2 open Dependabot alerts by updating the axios runtime dependency:
  - **axios**: 1.20.0 to 1.22.0 (High): CVE-2026-139876, CVE-2026-144616

## [1.3.5] - 2026-12-21

### Security

- Fixed all open Dependabot alerts and `npm audit` findings by updating transitive development dependencies (no runtime dependency changes):
  - **cross-spawn**: 7.0.6 to 7.1.2 (Critical): CVE-2026-137197, CVE-2026-137198, CVE-2026-137199
  - **minimatch**: 9.0.9 to 11.0.13, via @typescript-eslint 8.52.0 to 8.76.0 (Moderate): CVE-2026-140006, CVE-2026-118764
  - **semver**: 6.3.1 to 6.3.2 and 7.x to 7.8.6 (Moderate): CVE-2026-137201
  - **ajv**: 6.12.6 to 6.15.0 (Moderate): CVE-2025-69873
  - **diff**: 4.0.2 to 4.0.4 (Low): CVE-2026-24001

## [1.3.4] - 2026-10-29

### Security

- Fixed open Dependabot alerts by updating dependencies:
  - **brace-expansion**: Updated from 1.1.18 to 1.1.21 and 2.1.4 to 2.1.7 (Medium, transitive) — resolves GHSA-q2hr-2g5m-vwhr
  - **follow-redirects**: Updated from 1.16.0 to 1.16.2 (High, transitive via axios) — resolves GHSA-q3jh-wrc6-jgq8 and GHSA-8r9p-f939-6h3c

## [1.3.3] - 2026-09-19

### Security

- Fixed 2 open Dependabot alerts by updating dependencies:
  - **js-yaml**: Updated from 3.15.1 to 3.15.2 (High, transitive via ts-jest/babel-plugin-istanbul) — resolves GHSA-2883-xcg3-v3hh
  - **js-yaml**: Updated from 4.3.1 to 4.3.2 (High, transitive via eslint/@eslint/eslintrc) — resolves GHSA-2883-xcg3-v3hh

## [1.3.2] - 2026-09-04

### Security

- Fixed 42 open Dependabot alerts by updating dependencies:
  - **axios**: Updated from 1.13.2 to 1.20.0 (High) — resolves the full 1.13.x-1.18.0 advisory chain
  - **follow-redirects**: Updated from 1.15.9 to 1.16.0 (Moderate, transitive via axios)
  - **form-data**: Updated from 4.0.5 to 4.0.6 (High, transitive via axios)
  - **@babel/core**: Updated from 7.26.9 to 7.29.7 (Low)
  - **browserslist**: Updated from 4.24.4 to 4.28.9 (High, transitive via @babel/core)
  - **@humanfs/node**: Updated from 0.16.7 to 0.16.8 (Moderate)
  - **flatted**: Updated from 3.3.3 to 3.4.4 (High)
  - **minimatch**: Updated from 3.1.2 to 3.1.5, 5.1.6 to 5.1.9, and 9.0.5 to 9.0.9 (High)
  - **picomatch**: Updated from 2.3.1 to 2.3.2 and 4.0.3 to 4.0.7 (Moderate)
  - **brace-expansion**: Updated from 1.1.12 to 1.1.18 and 2.0.2 to 2.1.4 (High)

## [1.3.1] - 2026-01-05

### Security

- Fixed several security vulnerabilities by updating dependencies:
  - **form-data**: Updated from 4.0.2 to 4.0.5 (Critical)
  - **axios**: Updated from 1.7.9 to 1.13.2 (High)
  - **@babel/helpers**: Updated from 7.26.9 to 7.28.4 (Moderate)
  - **js-yaml**: Updated from 3.14.1 to 3.14.2 (Moderate)
  - **brace-expansion**: Updated from 1.1.11 to 1.1.12 and 2.0.1 to 2.0.2 (Low)

## [1.3.0] - 2026-01-05

### Changed

- Made `clientSecret` optional in `TradeStationClient` configuration to support public clients (e.g., mobile or desktop apps) that do not use a client secret.

## [1.2.1] - 2025-03-15

### Enhanced

- Added automatic reading of refresh token from environment variables
- Client initialization now supports simpler syntax that reads all credentials from environment

## [1.2.0] - 2025-03-09

### Added

- Support for refresh token authentication
- Helper script for obtaining refresh tokens (`docs/getauthtoken.sh`)

### Changed

- Updated authentication method from username/password to refresh token
- Modified client initialization to use refresh tokens
- Updated all examples to use refresh token authentication
- Simplified environment setup with consolidated `.env` file (replacing `.env.local`)
- Updated documentation to reflect the new authentication approach
- Token manager now supports refresh token rotation

### Removed

- Username/password authentication method
- References to `.env.local` in favor of `.env`

## [1.1.0] - 2025-02-18

### Fixed

- Fixed type errors in historical orders test
- Improved test coverage across all services
- Enhanced error handling in stream management

### Changed

- Updated package dependencies to latest versions
- Improved TypeScript type definitions
- Enhanced documentation with more examples

## [1.0.0] - 2025-02-18

### Added

- Initial release of the TradeStation API TypeScript wrapper
- Complete TypeScript implementation of TradeStation WebAPI v3
- Comprehensive test coverage
- Full documentation
- Example implementations for all API endpoints

#### Authentication

- OAuth 2.0 implementation with automatic token refresh
- Environment-based configuration (Simulation/Live)
- Secure credential management

#### Request Client

- Axios-based HTTP client with interceptors
- Automatic retry logic
- Comprehensive error handling
- Request/response logging

#### Rate Limiting

- Automatic rate limit handling
- Queue-based request management
- Headers-based rate tracking
- Configurable limits

#### Market Data

- Real-time quote streaming
- Historical bar data
- Option chain data
- Market depth information
- Symbol details
- Quote snapshots

#### Brokerage

- Account management
- Position tracking
- Balance information
- Order history
- Activity monitoring

#### Order Execution

- Order placement
- Order modification
- Order cancellation
- Complex order types
- OCO and bracket orders

#### Streaming

- WebSocket implementation
- Event-based data handling
- Automatic reconnection
- Stream management

#### Examples

- Comprehensive example implementations
- Helper script for running examples
- Documentation for all examples

#### Development

- Complete TypeScript configuration
- Jest test setup
- ESLint configuration
- Prettier formatting
- GitHub Actions CI/CD

### Changed

- N/A (Initial release)

### Deprecated

- N/A (Initial release)

### Removed

- N/A (Initial release)

### Fixed

- N/A (Initial release)

### Security

- Secure token management
- Environment variable handling
- API key protection
