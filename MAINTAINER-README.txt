================================================================================
MAINTAINER-README: CodeBrix.Platform.Fonts.OpenSans
Notes for people and agents MAINTAINING this repository — not for package
consumers
================================================================================

If you are CONSUMING the NuGet package, stop here and read AGENT-README.txt
instead. This file is about changing the repository itself.


PURPOSE AND SCOPE
=================

This repository produces exactly one NuGet package:

  PackageId   CodeBrix.Platform.Fonts.OpenSans.ApacheLicenseForever
  Assembly    CodeBrix.Platform.Fonts.OpenSans
  Covered by  AGENT-README.txt (repository root)

The package is a font asset carrier. It has no managed code beyond an
assembly-level `InternalsVisibleTo` attribute; the deliverable is the Open
Sans `.ttf` set, a static-instance manifest, a CodeBrix.Develop descriptor, a
`.uprimarker` marker and a buildTransitive MSBuild `.targets` file. The
assembly exists only so the content files get a stable, assembly-named folder
that `ms-appx:///` URIs can resolve against.

Consequence worth internalising before editing anything: the assembly name,
the root namespace, the packed content-folder path, the `.uprimarker`
filename, every `family_name` URI in the manifest, the `fontFamilyUri` in
CODEBRIX-DEVELOP.json, and the paths inside the `.targets` file all encode
the string `CodeBrix.Platform.Fonts.OpenSans`. Renaming the assembly means
renaming all of them in lockstep, and the test suite is written to catch a
partial rename.


REPOSITORY LAYOUT
=================

  CodeBrix.Platform.Fonts.OpenSans/
    CodeBrix.Platform.Fonts.OpenSans.slnx
    AGENT-README.txt              consumer documentation (packed into nupkg)
    MAINTAINER-README.txt         this file (not packed)
    EXTRAS-README.txt             non-package content (not packed)
    README-INDEX.txt              map of the README files (not packed)
    README.md                     human-facing readme (packed; nuget.org)
    CODEBRIX-DEVELOP.json         font descriptor (packed to nupkg root)
    LICENSE                       Apache-2.0, for the wrapper/build logic
    OFL.txt                       SIL OFL 1.1, for the bundled fonts (packed)
    THIRD-PARTY-NOTICES.txt       per-file attribution (packed)
    icon-codebrix-128.png         package icon (packed)
    global.json                   selects the Microsoft.Testing.Platform test
                                  runner; pins no SDK version (not packed)
    .gitignore                    (not packed)
    AGENTS.md, CLAUDE.md, .clinerules, .cursorrules,
    .cursor/rules/agent-readme.mdc, .windsurfrules,
    .github/copilot-instructions.md, .junie/guidelines.md
                                  the 8 AI-agent pointer stubs; they all
                                  point at README-INDEX.txt and are
                                  maintained centrally — do not hand-edit

    src/CodeBrix.Platform.Fonts.OpenSans/
      CodeBrix.Platform.Fonts.OpenSans.csproj
      InternalsVisibleTo.cs       grants internals to the .Tests assembly
      CodeBrix.Platform.Fonts.OpenSans.uprimarker    empty marker file
      buildTransitive/net10.0/
        CodeBrix.Platform.Fonts.OpenSans.ApacheLicenseForever.targets
      Fonts/
        OpenSans.ttf                                 variable font
        OpenSans.ttf.manifest                        36-entry manifest
        OpenSans-<Weight>[Italic].ttf                12 statics
        OpenSans_Condensed-<Weight>[Italic].ttf      12 statics
        OpenSans_SemiCondensed-<Weight>[Italic].ttf  12 statics

    tests/CodeBrix.Platform.Fonts.OpenSans.Tests/
      CodeBrix.Platform.Fonts.OpenSans.Tests.csproj
      AssemblyMetadataTests.cs
      ContentFilePresenceTests.cs
      ContentManifestTests.cs
      TargetsFileTests.cs
      TestAssetPaths.cs           single place that computes test asset paths

The `.slnx` carries a "Solution Items" folder (.gitignore, AGENT-README.txt,
CODEBRIX-DEVELOP.json, EXTRAS-README.txt, global.json, icon-codebrix-128.png,
LICENSE, MAINTAINER-README.txt, OFL.txt, README-INDEX.txt, README.md,
THIRD-PARTY-NOTICES.txt), a nested "Solution Items/src" folder holding the
`.targets` file, a "Tests" folder holding the test project, and the library
project at the root.


BUILDING
========

    dotnet restore CodeBrix.Platform.Fonts.OpenSans.slnx
    dotnet build   CodeBrix.Platform.Fonts.OpenSans.slnx

The library project sets `GeneratePackageOnBuild=true`, so an ordinary build
also produces a `.nupkg` under src/.../bin/<Configuration>/. There is no
separate pack step to remember, and no build script.

Nothing in this repository's build reads CodeBrix.Platform. The `.targets`
file references CodeBrix.Platform MSBuild target names, but only as strings
that matter in a CONSUMER's build; there is no reference here.


TESTING
=======

    dotnet test CodeBrix.Platform.Fonts.OpenSans.slnx

THE TEST RUNNER IS Microsoft.Testing.Platform, selected by global.json at the
repository root. That file does NOT pin an SDK version, so the newest
installed .NET 10 SDK is still used; it exists solely to select the runner:

    { "test": { "runner": "Microsoft.Testing.Platform" } }

Because the setting lives in global.json rather than in the test csproj, it
applies to every `dotnet test` run anywhere in the repository. Keep the file
committed -- without it `dotnet test` silently falls back to the older VSTest
bridge.

The test project's package references are Microsoft.NET.Test.Sdk, xunit.v3,
xunit.runner.visualstudio and SilverAssertions; there is no coverage
collector.

xUnit v3 with SilverAssertions; no opt-in environment variables, no special
prep, no network. Tests are pure file and metadata inspection and run
everywhere.

How the tests see the assets: the test `.csproj` links the font files, the
manifest, the `.uprimarker` and the `.targets` file into the test output
under `TestAssets/`, with `CopyToOutputDirectory=PreserveNewest`.
`TestAssetPaths` resolves everything from `AppContext.BaseDirectory` +
`TestAssets/`. If you add a new packed asset, add the matching `<None ...
Link="TestAssets\...">` item or the tests will not see it.

What the suite pins:

  AssemblyMetadataTests    assembly loads by simple name; simple name is
                           `CodeBrix.Platform.Fonts.OpenSans`; TFM starts
                           with ".NETCoreApp,Version=v10."; `GetExportedTypes()`
                           is empty — this is what keeps the package
                           API-free.
  ContentFilePresenceTests exactly 37 `.ttf` files; the variable font and the
                           manifest exist; all 36 statics exist under the
                           documented filename grammar (including the
                           Regular-italic quirk, where the weight word is
                           dropped); the `.uprimarker` exists and is
                           zero-length; the variable font is over 100 KB.
  ContentManifestTests     the manifest parses; its root has a `fonts` array;
                           36 entries; every `family_name` starts with
                           `ms-appx:///CodeBrix.Platform.Fonts.OpenSans/Fonts/`;
                           every referenced file exists on disk; weights are
                           exactly {300,400,500,600,700,800}; styles exactly
                           {Normal, Italic}; stretches exactly {Normal,
                           Condensed, SemiCondensed}; and the JSON contains
                           no residual upstream path token (a partial-rename
                           tripwire).
  TargetsFileTests         the `.targets` file exists; declares
                           `Name="CodeBrixRemoveUnusedOpenSans"`; hooks
                           `AfterTargets="_CodeBrixAddLibraryAssets"`; uses
                           `lib\net10.0\CodeBrix.Platform.Fonts.OpenSans\Fonts`
                           paths; carries the `$(SupportsFontManifest)`
                           condition; contains no residual upstream target
                           name or upstream lib path; and never names
                           `Fonts\OpenSans.ttf"` in a Remove expression, so
                           the variable font can never be pruned.

Note there is no DescriptorTests.cs here (the sibling Roboto repository has
one). CODEBRIX-DEVELOP.json in this repository is therefore NOT guarded by
tests: if you edit it, check by hand that `packageId` still matches the
csproj `PackageId`, that `fontFamilyUri` names a font that ships and carries
no `#` fragment, and that `keyboardLayouts` has no duplicates. Adding a
descriptor test modelled on the Roboto one would close that gap.


PACKAGING AND PUBLISHING
========================

Pack driver: `GeneratePackageOnBuild=true` in the library csproj. Build in
Release and publish the resulting `.nupkg`. `IsPackable` is true,
`IncludeContentInPack` is true, and `PackageRequireLicenseAcceptance` is
true.

Versioning scheme: date-stamped and auto-incrementing, computed entirely from
`System.DateTime.UtcNow` in the csproj, in the form 1.<x>.<y>.<z> where

  1  major     pinned to 1 for this library
  x  minor     whole years since `_VersionBaseYear` (2026 = 0)
  y  build     UTC day of year, 1-based (Jan 1 = 1)
  z  revision  UTC minute of day, 0..1439

`Version`, `AssemblyVersion` and `FileVersion` all take that value. It is
strictly increasing over time but it is NOT SemVer — major/minor say nothing
about API compatibility. Two builds inside the same UTC minute produce the
same version, so never publish twice within one minute. Re-baseline by
changing `_VersionBaseYear`.

What ships in the nupkg:

  buildTransitive/net10.0/CodeBrix.Platform.Fonts.OpenSans.ApacheLicenseForever.targets
  lib/net10.0/CodeBrix.Platform.Fonts.OpenSans.dll
  lib/net10.0/CodeBrix.Platform.Fonts.OpenSans.uprimarker
  lib/net10.0/CodeBrix.Platform.Fonts.OpenSans/Fonts/*.ttf          (37)
  lib/net10.0/CodeBrix.Platform.Fonts.OpenSans/Fonts/OpenSans.ttf.manifest
  AGENT-README.txt          <- the consumer documentation that ships
  CODEBRIX-DEVELOP.json
  README.md
  OFL.txt
  THIRD-PARTY-NOTICES.txt
  icon-codebrix-128.png

MAINTAINER-README.txt, EXTRAS-README.txt and README-INDEX.txt are NOT packed;
only AGENT-README.txt is. If that ever needs to change it is a csproj edit in
the first `<ItemGroup>` of `<None Include="..\..\..." Pack="true"
PackagePath="" />` items.

Packing quirks to keep in mind:

  * The manifest is packed by an explicit item naming `Fonts/OpenSans.ttf.manifest`,
    not by a wildcard. A second manifest added to Fonts/ would silently not
    be packed. (The sibling Roboto repository uses `Fonts/*.ttf.manifest`
    because it ships three.)
  * `Fonts/*.ttf` IS a wildcard, so a new `.ttf` dropped into the folder is
    packed automatically — and will then break the 37-file test until the
    expected count is updated deliberately.
  * The `.targets` file's on-disk NAME must stay equal to the PackageId, or
    NuGet's auto-import convention (NU5129) stops importing it in consumer
    builds and the prune silently never runs.
  * The content folder inside lib/net10.0/ must stay equal to the assembly
    name, because that is what `ms-appx:///` URIs resolve against.

License metadata: `PackageLicenseExpression` is `Apache-2.0 AND OFL-1.1` —
the wrapper and build logic under Apache-2.0, the bundled fonts under
SIL OFL 1.1. Do not narrow it back to `Apache-2.0`; the OFL redistribution
conditions are why `OFL.txt` is packed.


PROVENANCE AND VENDORED SOURCES
===============================

Two distinct third-party sources, both documented file-by-file in
THIRD-PARTY-NOTICES.txt — that file, not this one, is authoritative.

1. The packaging shape. The `.targets` logic, the `.uprimarker` mechanism and
   the `.ttf.manifest` JSON format come from an upstream font-packaging
   project (release 2.8.1, Apache-2.0). Adaptations made during the port:
   target framework moved to net10.0; assembly name, root namespace, package
   id and content-folder name changed to the CodeBrix names; the MSBuild
   target renamed to `CodeBrixRemoveUnusedOpenSans`; the `AfterTargets` hook
   repointed to `_CodeBrixAddLibraryAssets`; the variable-font-removal branch
   dropped so the variable font is always retained; all 36 `family_name`
   paths rewritten to the CodeBrix content folder; the license expression
   broadened to `Apache-2.0 AND OFL-1.1`; forbidden csproj properties pruned
   per family convention; standard CodeBrix scaffolding added.

   The `.targets` file carries a `<!-- was previously: ... -->` comment
   recording its origin path. Follow the family rule: comment out, never
   delete, such change notes.

2. The Open Sans font binaries (SIL OFL 1.1, Steve Matteson / the Open Sans
   Project). Redistributed bit-for-bit unmodified. Binary `.ttf` files cannot
   carry an inline provenance comment, which is why THIRD-PARTY-NOTICES.txt
   enumerates every one of them.

   Open Sans carries the Reserved Font Name "Open Sans" (OFL condition 3). Do
   not modify the font bytes, and do not rename files in a way that would
   imply a modified version distributed under the reserved name.

Generated data: the `keyboardLayouts` array in CODEBRIX-DEVELOP.json is
GENERATED, not hand-written. It is computed by intersecting each
software-keyboard layout's required character set (from the layout
definitions in CodeBrix.Platform) against the `cmap` of every font this
package ships. Nothing in this repository's build performs that computation —
the array is produced by a developer-run tool and checked in as data.
Regenerate it whenever the platform's layout set changes or this package's
font set changes. It currently declares 36 of the 38 platform layouts,
omitting `ka` and `hy`, because the fonts carry no Georgian or Armenian
glyphs and this package ships no companion families.

Verified font facts, for anyone regenerating or auditing (all derived from
the shipped binaries): `OpenSans.ttf` has two variation axes, wght 300..800
(default 400) and wdth 75..100 (default 100), and NO italic or slant axis;
it declares 10 named instances. Variable and static faces map the same 1010
codepoints. `.notdef` (glyph 0) is zero-length, so unsupported codepoints
render blank rather than as tofu boxes.


CODING CONVENTIONS
==================

This repository follows every CodeBrix family convention. Most are inherited
from the standard library scaffold; the ones that matter here:

  * Target framework net10.0 only. No multi-targeting, no netstandard.
  * Nullable reference types OFF — do not add `<Nullable>enable</Nullable>`,
    no `?` annotations on reference types, no `!` null-forgiveness operator.
    Value-type nullables (`int?`, `DateOnly?`) are fine.
  * No global usings.
  * `<GenerateDocumentationFile>true</GenerateDocumentationFile>` is on.
    Every public/protected member of a public type needs an XML doc comment;
    CS1591 is fixed at source, never suppressed. There are no public types
    here, so it is trivially clean — that changes the moment anyone adds one.
  * No project-level warning suppression: `<NoWarn>`, `<WarningLevel>0`,
    `<TreatWarningsAsErrors>false` and friends are all forbidden.
  * Tests: xUnit v3 + SilverAssertions, `<Class>Tests.cs` filenames,
    snake_case test method names, `//Arrange` `//Act` `//Assert` comments in
    the body, and `TestContext.Current.CancellationToken` threaded through
    any cancellable call.
  * Every packaging library ships an `InternalsVisibleTo.cs` granting
    internals to its `.Tests` assembly. This one does, even though there are
    no internals yet.
  * The csproj `<Copyright>` value is, verbatim:
        Copyright (c) 2026 Jeremy Ellis and contributors. Open Sans font (c)
        Steve Matteson, distributed under SIL OFL 1.1.
    The standard CodeBrix copyright line comes first, the upstream font
    attribution second.
  * The csproj `<Description>` mentions the manifest format's upstream
    compatibility by name. Leave that wording alone in the csproj, and do not
    reproduce it in any documentation file — family rule: the upstream
    project's name does not appear in CodeBrix prose.

For the full list of family conventions see CODEBRIX_LIBRARY_OBSERVATIONS.txt
in the CodeBrix.Library.Dev-private repository.


NOTES
=====

  * The static-font prune in the `.targets` file keys off a DASH in the
    filename. That is the entire rule. Any future font whose filename
    contains a dash will be pruned on non-manifest heads, and any font that
    must survive pruning must be named without one. This is why the variable
    font is `OpenSans.ttf` and not `OpenSans-Variable.ttf`.
  * `SupportsFontManifest` is set by the CodeBrix.Platform head being built,
    not by this package and not by consumers.
  * `_CodeBrixAddLibraryAssets` is an internal CodeBrix.Platform MSBuild
    target name. It has been renamed before. If it is renamed again, this
    repository's `.targets` file and TargetsFileTests must be updated in
    lockstep — otherwise the prune stops firing silently, with no build
    error and no failing test in a consumer's build.
  * The Open Sans variable font has no italic axis. Any future decision to
    prune statics more aggressively would remove the only source of italic
    Open Sans in this package.
  * There is no font-generation, subsetting or regeneration step in this
    repository. The `.ttf` files are checked in as received; the only
    generated artefact is the `keyboardLayouts` array described above.
  * Ship with the family. CodeBrix.Platform and its font packages are
    published together as one version, one event.
