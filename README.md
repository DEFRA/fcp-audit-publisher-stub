![Build](https://github.com/defra/fcp-audit-publisher-stub/actions/workflows/publish.yml/badge.svg)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=DEFRA_fcp-audit-publisher-stub&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=DEFRA_fcp-audit-publisher-stub)
[![Bugs](https://sonarcloud.io/api/project_badges/measure?project=DEFRA_fcp-audit-publisher-stub&metric=bugs)](https://sonarcloud.io/summary/new_code?id=DEFRA_fcp-audit-publisher-stub)
[![Code Smells](https://sonarcloud.io/api/project_badges/measure?project=DEFRA_fcp-audit-publisher-stub&metric=code_smells)](https://sonarcloud.io/summary/new_code?id=DEFRA_fcp-audit-publisher-stub)
[![Duplicated Lines (%)](https://sonarcloud.io/api/project_badges/measure?project=DEFRA_fcp-audit-publisher-stub&metric=duplicated_lines_density)](https://sonarcloud.io/summary/new_code?id=DEFRA_fcp-audit-publisher-stub)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=DEFRA_fcp-audit-publisher-stub&metric=coverage)](https://sonarcloud.io/summary/new_code?id=DEFRA_fcp-audit-publisher-stub)
[![Dependabot](https://img.shields.io/badge/dependabot-enabled-025E8C?logo=dependabot)](https://github.com/DEFRA/fcp-audit-publisher-stub/blob/main/.github/dependabot.yml)

# FCP Audit Publisher Stub

The FCP Audit Publisher Stub is a development and testing tool to support capturing of audit events across the FCP ecosystem.

FCP Audit subscribes to events across the FCP ecosystem via an AWS SQS queue. These events are persisted and precompiled into a data model which can be queried via REST API endpoints.

This stub service simulates the publishing of events to FCP Audit consistent with those published by other FCP services.

The intention of the stub is to support local development and performance testing of FCP Audit without the need to deploy and configure the full suite of FCP services.

## API

When the API is enabled (default for non-production environments) the following endpoints are available:

| Method | Endpoint                 | Description                                            |
| ------ | ------------------------ | ------------------------------------------------------ |
| `POST` | `/api/v1/simulate/audit` | Simulate the publishing of audit messages to FCP Audit |

All `/api/v1/simulate` endpoints accept the following optional query parameters:

| Parameter     | Type    | Description                                                                                   |
| ------------- | ------- | --------------------------------------------------------------------------------------------- |
| `scenario`    | String  | The name of a specific scenario to simulate. If not provided all scenarios will be simulated. |
| `repetitions` | Integer | The number of times to repeat the scenario(s). Default is `1`.                                |

## Requirements

### Docker

This application is intended to be run in a Docker container to ensure consistency across environments.

Docker can be installed from [Docker's official website](https://docs.docker.com/get-docker/).

> The test suite includes integration tests which are dependent on a Floci (AWS SQS/SNS emulator) container so cannot be run without Docker.

## Local development

### Setup

Install application dependencies:

```bash
npm install
```

### Development

To run the application in `development` mode run:

```bash
npm run docker:dev
```

The application runs on port 3005 by default.

### Code quality checks

After installing the development dependencies, run `npm run check` locally before opening a pull
request. CI runs the same code quality checks.

Run `npm run docker:test` separately to execute the Docker-based test suite.

### Testing

Tests **must** be run using Docker as configuration is applied via Docker Compose:

```bash
npm run docker:test
```

Tests can also be run in watch mode to support Test Driven Development (TDD):

```bash
npm run docker:test:watch
```

> Do not run `npm test` directly — environment configuration is only set correctly when running via Docker.

### Synthetic CRN/SBI check

A pre-commit hook and the pull request workflow use [fcp-sfd-core](https://github.com/DEFRA/fcp-sfd-core)'s `sfd-id-check` to block 10-digit (CRN) or 9-digit (SBI) numbers outside the synthetic ranges. Use synthetic-range values in tests, simulation scenarios and examples.

`.npmrc` sets `ignore-scripts=true`, so install the git hooks yourself once after `npm install`:

```bash
npm run setup:husky
```

To run the check on staged files by hand:

```bash
npm run check:synthetic-ids
```

## Licence

THIS INFORMATION IS LICENSED UNDER THE CONDITIONS OF THE OPEN GOVERNMENT LICENCE found at:

<http://www.nationalarchives.gov.uk/doc/open-government-licence/version/3>

The following attribution statement MUST be cited in your products and applications when using this information.

> Contains public sector information licensed under the Open Government license v3

### About the licence

The Open Government Licence (OGL) was developed by the Controller of Her Majesty's Stationery Office (HMSO) to enable
information providers in the public sector to license the use and re-use of their information under a common open
licence.

It is designed to encourage use and re-use of information freely and flexibly, with only a few conditions.
