# Project memory

- Releases are published by `.github/workflows/release.yml` on numeric `v` tags matching `pom.xml`; the build and publishing jobs have separate permissions. Maven Central deployment and signing are no longer configured. Use JDK 25 and `mvn clean verify` to check the release build locally.
