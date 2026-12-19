# Reviewing build tool updates

Review the shared workflow and its nested actions before changing the full Git commit in .github/workflows. Update EXPECTED in release.yml in the same change. The release check stops on upstream drift because some nested actions follow main. It cannot rule out changes after the check. Keep signing credentials restricted and review upstream again before signing.

For Windows, obtain the exact Microsoft.Trusted.Signing.Client package from NuGet and verify its origin before updating the version and SHA-256 together. Use a disposable build without signing credentials to check the package layout.

For Linux, update the AppImage tool and runtime pins together using official release digests for both architectures. APPIMAGETOOL must point to the matching executable. Run bash packaging/linux/verified-download-test.sh to exercise the cache and digest checks.

For web CI, compare the Trunk archive digest with the release checksum before changing TRUNK_VERSION and TRUNK_SHA256 together.
