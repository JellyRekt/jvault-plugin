# About this fork

This repository is a downstream distribution of
[VaultUnlocked](https://github.com/TheNewEconomy/VaultUnlocked), not a rewrite and not a competing
standard.

It exists so that **account isolation** can be demonstrated on a real server while the feature is
proposed upstream. Account isolation is an addition to the economy contract: a consumer composes
several economy operations (check a balance, then withdraw) and no other consumer, nor the provider
itself, changes the isolated accounts in between. It is developed in
[JellyRekt/jvault-api](https://github.com/JellyRekt/jvault-api), a fork of
[VaultUnlockedAPI](https://github.com/TheNewEconomy/VaultUnlockedAPI), and proposed upstream in
[TheNewEconomy/VaultUnlockedAPI#36](https://github.com/TheNewEconomy/VaultUnlockedAPI/issues/36).

A build of this repository is VaultUnlocked, shipping that API in place of upstream's. Everything
else behaves as VaultUnlocked does: the plugin keeps the runtime identity existing plugins rely on
(`name: Vault` in `plugin.yml`, the main class `net.milkbowl.vault.Vault`, `load: STARTUP`), and it
keeps upstream's Java packages, `net.milkbowl.vault` and `net.milkbowl.vault2`.

While the proposal is open this is a staging runtime, not a separate product. It has no name,
branding or version line of its own.

## What the fork changes

The downstream commits are deliberately few, so that rebases onto upstream releases stay cheap:

- **It ships the fork's API.** The build depends on `com.jellyrekt.vault:VaultUnlockedAPI` and
  shades it in place of `net.milkbowl.vault:VaultUnlockedAPI`.
- **It does not report as VaultUnlocked.** The update check against VaultUnlocked's Spigot resource
  is off, and so is reporting to VaultUnlocked's bStats and FastStats IDs. A server running this
  build must not be told to replace it with a release that lacks account isolation, and must not
  appear in upstream's metrics.
- **It builds and publishes itself.** Upstream has no workflows here, so the fork adds one.

Upstream's licence (LGPL-3.0-or-later) and copyright notices are unchanged, and no file is touched
for taste.

## Compatibility

| | |
|---|---|
| Upstream VaultUnlocked | 2.21.0 (tag `2.21.0`, commit `ab0b923`) |
| This series | `2.22.0-SNAPSHOT` |
| API shipped | `com.jellyrekt.vault:VaultUnlockedAPI:2.22-SNAPSHOT` |

The version names the upstream release the series targets, not an independent line. The group id
`com.jellyrekt.vault` says who publishes these artifacts; the artifact id stays upstream's, because
the work is intended for upstream.

The project's poms keep upstream's group id so that rebases do not conflict on them. The published
coordinates are applied at publish time.

## Installing a build

A build of this fork **replaces** VaultUnlocked. Install it instead of VaultUnlocked, never
alongside it: both declare the plugin `Vault`, and a server loads one of them.

1. Remove `VaultUnlocked.jar` (or `Vault.jar`) from `plugins/`.
2. Copy this build's jar into `plugins/`.
3. Restart the server.

Existing Vault and VaultUnlocked plugins keep working against it, both the permissions and chat
abstractions and the economy ones, because the runtime identity and the packages are upstream's.

Account isolation is only *available*; it is not provided by this plugin. A server has it when the
economy provider it runs implements it. [JConomy](https://github.com/JConomyMC/jconomy) is the
reference implementation.

### Where a build comes from

There are no releases while the proposal is open. Builds come from the snapshot published on every
push to `master`:

```xml
<repository>
  <id>central-snapshots</id>
  <url>https://central.sonatype.com/repository/maven-snapshots/</url>
</repository>
```

```xml
<dependency>
  <groupId>com.jellyrekt.vault</groupId>
  <artifactId>VaultUnlocked</artifactId>
  <version>2.22.0-SNAPSHOT</version>
</dependency>
```

That artifact is the server jar, for builds that need to install the plugin (an integration test, for
example). A plugin that *develops against* the API depends on
`com.jellyrekt.vault:VaultUnlockedAPI` in `provided` scope instead, and never bundles it.

To build the jar yourself, with JDK 17:

```bash
mvn --update-snapshots package
# VaultUnlocked/target/VaultUnlocked-2.22.0-SNAPSHOT.jar
```

The build still contains upstream's second module, `VaultUnlockedJava8`, as upstream has it. Whether
the fork ships that jar is open
([#4](https://github.com/JellyRekt/jvault-plugin/issues/4)); until it is decided, the jar above is
the one to install.

## If the proposal is accepted

Upstream releases account isolation, and this fork has nothing left to carry: its reason to exist
ends with it. If the proposal is declined, the fork takes a name, branding and a version line of its
own
([#10](https://github.com/JellyRekt/jvault-plugin/issues/10),
[#9](https://github.com/JellyRekt/jvault-plugin/issues/9)). Neither is settled, so nothing in this
repository states one.

## Licence

VaultUnlocked is free software under the GNU Lesser General Public License, version 3 or later, and
so is this fork. Upstream's copyright notices are kept unchanged; see
[`license.txt`](license.txt) and the notices in the source files.
