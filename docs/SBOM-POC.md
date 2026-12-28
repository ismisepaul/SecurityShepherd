# Build-time SBOM and OCI attestation

The merged upstream `dev` branch contains the canonical SBOM and image-attestation implementation. The PoC workflow was removed because it would duplicate the release pipeline with obsolete Java 8 settings.

## Maven SBOM

`.github/workflows/release-build.yml` builds the WAR with:

```bash
mvn clean install -Pdocker -DskipTests -B -DexcludeTestProject=true cyclonedx:makeBom
```

The CycloneDX Maven plugin is pinned in `pom.xml`, so the SBOM is generated from the resolved Maven dependency graph during the release build. The `security_shepherd_war` workflow artifact contains both the WAR and its CycloneDX SBOM; the build fails if the SBOM is missing.

The standalone WAR SBOM describes the WAR's Java dependencies. It does not include the Tomcat, operating-system, or JDK/JRE packages that are present only in the container runtime; those belong to the Docker image SBOM described below.

## Docker image SBOM and OCI attachment

The Tomcat image is built and pushed by `release-build.yml` with BuildKit attestations enabled:

```yaml
sbom: true
provenance: mode=max
```

On pushes that publish the image, BuildKit attaches an SPDX SBOM and provenance to the OCI image index on Docker Hub. Pull requests build the images without pushing or attesting them. The MariaDB and MongoDB SBOMs are retained as workflow artifacts; those images are not published by this workflow.

Inspect the SBOM attached to a published image with:

```bash
TAG=4.0.0
docker buildx imagetools inspect "owasp/security-shepherd:$TAG" \
  --format '{{ json (index .SBOM "linux/amd64").SPDX }}'
```

To inspect the immutable image digest and its provenance:

```bash
digest=$(docker buildx imagetools inspect "owasp/security-shepherd:$TAG" \
  --format '{{ .Manifest.Digest }}')
docker buildx imagetools inspect "owasp/security-shepherd@$digest" \
  --format '{{ json (index .Provenance "linux/amd64").SLSA }}'
```

### JDK/JRE coverage

BuildKit's default SBOM generator is Syft-based. Current Syft versions can detect OpenJDK and Oracle JVM installations from their `release` files and Java binaries, so the Temurin runtime may be included. This is not guaranteed: BuildKit scans the final stage by default, and a manually installed runtime without detectable metadata can still be missed.

Check the published SBOM explicitly rather than assuming the JDK is present:

```bash
docker buildx imagetools inspect "owasp/security-shepherd:$TAG" \
  --format '{{ json (index .SBOM "linux/amd64").SPDX }}' > /tmp/shepherd.spdx.json
grep -iE 'openjdk|temurin|/opt/java/openjdk' /tmp/shepherd.spdx.json
```

If the runtime is absent, use a base image that supplies its SBOM or enable Syft's JVM cataloging in the generator; scanning earlier build stages with `BUILDKIT_SBOM_SCAN_STAGE` only helps when the JDK is in those stages.

For an existing CycloneDX SBOM, Cosign can attach a signed in-toto attestation to the image digest:

```bash
cosign attest --predicate sbom.cdx.json --type cyclonedx \
  "registry.example.com/owner/image@sha256:<digest>"
```

The registry must support OCI attestations or Cosign's compatible storage fallback. Authenticate to the registry before running Cosign.

See [Verifying the images](verifying-images.md) for provenance verification and [Releasing](releasing.md) for the release workflow's security boundaries.
