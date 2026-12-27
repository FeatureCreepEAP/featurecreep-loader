# featurecreep-loader

FeatureCreep is a JBoss Modules based mod loader. The current implementation is
`FCLoaderBasicR9`; the legacy Flatloader path has been removed.

The loader currently builds and targets Java 25. The R9 class-loading path
does not require reflective access to JBoss Modules internals. Normal mods can see the game, FeatureCreep API, and other public mods
by default, while nested dependencies are private unless explicitly exported.

Transformer, Java-agent/premain, Mixin metadata, and game-provider integration
are supported. See [MODULE_XML.md](MODULE_XML.md).


## Repository moved to GitHub

Due to the closure of Pagure.io (see https://discussion.fedoraproject.org/t/decommissioning-of-pagure-io-anticipated-by-flock-2026/181997), this project has been moved from Pagure to GitHub:

- Old: https://pagure.io/FeatureCreep/featurecreep-loader/  
- New: https://github.com/FeatureCreepEAP/featurecreep-loader/

## JBoss-only loader model

The legacy Flatloader backend has been removed. FeatureCreep now uses JBoss
Modules with compatibility-first defaults: normal mods see game classes and
other public FeatureCreep mods automatically, while nested JAR dependencies are
private by default. See [MODULE_XML.md](MODULE_XML.md) for the module.xml
properties, Mixin configuration, transformer entry points, dependency
visibility, and GameProvider launch/classloader APIs.

## Branch and release policy

`main` tracks the current Extended Support Release (ESR). Like Firefox, we maintain a stable release line alongside ongoing development. Every eighth major version starting with 4 is an ESR: 4, 12, 20, 28, 36, and so on.

ESR point releases, such as 12.4, backport bug fixes from `nightly`. They generally do not include new features. Test ESR fixes on `main`.

`nightly` is the development branch for new features and fixes. Major versions between ESRs, including 13, are nightly releases. Target new features at `nightly` and identify fixes suitable for backporting to `main`.

See [BRANCHES.md](BRANCHES.md).

## Publishing a GitHub release

Release downloads are available on [GitHub Releases](https://github.com/FeatureCreepEAP/featurecreep-loader/releases), not published to Maven Central by this project. Each release includes the loader JAR, sources JAR, Javadoc JAR, and POM. The loader JAR does not bundle JBoss Modules; the POM declares that dependency.

To release, commit the desired `<version>` in `pom.xml` on the appropriate branch and push a matching `v`-prefixed numeric tag. For example, for version `12.4`:

```sh
git tag -a v12.4 -m "Release 12.4"
git push origin refs/tags/v12.4
```

GitHub Actions checks that the tag matches the POM version, builds and tests with JDK 25, and publishes the artifacts to a GitHub release with generated notes. No Maven Central credentials or GPG keys are required.
