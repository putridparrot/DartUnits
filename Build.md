# Build

dart pub get
dart format --output=none --set-exit-if-changed .
dart analyze
dart test

# Deploy to pub.dev

Change CHANGELOG.md to add version changes
Update version in pubspec.yaml and merge to main

Create a release with the tag v followed by the version, for example v0.2.0. The Publish workflow then publishes it to pub.dev, using the automated publishing settings on pub.dev.
