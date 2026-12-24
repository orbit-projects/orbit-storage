# Orbit Storage: development

This repository owns the shared object storage protocol and validated metadata models. Keep
vendor SDK behavior in the provider adapters and review all provider checkouts before changing a
contract used by S3, GCS, or Azure.

## Local setup and checks

From the repository root:

```bash
python -m pip install -e '.[dev]' build
pytest
ruff check src tests
ruff format --check src tests
mypy
pip-audit --skip-editable --progress-spinner off
python -m build
```

The contract tests run without cloud credentials. They validate input bounds, normalized metadata,
stream ownership, and cancellation-safe `StoredObject` cleanup. They do not validate provider
response behavior, cloud IAM, network access, or multipart transfer handling.

## Changing the contract

Before changing a shared type or method, inspect all provider consumers and consider the effects on
Python type compatibility, wire metadata, upload replay, pagination tokens, and resource cleanup.
Document any new guarantee only if all adapters can honor it; otherwise define a provider-specific
extension. Keep keys opaque and do not add local filesystem assumptions.

Add boundary tests for malformed metadata, Unicode and size limits, token handling, interrupted
streams, and cleanup races when related behavior changes. Update README examples, API docstrings,
architecture, operations, and security docs in the same change. Include migration notes for each
affected adapter.

## OSS contribution expectations

Follow the repository contribution guide, governance, code of conduct, and security policy. Keep
fixtures credential-free, examples explicit about object lifetime, and error messages free of
provider secrets. Report exact local checks and distinguish them from hosted CI or cloud release
validation.

## Release readiness

The package manifest currently declares `0.1.0a1`; the upstream repository has no Git tag. CI runs
the Python 3.11–3.14 matrix, audits dependencies, builds a wheel and source distribution, and
installs each archive into a separate temporary target without resolving dependencies before
verifying imports. There is no package-publishing workflow, and these checks do not verify clean
installation against a separately released dependency set or release provenance.

Before a release:

- Update the package version and changelog. Review the Python range, Pydantic and development
  dependency bounds, license metadata, and packaged README.
- Require the hosted matrix, dependency audit, and wheel/source builds on the exact release commit.
- Install and exercise both built distributions in a clean environment against the declared
  dependencies. Inspect their contents and metadata, including `Requires-Python` and the dependency
  bounds.
- Verify compatible versions of the S3, GCS, and Azure adapters against the candidate contract.
  Check streaming ownership, cancellation-safe cleanup, bounded metadata, and provider-specific
  semantics using deterministic clients. Keep encryption, retention, conditional writes, versioning,
  and consistency guarantees explicit where adapters differ.
- Add and review a protected publishing workflow with artifact provenance and short-lived
  credentials, such as trusted publishing with OIDC where the registry supports it. Verify registry
  ownership and release permissions before enabling publication.

Do not claim provider features through the shared contract unless every supported adapter can honor
them or the documentation marks them as provider-specific.
