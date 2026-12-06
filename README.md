name: build
on:
  push:
  workflow_dispatch:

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
        with:
          gradle-version: "8.5"
      - run: gradle build
      - name: Prepare JAR artifact
        shell: bash
        run: |
          mkdir -p artifact
          jar_file=$(find build/libs -maxdepth 1 -type f -name '*.jar' ! -name '*-sources.jar' -print -quit)
          test -n "$jar_file" || { echo "No built JAR found in build/libs"; exit 1; }
          cp "$jar_file" artifact/fogman.jar
      - uses: actions/upload-artifact@v4
        with:
          name: fogman-jar
          path: artifact/fogman.jar
          if-no-files-found: error
