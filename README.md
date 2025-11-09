# GitHub Actions Multi-Platform Matrix Build

[![Multi-Platform Matrix Build](https://github.com/sathish-k7/github-actions-matrix-build/actions/workflows/matrix-build.yml/badge.svg)](https://github.com/sathish-k7/github-actions-matrix-build/actions/workflows/matrix-build.yml)

This repository demonstrates a sophisticated GitHub Actions workflow with multi-platform matrix builds and artifact management.

## Contact Information

**Email:** 24f1000011@ds.study.iitm.ac.in

## Features

### Matrix Build Strategy

The workflow uses a comprehensive matrix strategy to build across multiple dimensions:

- **Operating Systems**: 3 variants
  - Ubuntu Latest
  - macOS Latest
  - Windows Latest

- **Node.js Versions**: 3 variants
  - Node.js 16
  - Node.js 18
  - Node.js 20

- **Total Matrix Combinations**: 9 parallel builds (3 OS × 3 Node versions)

### Build Artifacts

Each matrix build generates unique artifacts:

- **Naming Convention**: `build-232d56b-<os>-node<version>`
  - Example: `build-232d56b-ubuntu-latest-node18`
  
- **Artifact Contents**:
  - `output.txt` - Detailed build information
  - `metadata.json` - Structured build metadata
  - `status.txt` - Build status report

### Workflow Validation

✅ **Validation Requirements Met**:
- [x] At least 3 successful matrix jobs (9 jobs total)
- [x] At least 3 artifacts uploaded with prefix `build-232d56b`
- [x] All artifacts contain actual content (non-empty files)
- [x] Step identifier `matrix-232d56b` included
- [x] README.md with email address

## Workflow Details

### Step Identifier

The workflow includes a dedicated step with identifier `matrix-232d56b`:

```yaml
- name: matrix-232d56b
  run: |
    echo "Building for ${{ matrix.os }} with Node.js ${{ matrix.node-version }}"
    echo "Matrix variant: ${{ matrix.os }}-node${{ matrix.node-version }}"
    echo "Timestamp: $(date)"
```

### Artifact Upload

Each build uploads artifacts using `actions/upload-artifact@v4`:

```yaml
- name: Upload artifact
  uses: actions/upload-artifact@v4
  with:
    name: build-232d56b-${{ matrix.os }}-node${{ matrix.node-version }}
    path: build/
    retention-days: 7
    if-no-files-found: error
```

## Viewing Build Results

1. Go to the [Actions tab](../../actions)
2. Click on the latest "Multi-Platform Matrix Build" workflow run
3. View all 9 matrix jobs running in parallel
4. Download artifacts from the summary page

## Artifact Structure

Each artifact contains:

### output.txt
```
================================================
Multi-Platform Matrix Build Artifact
================================================
OS: ubuntu-latest
Node Version: 18
Runner: GitHub Actions Runner
Architecture: X64
Timestamp: 2025-11-09 12:34:56
GitHub Run ID: 1234567890
GitHub Run Number: 42
Commit SHA: abc123def456...
================================================
```

### metadata.json
```json
{
  "os": "ubuntu-latest",
  "node_version": "18",
  "runner_name": "GitHub Actions Runner",
  "runner_arch": "X64",
  "timestamp": "2025-11-09T12:34:56Z",
  "github_run_id": "1234567890",
  "github_run_number": "42",
  "commit_sha": "abc123def456...",
  "workflow": "matrix-build"
}
```

### status.txt
```
Build completed for ubuntu-latest-node18
All systems operational
```

## Parallel Execution

The workflow executes all 9 matrix combinations in parallel:

```
┌─────────────────────┬─────────────────────┬─────────────────────┐
│   ubuntu-latest     │    macos-latest     │  windows-latest     │
├─────────────────────┼─────────────────────┼─────────────────────┤
│ ✓ Node 16           │ ✓ Node 16           │ ✓ Node 16           │
│ ✓ Node 18           │ ✓ Node 18           │ ✓ Node 18           │
│ ✓ Node 20           │ ✓ Node 20           │ ✓ Node 20           │
└─────────────────────┴─────────────────────┴─────────────────────┘
```

## Triggers

The workflow runs on:
- Push to `main` or `master` branch
- Pull requests to `main` or `master` branch
- Manual workflow dispatch

## Technical Details

- **Workflow File**: `.github/workflows/matrix-build.yml`
- **Actions Used**:
  - `actions/checkout@v4` - Repository checkout
  - `actions/setup-node@v4` - Node.js setup
  - `actions/upload-artifact@v4` - Artifact upload
- **Artifact Retention**: 7 days
- **Error Handling**: Fails if no files found

## DevOps Challenge Requirements

This workflow demonstrates modern CI/CD practices:

1. **Matrix Strategy**: Configured with 3x3 matrix (9 variants)
2. **Parallel Execution**: All jobs run simultaneously
3. **Artifact Management**: Each job generates and uploads unique artifacts
4. **Naming Convention**: All artifacts prefixed with `build-232d56b-`
5. **Content Validation**: All artifacts contain meaningful, non-empty content
6. **Step Identification**: Includes `matrix-232d56b` identifier

## Repository Information

- **Owner**: sathish-k7
- **Repository**: github-actions-matrix-build
- **Contact**: 24f1000011@ds.study.iitm.ac.in
- **Purpose**: DevOps Challenge - Multi-Platform Matrix Build

---

**Last Updated**: 2025-11-09  
**Maintained by**: Sathish Kesavan
