# Tests

This repository uses three complementary test layers:

- `tests/units/` for fast `helm-unittest` suites and backward-compatibility rendering
- `tests/smokes/` for render-path validation without a live cluster
- `tests/e2e/` for local-only installation checks against a disposable kind cluster with Valkey Operator CRDs installed

GitLab CI runs linting, unit tests, backward-compatibility checks, manifest rendering, and `kubeconform`.

The CI kubeconform job skips `ValkeyCluster` and `ValkeyNode` through `KUBECONFORM_SKIP_KINDS` because these custom resources are validated against real upstream CRDs in the e2e layer instead of public kubeconform schema catalogs.

E2E is intentionally local-only because it requires Docker and kind.

## Unit Tests

Unit tests live under `tests/units/`.

Current layout:

```text
tests/units/
├── backward_compatibility_test.sh
├── example_resources_test.yaml
├── null_override_test.yaml
├── rendering_contract_test.yaml
└── values/
    ├── example.values.yaml
    ├── null_override.values.yaml
    ├── null_resources.values.yaml
    └── rendering_contract.values.yaml
```

### Covered unit checks

`rendering_contract_test.yaml` verifies chart-owned behavior:

- empty render by default for both supported templates
- label and annotation merge behavior
- namespace rendering
- tpl rendering for names and nested spec values
- top-level and global API version overrides
- `enabled: false`
- null resource entries

`example_resources_test.yaml` verifies representative resources for:

- `ValkeyCluster`
- `ValkeyNode`

`null_override_test.yaml` verifies that a higher-precedence values file can set a resource entry to `null` without suppressing sibling resources.

`backward_compatibility_test.sh` renders the current chart with `values.yaml` from previous stable git tags and checks that old values still pass `helm lint` and `helm template`.

### Running unit tests

```bash
helm unittest -f 'tests/units/*_test.yaml' .
sh tests/units/backward_compatibility_test.sh
```

Notes:

- values file paths inside the suites are resolved relative to `tests/units/`
- the compatibility script requires git tags to be available locally

## Smoke Tests

Smoke tests live under `tests/smokes/`.

Current layout:

```text
tests/smokes/
├── fixtures/
│   ├── example.values.yaml
│   ├── invalid-list-contract.values.yaml
│   └── rendering-contract.values.yaml
├── helpers/
├── run/
├── scenarios/
└── steps/
```

### Covered smoke scenarios

The smoke suite currently covers:

1. `default-empty`
   Verifies that the chart renders no manifests with default values.

2. `schema-invalid-list-contract`
   Verifies that `values.schema.json` is active and rejects list-based values for top-level resource collections.

3. `rendering-contract`
   Verifies label and annotation merge behavior, tpl rendering, and API version overrides.

4. `example-render`
   Renders representative Valkey Operator resources and checks nested `ValkeyCluster` and `ValkeyNode` fields.

5. `example-kubeconform`
   Renders representative Valkey Operator resources and runs `kubeconform`. `ValkeyCluster` and `ValkeyNode` are skipped by default because the public schema catalogs do not reliably include this upstream CRD set.

### Prerequisites

- `python3`
- `helm`
- `kubeconform` for the `example-kubeconform` scenario
- `PyYAML`

### Running smoke tests

Install the Python dependency once:

```bash
pip3 install -r tests/smokes/requirements.txt
```

Run the suite:

```bash
python3 tests/smokes/run/smoke.py
```

Equivalent `Makefile` targets:

```bash
make test-smoke
make test-smoke-fast
```

Run a single scenario:

```bash
python3 tests/smokes/run/smoke.py --scenario rendering-contract
```

Smoke tests stage a temporary clean copy of the chart so rendering runs against the same files shipped by the repository. The staged chart includes:

- `Chart.yaml`
- `values.yaml`
- `values.yaml.example`
- `values.schema.json`
- `templates/`

## E2E Tests

End-to-end tests live under `tests/e2e/`.

Current layout:

```text
tests/e2e/
├── crds/
│   ├── README.md
│   ├── valkey.io_valkeyclusters.yaml
│   └── valkey.io_valkeynodes.yaml
├── kind.yaml
├── test-e2e.sh
└── values/
    └── install.values.yaml
```

This layer validates that the chart can be installed into a real Kubernetes API server once Valkey Operator CRDs are present.

### What the e2e runner does

`tests/e2e/test-e2e.sh` performs the following steps:

1. Creates a disposable kind cluster from `tests/e2e/kind.yaml`
2. Installs Valkey Operator CRDs from `tests/e2e/crds`
3. Installs the chart with `helm upgrade --install`
4. Verifies the resulting `ValkeyCluster` and `ValkeyNode`
5. Deletes the kind cluster on exit

The e2e fixture does not install the Valkey Operator controller. The purpose here is API-server installability and Helm flow validation, not controller reconciliation.

### Running e2e locally

```bash
bash tests/e2e/test-e2e.sh
```

Pass extra arguments through to Helm:

```bash
bash tests/e2e/test-e2e.sh --debug
```

### E2E prerequisites

- `docker`
- `kind`
- `kubectl`
- `helm`
- `git`

Optional environment overrides:

- `CLUSTER_NAME`
- `K8S_VERSION`

### E2E notes

- The runner installs CRDs only as test setup because this repository renders Valkey custom resources, not CRDs.
- Resource existence checks are performed with `kubectl get` against the fixed namespace `nuc-valkey-e2e`.
