# brotes-y-plagas-app
name: Generar APK

on:
  push:
  workflow_dispatch:

jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - uses: android-actions/setup-android@v3

      - name: Compilar el APK
        working-directory: android
        run: |
          chmod +x gradlew
          ./gradlew assembleDebug --no-daemon --stacktrace

      - name: Guardar el APK para descargarlo
        uses: actions/upload-artifact@v4
        with:
          name: BrotesYPlagas-apk
          path: android/app/build/outputs/apk/debug/app-debug.apk
          if-no-files-found: error
