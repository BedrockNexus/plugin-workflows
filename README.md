# Plugin workflow templates

A collection of copyable GitHub Actions build templates for Minecraft Bedrock
server plugins and LeviLamina mods, maintained by BedrockNexus and community
contributors.

| Software or mod loader | Builder | Toolchain | Template |
| --- | --- | --- | --- |
| Axolotl-PM 5 | AxolotlBucketLabs DevTools `4.0.4` | PHP 8.4 | [axolotl.yml](templates/axolotl.yml) |
| Axolotl-PM 5 | Pharynx `0.3.8` | PHP 8.4 | [axolotl-pharynx.yml](templates/axolotl-pharynx.yml) |
| Altay 5 | Pharynx `0.3.8` | PHP 8.1 | [altay.yml](templates/altay.yml) |
| Falcon | CMake, [Falcon PluginAPI](https://github.com/Falcon-MC/PluginAPI) | The runner's GCC | [falcon.yml](templates/falcon.yml) |
| LeviLamina | xmake with levibuildscript | clang-cl (LLVM 22) | [levilamina.yml](templates/levilamina.yml) |

## Use a template

1. Choose the template for your server software or mod loader.
2. Replace `{{package_name}}` with your plugin's file basename, such as `MyPlugin`.
3. Copy the file into your plugin repository at
   `.github/workflows/bedrocknexus-publish.yml`.
4. Push and download `plugin-package` from the completed build's Artifacts section.

Each template contains the complete workflow. Builds run in the plugin's own
repository. This repository is the official template list used by Hub.

[templates/index.json](templates/index.json) maps stable template keys to server
software slugs, display names and YAML paths. Hub refreshes this list and its
templates from one Git commit every 15 minutes; administrators can also use
**Refresh catalog**. Template content is maintained here through pull requests.
Convex retains a read-only cache for reactive queries and the last good catalog
if GitHub is unavailable.

Keep `{{package_name}}` intact in this repository: the app replaces it when
installing the selected template. Each installation records its source commit
and path. Updating this list changes future installs and explicit updates;
workflows already installed in plugin repositories keep their recorded version.
Installing or editing a file manually does not automatically make it eligible
for Hub's managed build-selection gate.

## Build and artifact conventions

- Plugin templates expect `plugin.yml` and `src/` at the repository root.
- Upload one artifact named `plugin-package`, containing only the plugin file
  (for mods, one ZIP per target). Keep metadata, logs and additional files in
  separate artifacts.
- Use read-only repository permissions, hosted runners and pinned build tools.
- Builds produce artifacts; BedrockNexus handles moderation and approved release
  publication separately.

The Axolotl template gets libraries from Composer. Declare them in
`composer.json` and commit `composer.lock`, which pins the versions a build
bundles. Plugins without runtime libraries build without a lockfile. Each library
must be a supported Composer virion; see the upstream
[dependency guide](https://github.com/AxolotlBucketLabs/DevTools/blob/cd05e444a26b3c63720b443961b3646e22307f56/docs/dependencies.md).

The template no longer reads libraries from a committed `virions/` folder. Before
updating an installed workflow, move those libraries to Composer. If `.poggit.yml`
lists them too, set `import-poggit-libraries: false` in `devtools.yml`.

This Axolotl template does not establish PMMP compatibility.

The Falcon template builds a native C++ plugin. It expects `plugin.json` and a
`CMakeLists.txt` at the repository root. The CMake project gets the API through
`FetchContent` and declares the library with `falcon_add_plugin(<main> ...)`,
as in the [PluginAPI README](https://github.com/Falcon-MC/PluginAPI#readme).
Falcon loads a plugin from a folder holding `plugin.json` next to the library,
so the artifact is one file, `{{package_name}}.zip`, which contains the folder
`{{package_name}}/` with `plugin.json`, `lib<main>.so` and `resource_pack/` if
the repository has one. Unzip it into the server's `plugins/` directory. The
library is built on `ubuntu-latest` and runs on Linux x86-64 servers only.

The Axolotl (Pharynx) template is an alternative to the DevTools template for
plugins that build with [Pharynx](https://github.com/SOF3/pharynx). Libraries
come from Composer only: commit `composer.lock` and declare `src/` in
`autoload`; `.poggit.yml` and `virions/` are not read. The template stubs every
package that an installed package replaces (such as `pocketmine/pocketmine-mp`,
which Axolotl-PM replaces), since Pharynx looks for their `composer.json`, and
gzips the phar's files because Pharynx stores them uncompressed.

The Altay template installs PHP from Altay's own binaries and builds with
Pharynx. Libraries come from Composer: commit `composer.lock` with
`composer.json`, and declare the plugin's `src/` in its `autoload` section, since
Pharynx takes source paths from Composer when a `composer.json` is present.
Composer virions are shaded into the plugin namespace. Plugins without a
`composer.json` build from `src/` directly. `src-namespace-prefix` in
`plugin.yml` is not supported.

### LeviLamina mods

The LeviLamina template expects the layout of
[levilamina-mod-template](https://github.com/LiteLDev/levilamina-mod-template):
`xmake.lua` with the `@levibuildscript/modpacker` rule and `manifest.json` at
the repository root. It builds each target listed in `MOD_TARGETS` (`client`
for the game, `server` for Bedrock Dedicated Server; both by default) and
uploads `plugin-package` with one ZIP per target, named
`<package_name>-client.zip` and `<package_name>-server.zip`. Each ZIP holds the
mod's DLL, its PDB and the filled-in `manifest.json` at its root.

modpacker takes the mod version from the latest `vX.Y.Z` tag, so the template
checks out the full history. Pin the LeviLamina version in `xmake.lua`
(`add_requires("levilamina x.y.z", ...)`) so builds don't move to a new game
version on their own.

The template does not include or download LeviLamina for players. BedrockNexus
mods are not official LeviMC products.

The Axolotl and LeviLamina templates passed workflow linting and Hub's template
validator. Hosted builds and actual game and server behavior still need
verification.

## Contribute

Submit a pull request to improve a template or add support for another server
software or mod loader. See [CONTRIBUTING.md](CONTRIBUTING.md).

MIT licensed. Referenced tools retain their own licenses.
