<!-- markdownlint-disable -->

# Hardening Report: haskell-actions--hlint-scan/v1.2.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **haskell-actions--hlint-scan/v1.2.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of a SHA digest: `image: docker://ghcr.io/haskell-actions/hlint-scan:v1.2.0`. Whoever controls the registry can move that tag to a different image. Pin it to a digest, e.g. `docker://ghcr.io/haskell-actions/hlint-scan@sha256:<digest> # v1.2.0`.

Locations:

- `action.yaml:44`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yaml b/action.yaml
index 26e10ea..9385297 100644
--- a/action.yaml
+++ b/action.yaml
@@ -41,7 +41,7 @@ outputs:
 
 runs:
   using: docker
-  image: docker://ghcr.io/haskell-actions/hlint-scan:v1.2.0
+  image: docker://ghcr.io/haskell-actions/hlint-scan:v1.2.0@sha256:e29c0529d40b759655e7d861add6b96c2e72b0aa28dc493dbdba5b4b6fda5ac6
   args:
     - binary=${{ inputs.binary }}
     - path=${{ inputs.path }}

```

Locations:

- `action.yaml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image in action.yaml to docker://ghcr.io/haskell-actions/hlint-scan:v1.2.0@sha256:e29c0529d40b759655e7d861add6b96c2e72b0aa28dc493dbdba5b4b6fda5ac6 (digest from registry lookup, same as previous harden). Kept docker:// scheme and inline tag; args left unchanged.

