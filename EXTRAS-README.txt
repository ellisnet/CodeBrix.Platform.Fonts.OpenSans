================================================================================
EXTRAS-README: CodeBrix.Platform.Fonts.OpenSans
Samples, tools and other content in this repository that is not part of a
NuGet package
================================================================================

This repository contains NO samples, demo applications, tools, scripts or
optional test-data sets.

Everything in the repository is either packaged content, packaging metadata,
documentation, or the test project.


TESTS — the only non-package content
====================================

  tests/CodeBrix.Platform.Fonts.OpenSans.Tests/

The test project is not shipped in the NuGet package. It is an asset- and
metadata-inspection suite: it links the packaged font files, the manifest,
the `.uprimarker` and the buildTransitive `.targets` file into its own output
under `TestAssets/`, then asserts the file inventory, the manifest shape and
the `.targets` contract.

Run it with:

    dotnet test CodeBrix.Platform.Fonts.OpenSans.slnx

There are no opt-in environment variables and no special preparation; the
suite needs no network and no display.

It doubles as the worked example of how to read `OpenSans.ttf.manifest`
correctly — see ContentManifestTests.cs, and the WORKING EXAMPLES ON GITHUB
section of AGENT-README.txt. Details of what each test class pins are in
MAINTAINER-README.txt.


WHAT YOU WILL NOT FIND HERE
===========================

  * No sample application. To see the font in use, reference the NuGet
    package from a CodeBrix.Platform application and follow the COMPLETE
    EXAMPLES section of AGENT-README.txt.
  * No font-generation, subsetting or conversion tool. The `.ttf` files are
    checked in exactly as received from upstream.
  * No generator for the `keyboardLayouts` array in CODEBRIX-DEVELOP.json.
    That array is produced by a developer-run tool that lives outside this
    repository and is checked in here as data.
  * No benchmark project and no optional test-data downloads.
