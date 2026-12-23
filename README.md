# on

Release trigger: a git tag. The tag is the only place the platform version is written.

1. Format vX.Y.Z (semver), or vX.Y.Z-rc.N for a release candidate. Pushing such a tag starts the release workflow; nothing else publishes.
2. Push to main runs unit tests and the release gate on kind, and never publishes.
3. Release workflow on a tag:
   a. refuse if the tagged commit is not on main
   b. refuse if X.Y.Z already exists in the chart registry (releases are immutable; a fix is a new patch version)
   c. refuse if the bump is too small for the change since the previous release: oldest contract dropped from the window -> major must increase; a contract snapshot gained an addition -> minor must increase at least
   d. build images, record digests
   e. run the release gate on kind with those digests
   f. green only: helm package --version X.Y.Z --app-version X.Y.Z with the digests written into values, push the chart to the OCI registry, push the images
4. Chart.yaml holds version: 0.0.0 and is never published as is. No other file holds the platform version. Python packages released with the platform (ort) take their version from the tag through the build backend's VCS version plugin.
5. Delete any check comparing the chart version with another version: there is nothing left to compare.

Check: tag v0.1.0 on a green main commit -> chart 0.1.0 and images appear in the registry; re-push the same tag on another commit -> refused; tag on a branch commit not on main -> refused; grep the repo for a hardcoded platform version -> only Chart.yaml's 0.0.0.
