# v2.9.1 (Thu Dec 17 2026)

#### 🐛 Bug Fix

- update pnpm min release [#123](https://github.com/player-ui/rules_player/pull/123) ([@spentacular](https://github.com/spentacular))

#### Authors: 1

- Spencer Hamm ([@spentacular](https://github.com/spentacular))

---

# v2.9.0 (Fri Sep 25 2026)

#### 🚀 Enhancement

- Add xlr_bundle rule [#122](https://github.com/player-ui/rules_player/pull/122) ([@cehan-Chloe](https://github.com/cehan-Chloe))

#### Authors: 1

- Chloe ([@cehan-Chloe](https://github.com/cehan-Chloe))

---

# v2.8.0 (Tue Sep 15 2026)

#### 🚀 Enhancement

- Add mobile package name to js_xlr_pipeline [#121](https://github.com/player-ui/rules_player/pull/121) ([@cehan-Chloe](https://github.com/cehan-Chloe))

#### Authors: 1

- Chloe ([@cehan-Chloe](https://github.com/cehan-Chloe))

---

# v2.7.0 (Wed Sep 09 2026)

#### 🚀 Enhancement

- Pass the package name and stamped version to xlr compile [#120](https://github.com/player-ui/rules_player/pull/120) ([@cehan-Chloe](https://github.com/cehan-Chloe))

#### Authors: 1

- Chloe ([@cehan-Chloe](https://github.com/cehan-Chloe))

---

# v2.6.7 (Mon Jul 27 2026)

### Release Notes

#### Fix kt_android emitting an empty ABI .api dump (#112) ([#115](https://github.com/player-ui/rules_player/pull/115))

Fix `kt_android` emitting an empty `.api` ABI dump. `kt_android` libraries that track binary compatibility (`api_file`) now dump the compiled public surface instead of an empty file; generated `-abi-dump` / `-abi-check` / `-abi-update` target names and the `api/{name}.api` path are unchanged, so no consumer action is required.

---

#### 🐛 Bug Fix

- Fix kt_android emitting an empty ABI .api dump (#112) [#115](https://github.com/player-ui/rules_player/pull/115) ([@sugarmanz](https://github.com/sugarmanz))

#### Authors: 1

- Jeremiah Zucker ([@sugarmanz](https://github.com/sugarmanz))

---

# v2.6.6 (Mon Jul 20 2026)

#### 🐛 Bug Fix

- When making the ios release, strip the branch down before unzip [#118](https://github.com/player-ui/rules_player/pull/118) ([@KVSRoyal](https://github.com/KVSRoyal))

#### Authors: 1

- Koriann South ([@KVSRoyal](https://github.com/KVSRoyal))

---

# v2.6.5 (Mon Jul 20 2026)

#### 🐛 Bug Fix

- Use prebuilt native.js [#119](https://github.com/player-ui/rules_player/pull/119) ([@brocollie08](https://github.com/brocollie08))

#### Authors: 1

- [@brocollie08](https://github.com/brocollie08)

---

# v2.6.4 (Fri Jul 10 2026)

### Release Notes

#### Enable HBC Compilation by Default ([#117](https://github.com/player-ui/rules_player/pull/117))

Enable Hermes Byte Code compilation in `js_pipeline` by default. Disable with `skip_hbc` flag.

---

#### 🐛 Bug Fix

- Enable HBC Compilation by Default [#117](https://github.com/player-ui/rules_player/pull/117) ([@KetanReddy](https://github.com/KetanReddy))

#### Authors: 1

- Ketan Reddy ([@KetanReddy](https://github.com/KetanReddy))

---

# v2.6.3 (Thu Jul 09 2026)

#### 🐛 Bug Fix

- js_pipeline automatically precompile hbc [#116](https://github.com/player-ui/rules_player/pull/116) ([@brocollie08](https://github.com/brocollie08))

#### Authors: 1

- [@brocollie08](https://github.com/brocollie08)

---

# v2.6.2 (Thu Jul 02 2026)

#### 🐛 Bug Fix

- `ios_publish` and `spm_publish` with release notes [#114](https://github.com/player-ui/rules_player/pull/114) ([@KVSRoyal](https://github.com/KVSRoyal))

#### Authors: 1

- Koriann South ([@KVSRoyal](https://github.com/KVSRoyal))

---

# v2.6.1 (Tue Jun 23 2026)

#### 🐛 Bug Fix

- For Bazel 9: fix string literal xlr_output_dir [#113](https://github.com/player-ui/rules_player/pull/113) ([@KVSRoyal](https://github.com/KVSRoyal))

#### Authors: 1

- Koriann South ([@KVSRoyal](https://github.com/KVSRoyal))

---

# v2.6.0 (Tue Jun 23 2026)

#### 🚀 Enhancement

- Migrate to Bazel 9.1.1 [#111](https://github.com/player-ui/rules_player/pull/111) ([@KVSRoyal](https://github.com/KVSRoyal))

#### Authors: 1

- Koriann South ([@KVSRoyal](https://github.com/KVSRoyal))

---

# v2.5.0 (Wed Jun 03 2026)

#### 🚀 Enhancement

- Add `features` and `minimum_os_version` parameter to `ios_pipeline` [#110](https://github.com/player-ui/rules_player/pull/110) ([@KVSRoyal](https://github.com/KVSRoyal))

#### Authors: 1

- Koriann South ([@KVSRoyal](https://github.com/KVSRoyal))

---

# v2.4.0 (Tue Jun 02 2026)

### Release Notes

#### Add Support for Passing `env` Params to Vitest Benchmark Rule ([#109](https://github.com/player-ui/rules_player/pull/109))

Add support for passing `env` params to vitest benchmark rule to allow env substitution for benchmark runs.

#### Kotlin ABI compatibility checking ([#108](https://github.com/player-ui/rules_player/pull/108))

## Kotlin ABI compatibility checking

New first-class support for tracking the public ABI of Kotlin libraries, mirroring JetBrains' [Binary Compatibility Validator](https://kotlinlang.org/docs/gradle-binary-compatibility-validation.html) Gradle plugin.

Enabled by default on `kt_jvm` and `kt_android`. Each library gains three sibling targets that maintain a checked-in `api/{name}.api` golden file:

```python
load("@rules_player//kotlin:defs.bzl", "kt_jvm")

kt_jvm(
    name = "my-lib",
    # api_file = "api/custom-name.api"   # override path
    # api_file = None                    # disable
)
```

Generated targets:

- **`:my-lib-abi-dump`** — `bazel build` emits a canonical BCV-format `.api` dump
- **`:my-lib-abi-check`** — `bazel test` diffs the dump against the golden, failing with a unified diff on mismatch
- **`:my-lib-abi-update`** — `bazel run` regenerates the golden file in the source tree

First-time bootstrap is friction-free: if the golden file doesn't exist yet, an empty placeholder is auto-stubbed so the first `abi-check` produces a clean "everything is new" diff instead of a load-time error. Run `:my-lib-abi-update` to materialize the real file.

```
$ bazel test //my-lib:my-lib-abi-check
FAILED — public ABI changed
--- api/my-lib.api
+++ my-lib-abi-dump.api
@@ -2,3 +2,4 @@
 public final class com/example/Foo {
   public fun <init> ()V
+  public fun newApi (Ljava/lang/String;)V
 }

Run: bazel run //my-lib:my-lib-abi-update
```

Advanced filtering matches BCV's Gradle plugin — opt declarations in/out via package, class, or annotation:

```python
kt_jvm(
    name = "my-lib",
    abi_public_packages = ["com.example.api"],
    abi_public_markers = ["com/example/PublicApi"],
    abi_non_public_packages = ["com.example.internal"],
    abi_non_public_markers = ["kotlin/RequiresOptIn"],
)
```

## Workspace-level batch runners

Two new macros enumerate every matching target in the workspace at `bazel run` time and invoke each in turn — no `deps` list to maintain:

```python
load("@rules_player//kotlin:defs.bzl", "abi_update_all", "lint_fix_all")

abi_update_all(name = "abi-update-all")
lint_fix_all(name = "lint-fix-all")
```

```
$ bazel run :abi-update-all
==> run //libs/auth:auth-abi-update
==> run //libs/parser:parser-abi-update
...

$ bazel run :lint-fix-all
==> run //libs/auth:auth-lint-fix
==> run //libs/parser:parser-lint-fix
...
```

Discovery is automatic: any newly-introduced `abi_update` or `ktlint_fix` target is picked up on the next run.

---

#### 🚀 Enhancement

- Add Support for Passing `env` Params to Vitest Benchmark Rule [#109](https://github.com/player-ui/rules_player/pull/109) ([@KetanReddy](https://github.com/KetanReddy))
- Kotlin ABI compatibility checking [#108](https://github.com/player-ui/rules_player/pull/108) ([@sugarmanz](https://github.com/sugarmanz))

#### Authors: 2

- Jeremiah Zucker ([@sugarmanz](https://github.com/sugarmanz))
- Ketan Reddy ([@KetanReddy](https://github.com/KetanReddy))

---

# v2.3.3 (Wed Apr 29 2026)

#### 🐛 Bug Fix

- Fix DSL Package Being Hardcoded [#107](https://github.com/player-ui/rules_player/pull/107) ([@KetanReddy](https://github.com/KetanReddy))

#### Authors: 1

- Ketan Reddy ([@KetanReddy](https://github.com/KetanReddy))

---

# v2.3.2 (Tue Apr 28 2026)

### Release Notes

#### Make CLI Package Configurable ([#106](https://github.com/player-ui/rules_player/pull/106))

Make Player CLI package configurable. Default for now is `@player-tools/cli` but will switch to `@player-cli/cli` for next major.

---

#### 🐛 Bug Fix

- Make CLI Package Configurable [#106](https://github.com/player-ui/rules_player/pull/106) ([@KetanReddy](https://github.com/KetanReddy))

#### Authors: 1

- Ketan Reddy ([@KetanReddy](https://github.com/KetanReddy))

---

# v2.3.1 (Thu Mar 05 2026)

### Release Notes

#### Add support for README.md files in JS Macros ([#104](https://github.com/player-ui/rules_player/pull/104))

Include README.md file if present for `js_pipeline` and `oclif_pipeline` macros

---

#### 🐛 Bug Fix

- Add support for README.md files in JS Macros [#104](https://github.com/player-ui/rules_player/pull/104) ([@KetanReddy](https://github.com/KetanReddy))

#### Authors: 1

- Ketan Reddy ([@KetanReddy](https://github.com/KetanReddy))

---

# v2.3.0 (Wed Jan 21 2026)

### Release Notes

#### Feature: Python Rules ([#92](https://github.com/player-ui/rules_player/pull/92))

Add `py_pipeline` macro to offer a simple, slightly opinionated, pipeline for building/testing Python libraries.

---

#### 🚀 Enhancement

- Feature: Python Rules [#92](https://github.com/player-ui/rules_player/pull/92) ([@KetanReddy](https://github.com/KetanReddy))

#### Authors: 1

- Ketan Reddy ([@KetanReddy](https://github.com/KetanReddy))

---

# v2.2.3 (Mon Jan 12 2026)

#### 🐛 Bug Fix

- Update rules_swift/apple; xcode26 compatible [#102](https://github.com/player-ui/rules_player/pull/102) ([@KVSRoyal](https://github.com/KVSRoyal))

#### Authors: 1

- Koriann South ([@KVSRoyal](https://github.com/KVSRoyal))

---

# v2.2.2 (Thu Dec 18 2025)

#### 🐛 Bug Fix

- Pass AndroidManifest into kt_android_local_test [#101](https://github.com/player-ui/rules_player/pull/101) ([@brocollie08](https://github.com/brocollie08))

#### Authors: 1

- [@brocollie08](https://github.com/brocollie08)

---

# v2.2.1 (Fri Nov 21 2025)

#### 🐛 Bug Fix

- add  --config=release to staged-maven-deploy.sh [#100](https://github.com/player-ui/rules_player/pull/100) ([@sugarmanz](https://github.com/sugarmanz))

#### Authors: 1

- Jeremiah Zucker ([@sugarmanz](https://github.com/sugarmanz))

---

# v2.2.0 (Mon Oct 27 2025)

#### 🚀 Enhancement

- feat: add Support for Custom tsconfig in js_pipeline [#99](https://github.com/player-ui/rules_player/pull/99) ([@rafbcampos](https://github.com/rafbcampos))

#### Authors: 1

- Rafael Campos ([@rafbcampos](https://github.com/rafbcampos))

---

# v2.1.1 (Thu Sep 11 2025)

### Release Notes

#### Add Android resources when publishing `kt_android` artifacts ([#90](https://github.com/player-ui/rules_player/pull/90))

Propagate Android resources to published `kt_android` artifacts

---

#### 🐛 Bug Fix

- Add Android resources when publishing `kt_android` artifacts [#90](https://github.com/player-ui/rules_player/pull/90) ([@sugarmanz](https://github.com/sugarmanz))

#### Authors: 1

- Jeremiah Zucker ([@sugarmanz](https://github.com/sugarmanz))

---

# v2.1.0 (Mon Sep 08 2025)

#### 🚀 Enhancement

- Add assemble_ios_release; deprecate assemble_pod [#89](https://github.com/player-ui/rules_player/pull/89) ([@KVSRoyal](https://github.com/KVSRoyal))

#### Authors: 1

- Koriann South ([@KVSRoyal](https://github.com/KVSRoyal))

---

# v2.0.1 (Fri Aug 22 2025)

### Release Notes

#### allow `kt_jvm` configuration to be overridden for `kt_player_plugin_wrapper` ([#85](https://github.com/player-ui/rules_player/pull/85))

`kt_player_plugin_wrapper` now accepts arbitrary parameters (via `kwargs`) that are passed into `kt_jvm` for granular configuration control — see [`kt_jvm` documentation](https://github.com/player-ui/rules_player/blob/main/docs/kotlin.md#kt_jvm) for information on what parameters are accepted.

```python
kt_player_plugin_wrapper(
    # main params (required)
    name = "example-plugin",
    package = "com.intuit.playerui.plugins.example",
    plugin_name = "ExamplePlugin",
    plugin_source = "plugins/example/core/dist/ExamplePlugin.native.js",
    resources = ["//plugins/example/core:core_native_bundle"],
    
    # override dependencies (optional)
    main_exports = ["//jvm/core"],
    main_deps = ["//jvm/core"],
    test_deps = ["//jvm/testutils"],
    
    # enable publishing (optional)
    group = GROUP,
    version = VERSION,
    pom_template = "//jvm:pom.tpl",
    
    # provide compiler opts (optional)
    main_opts = "//jvm:main_options",
    test_opts = "//jvm:test_options",
)
```

---

#### 🐛 Bug Fix

- allow `kt_jvm` configuration to be overridden for `kt_player_plugin_wrapper` [#85](https://github.com/player-ui/rules_player/pull/85) ([@sugarmanz](https://github.com/sugarmanz))

#### Authors: 1

- Jeremiah Zucker ([@sugarmanz](https://github.com/sugarmanz))

---

# v2.0.0 (Thu Jul 31 2025)

#### 💥 Breaking Change

- Bazel 8 Support [#83](https://github.com/player-ui/rules_player/pull/83) ([@KetanReddy](https://github.com/KetanReddy) [@sugarmanz](https://github.com/sugarmanz) [@KVSRoyal](https://github.com/KVSRoyal))

#### Authors: 3

- Jeremiah Zucker ([@sugarmanz](https://github.com/sugarmanz))
- Ketan Reddy ([@KetanReddy](https://github.com/KetanReddy))
- Koriann South ([@KVSRoyal](https://github.com/KVSRoyal))

---

# v1.2.1 (Fri Jul 18 2025)

#### 🐛 Bug Fix

- add vitest_bench rule and add it to js_pipeline [#81](https://github.com/player-ui/rules_player/pull/81) ([@tmarmer](https://github.com/tmarmer))

#### Authors: 1

- Thomas Marmer ([@tmarmer](https://github.com/tmarmer))

---

# v1.2.0 (Tue Jun 10 2025)

#### 🚀 Enhancement

- Central Portal Support [#80](https://github.com/player-ui/rules_player/pull/80) ([@sugarmanz](https://github.com/sugarmanz))

#### Authors: 1

- Jeremiah Zucker ([@sugarmanz](https://github.com/sugarmanz))

---

# v1.1.6 (Thu Jan 02 2025)

### Release Notes

#### Collect Source Maps During DSL compilation ([#76](https://github.com/player-ui/rules_player/pull/76))

Collect source maps as outputs from DSL compilation rule

---

#### 🐛 Bug Fix

- Collect Source Maps During DSL compilation [#76](https://github.com/player-ui/rules_player/pull/76) ([@KetanReddy](https://github.com/KetanReddy))

#### 📝 Documentation

- docs: JavaScript linting guide [#74](https://github.com/player-ui/rules_player/pull/74) ([@cehan-Chloe](https://github.com/cehan-Chloe))

#### Authors: 2

- Chloeeeeeee ([@cehan-Chloe](https://github.com/cehan-Chloe))
- Ketan Reddy ([@KetanReddy](https://github.com/KetanReddy))

---

# v1.1.5 (Fri Aug 30 2024)

### Release Notes

#### Update JS Rules to Latest ([#73](https://github.com/player-ui/rules_player/pull/73))

- Update aspect rules for js builds to the latest major
- Update iOS rules to support Bazel 7

---

#### 🐛 Bug Fix

- Create Specific Export for XLR Manifest [#72](https://github.com/player-ui/rules_player/pull/72) ([@KetanReddy](https://github.com/KetanReddy))
- Update JS Rules to Latest [#73](https://github.com/player-ui/rules_player/pull/73) ([@KetanReddy](https://github.com/KetanReddy))

#### Authors: 1

- Ketan Reddy ([@KetanReddy](https://github.com/KetanReddy))

---

# v1.1.4 (Mon Aug 05 2024)

#### 🐛 Bug Fix

- Add XLR entries to generated package.json [#63](https://github.com/player-ui/rules_player/pull/63) ([@adierkens](https://github.com/adierkens))

#### Authors: 1

- Adam Dierkens ([@adierkens](https://github.com/adierkens))

---

# v1.1.3 (Sun Aug 04 2024)

#### 🐛 Bug Fix

- Stamping Fix - Calls the right stamp file [#71](https://github.com/player-ui/rules_player/pull/71) ([@mercillo](https://github.com/mercillo))

#### Authors: 1

- Marlon "Marky" Ercillo ([@mercillo](https://github.com/mercillo))

---

# v1.1.2 (Sat Aug 03 2024)

#### 🐛 Bug Fix

- Fix stamp_tar_files [#70](https://github.com/player-ui/rules_player/pull/70) ([@mercillo](https://github.com/mercillo))

#### Authors: 1

- Marlon "Marky" Ercillo ([@mercillo](https://github.com/mercillo))

---

# v1.1.1 (Fri Aug 02 2024)

#### 🐛 Bug Fix

- Removing generation of js file [#69](https://github.com/player-ui/rules_player/pull/69) ([@mercillo](https://github.com/mercillo))
- Add GH script [#67](https://github.com/player-ui/rules_player/pull/67) ([@mercillo](https://github.com/mercillo))

#### Authors: 1

- Marlon "Marky" Ercillo ([@mercillo](https://github.com/mercillo))

---

# v1.1.0 (Thu Aug 01 2024)

#### 🚀 Enhancement

- Bazel6 - stamping tars, generating gh-page.js, and deploying gh-pages [#62](https://github.com/player-ui/rules_player/pull/62) ([@mercillo](https://github.com/mercillo))

#### 🐛 Bug Fix

- Gitignore update [#65](https://github.com/player-ui/rules_player/pull/65) ([@mercillo](https://github.com/mercillo))
- Gitignore - ghpage.js update [#64](https://github.com/player-ui/rules_player/pull/64) ([@mercillo](https://github.com/mercillo))

#### 🏠 Internal

- Lint & Fix all *.bzl files [#60](https://github.com/player-ui/rules_player/pull/60) ([@adierkens](https://github.com/adierkens))
- Update examples to use rules_bazel_integration_test [#59](https://github.com/player-ui/rules_player/pull/59) ([@adierkens](https://github.com/adierkens))
- Generate docs for all rules [#58](https://github.com/player-ui/rules_player/pull/58) ([@adierkens](https://github.com/adierkens))

#### Authors: 2

- Adam Dierkens ([@adierkens](https://github.com/adierkens))
- Marlon "Marky" Ercillo ([@mercillo](https://github.com/mercillo))

---

# v1.0.1 (Thu Jul 18 2024)

#### 🐛 Bug Fix

- iOS publishing rule updates [#51](https://github.com/player-ui/rules_player/pull/51) ([@hborawski](https://github.com/hborawski))
- Update Generated Release Notes to Conform to Bazel 6 Standard [#57](https://github.com/player-ui/rules_player/pull/57) ([@KetanReddy](https://github.com/KetanReddy))

#### Authors: 2

- Harris Borawski ([@hborawski](https://github.com/hborawski))
- Ketan Reddy ([@KetanReddy](https://github.com/KetanReddy))

---

# v1.0.0 (Thu Jul 11 2024)

### Release Notes

#### Oclif Macro ([#43](https://github.com/player-ui/rules_player/pull/43))

Add macro for building Oclif CLIs and Plugins.

---

#### 💥 Breaking Change

- Bazel 6 Migration [#34](https://github.com/player-ui/rules_player/pull/34) ([@adierkens](https://github.com/adierkens) [@hborawski](https://github.com/hborawski) [@rafbcampos](https://github.com/rafbcampos) [@KetanReddy](https://github.com/KetanReddy) [@sugarmanz](https://github.com/sugarmanz) [@brocollie08](https://github.com/brocollie08) nancy_wu1@intuit.com [@nancywu1](https://github.com/nancywu1))

#### 🐛 Bug Fix

- Update docs [#53](https://github.com/player-ui/rules_player/pull/53) ([@adierkens](https://github.com/adierkens) [@sugarmanz](https://github.com/sugarmanz))
- Bazel 6 JVM [#50](https://github.com/player-ui/rules_player/pull/50) ([@adierkens](https://github.com/adierkens) [@brocollie08](https://github.com/brocollie08) [@sugarmanz](https://github.com/sugarmanz))
- Update config search path to remove bin/ prefix [#44](https://github.com/player-ui/rules_player/pull/44) ([@adierkens](https://github.com/adierkens) [@KetanReddy](https://github.com/KetanReddy))
- Bazel 6 xlr [#45](https://github.com/player-ui/rules_player/pull/45) ([@adierkens](https://github.com/adierkens))
- Oclif Macro [#43](https://github.com/player-ui/rules_player/pull/43) ([@KetanReddy](https://github.com/KetanReddy))
- iOS_pipeline macro seperate out uitests [#49](https://github.com/player-ui/rules_player/pull/49) (nancy_wu1@intuit.com [@nancywu1](https://github.com/nancywu1))
- iOS: Move over common utils.bzl macros to be reused for playerplugins [#48](https://github.com/player-ui/rules_player/pull/48) (nancy_wu1@intuit.com [@nancywu1](https://github.com/nancywu1))
- add generic stamp rule back in to stamp Podspec [#46](https://github.com/player-ui/rules_player/pull/46) ([@hborawski](https://github.com/hborawski))
- Bazel 6 - Support artifact stamping [#40](https://github.com/player-ui/rules_player/pull/40) ([@adierkens](https://github.com/adierkens) [@KetanReddy](https://github.com/KetanReddy))
- set visibility for native bundles [#36](https://github.com/player-ui/rules_player/pull/36) ([@hborawski](https://github.com/hborawski))

#### Authors: 8

- [@brocollie08](https://github.com/brocollie08)
- [@nancywu1](https://github.com/nancywu1)
- Adam Dierkens ([@adierkens](https://github.com/adierkens))
- Harris Borawski ([@hborawski](https://github.com/hborawski))
- Jeremiah Zucker ([@sugarmanz](https://github.com/sugarmanz))
- Ketan Reddy ([@KetanReddy](https://github.com/KetanReddy))
- Rafael Campos ([@rafbcampos](https://github.com/rafbcampos))
- zwu01 (nancy_wu1@intuit.com)

---

# v0.12.0 (Fri Mar 15 2024)

#### 🚀 Enhancement

- Migrate from bazel-distribution to rules_jvm_external for Maven distribution [#39](https://github.com/player-ui/rules_player/pull/39) ([@sugarmanz](https://github.com/sugarmanz))

#### Authors: 1

- Jeremiah Zucker ([@sugarmanz](https://github.com/sugarmanz))

---

# v0.11.1 (Fri Mar 15 2024)

#### 🐛 Bug Fix

- Fix Android SDK and build tools versions [#41](https://github.com/player-ui/rules_player/pull/41) ([@brocollie08](https://github.com/brocollie08))

#### Authors: 1

- [@brocollie08](https://github.com/brocollie08)

---

# v0.11.0 (Wed Dec 13 2023)

### Release Notes

#### `maven_install` for publishing to local Maven repository ([#37](https://github.com/player-ui/rules_player/pull/37))

`maven_install` rule that installs an artifact to the consumers local Maven repository (typically `~/.m2/repository`). The target must provide `MavenDeploymentInfo` (i.e. `assemble_maven` targets).

This is tied into the top-level `kt_jvm` macro and will generate a target if `distribution` is configured.

---

#### 🚀 Enhancement

- `maven_install` for publishing to local Maven repository [#37](https://github.com/player-ui/rules_player/pull/37) ([@sugarmanz](https://github.com/sugarmanz))

#### Authors: 1

- Jeremiah Zucker ([@sugarmanz](https://github.com/sugarmanz))

---

# v0.10.4 (Mon Dec 04 2023)

#### 🐛 Bug Fix

- Kotlin rules v1.7.1 [#35](https://github.com/player-ui/rules_player/pull/35) ([@sugarmanz](https://github.com/sugarmanz))

#### Authors: 1

- Jeremiah Zucker ([@sugarmanz](https://github.com/sugarmanz))

---

# v0.10.3 (Wed Oct 18 2023)

#### 🐛 Bug Fix

- Point to fork of rules_ios [#33](https://github.com/player-ui/rules_player/pull/33) ([@hborawski](https://github.com/hborawski))

#### Authors: 1

- Harris Borawski ([@hborawski](https://github.com/hborawski))

---

# v0.10.2 (Mon Dec 12 2022)

#### 🐛 Bug Fix

- upgrade bazel distribution to branch that includes curl fix [#25](https://github.com/player-ui/rules_player/pull/25) ([@sugarmanz](https://github.com/sugarmanz))

#### Authors: 1

- Jeremiah Zucker ([@sugarmanz](https://github.com/sugarmanz))

---

# v0.10.1 (Wed Dec 07 2022)

### Release Notes

#### Externalize entrypoint for webpack bundle ([#24](https://github.com/player-ui/rules_player/pull/24))

Webpack bundle macro now requires an entrypoint to be supplied.

---

#### 🐛 Bug Fix

- Externalize entrypoint for webpack bundle [#24](https://github.com/player-ui/rules_player/pull/24) ([@KetanReddy](https://github.com/KetanReddy))

#### Authors: 1

- Ketan Reddy ([@KetanReddy](https://github.com/KetanReddy))

---

# v0.10.0 (Wed Oct 26 2022)

#### 🚀 Enhancement

- Add rule for using the Player CLI to compile XLRs [#21](https://github.com/player-ui/rules_player/pull/21) ([@KetanReddy](https://github.com/KetanReddy))

#### Authors: 1

- Ketan Reddy ([@KetanReddy](https://github.com/KetanReddy))

---

# v0.9.0 (Mon Oct 17 2022)

#### 🚀 Enhancement

- [js_pipeline] add rollup image plugin [#22](https://github.com/player-ui/rules_player/pull/22) ([@sugarmanz](https://github.com/sugarmanz))

#### Authors: 1

- Jeremiah Zucker ([@sugarmanz](https://github.com/sugarmanz))

---

# v0.8.0 (Thu Aug 18 2022)

#### 🚀 Enhancement

- update swift rules to work with xcode 13.3+ [#20](https://github.com/player-ui/rules_player/pull/20) ([@hborawski](https://github.com/hborawski))

#### Authors: 1

- Harris Borawski ([@hborawski](https://github.com/hborawski))

---

# v0.7.0 (Mon Aug 08 2022)

#### 🚀 Enhancement

- Update gh_pages and enable tarball stamping [#19](https://github.com/player-ui/rules_player/pull/19) ([@adierkens](https://github.com/adierkens))

#### Authors: 1

- Adam Dierkens ([@adierkens](https://github.com/adierkens))

---

# v0.6.4 (Wed Aug 03 2022)

#### 🐛 Bug Fix

- Don't include v in strip_prefix [#18](https://github.com/player-ui/rules_player/pull/18) ([@adierkens](https://github.com/adierkens))

#### ⚠️ Pushed to `main`

- Add syntax highlight ([@adierkens](https://github.com/adierkens))

#### Authors: 1

- Adam Dierkens ([@adierkens](https://github.com/adierkens))

---

# v0.6.3 (Wed Aug 03 2022)

#### ⚠️ Pushed to `main`

- Update .autorc ([@adierkens](https://github.com/adierkens))

#### Authors: 1

- Adam Dierkens ([@adierkens](https://github.com/adierkens))

---

# v0.6.2 (Wed Aug 03 2022)

#### 🐛 Bug Fix

- Add auto plugin to add usage notes to release [#17](https://github.com/player-ui/rules_player/pull/17) ([@adierkens](https://github.com/adierkens))

#### Authors: 1

- Adam Dierkens ([@adierkens](https://github.com/adierkens))

---

# v0.6.1 (Mon Aug 01 2022)

#### 🐛 Bug Fix

- Fix non-utf8 files from being changed during nextjs stamping [#16](https://github.com/player-ui/rules_player/pull/16) ([@adierkens](https://github.com/adierkens))

#### 📝 Documentation

- Add build badge to README [#15](https://github.com/player-ui/rules_player/pull/15) ([@adierkens](https://github.com/adierkens))

#### Authors: 1

- Adam Dierkens ([@adierkens](https://github.com/adierkens))

---

# v0.6.0 (Mon Aug 01 2022)

#### 🚀 Enhancement

- Add publish and stamping support to VSCE rule [#13](https://github.com/player-ui/rules_player/pull/13) ([@adierkens](https://github.com/adierkens))

#### Authors: 1

- Adam Dierkens ([@adierkens](https://github.com/adierkens))

---

# v0.5.1 (Fri Jul 29 2022)

#### 🐛 Bug Fix

- flip ternary logic for templates [#12](https://github.com/player-ui/rules_player/pull/12) ([@hborawski](https://github.com/hborawski))

#### Authors: 1

- Harris Borawski ([@hborawski](https://github.com/hborawski))

---

# v0.5.0 (Thu Jul 21 2022)

### Release Notes

#### Better support for additional package.json attributes ([#11](https://github.com/player-ui/rules_player/pull/11))

Adds new rules to the `package.json` creation pipeline:

Adds `merge_json` rule to flatten multiple `json` files into one. This can be combined with the `base_package_json` attribute to create more dynamic package attributes. 

Adds a `create_contributors` rule for generating the `contributors` section of a `package.json` from an `.all-contributorsrc`


Example: 
```python
load("@rules_player//javascript/package_json:index.bzl", "merge_json", "create_contributors")

create_contributors(
    name = "pkg_json_contrib",
    all_contributors = "//:.all-contributorsrc",
)

merge_json(
    name = "pkg_json_template",
    srcs = [
        "package-template.json",
        ":pkg_json_contrib",
    ]
)
```

---

#### 🚀 Enhancement

- Better support for additional package.json attributes [#11](https://github.com/player-ui/rules_player/pull/11) ([@adierkens](https://github.com/adierkens))

#### Authors: 1

- Adam Dierkens ([@adierkens](https://github.com/adierkens))

---

# v0.4.1 (Wed Jul 20 2022)

#### ⚠️ Pushed to `main`

- propagate args for closing staging repo ([@sugarmanz](https://github.com/sugarmanz))

#### Authors: 1

- Jeremiah Zucker ([@sugarmanz](https://github.com/sugarmanz))

---

# v0.4.0 (Wed Jul 20 2022)

### Release Notes

#### Scope naming for kt_jvm intermediate targets ([#3](https://github.com/player-ui/rules_player/pull/3))

If the target name is the same as the local package name, the generated targets will omit the names. 

### Regular scope naming strategy:
```python

#### broader maven publishing support ([#9](https://github.com/player-ui/rules_player/pull/9))

- Maven Central compliant POM (`developers` tag)
- Coordinate `deploy_maven` targets under a single staging repository
- Allow for GPG passphrase

---

#### 🚀 Enhancement

- Scope naming for kt_jvm intermediate targets [#3](https://github.com/player-ui/rules_player/pull/3) ([@sugarmanz](https://github.com/sugarmanz))
- broader maven publishing support [#9](https://github.com/player-ui/rules_player/pull/9) ([@sugarmanz](https://github.com/sugarmanz))

#### Authors: 1

- Jeremiah Zucker ([@sugarmanz](https://github.com/sugarmanz))

---

# v0.3.0 (Wed Jul 20 2022)

#### 🚀 Enhancement

- Add stamp substitution support for nextjs docs [#10](https://github.com/player-ui/rules_player/pull/10) ([@adierkens](https://github.com/adierkens))

#### Authors: 1

- Adam Dierkens ([@adierkens](https://github.com/adierkens))

---

# v0.2.1 (Sun Jul 17 2022)

#### 🐛 Bug Fix

- Fix package name resolution for create_package_json [#8](https://github.com/player-ui/rules_player/pull/8) ([@adierkens](https://github.com/adierkens))

#### Authors: 1

- Adam Dierkens ([@adierkens](https://github.com/adierkens))

---

# v0.2.0 (Fri Jul 15 2022)

### Release Notes

#### Add better support for publishing npm packages ([#6](https://github.com/player-ui/rules_player/pull/6))

* Adds support for `registry` in the `js_pipeline`
* Adds `private` flag to omit publishing a package to `npm`
* Fixes version substitutions

---

#### 🚀 Enhancement

- Add better support for publishing npm packages [#6](https://github.com/player-ui/rules_player/pull/6) ([@adierkens](https://github.com/adierkens))

#### Authors: 1

- Adam Dierkens ([@adierkens](https://github.com/adierkens))

---

# v0.1.0 (Wed Jul 13 2022)

### Release Notes

#### Add rule for publishing to org-level github-pages repo ([#5](https://github.com/player-ui/rules_player/pull/5))

Adds a new rule for handling github-pages deployments specific to an organization. 
Releases are organized by major version number, with aliases for the latest release and canary versions.

---

#### 🚀 Enhancement

- Add rule for publishing to org-level github-pages repo [#5](https://github.com/player-ui/rules_player/pull/5) ([@adierkens](https://github.com/adierkens))

#### Authors: 1

- Adam Dierkens ([@adierkens](https://github.com/adierkens))

---

# v0.0.3 (Fri Jun 24 2022)

#### ⚠️ Pushed to `main`

- update kotlin rules sha checksum ([@sugarmanz](https://github.com/sugarmanz))

#### Authors: 1

- Jeremiah Zucker ([@sugarmanz](https://github.com/sugarmanz))

---

# v0.0.2 (Tue Jun 21 2022)

### Release Notes

#### Change rule name to just rules_player ([#1](https://github.com/player-ui/rules_player/pull/1))

Changes documentation and examples to use `@rules_player` as the workspace name

---

#### 🐛 Bug Fix

- Handle duplicate data refs in build + test rules [#2](https://github.com/player-ui/rules_player/pull/2) ([@adierkens](https://github.com/adierkens))
- Change rule name to just rules_player [#1](https://github.com/player-ui/rules_player/pull/1) ([@adierkens](https://github.com/adierkens))

#### Authors: 1

- Adam Dierkens ([@adierkens](https://github.com/adierkens))

---

# v0.0.1 (Thu Jun 09 2022)

#### ⚠️ Pushed to `main`

- Add auto name ([@adierkens](https://github.com/adierkens))
- Update deps ([@adierkens](https://github.com/adierkens))
- Fix circle config ([@adierkens](https://github.com/adierkens))
- fix executor ([@adierkens](https://github.com/adierkens))
- Add circle and auto ([@adierkens](https://github.com/adierkens))
- fix paths ([@adierkens](https://github.com/adierkens))
- Add player rules ([@adierkens](https://github.com/adierkens))

#### Authors: 1

- Adam Dierkens ([@adierkens](https://github.com/adierkens))
