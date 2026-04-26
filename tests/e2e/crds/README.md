# Valkey Operator CRD Fixtures

These files are test-only copies of upstream Valkey Operator CRDs from:

```text
https://github.com/valkey-io/valkey-operator/tree/main/config/crd/bases
```

Source commit used for this fixture refresh:

```text
5e1621b85462269ce5b8e5fc3c409b0c510e646a
```

The chart does not install these CRDs from `templates/`; the e2e runner applies them only to prepare a disposable kind cluster for custom resource installability checks.
