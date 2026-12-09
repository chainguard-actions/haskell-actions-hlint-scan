<!-- markdownlint-disable -->

# Hardening Report: haskell-actions--hlint-scan/v1.4.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **haskell-actions--hlint-scan/v1.4.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action image uses a mutable tag instead of a SHA digest: `image: docker://ghcr.io/haskell-actions/hlint-scan:v1.4.0`. Pin to `ghcr.io/haskell-actions/hlint-scan@sha256:<digest> # v1.4.0`.

Locations:

- `action.yaml:47`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yaml b/action.yaml
index 9e32f43..54f5526 100644
--- a/action.yaml
+++ b/action.yaml
@@ -44,7 +44,7 @@ outputs:
 
 runs:
   using: docker
-  image: docker://ghcr.io/haskell-actions/hlint-scan:v1.4.0
+  image: docker://ghcr.io/haskell-actions/hlint-scan:v1.4.0@sha256:8b3630d73ebbf5d61210febf6fcb2fe354418585a0845d382ca30a16c1d48859
   args:
     - path=${{ inputs.path }}
     - category=${{ inputs.category }}

```

Locations:

- `action.yaml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image in action.yaml to docker://ghcr.io/haskell-actions/hlint-scan:v1.4.0@sha256:8b3630d73ebbf5d61210febf6fcb2fe354418585a0845d382ca30a16c1d48859. I kept the docker:// scheme and left the tag inline. The digest came from a registry lookup and is the same one the previous harden used. The args are unchanged.

