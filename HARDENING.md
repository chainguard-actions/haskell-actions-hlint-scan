<!-- markdownlint-disable -->

# Hardening Report: haskell-actions--hlint-scan/v1.3.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **haskell-actions--hlint-scan/v1.3.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yaml runs.image references a mutable Docker image tag instead of a SHA digest: `image: docker://ghcr.io/haskell-actions/hlint-scan:v1.3.0`. Pin it to a digest (ghcr.io/haskell-actions/hlint-scan@sha256:<digest> # v1.3.0).

Locations:

- `action.yaml:50`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yaml b/action.yaml
index 21de709..6041db2 100644
--- a/action.yaml
+++ b/action.yaml
@@ -47,7 +47,7 @@ outputs:
 
 runs:
   using: docker
-  image: docker://ghcr.io/haskell-actions/hlint-scan:v1.3.0
+  image: docker://ghcr.io/haskell-actions/hlint-scan:v1.3.0@sha256:2191ddbe3ed0d0e4eadaa5a23fc52f29d2de8982b05d29acf662e40e2b8bbed3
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

Pinned runs.image in action.yaml to docker://ghcr.io/haskell-actions/hlint-scan:v1.3.0@sha256:2191ddbe3ed0d0e4eadaa5a23fc52f29d2de8982b05d29acf662e40e2b8bbed3. The digest came from a registry lookup and matches the previous harden. The docker:// scheme and the inline tag are unchanged. The Docker args are left as upstream wrote them.

