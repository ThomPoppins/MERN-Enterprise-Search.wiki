### Semantic Versioning ([semver:MAJOR.MINOR.PATCH](Semantic Versioning))

- **MAJOR Version:**

  - Increment when you make changes that break compatibility with the existing code. These are significant changes that might cause existing code to not work with the new version.

- **MINOR Version:**

  - Increment when you add new functionality in a way that is backward compatible with the existing code. This means you're introducing new features, but existing features should still work as expected.

- **PATCH Version:**
  - Increment for backward-compatible bug fixes. If there are issues in the existing code that need fixing but won't break anything else, you increment the patch version.

### Additional Labels:

- **Pre-release Versions:**

  - Denoted by appending a hyphen and dot-separated identifiers following the patch version. Used for versions that are not yet stable and might not fully meet compatibility requirements.

  Examples: 1.0.0-alpha, 1.0.0-alpha.1, 1.0.0-0.3.7

- **Build Metadata:**

  - Denoted by appending a plus sign and dot-separated identifiers following the patch or pre-release version. This is additional information like build numbers or commit hashes.

  Examples: 1.0.0+20130313144700, 1.0.0-beta+exp.sha.5114f85

### Semantic Versioning (SemVer) Rules:

1. **Declare Public API:**

   - Software using SemVer must declare a clear and precise public API, either in code or documentation. This API represents the interface through which other code interacts with your software.

2. **Version Number Format:**

   - Follows the format X.Y.Z, where X is the major version, Y is the minor version, and Z is the patch version.

3. **No Modification to Released Versions:**

   - Once a version is released, you cannot modify its contents. Any changes require a new version.

4. **Major Version Zero (0.y.z):**

   - Used for initial development; the public API is not considered stable. Expect frequent changes during this phase.

5. **Version 1.0.0:**

   - Marks the stable public API. Subsequent version increments depend on this API.

6. **Incrementing PATCH Version:**

   - Increment for backward-compatible bug fixes. These are changes that correct incorrect behavior but don't introduce new features.

7. **Incrementing MINOR Version:**

   - Increment for new, backward-compatible functionality or improvements within the private code. Also, if any public API functionality is marked as deprecated.

8. **Incrementing MAJOR Version:**
   - Increment for any backward incompatible changes to the public API. This signals that existing code using the old API might break.

### Precedence in Version Comparison:

- **Precedence Calculation:**

  - Versions are compared based on major, minor, patch, and pre-release identifiers. Build metadata is not considered in precedence.

- **Comparison Rules:**

  - Major, minor, and patch versions are compared numerically.
  - Pre-release versions have lower precedence than normal versions.
  - Numeric identifiers have lower precedence than non-numeric identifiers.
  - Larger sets of pre-release fields have higher precedence.

  Example: 1.0.0 < 2.0.0 < 2.1.0 < 2.1.1
