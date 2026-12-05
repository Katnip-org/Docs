---
title: "Packages and libraries"
---

A **library** is a folder of Katnip code that other projects can depend on. It ships as a `.kpkg` file, which you host anywhere over `https://` or keep on disk. There is no central registry: a dependency is named by where its `.kpkg` lives.

```bash
katnip add https://example.com/vector-math-0.1.0.kpkg
```

```katnip
import "vector-math";

sprite Main {
    events.onFlag() { looks.say(Str(vec.scale(2))); }
}
```

## Projects and `katnip.toml`

A folder with a `katnip.toml` is a project. The package commands look for one in the current folder or any folder above it.

```toml
[package]
name = "my-game"
version = "0.1.0"
description = "Catch the falling treats"   # optional
authors = ["Sam"]                         # optional
license = "MIT"                           # optional
license-file = "LICENSE"                  # optional
repository = "https://github.com/..."     # optional

[dependencies]
vector-math = { version = "^0.1.0", source = "https://example.com/vector-math-0.1.0.kpkg" }
```

A package name is lowercase letters, digits and `-`, up to 64 characters, starting with a letter or digit. `version` is SemVer, `MAJOR.MINOR.PATCH`.

`katnip decompile` writes a `katnip.toml` with just a `[package]` section, so a decompiled project is ready for `katnip add`.

## Making a library

A project is a library if, and only if, it has a `[library]` section:

```toml
[package]
name = "vector-math"
version = "0.1.0"

[library]
entry = "src/lib.knip"
namespace = "vec"
```

| Key | Meaning |
| --- | --- |
| `entry` | the `.knip` file `import "vector-math"` loads, inside the library folder |
| `namespace` | what `import "vector-math";` binds, and the prefix on everything it emits |

A library needs `name` and `version`. `namespace` must be a valid Katnip identifier. The entry file follows the usual [module rules](/language/modules/): only `public` names cross, and it can import its own files by relative path.

### Packing

```bash
katnip pack
```

Writes `<name>-<version>.kpkg` in the library folder: a zip of the folder with `katnip.toml` at its root. `libs/`, `katnip.lock`, `.git`, `.DS_Store`, `Thumbs.db`, the folders of path dependencies, and a `.kpkg` of the same name and version are left out. The packed archive is run through the same checks `katnip add` applies, so if it packs, it installs.

Upload the file anywhere that serves it over `https://`, and others can `katnip add` the URL. The file name is only a suggestion; a package's identity comes from its manifest.

## Using a library

### Adding

```bash
katnip add https://example.com/vector-math-0.1.0.kpkg   # a hosted .kpkg
katnip add ./vendor/vector-math-0.1.0.kpkg              # a .kpkg on disk
katnip add --path ../vector-math                        # a library folder, read in place
```

`add` downloads and checks the package, adds it to `[dependencies]` with a caret range on the version it found (`^0.1.0`), resolves its own dependencies, and writes `katnip.lock` and `libs/`. Adding a name that is already a dependency asks before replacing it, and warns on a downgrade; `--yes` skips the question, and is required when there's no terminal to ask in. Your comments and layout in `katnip.toml` are kept.

### Importing

A package import is a bare name, with no `./`:

```katnip
import "vector-math";            # binds vec, the library's namespace
import "vector-math" as v;       # binds v instead
import "vector-math" as *;       # public names unprefixed
import scale, Cat from "vector-math";
```

These are the same forms as [file imports](/language/modules/#importing). Two rules are specific to packages:

* A file may only import a package its own project lists in `[dependencies]`. A library's dependencies aren't yours to import; add them yourself if you need them.
* The project must be installed. A missing lock or library is an error at the import, telling you which command fixes it.

### What a library emits

Every top-level name a library declares carries its prefix in the `.sb3`: variables, lists, procedure names and broadcasts, private and public alike. That's the `namespace` unless your project overrides it. `as` aliases and `as *` change only what *you* type, never what's emitted:

```katnip
import "vector-math" as *;

sprite Main {
    events.onFlag() { shared = scale(1); }   # stage variable 'vec.shared', proc 'vec.scale'
}
```

Your own project's names are never prefixed, so a library's `total` and your `total` coexist as `vec.total` and `total`.

Sprites are the exception: a library sprite keeps its own name, or the one you give it with `import Cat as Kitty from "vector-math";`. A renamed sprite is renamed everywhere, including the library's own `motion.goTo("Cat")`.

### Prefix clashes

Two libraries with the same prefix would write over each other's variables, so `add` refuses. Override one with `prefix`, which only the root project can set:

```toml
[dependencies]
vector-math = { version = "^0.1.0", source = "https://...", prefix = "vm" }
math-utils  = { version = "^0.1.0", source = "https://..." }
```

`prefix` changes what's emitted, not what you import; `import "vector-math";` still binds `vec`.

## Dependency forms

```toml
[dependencies]
# remote: a version range and a .kpkg source
trig = { version = "^0.2.0", source = "https://example.com/trig-0.2.3.kpkg" }

# path: a library folder, read in place and never copied
trig = { path = "../trig" }

# both: the path locally, the source once packed
trig = { version = "^0.2.0", source = "https://example.com/trig-0.2.3.kpkg", path = "../trig" }
```

A `source` is an `https://` URL or a file path. A relative source inside a downloaded package resolves against that package's URL. Plain `http://` and other schemes are refused.

Version ranges:

| Range | Accepts |
| --- | --- |
| `^1.2.3` | `>=1.2.3 <2.0.0`; before 1.0, only the leftmost non-zero part is fixed (`^0.2.3` is `<0.3.0`) |
| `~1.2.3` | `>=1.2.3 <1.3.0` |
| `>=1.2.3` | anything from 1.2.3 up |
| `1.2.3` or `=1.2.3` | exactly that version |

A prerelease such as `1.3.0-beta.1` only matches a range whose base is the same release.

### Path dependencies

Use a path while you're working on a library and the project that uses it together. Edits show up on the next build with no reinstall. A path dependency always wins its name: if another library pulls in a remote copy of the same package, the path version replaces it, as long as it still fits that library's range.

A path means nothing on someone else's machine, so `katnip pack` swaps each path dependency for its `version` and `source`, and refuses one that has no `source`. A downloaded package that declares a path-only dependency is an error.

## Resolution

Dependencies are resolved breadth-first into one flat set: **one version per package name**, with no backtracking. If two libraries need ranges of one package that no single version satisfies, the command fails, names both requirers, and changes nothing:

```
error[version-conflict]: 'physics' needs 'trig ^0.2.0', but 'trig 0.3.1' is installed (required by 'vector-math')
```

Every command works out the complete new state first and only then writes `katnip.toml`, `katnip.lock` and `libs/`, so a failure leaves your project as it was.

## `katnip.lock` and `libs/`

`katnip.lock` is generated: the exact version, source and content hash of every installed library, and who required it. Commit it, so everyone builds against the same code. Only the root project's lock is read; a library's own lock is ignored.

`libs/` holds the unpacked remote libraries and is owned by the tool. It's rebuilt from the lock, so `add` puts `libs/` in your `.gitignore` if the project uses Git. Path dependencies are never copied into it.

## Building

Before compiling, `katnip build` checks that:

* the lock matches `katnip.toml`: every dependency is locked from the source it declares, at a version inside its range, and nothing removed is still locked
* every remote library in `libs/` is present and its hash still matches the lock

A library edited inside `libs/` fails the hash check. To change a library, switch it to a `path` dependency instead. The hash ignores line endings in text files, so a Git checkout on Windows doesn't trip it.

A file outside any project has no packages to check and builds as before.

## Commands

| Command | Does |
| --- | --- |
| `katnip add <source>` | add a `.kpkg` from a URL or file |
| `katnip add --path <dir>` | add a library folder, read in place |
| `katnip install` | rebuild `libs/` exactly from `katnip.lock`; for a fresh clone |
| `katnip update [name]` | re-fetch sources and re-resolve within the declared ranges |
| `katnip remove <name>` | drop a dependency and whatever only it needed |
| `katnip pack` | build `<name>-<version>.kpkg` from the current library |

`install` never re-resolves. If a source no longer serves what the lock recorded, it stops with `hash-mismatch` and tells you to run `katnip update <name>` to accept the new contents. `update` with a name re-fetches only that library and reuses the rest from `libs/`. `remove` works from `libs/` alone and needs no network.

`add`, `install`, `update` and `pack` take limits on what they'll unpack:

| Flag | Default |
| --- | --- |
| `--max-size` | 20 MB compressed |
| `--max-unpacked-size` | 100 MB unpacked |
| `--max-files` | 2000 files |

## Archive safety

Every `.kpkg` is checked in memory before anything is written. An archive is rejected if it has an entry that escapes its folder, a symlink, two names that differ only by case, a suspicious compression ratio, goes over a limit above, or lacks a root `katnip.toml` with a `[library]` section whose `entry` exists.

## Errors

Package errors print as `error[code]: message`. The codes are stable:

| Code | Means |
| --- | --- |
| `invalid-manifest`, `invalid-name`, `missing-manifest` | a bad or missing `katnip.toml` |
| `invalid-lock`, `missing-lock`, `stale-lock` | the lock is unreadable, absent or out of date |
| `bad-archive`, `path-escape`, `link-entry`, `too-large`, `too-many-files`, `suspicious-ratio`, `case-collision` | a `.kpkg` failed a safety check |
| `name-mismatch` | a dependency's key isn't the package's own name |
| `version-mismatch`, `version-conflict` | no version fits the ranges asked for |
| `prefix-conflict` | two libraries emit under one prefix |
| `fetch-failed`, `no-source` | a source couldn't be downloaded, or a path dependency has none |
| `not-a-dependency`, `undeclared-dependency` | the name isn't in `[dependencies]` |
| `not-a-project` | no `katnip.toml` here or above |
| `missing-lib`, `hash-mismatch` | `libs/` is missing a library, or one was changed |
