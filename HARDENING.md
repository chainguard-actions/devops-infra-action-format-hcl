<!-- markdownlint-disable -->

# Hardening Report: devops-infra--action-format-hcl/v1.1.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **devops-infra--action-format-hcl/v1.1.5** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action image is referenced by a mutable tag instead of a SHA256 digest: `image: docker://devopsinfra/action-format-hcl:v1.1.5`. Pin it as devopsinfra/action-format-hcl@sha256:<digest> # v1.1.5.

Locations:

- `action.yml:37`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://devopsinfra/action-format-hcl:v1.1.5@sha256:3f2fa7614df013b5d78de1748e446bd16cc08fcc5b05241b107ece00cbc1fe24, keeping the docker:// scheme and the tag inline.

