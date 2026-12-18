# Synqt workflows

Reusable GitHub Actions workflows that run the tests of the Synqt SDK repositories. Each SDK repo keeps a short `.github/workflows/test.yml` that says when to run (every branch push) and calls one of these with its folder name, so the steps live in one place.

| Workflow | For | Runs |
|---|---|---|
| `android.yml` | `synqt-android-core`, `synqt-android-ui` | `./gradlew :<module>:testDebugUnitTest` on Linux |
| `ios.yml` | `synqt-ios-core`, `synqt-ios-ui` | `swift build` and `swift test` on macOS |
| `flutter.yml` | `synqt-flutter-core`, `synqt-flutter-ui` | `flutter analyze` and `flutter test` on Linux |
| `javascript.yml` | `synqt-js-core`, `synqt-js-ui` | `npm test` and `npm run lint` on Linux |

A UI package passes `core-repo` and `core-dir`, so its core package is checked out next to it and built from source, as in local development.

## Calling a workflow

```yaml
name: Tests
on:
  push:
    branches: ['**']
    paths-ignore: ['**.md', 'docs/**']
concurrency:
  group: tests-${{ github.ref }}
  cancel-in-progress: true
permissions:
  contents: read
jobs:
  test:
    uses: synqt-pay/synqt-workflows/.github/workflows/android.yml@main
    with:
      dir: android-ui
      module: synqt-sdk-ui
      core-repo: synqt-pay/synqt-android-core
      core-dir: android-core
```

Only public repositories can call these workflows without extra settings, and runs on public repositories use free GitHub-hosted runner minutes.

## Licence

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
