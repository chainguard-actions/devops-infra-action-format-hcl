<!-- markdownlint-disable -->

# Hardening Report: devops-infra--action-format-hcl/v1.1.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **devops-infra--action-format-hcl/v1.1.1** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

This Docker action's runs.image points to a mutable tag, not a SHA256 digest: `image: docker://devopsinfra/action-format-hcl:v1.1.1`. Whoever controls that tag can point it at a different image, so it is a supply-chain risk. Pin it to a digest instead, e.g. `docker://devopsinfra/action-format-hcl@sha256:<digest> # v1.1.1`.

Locations:

- `action.yml:36`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://devopsinfra/action-format-hcl:v1.1.1@sha256:9a77d0fc92d9c4693059a8a3ce5ccaa9d70b127fb5f79d03ce0bdbd986ab3a26 (digest resolved via registry lookup), preserving docker:// scheme and tag.

