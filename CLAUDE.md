# CLAUDE.md

This file provides guidance to Claude Code (`claude.ai/code`) when working with code in this TensorFlow Extended (TFX) repository snapshot (pre-merge state of PR [#6795](https://github.com/tensorflow/tfx/pull/6795)).

**For contribution guidelines, code standards, and additional development information not covered here, please refer to [`CONTRIBUTING.md`](./CONTRIBUTING.md) and [`README.md`](./README.md).**

---

## Repository Overview

TFX is a Google-production-scale machine learning platform based on TensorFlow. It provides:

- **Pipeline authoring and orchestration**: Define end-to-end ML pipelines that run on Apache Airflow, Kubeflow Pipelines, and other orchestrators.
- **Standard components**: ExampleGen, StatisticsGen, SchemaGen, ExampleValidator, Transform, Trainer, Evaluator, Pusher, etc.
- **ML Metadata integration**: Tracks artifacts, executions, and configuration for experiment tracking and reproducibility.
- **Extensibility**: Custom components, executors, and integrations with external systems.

This checkout reflects the codebase **immediately before** PR `Add tag to ExternalPipelineChannel so we can get artifacts by tags.` was merged. Please do not assume that PR’s behavior is present.

---

## Environment & Setup

- **Supported platforms**: Linux and macOS are the officially supported development and test environments. Behavior on Windows is not guaranteed; prefer WSL2 or a Linux container when running the full test suite.
- **Python versions**: See the compatibility table in `README.md`, but in general TFX targets modern CPython 3.x (e.g., 3.9 and 3.10 for recent releases).

### Create a virtual environment

Claude, prefer to keep all operations inside a virtual environment and avoid installing packages globally:

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows PowerShell: .venv\Scripts\Activate.ps1
pip install --upgrade pip
```

### Install TFX in editable mode

Use the guidance from `CONTRIBUTING.md` and prefer nightly dependencies for active development:

```bash
export TFX_DEPENDENCY_SELECTOR=NIGHTLY
pip install -e . --extra-index-url https://pypi-nightly.tensorflow.org/simple
```

For running more complete tests (including orchestrator-specific tests), install extras as needed, for example:

```bash
# KFP-focused dev environment
pip install -e .[kfp] --extra-index-url https://pypi-nightly.tensorflow.org/simple

# Airflow-focused dev environment
pip install -e .[airflow] --extra-index-url https://pypi-nightly.tensorflow.org/simple
```

If you need to rely strictly on the versions defined in this snapshot without nightly indices, follow the guidance in `tfx/dependencies.py` and `CONTRIBUTING.md`.

---

## Quick Start: Local Development

There is no single monolithic “dev server” for TFX. Development typically involves:

- Editing core Python libraries under `tfx/`.
- Running unit tests for affected modules.
- Optionally running example pipelines (e.g., Chicago Taxi) using an orchestrator.

### Example: run a small test to validate the environment

```bash
python -m pip show tfx

# Run a small unit test file (replace with a real test path)
python tfx/some/module/some_module_test.py
```

For more complete guidance on running tests, see the Testing section below and the “Testing” section of `CONTRIBUTING.md`.

---

## Development Commands

### Protobuf generation

If `.proto` files are modified, regenerate Python stubs using Bazel:

```bash
# Ensure Bazel is installed and on PATH
bazel --version

# From the TFX root directory
bazel run //build:gen_proto
```

Do **not** run Bazel or regeneration commands unless you have actually changed `.proto` definitions or are instructed to by the existing build files or documentation.

### Installing local dependencies for tests

Some end-to-end tests rely on external services such as MySQL for Airflow metadata. See `CONTRIBUTING.md` for details. Claude should:

- **Avoid installing OS-level packages** (e.g., `apt`, `yum`, `brew`) without explicit user request.
- Prefer documenting required system dependencies rather than attempting to install them automatically.

---

## Testing

TFX uses standard Python unit tests (based on `tf.test.TestCase` and `absltest`).

### Running unit tests

Run unit tests with Python directly. For a narrow change, prefer running only the relevant tests:

```bash
# Single test file
python path/to/some_module_test.py

# Run all non-e2e tests (from CONTRIBUTING.md pattern)
find ./tfx -name '*_test.py' | grep -v e2e | xargs -I {} python {}
```

On Windows, `find`/`xargs` usage may differ; when in doubt, construct explicit `python <test>` invocations instead of shell pipelines.

### End-to-end tests

End-to-end tests (`*_e2e_test.py`) may require:

- Specific orchestrators (Airflow, Kubeflow Pipelines).
- External services (e.g., MySQL).

Claude should:

- Avoid enabling or starting external services automatically.
- Clearly document any prerequisites in the assistant response when suggesting e2e tests.

---

## Code Quality & Linting

Python code should follow the [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html).

### Pylint

Use the project’s `pylintrc`:

```bash
pylint some_python_file.py                # from repo root, picks up ./pylintrc
pylint tfx/some/module/*.py
```

Guidance for Claude:

- **Do not** attempt to “fix” all existing lint violations across the repo.
- Focus on **new or modified code** only.
- When suggesting changes, keep them minimal and scoped to the user’s requested files.

---

## Important Directories & Files

- `tfx/`: Core TFX libraries and components.
- `tfx/orchestration/`: Orchestrator integrations and pipeline orchestration logic.
- `tfx/examples/`: Example pipelines (e.g., Chicago Taxi).
- `tfx/dependencies.py`: Dependency selector logic and version constraints.
- `build/`: Bazel build rules, including protobuf generation targets.
- `CONTRIBUTING.md`: Official development and contribution guidelines.
- `README.md`: Project overview and version compatibility table.

When editing or creating new modules:

- Mirror existing module structure and naming.
- Prefer existing patterns in nearby files over introducing new styles.

---

## Git & Workflow (If Reinitialized)

This local copy currently has **no `.git` directory**; it is a plain snapshot. If the user reinitializes git, Claude should:

- Avoid running destructive git commands (`git reset --hard`, `git push --force`, etc.) unless explicitly instructed.
- Prefer simple, linear workflows:

```bash
git init
git add .
git commit -m "Initial commit from TFX pre-PR-6795 snapshot"
git branch -M main
```

When proposing commands for feature work:

```bash
git checkout -b feature/my-change
# edit files
git add path/to/changed_files
git commit -m "Describe the change"
```

Claude should **not** create or amend commits automatically; instead, provide clear commands and let the user execute them.

---

## How Claude Should Operate in This Repo

- **Be conservative with tooling**:
  - Prefer `pip`-based operations within a virtual environment.
  - Avoid OS-level package installation unless the user explicitly asks for it.
- **Scope changes narrowly**:
  - Operate on the smallest set of files necessary for the user’s goal.
  - Follow existing code patterns and module boundaries.
- **Preserve pre-PR-6795 semantics**:
  - When editing areas related to `ExternalPipelineChannel` or artifact tagging, assume that the tag-based behavior from PR [#6795](https://github.com/tensorflow/tfx/pull/6795) is **not** yet present.
  - Clearly distinguish any new behavior from the original snapshot in explanations.
- **Document non-obvious behavior**:
  - Use comments only where intent or design choices are not obvious from the code itself.
  - Avoid redundant comments that simply restate the code.

If any instruction here conflicts with `CONTRIBUTING.md`, **prefer `CONTRIBUTING.md`** and call out the discrepancy in the response so the user can decide how to proceed.

