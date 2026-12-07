# Heimdall Test Compass App

A synchronizable partial fork of **Compass**, the sample used in Flutter's [official architecture case study](https://docs.flutter.dev/app-architecture/case-study).

This repository provides a reference application for developing and validating an architecture rules plugin for [Heimdall Test](https://github.com/Willian199/heimdall_test). The plugin has not been implemented here yet.

It contains only `compass_app/` from [`flutter/samples`](https://github.com/flutter/samples/tree/main/compass_app), including that directory's history, plus the legal notices and configuration needed to run it independently. Other samples are excluded. This is an independent derived repository, without a native GitHub fork relationship.

## Structure

- `app/`: Flutter application, unit tests, widget tests, and integration tests.
- `server/`: Dart demonstration server for the staging environment.
- `docs/`: sample screenshots and provenance recorded in [UPSTREAM.md](docs/UPSTREAM.md).

The application's structure and architecture code have been preserved. The Flutter package is still named `compass_app`.

## Updating through GitHub

1. Open [Actions → Sync Compass upstream](https://github.com/Willian199/heimdall_test_compass_app/actions/workflows/sync-upstream.yml).
2. Click **Run workflow** on the `main` branch.
3. If `flutter/samples/compass_app` has new commits, review and merge the pull request created by the workflow.

No local extraction or configuration is required. The workflow preserves Compass history, merges upstream changes with this project's adaptations, refreshes the lockfile, and runs analysis and tests. If the repository is already up to date, it does not open a pull request.

Code conflicts appear in the pull request for normal resolution through GitHub. The workflow never modifies `main` directly. The `sync/compass-upstream` branch is managed by the workflow; use other branches for your own changes.

Use **Create a merge commit** when merging updates. Squash and rebase merging are disabled in this repository to preserve the ancestry needed for subsequent synchronizations.

GitHub does not support native forks of subdirectories: its **Sync fork** button would require including the entire monorepo. This partial fork uses the workflow above to keep only Compass synchronizable through GitHub.

## Setup

Use Flutter with a Dart SDK compatible with `^3.14.0-0`, such as Flutter 3.50.2 / Dart 3.14.2.

From the repository root:

```sh
flutter pub get
```

The Dart workspace contains only `app` and `server`; dependencies for both packages are resolved together.

## Running with local data

```sh
cd app
flutter run --target lib/main_development.dart
```

This environment uses the JSON files in `app/assets/` and does not require the server.

## Running with the server

In one terminal:

```sh
cd server
dart run bin/compass_server.dart
```

In another terminal, starting from the repository root:

```sh
cd app
flutter run --target lib/main_staging.dart
```

The server uses port 8080 by default. The client connects to `localhost`; emulators or physical devices may require a different host in `app/lib/data/services/api/api_client.dart` and `auth_api_client.dart`.

## Validation

Starting from the repository root:

```sh
cd app
flutter analyze
flutter test
cd ../server
dart analyze
dart test
```

Integration tests require a compatible device. Run each suite separately from `app/`:

```sh
flutter test integration_test/app_local_data_test.dart
flutter test integration_test/app_server_data_test.dart
```

The remote suite starts the server automatically and requires the sibling `server/` directory. The original sample advises against running both suites together; see [flutter/flutter#101031](https://github.com/flutter/flutter/issues/101031).

## Origin and license

Original code: the Flutter team and contributors to [`flutter/samples`](https://github.com/flutter/samples). Compass was originally [created by the Firebase GenKit team](https://developers.googleblog.com/en/how-firebase-genkit-helped-add-ai-to-our-compass-app/).

The [LICENSE](LICENSE), [AUTHORS](AUTHORS), and [PATENTS](PATENTS) files, along with the original file headers, have been preserved. This project is not an official Flutter or Google product.
