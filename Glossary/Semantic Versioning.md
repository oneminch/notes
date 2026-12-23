---
aliases:
    - SemVer
---

- Semantic Versioning (SemVer) is a versioning scheme for software that conveys meaning about the underlying changes through version numbers.
- It helps developers and users understand the nature and impact of changes in a release.
- It follows the format:

```
MAJOR.MINOR.PATCH[-PRERELEASE][+BUILD]
```

- **MAJOR Version (X)**
    - Incremented when there are *backward-incompatible API changes*.
    - Indicates breaking changes that require users to modify their code to adapt.
    - e.g. If the current version is `1.23.11`, a major change would be introduced in `2.0.0`
- **MINOR Version (Y)**
    - Incremented when *backward-compatible functionality (feature or enhancement)* is added.
    - Indicates new functionality that does not break existing code.
    - e.g. If the current version is `1.23.11` and a minor feature is added, the new version would be `1.24.0`.
- **PATCH Version (Z)**
    - Incremented for *backward-compatible bug fixes* and minor improvements.
    - Indicates small changes that do not affect the software’s API.
    - Example: If the current version is `1.23.11` and a bug is fixed, the new version would be `1.23.12`.

- **Additional Labels**
    - **Pre-Release Versions**
        - Indicated by appending a hyphen and an identifier.
            - e.g., `1.0.0-alpha`, `1.0.0-beta.1`
        - For testing and may not be stable or fully compatible with the final release.
    - **Build Metadata**
        - Appended with a plus sign and additional data.
            - e.g., `1.0.0+build.123`, `2.4.1+linux.x64`
        - Does not affect version precedence.

> [!example]
>
> - Initial Release: `1.0.0`
> - Adding a New Feature: `1.1.0`
> - Fixing a Bug: `1.1.1`
> - Introducing Breaking Changes: `2.0.0`
> - Pre-release for Testing: `2.0.0-alpha.1`
> - Including Build Metadata: `2.0.0+build.20230725`

## Prerelease Stages

1. **`alpha`**
    - Early development
    - The software is still being actively developed.
        - Features may be incomplete.
        - Bugs are expected.
        - APIs may change.
        - Not generally recommended for production.
    - Example: `2.0.0-alpha.1`
2. **`beta`**
    - Testing
    - Most planned functionality is implemented, but the software needs broader testing.
        - Features are generally available.
        - Bugs may still exist.
        - Developers collect feedback.
        - APIs may still change.
    - Example: `2.0.0-beta.1`
3. **`rc`** (Release Candidate)
    - Nearly stable
    - The release is considered ready, assuming no serious issues are discovered.
        - Features should be finalized.
        - Testing and bug fixing continue.
        - Only important fixes should normally be introduced.
        - Intended to become the final release.
    - Example: `2.0.0-rc.1`
4. **Stable** release
    - Production release
    - The official release is published.
        - Considered ready for general use.
        - Public API is expected to follow its compatibility contract.
        - Normal support and maintenance begin.
    - Example: `2.0.0`

> [!example]
> For an upcoming `2.0.0` release, a typical release progression might look like this:
> 
> | Version                        | Typical meaning                    |
> | ------------------------------ | ---------------------------------- |
> | `2.0.0-alpha.1`                | Early development                  |
> | `2.0.0-alpha.2`                | Another alpha iteration            |
> | `2.0.0-beta.1`, `2.0.0-beta.2` | Feature-complete testing candidate |
> | `2.0.0-rc.1`                   | Release candidate                  |
> | `2.0.0`                        | Stable release                     |
