# Ghidra_NodeJS

<p>
  <a href="https://github.com/drylikov/Ghidra_NodeJS/actions/workflows/ci.yml">
    <img src="https://github.com/drylikov/Ghidra_NodeJS/actions/workflows/ci.yml/badge.svg?branch=drylikov" alt="CI" />
  </a>
  <img src="https://img.shields.io/badge/Ghidra-Extension-red" alt="Ghidra Extension" />
  <img src="https://img.shields.io/badge/Java-98.3%25-ED8B00?logo=openjdk&logoColor=white" alt="Java" />
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" />
  </a>
</p>

GHIDRA plugin to parse, disassemble, and decompile Node.js Bytenode (`.jsc`) binaries.

## Build Instructions

### Option 1: Eclipse (GhidraDev)

1. Clone the repository.
2. Import the repository into Eclipse with the **GhidraDev** plugin installed.
3. Link Ghidra to your Ghidra installation (from the project's context menu).
4. Export and build the plugin using the project's context menu. Eclipse generates a `.zip` archive containing the extension.
5. In Ghidra: **File → Install Extensions… →** click the green **+** button, select the generated `.zip` archive, click **OK**, and restart Ghidra.
6. Drag and drop `.jsc` files into Ghidra.

### Option 2: Gradle CLI

Pass the path to your Ghidra installation via `GHIDRA_INSTALL_DIR` (see `application.gradle.version` in `<GHIDRA_INSTALL_DIR>/Ghidra/application.properties` for the compatible Gradle version):

```bash
export GHIDRA_INSTALL_DIR=/path/to/ghidra
gradle
```

Or as a project property:

```bash
gradle -PGHIDRA_INSTALL_DIR=/path/to/ghidra
```

## Roadmap

See [`TODO.md`](./TODO.md) for planned improvements:

- Function arguments order
- Types
- Imports
- Semantics for pcodeop stub instructions

## License

[MIT](./LICENSE) © [Denis Rylikov](https://github.com/drylikov)
