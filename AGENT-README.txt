================================================================================
AGENT-README: CodeBrix.Platform.Fonts.OpenSans
A Guide for AI Coding Agents — CONSUMING the
CodeBrix.Platform.Fonts.OpenSans.ApacheLicenseForever NuGet package
================================================================================


OVERVIEW
========

CodeBrix.Platform.Fonts.OpenSans is a redistribution of the Open Sans font
family, packaged as a content-files NuGet library. It supplies the Open Sans
variable font and a curated set of static instances as build-time content
assets for CodeBrix.Platform applications, and is equally usable as a plain
content-files NuGet in any .NET 10 project that wants the Open Sans font set.

Target framework: .NET 10 or later.

The package has effectively no managed code. Its assembly is a metadata-only
DLL whose sole purpose is to host the bundled font content files and to give
those files a stable content-folder name. Everything a consumer uses is data:

  - 37 `.ttf` font files (1 variable + 36 static) laid out under
    lib/net10.0/CodeBrix.Platform.Fonts.OpenSans/Fonts/ inside the nupkg.
  - `OpenSans.ttf.manifest` — a JSON document that maps
    font_style / font_weight / font_stretch triples to the matching static
    font file, so a platform that cannot render variable fonts can still
    honour a weight/style/stretch request.
  - `CODEBRIX-DEVELOP.json` at the package root — the font's own description
    of how to wire it into an application.
  - A `.uprimarker` marker file that CodeBrix.Platform build pipelines use to
    discover font asset packages.
  - An MSBuild `.targets` file under buildTransitive/net10.0/ that prunes the
    redundant static fonts at consumer-build time.

Provenance (one line): the Open Sans `.ttf` binaries are redistributed
bit-for-bit unmodified, and the packaging shape — the `.targets` logic, the
`.uprimarker` mechanism and the `.ttf.manifest` JSON format — is adapted from
the upstream font-packaging project, retargeted to .NET 10 and
renamed into the CodeBrix content-folder name. Do NOT use the upstream
`ms-appx:///` content-folder name in URIs; only the CodeBrix folder name
shipped by this package resolves.


INSTALLATION
============

NuGet PackageId: CodeBrix.Platform.Fonts.OpenSans.ApacheLicenseForever

    dotnet add package CodeBrix.Platform.Fonts.OpenSans.ApacheLicenseForever

License: Apache-2.0 AND OFL-1.1 (that exact SPDX expression is the package's
declared license). The wrapper assembly, the MSBuild `.targets` file and the
packaging metadata are Apache-2.0; the bundled Open Sans `.ttf` files are
SIL OFL 1.1. Both license texts ship inside the nupkg (LICENSE terms via the
SPDX expression, and `OFL.txt` as a packaged file), alongside
`THIRD-PARTY-NOTICES.txt`. The package sets
PackageRequireLicenseAcceptance, so a restore in an interactive tool will
prompt for license acceptance.

NuGet dependencies: none. The package has no PackageReference of its own.

Requirements and limits:
  - .NET 10.0 or later. There is no multi-targeting and no netstandard asset.
  - No native libraries, no OS restriction: the payload is font data.
  - The `ms-appx:///` URIs below are resolved by the CodeBrix.Platform
    runtime. Outside a CodeBrix.Platform host they are just strings — see
    COMMON PITFALLS TO AVOID for how a plain .NET app reaches the files.

The assembly (and therefore the content-folder name inside the nupkg) is
`CodeBrix.Platform.Fonts.OpenSans`, without the `.ApacheLicenseForever`
suffix. That suffix exists only on the NuGet PackageId, to disambiguate
license variants across the CodeBrix family. Use the un-suffixed name in
every URI; use the suffixed name only in `dotnet add package` and in the
`.targets` filename.

See also: the sibling font packages
`CodeBrix.Platform.Fonts.Roboto.OflLicenseForever` and
`CodeBrix.Platform.Fonts.Merriweather.OflLicenseForever` ship Armenian and
Georgian companion faces that this package does not.


KEY NAMESPACES / USINGS
=======================

There are no namespaces to import and no `using` directives to add. The
assembly exports no public types (a test in this repository asserts that
`GetExportedTypes()` is empty), so nothing in it can be referenced from C#.

The "namespace" a consumer actually works in is the `ms-appx:///` URI space
rooted at the assembly content-folder name:

    ms-appx:///CodeBrix.Platform.Fonts.OpenSans/Fonts/<FileName>.ttf

Examples:

    ms-appx:///CodeBrix.Platform.Fonts.OpenSans/Fonts/OpenSans.ttf
    ms-appx:///CodeBrix.Platform.Fonts.OpenSans/Fonts/OpenSans-Bold.ttf
    ms-appx:///CodeBrix.Platform.Fonts.OpenSans/Fonts/OpenSans-Italic.ttf
    ms-appx:///CodeBrix.Platform.Fonts.OpenSans/Fonts/OpenSans_Condensed-Regular.ttf

Never append a `#FamilyName` fragment to these URIs. CodeBrix.Platform strips
the fragment before resolving the font, so it buys nothing.

The one C# symbol a consumer typically touches lives in CodeBrix.Platform,
not here:

    global::CodeBrix.Platform.UI.FeatureConfiguration.Font.DefaultTextFontFamily


CORE API REFERENCE
==================

This package has no managed API. Its complete consumer contract is these
four surfaces.

1. Font URIs
------------
Every `.ttf` in the package is addressable as

    ms-appx:///CodeBrix.Platform.Fonts.OpenSans/Fonts/<FileName>.ttf

and is valid anywhere CodeBrix.Platform accepts a `FontFamily` value: the
`FontFamily` property of `TextBlock`, `Run`, `TextBox`, `Button` and other
text-bearing controls; a `FontFamily` resource in a ResourceDictionary; and
`FeatureConfiguration.Font.DefaultTextFontFamily`. The full URI list is in
QUICK REFERENCE CARD below.

2. The static-instance manifest
-------------------------------
`OpenSans.ttf.manifest` sits beside `OpenSans.ttf` in the same Fonts folder
and is discovered by name (font file path + ".manifest"). It is a JSON
OBJECT with a single `fonts` property holding an array of 36 entries — it is
NOT a bare JSON array. Each entry has exactly four properties:

    {
      "font_style":   "Normal" | "Italic",
      "font_weight":  300 | 400 | 500 | 600 | 700 | 800,
      "font_stretch": "Normal" | "Condensed" | "SemiCondensed",
      "family_name":  "ms-appx:///CodeBrix.Platform.Fonts.OpenSans/Fonts/<file>.ttf"
    }

Despite its name, `family_name` holds a URI, not a typographic family name.

The three key properties are exactly the XAML text properties `FontStyle`,
`FontWeight` and `FontStretch`, using the same value names and the same
numeric weight scale. That is the whole selection mechanism: you set those
properties on the element, CodeBrix.Platform looks the triple up in the
manifest of the font family you named, and renders the static instance the
matching entry points at. You never name a static file yourself unless you
want to pin one exactly.

Coverage of the triple space is complete and rectangular:
2 styles x 6 weights x 3 stretches = 36 entries, one per static `.ttf`.

3. The build-time `.targets` file
---------------------------------
`buildTransitive/net10.0/CodeBrix.Platform.Fonts.OpenSans.ApacheLicenseForever.targets`
is auto-imported into consumer builds by NuGet convention (its on-disk
filename matches the PackageId, per NU5129). It declares one target:

    <Target Name="CodeBrixRemoveUnusedOpenSans"
            AfterTargets="_CodeBrixAddLibraryAssets">

Behaviour: when the MSBuild property `SupportsFontManifest` is not `'true'`,
the target removes every dash-bearing font filename — that is, all 36 static
instances — from the asset item list, leaving only the variable
`OpenSans.ttf` in the application output. When `SupportsFontManifest` is
`'true'`, nothing is removed and all 37 files ship.

The variable `OpenSans.ttf` is never removed on any platform, so a direct
`ms-appx:///CodeBrix.Platform.Fonts.OpenSans/Fonts/OpenSans.ttf` reference
always resolves. The prune keys off the dash in the filename; that is why the
variable font is named without one.

Consumers do not set `SupportsFontManifest` themselves — the CodeBrix.Platform
head being built sets it. Treat it as an input you read, not one you write.

4. `CODEBRIX-DEVELOP.json`
--------------------------
Packed to the root of the nupkg. It is this font's self-description, read by
CodeBrix.Develop's "New CodeBrix.Platform Application" experience so the IDE
does not have to carry per-font wiring logic. Fields actually present in this
package:

  schemaVersion     1. A reader that does not recognise the value should
                    decline the font with a clear message rather than guess.
  packageId         "CodeBrix.Platform.Fonts.OpenSans.ApacheLicenseForever" —
                    equal to the NuGet PackageId.
  displayName       "Open Sans" — the typographic family name shown to a
                    user and written into generated source.
  fontFamilyUri     "ms-appx:///CodeBrix.Platform.Fonts.OpenSans/Fonts/OpenSans.ttf"
                    — the primary font. No `#` fragment.
  resourceKey       "OpenSansFont" — the App.xaml resource key a generated
                    application declares and binds to.
  keyboardLayouts   The 36 software-keyboard layout ids this package's glyph
                    coverage supports (listed in QUICK REFERENCE CARD). Ids
                    absent from the list are not supported; there is
                    deliberately no "unsupported" list, so the complement of
                    the platform's layout set is always the correct answer.

  fallbackFontUris  NOT PRESENT in this package's descriptor. This package
                    ships no companion fonts, so there is nothing to fall
                    back to. A reader must treat the absent property as an
                    empty list, not as an error.


FONT INVENTORY
==============

37 `.ttf` files plus 1 `.ttf.manifest`.

Variable font (always shipped, never pruned)
--------------------------------------------
  OpenSans.ttf
      Two variation axes, read from the font's own `fvar` table:
        wght  300..800, default 400
        wdth   75..100, default 100  (100 = Normal, 75 = Condensed)
      There is NO italic or slant axis. Italic Open Sans is available only
      from the static instances below. The font declares 10 named instances
      (Light/Regular/SemiBold/Bold/ExtraBold, each Normal and Condensed);
      Medium (500) and the SemiCondensed width are reachable as continuous
      axis positions rather than named instances.

Static instances (36 files; pruned when SupportsFontManifest is not 'true')
---------------------------------------------------------------------------
Six weights x two styles x three stretches:

  weights    Light 300, Regular 400, Medium 500,
             SemiBold 600, Bold 700, ExtraBold 800
  styles     Normal, Italic
  stretches  Normal, Condensed, SemiCondensed

  Normal stretch         OpenSans-<Weight>[Italic].ttf              12 files
  Condensed stretch      OpenSans_Condensed-<Weight>[Italic].ttf    12 files
  SemiCondensed stretch  OpenSans_SemiCondensed-<Weight>[Italic].ttf 12 files

Naming quirk to expect: the italic of the Regular weight drops the weight
word entirely — `OpenSans-Italic.ttf`, `OpenSans_Condensed-Italic.ttf`,
`OpenSans_SemiCondensed-Italic.ttf`. Every other weight carries its weight
word in the italic filename (`OpenSans-BoldItalic.ttf`, and so on). Do not
construct `OpenSans-RegularItalic.ttf`; it does not exist.

Stretch is expressed in the filename with an underscore before the stretch
word and a dash before the weight word: `OpenSans_SemiCondensed-Bold.ttf`.

Manifest
--------
  OpenSans.ttf.manifest — 36 entries, one per static file (see CORE API
  REFERENCE). The companion families' manifests that sibling packages ship do
  not exist here; this package has exactly one manifest.


SCRIPT AND CODEPOINT COVERAGE
=============================

Derived by parsing the `cmap` table of the shipped font files. The variable
font and the static instances carry the same character set (1010 mapped
codepoints each; `OpenSans.ttf`, `OpenSans-Regular.ttf` and
`OpenSans_Condensed-Regular.ttf` were each parsed and agree).

Scripts covered
---------------
  Latin        complete for Western, Central and Eastern European
               orthographies, plus Vietnamese
  Greek        modern monotonic Greek
  Cyrillic     essentially the whole base block (255 of 256 codepoints),
               covering Russian, Ukrainian, Belarusian, Bulgarian,
               Serbian, Macedonian
  Hebrew       consonants, final forms and vowel points

Unicode blocks present (mapped codepoints / block size)
--------------------------------------------------------
  U+0020-U+007E  Basic Latin (ASCII)                        95 / 95
  U+00A0-U+00FF  Latin-1 Supplement                         96 / 96
  U+0100-U+017F  Latin Extended-A                          128 / 128
  U+0180-U+024F  Latin Extended-B                           21 / 208
  U+0250-U+02AF  IPA Extensions                              1 / 96
  U+02B0-U+02FF  Spacing Modifier Letters                   11 / 80
  U+0300-U+036F  Combining Diacritical Marks                18 / 112
  U+0370-U+03FF  Greek and Coptic                           75 / 144
  U+0400-U+04FF  Cyrillic                                  255 / 256
  U+0500-U+052F  Cyrillic Supplement                        20 / 48
  U+0590-U+05FF  Hebrew                                     45 / 112
  U+1E00-U+1EFF  Latin Extended Additional                 101 / 256
  U+1F00-U+1FFF  Greek Extended                              2 / 256
  U+2000-U+206F  General Punctuation                        34 / 112
  U+2070-U+209F  Superscripts and Subscripts                34 / 48
  U+20A0-U+20CF  Currency Symbols                            6 / 48
  U+2100-U+214F  Letterlike Symbols                          7 / 80
  U+2150-U+218F  Number Forms                                4 / 64
  U+2200-U+22FF  Mathematical Operators                     13 / 256
  U+25A0-U+25FF  Geometric Shapes                            1 / 96
  U+A720-U+A7FF  Latin Extended-D                            3 / 224
  U+AB30-U+AB6F  Latin Extended-E                            1 / 64
  U+FB00-U+FB4F  Alphabetic Presentation Forms              34 / 80
  U+FFF0-U+FFFF  Specials                                    2 / 16

Blocks deliberately absent — text in these scripts will not render from this
package at all:

  U+0530-U+058F  Armenian
  U+10A0-U+10FF  Georgian (and U+2D00 Georgian Supplement,
                 U+1C90 Georgian Extended)
  U+0600-U+06FF  Arabic
  U+0900-U+097F  Devanagari
  U+0E00-U+0E7F  Thai
  U+2190-U+21FF  Arrows
  U+1F300+       emoji and pictographs

Spot-checked present:  U+1EA1, U+1EF9, U+01B0, U+0110 (Vietnamese),
U+05D0 and U+05B4 (Hebrew letter and vowel point), U+03B1 (Greek),
U+0410 (Cyrillic), U+0452 / U+045C / U+045E (Serbian, Macedonian,
Belarusian), U+0131 (Turkish dotless i), U+0126 (Maltese H-bar),
U+00FE (Icelandic thorn), U+2116 (numero), U+20AC (euro), U+FB01 (fi).

Spot-checked ABSENT: U+0531 (Armenian), U+10D0 (Georgian), U+1F00 (polytonic
Greek), U+20B9 (rupee), U+20BD (ruble), U+20B4 (hryvnia), U+2190 (arrow),
U+1F600 (emoji).

Missing-glyph behaviour: the `.notdef` glyph (glyph 0) of these fonts is
EMPTY — zero-length in the `glyf` table. An unsupported codepoint that no
other font supplies therefore renders as a blank gap, not as a tofu box.
By default CodeBrix.Platform looks for a missing character first in the
framework's symbols font, then in
`FeatureConfiguration.Font.FallbackFontFamilies` (empty by default) and
then in the host machine's installed fonts; setting
`FeatureConfiguration.Font.RestrictToEmbeddedFonts = true` before the
first text is measured confines it to the fonts the application ships (the
PlayTest head always turns it on; the frame-buffer emulated head turns it
on when its launch contract asks for font isolation). Plan for silent gaps
rather than visible boxes when auditing coverage, and do not rely on a
host font to fill them in: ship the fonts your text needs.


COMPLETE EXAMPLES
=================

Example 1 — a TextBlock and a Run, selecting a static instance by property
---------------------------------------------------------------------------
`FontWeight`, `FontStyle` and `FontStretch` are what drive static-instance
selection: their values are looked up as the {font_style, font_weight,
font_stretch} triple in `OpenSans.ttf.manifest`, and the matching static
`.ttf` is used. Name the family once, by URI, and vary the properties.

    <StackPanel>

        <!-- Regular 400, upright, Normal stretch: the manifest entry for
             {Normal, 400, Normal} resolves to OpenSans-Regular.ttf -->
        <TextBlock Text="Hello, world."
                   FontFamily="ms-appx:///CodeBrix.Platform.Fonts.OpenSans/Fonts/OpenSans.ttf" />

        <!-- Bold italic: {Italic, 700, Normal} -> OpenSans-BoldItalic.ttf -->
        <TextBlock Text="Bold italic sample"
                   FontFamily="ms-appx:///CodeBrix.Platform.Fonts.OpenSans/Fonts/OpenSans.ttf"
                   FontWeight="Bold"
                   FontStyle="Italic" />

        <!-- SemiCondensed SemiBold: {Normal, 600, SemiCondensed}
             -> OpenSans_SemiCondensed-SemiBold.ttf -->
        <TextBlock Text="Narrow heading"
                   FontFamily="ms-appx:///CodeBrix.Platform.Fonts.OpenSans/Fonts/OpenSans.ttf"
                   FontWeight="SemiBold"
                   FontStretch="SemiCondensed" />

        <!-- Mixed runs inside one paragraph -->
        <TextBlock FontFamily="ms-appx:///CodeBrix.Platform.Fonts.OpenSans/Fonts/OpenSans.ttf">
            <Run Text="Light " FontWeight="Light" />
            <Run Text="Medium " FontWeight="Medium" />
            <Run Text="ExtraBold " FontWeight="ExtraBold" />
            <Run Text="Condensed italic"
                 FontStyle="Italic"
                 FontStretch="Condensed" />
        </TextBlock>

    </StackPanel>

Weight words map to the manifest's numeric weights as
Light=300, Normal=400, Medium=500, SemiBold=600, Bold=700, ExtraBold=800.
Only those six numeric weights exist in the manifest; a request for a weight
outside that set has no exact entry and is resolved by the platform's nearest
-match rule rather than by this package.

Example 2 — pin one exact static file
--------------------------------------
When you want a specific face regardless of property resolution, name the
static file directly and leave the properties alone.

    <TextBlock Text="Pinned face"
               FontFamily="ms-appx:///CodeBrix.Platform.Fonts.OpenSans/Fonts/OpenSans_Condensed-ExtraBoldItalic.ttf" />

This is the only form that survives on a head where the statics are NOT
pruned; on a head that prunes them (SupportsFontManifest not 'true') a pinned
static file is not deployed. Prefer Example 1's property-driven form unless
you know the head keeps statics.

Example 3 — App.xaml resource, using the descriptor's resource key
-------------------------------------------------------------------
`CODEBRIX-DEVELOP.json` names the resource key an application should use for
this font: `OpenSansFont`. Declare it once in App.xaml and reference it
everywhere by `{StaticResource}`, so the font URI appears exactly once in the
whole application.

    <Application
        x:Class="MyApp.App"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
        <Application.Resources>
            <ResourceDictionary>

                <FontFamily x:Key="OpenSansFont">ms-appx:///CodeBrix.Platform.Fonts.OpenSans/Fonts/OpenSans.ttf</FontFamily>

            </ResourceDictionary>
        </Application.Resources>
    </Application>

    <!-- and at every use site -->
    <TextBlock Text="Hello, world."
               FontFamily="{StaticResource OpenSansFont}"
               FontWeight="SemiBold" />

The key name `OpenSansFont` and the URI above are the two values taken
verbatim from the descriptor; the surrounding ResourceDictionary declaration
is ordinary XAML.

Example 4 — make Open Sans the application-wide default text font
------------------------------------------------------------------
Set this before the first UI element is created (in the application entry
point, ahead of building the host).

    global::CodeBrix.Platform.UI.FeatureConfiguration.Font.DefaultTextFontFamily =
        "ms-appx:///CodeBrix.Platform.Fonts.OpenSans/Fonts/OpenSans.ttf";

No `#FamilyName` fragment. See COMMON PITFALLS TO AVOID.


MINIMUM VIABLE PROJECT
======================

There is no code to write: adding the PackageReference is the whole
integration. A minimal consuming project file:

    <Project Sdk="Microsoft.NET.Sdk">

      <PropertyGroup>
        <TargetFramework>net10.0</TargetFramework>
      </PropertyGroup>

      <ItemGroup>
        <PackageReference Include="CodeBrix.Platform.Fonts.OpenSans.ApacheLicenseForever"
                          Version="..." />
      </ItemGroup>

    </Project>

Pin whatever version you resolved; this file never states versions because
they go stale. With that reference in place:

  * the 37 `.ttf` files and the `.ttf.manifest` are contributed to the
    application's asset set,
  * the buildTransitive `.targets` file is auto-imported and prunes the
    static fonts on heads that do not support the manifest,
  * every `ms-appx:///CodeBrix.Platform.Fonts.OpenSans/Fonts/...` URI in your
    XAML resolves.

Then either set `DefaultTextFontFamily` (Example 4) or declare the
`OpenSansFont` resource (Example 3) and use `{StaticResource OpenSansFont}`.

Do not add any `<Content>`, `<None>` or `<EmbeddedResource>` item for the
fonts yourself, and do not copy the `.ttf` files into your project. The
package contributes them; a hand-rolled copy will duplicate assets and can
shadow the manifest lookup.


PERFORMANCE TIPS
================

  * Prefer ONE family URI plus `FontWeight`/`FontStyle`/`FontStretch` over a
    different file URI per face. Every distinct font URI is a separate font
    resource to load and cache; the property-driven form lets the platform
    resolve faces out of one already-loaded family.

  * Declare the family URI once as an App.xaml `FontFamily` resource
    (Example 3) and bind with `{StaticResource}`. Repeating the literal URI
    at dozens of use sites creates repeated string-to-FontFamily conversions
    and makes a later font swap a find-and-replace.

  * Setting `DefaultTextFontFamily` is cheaper than setting `FontFamily` on
    every element, and it lets the startup font-manifest preload warm the
    manifest once.

  * Let the head prune. On a head where `SupportsFontManifest` is not
    `'true'`, the 36 static files are removed from the output — that is a
    deliberate size win of roughly the whole static set. Do not defeat it by
    hard-referencing static files (Example 2) in code that also has to run on
    those heads.

  * On a manifest-capable head (every CodeBrix.Platform head) a weight
    request resolves through the manifest to the nearest shipped static
    instance, so an intermediate weight snaps to one of the six static
    weights; CodeBrix.Platform does not apply the variable font's weight
    axis.


COMMON PITFALLS TO AVOID
========================

  * NEVER append `#FamilyName` to a font URI. CodeBrix.Platform strips the
    fragment during resolution, so it never helps.

  * There is no italic axis in the variable font. On a head where the statics
    are pruned (`SupportsFontManifest` not `'true'`), `FontStyle="Italic"`
    has no italic face to resolve to and the platform will synthesise or
    ignore it. If real italics matter on such a head, this package cannot
    supply them.

  * `OpenSans-RegularItalic.ttf` does not exist. The Regular italic is
    `OpenSans-Italic.ttf` (and `OpenSans_Condensed-Italic.ttf`,
    `OpenSans_SemiCondensed-Italic.ttf`). Constructing filenames by
    concatenating weight + "Italic" breaks for exactly this one weight.

  * Stretch and weight use different separators in filenames: an underscore
    before the stretch, a dash before the weight —
    `OpenSans_SemiCondensed-Bold.ttf`. `OpenSans-SemiCondensed-Bold.ttf` and
    `OpenSans_SemiCondensed_Bold.ttf` are both wrong.

  * The manifest is a JSON OBJECT with a `fonts` array, not a bare JSON
    array. Code that does `JsonDocument.Parse(json).RootElement.EnumerateArray()`
    on it throws; you must read the `fonts` property first.

  * `family_name` in a manifest entry holds a URI, not a typographic family
    name. Do not feed it to an API that expects "Open Sans".

  * Armenian and Georgian text will not render from this package, and it
    ships no companions to supply them. Because `.notdef` is an empty glyph,
    wherever no other font supplies them the failure is invisible — blank
    space, not boxes. If your application
    needs those scripts, use `CodeBrix.Platform.Fonts.Roboto.OflLicenseForever`
    or `CodeBrix.Platform.Fonts.Merriweather.OflLicenseForever` instead of,
    or in addition to, this package.

  * `ms-appx:///` URIs are resolved by the CodeBrix.Platform runtime, not by
    .NET. In a plain .NET 10 console or test application that merely
    references this package, those URIs resolve to nothing. Such an
    application can still read the `.ttf` files out of the restored package
    folder under the NuGet cache — the package id is lower-cased in that
    path, and the fonts sit under
    lib/net10.0/CodeBrix.Platform.Fonts.OpenSans/Fonts/ — but it must perform
    that lookup itself.

  * Do not rename the `.ttf` files. Open Sans carries the Reserved Font Name
    "Open Sans" under SIL OFL 1.1 condition 3: a modified version may not be
    distributed under that name. Renaming files in a way that implies a
    derivative work bearing the same display name is a license problem, not
    just a broken URI.

  * Do not treat the absence of `fallbackFontUris` in `CODEBRIX-DEVELOP.json`
    as malformed input. It is absent because there are no companions.


WHAT THIS PACKAGE DOES NOT DO
=============================

  * It exposes no managed API — no types, no methods, no font loader, no
    stream accessors. There is nothing to `using`.
  * It does not resolve `ms-appx:///` URIs. That is CodeBrix.Platform's job.
  * It does not register fonts with the operating system, and it does not
    install anything outside the application's own asset set.
  * It ships no Armenian, Georgian, Arabic, Devanagari, Thai, CJK or emoji
    glyphs, and no companion font families to supply them.
  * It ships no polytonic Greek (the Greek Extended block is essentially
    empty), and no arrow glyphs.
  * It ships no italic variable font, and no Thin (100), ExtraLight (200) or
    Black (900) static instances — the variable font's weight axis starts at
    300 and stops at 800.
  * It ships no `.otf`, `.woff` or `.woff2` files; TrueType `.ttf` only.
  * It does not set `SupportsFontManifest`; it only reads it.
  * It does not make itself the default font. You must set
    `DefaultTextFontFamily` or a `FontFamily` yourself.
  * It supplies no fallback font for missing glyphs. A missing codepoint
    that no other font supplies (see FallbackFontFamilies and
    RestrictToEmbeddedFonts above) renders blank.


WORKING EXAMPLES ON GITHUB
==========================

The test project is the executable specification for everything above — every
claim about counts, URIs, manifest shape and `.targets` behaviour is asserted
there.

  https://github.com/ellisnet/CodeBrix.Platform.Fonts.OpenSans/tree/main/tests/CodeBrix.Platform.Fonts.OpenSans.Tests

  ContentManifestTests.cs
      How to read the manifest correctly: parse the document, take the
      `fonts` property, enumerate the array, and project each entry's
      font_style / font_weight / font_stretch / family_name. Copy this
      reader if you need to consume the manifest yourself. Also asserts the
      36-entry count, the six weights, both styles and all three stretches.
  ContentFilePresenceTests.cs
      The 37-file inventory and the exact static filename grammar, including
      the Regular-italic naming quirk.
  TargetsFileTests.cs
      The `.targets` contract: target name, the `_CodeBrixAddLibraryAssets`
      hook, the `SupportsFontManifest` condition, and the assertion that the
      variable font is never removed.
  AssemblyMetadataTests.cs
      That the assembly is named `CodeBrix.Platform.Fonts.OpenSans`, targets
      .NET 10, and exports no public types.

  https://github.com/ellisnet/CodeBrix.Platform.Fonts.OpenSans/blob/main/README.md
      Short human-facing samples of the same XAML and C# usage.


QUICK REFERENCE CARD
====================

PackageId   CodeBrix.Platform.Fonts.OpenSans.ApacheLicenseForever
Assembly    CodeBrix.Platform.Fonts.OpenSans
License     Apache-2.0 AND OFL-1.1
TFM         net10.0 or later
URI root    ms-appx:///CodeBrix.Platform.Fonts.OpenSans/Fonts/
Resource    OpenSansFont            Display name: Open Sans
Descriptor  CODEBRIX-DEVELOP.json (nupkg root)
Targets     CodeBrixRemoveUnusedOpenSans, AfterTargets=_CodeBrixAddLibraryAssets
Prune rule  static fonts removed when SupportsFontManifest != 'true'

Weight words -> manifest font_weight
------------------------------------
  Light 300   Normal 400   Medium 500   SemiBold 600   Bold 700   ExtraBold 800

FontStretch values -> filename infix
-------------------------------------
  Normal          (none)                 OpenSans-Bold.ttf
  Condensed       _Condensed             OpenSans_Condensed-Bold.ttf
  SemiCondensed   _SemiCondensed         OpenSans_SemiCondensed-Bold.ttf

All 37 URIs (prefix every one with the URI root above)
-------------------------------------------------------
  Variable
    OpenSans.ttf                              wght 300-800, wdth 75-100

  Normal stretch                  style   weight
    OpenSans-Light.ttf              Normal   300
    OpenSans-LightItalic.ttf        Italic   300
    OpenSans-Regular.ttf            Normal   400
    OpenSans-Italic.ttf             Italic   400
    OpenSans-Medium.ttf             Normal   500
    OpenSans-MediumItalic.ttf       Italic   500
    OpenSans-SemiBold.ttf           Normal   600
    OpenSans-SemiBoldItalic.ttf     Italic   600
    OpenSans-Bold.ttf               Normal   700
    OpenSans-BoldItalic.ttf         Italic   700
    OpenSans-ExtraBold.ttf          Normal   800
    OpenSans-ExtraBoldItalic.ttf    Italic   800

  Condensed stretch
    OpenSans_Condensed-Light.ttf             Normal   300
    OpenSans_Condensed-LightItalic.ttf       Italic   300
    OpenSans_Condensed-Regular.ttf           Normal   400
    OpenSans_Condensed-Italic.ttf            Italic   400
    OpenSans_Condensed-Medium.ttf            Normal   500
    OpenSans_Condensed-MediumItalic.ttf      Italic   500
    OpenSans_Condensed-SemiBold.ttf          Normal   600
    OpenSans_Condensed-SemiBoldItalic.ttf    Italic   600
    OpenSans_Condensed-Bold.ttf              Normal   700
    OpenSans_Condensed-BoldItalic.ttf        Italic   700
    OpenSans_Condensed-ExtraBold.ttf         Normal   800
    OpenSans_Condensed-ExtraBoldItalic.ttf   Italic   800

  SemiCondensed stretch
    OpenSans_SemiCondensed-Light.ttf            Normal   300
    OpenSans_SemiCondensed-LightItalic.ttf      Italic   300
    OpenSans_SemiCondensed-Regular.ttf          Normal   400
    OpenSans_SemiCondensed-Italic.ttf           Italic   400
    OpenSans_SemiCondensed-Medium.ttf           Normal   500
    OpenSans_SemiCondensed-MediumItalic.ttf     Italic   500
    OpenSans_SemiCondensed-SemiBold.ttf         Normal   600
    OpenSans_SemiCondensed-SemiBoldItalic.ttf   Italic   600
    OpenSans_SemiCondensed-Bold.ttf             Normal   700
    OpenSans_SemiCondensed-BoldItalic.ttf       Italic   700
    OpenSans_SemiCondensed-ExtraBold.ttf        Normal   800
    OpenSans_SemiCondensed-ExtraBoldItalic.ttf  Italic   800

  Manifest
    OpenSans.ttf.manifest                    36 entries, object with `fonts`

Software-keyboard layouts declared supported (36)
--------------------------------------------------
  en, en-GB, de, de-CH, fr, fr-BE, fr-CH, nl, es, pt, it, mt, sq, tr, el,
  da, no, sv, fi, is, lt, lv, et, pl, cs, sk, hu, ro, hr, sr-Latn, ru, uk,
  be, bg, sr, mk

  NOT declared: ka (Georgian), hy (Armenian).

Missing glyph renders as: blank (empty .notdef), never a tofu box.
