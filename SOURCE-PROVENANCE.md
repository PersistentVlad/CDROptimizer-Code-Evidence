# Source Provenance

## Reviewed archives

Two archives were supplied for this evidence review.

| Archive | Size | SHA-256 | Contents |
|---|---:|---|---|
| `CDR.zip` | 9,298,359 bytes | `0f73607c137baefc66d795791af5b6fd7868df1a690efa900ab9342ea15c7833` | Application projects, solution, executable outputs, PDBs, configuration and dependencies |
| `WS(1).zip` | 9,001,970 bytes | `112ea453eccdebc8a0537176b005df024833532f151c439b2e14c221fbe2d189` | CDR domain/application source, shared utility source, project files, PDBs and dependencies |

The hashes identify the exact archive copies reviewed. They do not independently establish authorship, original creation date or production deployment.

## Source archive coverage

The `WS(1).zip` archive includes source files for `WS.CDR`, `WS.CDR.App`, and shared libraries. Notable implementation files include:

- `WS/WS.CDR/Parser.cs`
- `WS/WS.CDR/Phone.cs`
- `WS/WS.CDR/PhoneBook.cs`
- `WS/WS.CDR/Dialpeer.cs`
- `WS/WS.CDR/Operator.cs`
- `WS/WS.CDR/Managers/OptimalDialpeerManager.cs`
- `WS/WS.CDR/Automation/AutoManager.cs`
- `WS/WS.CDR/Predictors/DataManager.cs`
- `WS/WS.CDR/Reports/*`
- `WS/WS.CDR.App/PhoneBookDataManager.cs`

The `CDR.zip` archive includes the Visual Studio solution and the executable application projects, including their project files and `Program.cs` entry points.

## Archive timestamps and metadata

The ZIP entry timestamps for the inspected archives are November 29, 2026. This reflects the timestamps present in the supplied archive copies and must not be treated as proof of the original development or deployment period. AssemblyInfo files contain default-looking Microsoft company/copyright metadata and generic version values; they do not establish the developer's identity.

## Public evidence policy

This repository publishes a technical description and provenance fingerprints, not the original archives, production data, customer identifiers, or compiled binaries. Original source and build archives are retained by the developer and can be made available for private technical verification upon reasonable request, subject to confidentiality and third-party licensing restrictions.
