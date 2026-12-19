# EFREE and ESPACE VIP project handoff

This repository documents the Android interface builds produced for EFREE and ESPACE VIP. EFREE has a Spotify inspired dark interface. ESPACE VIP has a minimal dark interface with blue accents. Both use custom dimensional artwork, transitions, search, appearance controls, and a button that opens the original virtual-space interface.

## Current scope

The builds integrate new launcher interfaces into the supplied GSpace based APK. Category cards show display information. They do not download, select, or inject a library into a game. VIP billing and entitlement enforcement are unfinished. GitHub status checks display repository information. Publishing a library on GitHub does not automatically install or execute it.

## Downloads

These links point to artifacts uploaded during development. They are experimental unsigned APKs, and Android runtime behavior has not been verified on a device by the builder. Drive availability may change.

| Artifact | Link | Notes |
| --- | --- | --- |
| EFREE with GitHub status | [Download APK](https://drive.google.com/file/d/1bdPuiYxDpEec40OqXQbxSMNofMcJMnjr/view) | Latest delivered EFREE build. Includes seven-category catalog and repository status card. |
| ESPACE VIP with category correction | [Download APK](https://drive.google.com/file/d/1tjTYUIOrkuKkntYNYngXTMsEZjJ39KeW/view) | Seven-category catalog. GitHub status is specific to EFREE. |
| Category correction source | [Download source](https://drive.google.com/file/d/1uB5Njt3WT1HHQ3mMApl3l1s-IkSSSuvf/view) | Java UI host, interface assets, build scripts and notes from the category fix. |
| GitHub status source update | [Download source update](https://drive.google.com/file/d/1gcZdfz5ZsbnUPBGI0wUJCEhQtyuha5Ii/view) | Earlier source update for GitHub status. It predates the final APK's repository-file row. |
| Original supplied base | [Hugging Face file](https://huggingface.co/datasets/jeudhehs/dump/blob/main/EFREE%20(2).apk) | Source of the inspected base APK. Its safety and authorship have not been independently established. |
| Dark browser interface previews | [Download previews](https://drive.google.com/file/d/1gcNVfatNkVvIJp-r-BYmjdeY4vJOXP48/view) | Historical preview package, preceding live category integration. |

Get MT Manager through its publisher's official distribution channel if using it for signing. No MT Manager download URL was independently verified for this handoff. An Android developer can also use established Android SDK signing tools. Avoid treating unofficial mirrors as verified sources. A recent Android System WebView is needed for the interface's modern browser features.

## Package and replacement behavior

Both APK variants retain the following base identity.

| Property | Value |
| --- | --- |
| Package | com.gspace.android |
| Version name | 2.3.1 |
| Version code | 50 |
| Declared minimum SDK | 19 |
| Declared target SDK | 28 |

The variants replace one another. They cannot coexist as separate installations with this package identity.

The delivered APKs require signing before installation. For ordinary replacement, every variant, including any re-signed copy of the original, must have the same signing identity. An APK re-signed with a personal key cannot ordinarily replace a currently installed copy signed with the original developer's key. Keep the signing key private and backed up. No signature-check bypass is implemented or documented here. Identical package names and version numbers alone do not establish that user data or runtime behavior will remain compatible.

## Architecture

The manifest now opens studio.espace.ui.EditionActivity. This added Activity hosts packaged HTML, CSS and JavaScript in Android WebView. An intercepted HTTPS asset origin serves the local interface. File and content access are disabled and there is no JavaScript bridge.

The Open virtual space control launches the existing com.gspace.android.ui.activity.SplashActivity. The original splash, main screen and app-import activities remain registered.

Original DEX files, resources, native libraries and retained assets were checked against the base APK. A new classes4.dex and assets/espace_ui directory provide the interface. The supplied libV2.so remains bundled in the original native-library directory. Hosting another copy online does not remove the bundled copy or make downloaded code secret.

The base APK is not a full Android emulator or an independently audited sandbox. A phone-installed app and an app registered inside the virtual environment are separate inventories.

## Categories and the Ethnir panel

The public catalog endpoint is https://ethnir.x10.mx/online-release.php?action=catalog.

At inspection it contained seven categories and a separate list of three releases. The interface now uses categories. Both visual editions display the shared category list.

1. SHAI ETHNIR NOIR
2. ETHNIR LITE
3. SHAICOM
4. SHAISIM
5. SHAI HUB
6. SHAI EXTREME
7. ULTIMA

Startup and Refresh request current category metadata. The native host copies category IDs, display labels, game/status information and versions into a display catalog. Library filenames and binary download URLs are excluded from that display catalog.

A successful list is cached in app-private storage. An unavailable server falls back to saved metadata, then to the bundled seven-category snapshot if necessary. The screen identifies offline fallback data. The parser accepts up to 1,000 categories within a 1 MiB response. Seven is the observed count, not a fixed display limit.

The existing panel's Global and Garena slots do not constitute a separate EFREE library uploader. No EFREE executable upload-and-load system was added to the panel.

## GitHub upload status

The repository used for EFREE status is https://github.com/MeatSucka/lib.

The latest delivered EFREE APK displays a repository file, the latest main-branch commit and the latest published release. It checks on startup, periodically every five minutes while visible, and on manual Refresh. Foreground visibility changes can trigger another check after two minutes.

The observed upload was libV2.so, 6,773,952 bytes, on main with commit 93d0878. No GitHub Release existed at that inspection. These observations can become outdated.

To publish repository content, use GitHub's normal upload or commit workflow on main. A new commit updates the commit status row. A published GitHub Release updates the release row. The file row currently displays the first root-directory entry returned by GitHub. It is not a complete multi-file catalog and does not select the latest binary automatically.

The repository is public. Repository status checks are unauthenticated and can fail because of networking or GitHub API rate limits. Failed checks show a retry message. The app does not automatically replace its APK or execute uploaded content.

## Installation and functional checks

After signing with the intended key, test on a device where the package's existing signing identity is compatible. Preserve important app data before installation changes.

1. Confirm the correct EFREE or ESPACE VIP branded home screen opens.
2. Check dark mode, manual light/dark switching and remembered appearance.
3. Confirm all seven published categories appear under All.
4. Search for ULTIMA and check Available and Unavailable filters.
5. Refresh online and confirm the panel sync indication.
6. Test offline and confirm the saved-list indication.
7. In EFREE, check the repository file and latest commit rows.
8. Open virtual space and check that the original interface opens.
9. Confirm imported apps through the original interface and use Back to return.

These are checks still requiring a real Android device. Browser tests do not prove Android installation, startup, native navigation or game compatibility.

## Troubleshooting

### Only three categories appear

Older builds used placeholder data. Use the category-corrected builds linked above, select All, clear the search field and refresh. The panel's categories and releases arrays have different counts.

### Call of Duty appears in the Add list but is absent afterward

The Add list reflects apps installed on the phone. Check whether the original virtual-space home screen actually contains the imported app. Returning from the importer does not prove registration succeeded. Earlier diagnostics found zero registered virtual apps despite the phone-installed listing. This does not establish the cause of every future import failure.

### GitHub shows no releases

A file committed to main does not create a GitHub Release. The commit row can update while the release row continues to say no releases.

### An update will not install

Check package identity, signing identity and accepted version rules. These builds deliberately preserve the base package and version values. The unsigned files cannot be installed until signed.

### The new interface is blank

Check Android System WebView availability and collect startup logs from a test device. Device testing and crash diagnosis are still needed. Do not assume that the browser preview proves the Android host works on every OS version.

## Build source and reproducibility

The category source bundle contains build.py, manifest_ui.py, the Java Activity source, interface assets and regression checks. It excludes the large base APK, decoded base copies and compiler dependencies.

The base APK SHA-256 is 5115006e9fc99dd644105aa24cf70745cc81cfa0716d6b07dbe3a8badfc6ac7f.

The workspace build uses ECJ to compile Java and D8 to create the added DEX. The packaging script changes the label and launcher declaration, retains the base identity and generates unsigned outputs. Compiler paths must be configured for the build machine. Follow the source bundle's README for its directory structure.

The available source archives were uploaded at different stages. Neither archived source download is claimed to reproduce the final GitHub-status APK exactly. Preserve and publish a synchronized source snapshot, dependency versions and checksums before calling the build reproducible.

## Verification completed

Java compilation and D8 generation passed. Android aapt2 read the APK metadata and launcher declarations. Archive integrity checks passed. At the category-fix stage, 1,365 retained original entries were checked byte-for-byte against the base. Browser checks covered seven categories in both editions and an eighth arriving through a simulated refresh, search, filters, offline indicators and responsive layouts.

The final EFREE GitHub screen was checked with simulated file and commit responses matching the observed upload. The existence of the real repository upload was separately confirmed through GitHub. End-to-end Android network behavior and installation have not been verified.

## Remaining engineering work

- Test installation and startup on supported Android devices.
- Verify original virtual-space navigation and app import behavior.
- Diagnose real crash reports and update failures without weakening signing or security checks.
- Publish synchronized source for the latest APK and record dependency versions.
- Improve the GitHub file listing when multiple root files or directories exist.
- Add accessible progress and error states based on observed device behavior.
- Design server-enforced VIP entitlements and payment handling if a paid product is developed.
- Establish maintenance, licensing, privacy and distribution requirements before public release.

Remote game-library injection and security-check bypass instructions are outside this handoff. Functional plugin updates for software the project owns would require a separate design and implementation.
