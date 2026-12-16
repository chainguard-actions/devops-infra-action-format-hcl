<!-- markdownlint-disable -->

# Hardening Report: devops-infra--action-format-hcl/v1.1.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **devops-infra--action-format-hcl/v1.1.3** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose runs.image uses a mutable tag instead of a SHA digest: `image: docker://devopsinfra/action-format-hcl:v1.1.3`. Pin it to an @sha256:<digest> reference.

Locations:

- `action.yml:37`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://devopsinfra/action-format-hcl:v1.1.3@sha256:cdedcef9ef3844e4bc33dabc46553bf978221d7d17090dfd4ed8a84fee50733c, keeping the docker:// scheme and tag inline.

