---
status: superseded
archived_at: 20261227-144315 (2026-12-27 14:43))
title: Publish FeatureCreep bootstrap and Minecraft bridge builds to GitHub Releases
---

# VibeSolaris Plan
title: Publish FeatureCreep bootstrap and Minecraft bridge builds to GitHub Releases
revision: 4
state: accepted

tasks:
1|0|-|completed|Replace Maven Central publishing for bootstrap and Minecraft 26.1+ with a tag-triggered release build that installs sibling dependencies and runs the matching FPM specs
2|0|1|running|Split each FPM bundle into a vanilla installer and an installer-free modloader JAR while preserving NilLoader and Paper runtime support
3|0|2|planned|Build the supported specs on JDK 25 and verify release assets and tag validation without publishing
