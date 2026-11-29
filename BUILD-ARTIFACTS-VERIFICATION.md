# Build Artifacts and Verification Notes

## Archive inventory

| Archive | ZIP entries | Notable file counts |
|---|---:|---|
| `CDR.zip` | 306 | 20 `.cs`, 5 `.csproj`, 1 `.sln`, 18 `.exe`, 42 `.pdb` |
| `WS(1).zip` | 367 | 64 `.cs`, 6 `.csproj`, 1 `.sln`, 64 `.pdb`, 68 `.dll` |

Counts include repeated build outputs, copied dependencies and files under `bin`/`obj`; they are not counts of unique modules authored by the developer.

## Project configuration

The supplied `.csproj` files for `CDR.Analyzer` and `WS.CDR` target `.NET Framework 4.8`. The Visual Studio solution lists five executable application projects and supporting libraries, including `WS.CDR` and `WS.CDR.App`.

## PDB/build-output presence

The application archive contains Debug and Release output folders with executables and matching-named PDB files for the application projects. The source archive contains Debug and Release PDBs for `WS.CDR`, `WS.CDR.App` and shared libraries. This is consistent with a project containing debug-symbol build outputs.

The archive review did not perform a full portable-PDB/CodeView identity validation or reproducible build comparison. Therefore, this report does not claim that every PDB is conclusively paired with a particular executable or that the binaries were built from the exact source snapshot in the source archive.

## Representative SHA-256 fingerprints

These hashes can be reproduced from the exact supplied archive copies by extracting the corresponding entries. The repository records archive-level hashes as the primary provenance fingerprints; individual binary fingerprints are not published here because the build folders contain repeated copies and third-party dependencies.

## Timestamp limitation

ZIP entry timestamps for both supplied archives are November 29, 2026. They are not evidence of when the system was originally developed or used. Project metadata and build outputs may be regenerated or modified. The developer's stated operational history must be treated separately from these archive metadata.
