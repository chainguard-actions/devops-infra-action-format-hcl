<!-- markdownlint-disable -->

# Hardening Report: devops-infra--action-format-hcl/v1.1.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **devops-infra--action-format-hcl/v1.1.2** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action references a mutable image tag instead of a SHA digest: `image: docker://devopsinfra/action-format-hcl:v1.1.2`. Pin to `devopsinfra/action-format-hcl@sha256:<digest> # v1.1.2`.

Locations:

- `action.yml:37`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://devopsinfra/action-format-hcl:v1.1.2@sha256:aa0d53aa6d6a03d6c092a1d549996e2f7a62721b61104e261683a5fff7223a34, keeping the docker:// scheme and the tag inline.

