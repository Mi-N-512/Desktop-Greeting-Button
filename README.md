# Desktop Greeting Button

Displays a WPF button that opens a greeting message box.

## Implemented behavior and limitations

Displays a WPF button that opens a greeting message box.

Single-action desktop demonstration. Desktop UI interaction was not manually verified.

## Technology and architecture

- Language: C#.
- Framework: WPF.
- Application type: Windows desktop application.
- Target framework(s): net8.0-windows.
- Build system: .NET SDK / MSBuild.

The entry point and supporting classes implement the behavior directly; no separate backend is included.

Entry points: `App.xaml`, `App.xaml.cs`.

## Important structure

- `WpfApp_firstAppp.csproj`
- `WpfApp_firstAppp.sln`

## Prerequisites and setup

Install a .NET SDK compatible with the target framework listed above. Windows is required. Clone the repository and run commands from its root.

### Restore dependencies

```powershell
dotnet restore "WpfApp_firstAppp.csproj"
```

Declared dependencies:

Only framework-provided libraries are declared.

### Build

```powershell
dotnet build "WpfApp_firstAppp.csproj"
```

### Tests

No automated test project is included. A successful build is not a functional test.

### Run

```powershell
dotnet run --project "WpfApp_firstAppp.csproj" --no-launch-profile
```

## Environment and local configuration

No required environment variables are read by the implemented code.

Example (PowerShell):

```powershell
# No secret configuration required for this sample.
```

## Database, datasets and external systems

No external dataset or database is required; sample data is defined in source.

## Verification

Build passed but no meaningful tests exist. Verified on Windows on 2026-09-10 using the declared project files. No automated test suite was present; compilation alone does not prove runtime behavior.

## Security and privacy

Original Git metadata, build output, dependency caches, user settings, deployment profiles and private signing material are excluded. Machine-specific configuration, embedded credentials and personal identifiers were removed or replaced where present. Required source, designer resources, migrations and assets remain in their original relative structure except privacy-safe identifier substitutions and companion-test grouping. Populate local credentials through the configuration described above; never commit real secrets. The ignore rules exclude local secret files. Third-party frontend assets are retained where the pages depend on them and marked as vendored.
