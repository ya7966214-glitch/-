
name: Build APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
      - name: Unzip project
        run: |
          ls -la
          unzip -o "AXP_Android"*.zip -d project
          find project -maxdepth 3 | head -50
      - name: Build
        run: |
          ROOT=$(dirname "$(find project -name 'settings.gradle*' | head -1)")
          echo "Project root: $ROOT"
          cd "$ROOT"
          gradle assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: app-debug
          path: project/**/outputs/apk/debug/*.apk
