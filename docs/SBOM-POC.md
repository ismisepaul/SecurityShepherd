# Build-Time SBOM Generation PoC

This document describes the Proof of Concept (PoC) for build-time Software Bill of Materials (SBOM) generation implemented in this repository.

## Overview

This PoC demonstrates industry best practices for generating SBOMs **during the build process** rather than after the fact. The key principle is to generate SBOMs from the **resolved dependency tree** of an actual build, capturing exact versions and transitive dependencies.

## Best Practices Implemented

### 1. Generate at Build Time

SBOMs are generated as part of the Maven build lifecycle (bound to the `package` phase), ensuring they reflect the actual resolved dependencies:

```xml
<plugin>
    <groupId>org.cyclonedx</groupId>
    <artifactId>cyclonedx-maven-plugin</artifactId>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>makeAggregateBom</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

The Docker profile also includes an explicit `plexus-utils` plugin dependency so the legacy `keytool-maven-plugin` works with Maven 3.9 CI runners.

### 2. Multi-Format Support

The PoC generates SBOMs in CycloneDX JSON format (security-focused). For compliance use cases, SPDX format can be added.

### 3. Validation

SBOMs are validated against the CycloneDX schema before being published:

```yaml
- name: Validate CycloneDX SBOM
  run: |
    docker run --rm -v $(pwd)/target:/work \\
      cyclonedx/cyclonedx-cli validate --input-file /work/sbom.json --input-version v1_5 --fail-on-errors
```

### 4. Signing and Attestation

SBOMs can be signed and attested using Cosign, binding them to artifact digests. This job is manual-only because it requires images to have been pushed to a registry:

```yaml
- name: Attest SBOM
  run: |
    cosign attest \\
      --predicate sbom.json \\
      --type cyclonedx \\
      image@sha256:...
```

### 5. Artifact Storage

SBOMs are stored as GitHub Actions artifacts with configurable retention (90 days in this PoC). For production, consider:

- Attaching SBOMs to GitHub Releases
- Pushing attestations to container registries (GHCR, Docker Hub, etc.)
- Integrating with OWASP Dependency-Track for central storage and continuous monitoring

## Workflows

### `sbom.yml`

The main SBOM generation workflow with the following jobs:

1. **sbom-maven**: Generates SBOM for Maven dependencies during build
2. **sbom-docker**: Generates SBOMs for all Docker images (Tomcat, MariaDB, MongoDB)
3. **sbom-attest**: Manual-only Cosign attestation for pushed registry images
4. **sbom-summary**: Generates a summary report and comments on PRs

### Existing Workflows

- `release.yml`: Already generates SBOMs during release builds
- `dependency-check.yml`: Runs OWASP Dependency-Check (complements SBOM with vulnerability data)
- `test.yml`: Build and test workflow

## Usage

### Local Development

Generate SBOM locally:

```bash
mvn clean package -Pdocker -DskipTests
# SBOM generated at target/sbom.json
```

### CI/CD

The SBOM workflow triggers on:
- Push to `master` or `dev` branches
- Pull requests
- Manual dispatch

## Next Steps for Production

1. **Attach SBOMs to GitHub Releases**: Modify release workflow to upload SBOMs as release assets
2. **Registry Attestations**: Push cosign attestations to container registries
3. **Dependency-Track Integration**: Send SBOMs to OWASP Dependency-Track for continuous monitoring
4. **Policy Gates**: Fail builds if SBOM contains components with critical vulnerabilities
5. **VEX Support**: Add Vulnerability Exploitability eXchange (VEX) statements
6. **SPDX Format**: Generate SPDX format alongside CycloneDX for compliance requirements

## References

- [CycloneDX Specification](https://cyclonedx.org/specification/overview/)
- [SPDX Specification](https://spdx.dev/specification/)
- [OWASP SBOM Guide](https://owasp.org/www-project-sbom/)
- [Cosign Documentation](https://docs.sigstore.dev/cosign/overview/)
- [SLSA Framework](https://slsa.dev/)
- [NTIA SBOM Minimum Elements](https://www.ntia.doc.gov/files/ntia/publications/sbom_minimum_elements_report.pdf)
