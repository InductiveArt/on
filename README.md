# on

1. Chart OCI destination
   - Base path: oci://ghcr.io/<owner>/charts, held in one workflow variable (CHART_REGISTRY), nowhere else.
   - Chart name: ontology-platform (not "platform"): published as oci://ghcr.io/<owner>/charts/ontology-platform:X.Y.Z.
   - Images: ghcr.io/<owner>/ontology-platform-<component>, referenced in the chart by digest.
   - The registry is private: the kind cluster and Argo CD pull with credentials from a Kubernetes Secret; document the Secret name in values, never a value in the repo.
   - Do not publish yet: wait for <owner> to be confirmed.

2. Packages versioned from tag: option 1.
   - ontology-sdk and ontology-cli take their version from the git tag through the build backend's VCS plugin.
   - Every internal ort-* package keeps version = "0.0.0" in its pyproject, like Chart.yaml: they ship only inside images and never carry a release version.
   - SDK compatibility stays governed by its CONTRACT number; the package version only says which release it came from.

Check: building ontology-sdk from a checkout of tag v0.1.0 yields version 0.1.0; every ort-* pyproject reads 0.0.0; grep the workflows for ghcr.io and find it only in CHART_REGISTRY and the image base.
