# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Status: Deprecated.** operator-curator is a Python CLI tool that scans Quay.io app registries to vet operators for OSD v4 compatibility. It validates operator bundles against inclusion criteria (cluster permissions, SCCs, MultiNamespace install mode) and uploads approved operators to curated registries.

The entire application is two files: `curator.py` (main logic) and `test_curator.py` (unit tests).

## Build and Test Commands

There is no Makefile. All operations use Python directly or Docker.

```bash
# Run all unit tests (21 tests)
python3 -m unittest test_curator.py

# Run tests verbose
python3 -m unittest test_curator.py -v

# Run a single test class
python3 -m unittest test_curator.TestBundleValidation -v

# Run a single test method
python3 -m unittest test_curator.TestStringFormattingHelpers.test_url -v

# Lint (not fully passing; several rules are disabled)
pylint curator.py
pylint test_curator.py

# Build container (runs lint and tests during build)
podman build -t operator-curator .

# Run
./curator.py --app-token "basic ..." --oauth-token "..."
```

## Architecture

**Pipeline:** List operators from 3 source namespaces -> download release tarballs -> validate bundles -> push valid operators to `curated-*` namespaces on Quay.

**Validation chain in `validate_bundle()`:**
1. Check allow list (`ALLOWED_PACKAGES`) — auto-pass
2. Check deny list (`DENIED_PACKAGES`) — auto-fail
3. Extract `bundle.yaml` from tarball
4. Parse YAML, extract packages and CSVs
5. For each channel, validate the latest CSV via `validate_csv()`, then walk the `replaces` chain
6. If intermediate CSVs fail, truncate the bundle (but don't reject it) and regenerate

**`validate_csv()` rejects operators that:**
- Require `clusterPermissions`
- Grant `securitycontextconstraints` usage permissions
- Support `MultiNamespace` install mode

**Two Quay APIs used:**
- CNR API (`quay.io/cnr/api/v1/`) — list, download, and push app registry packages
- Repository API (`quay.io/api/v1/`) — set repository visibility

## Dependencies

Pinned in `requirements.txt`. Core runtime deps: `requests`, `PyYAML`. The rest are pylint transitive dependencies.

## Pylint Disabled Rules

The Dockerfile disables these during lint (see lines 19-29): W0621, W0707, W1202, W1203, C0103, C0301, R0911, R0913, R0914, R0915.

## Test Structure

Tests use `unittest` with `unittest.mock.patch` for HTTP mocking. Test classes:
- `TestStringFormattingHelpers` — URL builders, namespace/shortname parsing
- `TestRequests` — mocked HTTP calls to `list_operators` and `get_release_data`
- `TestBundleValidation` — allow/deny list checks, bundle extraction, YAML loading
- `TestNewBundleAndTarfileCreation` — bundle regeneration
- `TestPrintingSummary` — `summarize()` output formatting
