# box-build

GitHub Action to build iOS and macOS apps on XenoBox macOS runners.

New workflows do not need this action. Run your build steps directly on a XenoBox Mac, at $0.03/min billed by the second:

```yaml
jobs:
  build:
    runs-on: xenobox-macos-latest
    steps:
      - uses: actions/checkout@v4
      - run: xcodebuild -version
```

Replace the last step with your own build and test commands. Setup: [https://docs.xenobox.dev/start](https://docs.xenobox.dev/start)

`@v1` stays available for workflows that already use it.
