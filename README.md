# android-workflows

Reusable GitHub Actions workflows for building Android apps — one place to keep the CI so every app
doesn't carry its own copy. Written for my own apps, but there's nothing app-specific in here.

## Workflows

| Workflow | Purpose |
| --- | --- |
| [`android-build.yml`](.github/workflows/android-build.yml) | Assemble a debug APK, run lint and unit tests, upload the APK as an artifact. For pushes and pull requests. |
| [`android-release.yml`](.github/workflows/android-release.yml) | Build a **signed** AAB and APK from a keystore in the caller's secrets, upload them, and attach them to a tag's release. For version tags. |

## Using it from an app

Add a thin caller workflow to the app repository:

```yaml
# .github/workflows/ci.yml
name: CI
on:
  push:
    branches: [main]
  pull_request:

jobs:
  build:
    uses: seb5594/android-workflows/.github/workflows/android-build.yml@main
    with:
      checkout-submodules: "true"   # if the app vendors a shared fixtures repo
```

And a release caller for tags:

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    tags: ["*"]

jobs:
  release:
    uses: seb5594/android-workflows/.github/workflows/android-release.yml@main
    secrets:
      keystore-base64: ${{ secrets.KEYSTORE_BASE64 }}
      keystore-password: ${{ secrets.KEYSTORE_PASSWORD }}
      key-alias: ${{ secrets.KEY_ALIAS }}
      key-password: ${{ secrets.KEY_PASSWORD }}
```

The release job expects the app module to read its signing config from these Gradle properties,
which the workflow passes in: `RELEASE_STORE_FILE`, `RELEASE_STORE_PASSWORD`, `RELEASE_KEY_ALIAS`,
`RELEASE_KEY_PASSWORD`.

## Access note

A **private** reusable-workflow repo can only be called by repos that are allowed to reach it:
*Settings → Actions → General → Access → "Accessible from repositories owned by the user"*. Making
this repo **public** removes that step — it holds only generic CI YAML and no secrets (secrets are
always passed in by the caller), so public is the simplest choice.

## License

[MIT](LICENSE) © seb5594.
