# Release qualification

Beta 0.0.59 is published as latest from release-metadata commit `0b2bf2b`.
Exactly two assets were uploaded draft-first, with GitHub sizes and SHA-256
digests verified against the qualified local files before publication. Anonymous
latest/manifest and archive byte-prefix checks passed; a complete anonymous ZIP
download was not performed. Development is reopened as the sole active instance
through its root wrapper, using its persistent Data path and 0.0.59 metadata.
No new fatal, plugin-load or personal-path startup issues were found. Personal
program files were read only; its tray instance was gracefully closed for tests.
Unrelated working-tree source changes remain uncommitted and were not included
in the release-metadata commit; the package uses the prepared program files.

Beta 0.0.59 qualified on 25 December 2026 from the prepared Development program
installation, synchronized from the explicitly authorized personal installation.
All 12,475 pre-existing Development Data files were verified byte-for-byte before
runtime startup; neither profile was used as package input. Program files and
root metadata were backed up outside Git before synchronization.

Candidate: 836,388,362 bytes, SHA-256
`4ab95aa393ad2c204d192e3092fa00aae8634bfc9dc5501c4bc7231e0014dad3`.
CleanInstall and real 0.0.58 UpgradeTest startup passed under suffix
`Beta_0.0.59-qualification-20261225-112545`; Data sentinel and old Stats files
were preserved. Qualification now requires built-in Stats/Time Tracking modules
and verifies that retired Stats/Exophase plugins do not load beside them. Ten
remaining extension fixtures loaded. The old qualification expectation for the
retired plugins was corrected after the first startup run.

806 creator and 204 Store/session/wallet checks passed. Updater integration
passed upgrade, forced failure rollback, two-copy retention, Data preservation
and external junction protection. Archive privacy/checksum, matched theme DLLs,
branding, tracking hooks and inherited update/protocol guards passed. Backup and
test logs: Programming/Temp/release-0.0.59-backup-path.txt in the local workspace.

Beta 0.0.58 is published as latest, source `8f37f4b`. Exactly two assets were
uploaded draft-first and verified against local sizes and GitHub SHA-256 digests
before promotion. A full anonymous application download, public manifest and
archive prefix all match the qualified candidate. Gallery 2.0.7, Screenshots
Gallery 0.1.4 and Exophase 0.2.10 (source `0ddb00c`) are published, and their
complete anonymous downloads match local checksums. Catalog `0f79fa3` verifies
all twelve artifacts and exposes the three versions through its immutable public
URL; raw main was still serving the previous cached versions immediately after
publication.
Development is reopened through its root wrapper with the persistent Data path.
All three new extension versions loaded and normal imports completed without
new core fatal/unhandled/plugin-load failures. Release metadata/footer and the
three manifests were backed up under Data/Recovery/ManualFixes/
`release-0.0.58-20261104-185937` before updating. Packaged extension modules match
the already tested Development modules byte-for-byte. The new retention updater
is installed there. Personal program files were not changed.

Beta 0.0.58 qualification passed on 4 November 2026. Candidate SHA-256:
`3a2fb271d9b327d2975d1bc821ac7bcb4fe32880ae293d41bba328deae4dc52d`
(441,008,726 bytes). Clean startup loaded all twelve extension fixtures,
including Gallery 2.0.7, Screenshots Gallery 0.1.4 and Exophase 0.2.10.
The real 0.0.57 upgrade preserved Data and the installed old Stats files.
Qualification suffix: `Beta_0.0.58-qualification-20261104-185643`.
All 155 actual-WPF/profile/mirror/time checks passed against the release package
modules. Updater integration passed successful upgrade, two-copy retention by
UTC timestamp, old failed-snapshot cleanup, rollback without pruning, Data and
unrelated Recovery preservation, and external junction-target preservation.
Archive privacy/checksums, inherited update/protocol guards, shell branding,
tracking core/helper and matching three theme DLLs passed. No personal files
were changed and persistent Development Data was not used for fresh testing.

The three coordinated extensions are rebuilt from pinned public baselines with
original licenses preserved; paused dirty source changes remain excluded.
Use Extensions `build/New-EditionMirrorPackages.ps1 -ExtensionName
Exophase,GameGallery,ScreenshotsGallery`. HLTB 1.2.6, Stats 0.1.5 and Trophies
0.1.2 remain current. The existing optional bridge API remains unchanged.

Beta 0.0.57 is published as latest, source `e3e9fa6`, with exactly two verified
assets. Upload sizes and GitHub digests match the qualified files. A complete
anonymous application ZIP download also matches SHA-256
`5360f29f670dbc32fb44d77f29d4165feb34f475ec08e624b190c12c4cc8d191`.
The public manifest and archive prefix were independently checked. All five
coordinated extension releases (source `356ec31`) were uploaded draft-first,
verified, published, and fully anonymously downloaded with matching checksums.
The 12-entry catalog `909d709` validates all local artifacts; the immutable
public catalog exposes the five new versions. Raw main was temporarily cached
at its previous versions during immediate verification.
Development was backed up under Data/Recovery/ManualFixes/
`release-0.0.57-20261104-124544`, updated to released program files/extension
packages and footer version, and reopened through its root wrapper. Sole engine
uses the persistent Development Data path; all five new plugin versions loaded,
normal imports completed, no core fatal/unhandled/plugin-load failures. Existing
Xbox unavailable-title warnings are unchanged. Personal files remain untouched.

Beta 0.0.57 qualification passed on 4 November 2026. Candidate SHA-256:
`5360f29f670dbc32fb44d77f29d4165feb34f475ec08e624b190c12c4cc8d191`
(441,004,798 bytes). Clean installation loaded all twelve extensions, including
coordinated Game Gallery 2.0.6, Screenshots Gallery 0.1.3, Stats 0.1.5,
HowLongToBeat 1.2.6 and Exophase 0.2.9. Trophies remains 0.1.2.
Real 0.0.56 upgrade preserved the Data sentinel and existing Stats program files.
Forced updater failure/rollback preserved Data. Qualification suffix:
`Beta_0.0.57-qualification-20261104-124157`. All 138 isolated edition/editor/
mirror checks pass against the actual release adapters, including absent-host
fallback, unique identities, shared counters and independent resource snapshots.
Archive privacy/checksums, branding, matching theme DLLs, tracking helper and
disabled inherited update channel passed. A first startup attempt refused an
active Development engine; Development was gracefully closed before the passing
run. Personal files were not changed.

The five extension packages are reproducible from pinned, checksum-verified
public baselines through Extensions `build/New-EditionMirrorPackages.ps1`,
`shared/EditionMirrorBridge`, and the app's guarded `tools/EditionMirrorExtensions`.
The bridge uses optional host reflection so older hosts retain independent-page
behaviour. Original licenses are preserved. No installed extension or live Data
was used as an extension build input. Paused Screenshots/Steam Library changes
are excluded. Public promotion and download verification are recorded below.

Beta 0.0.56 qualification passed on 3 November 2026. Candidate SHA-256:
`0eed8cf96cf0a80c0e7b3e1161afa8263e5d0e9532d59136be575aec61f6ec6c`
(440,967,668 bytes). Clean installation loaded all twelve extension fixtures,
including Trophies 0.1.2. Real 0.0.55 upgrade preserved the Data sentinel and old
Stats installation. Forced updater failure/rollback also preserved Data. Suffix:
`Beta_0.0.56-qualification-20261103-144921`. Startup paths, archive privacy,
checksums, inherited update/protocol guards, tracking helper/core, matching three
theme DLLs and shell icon branding passed. 77 isolated edition/copy/sharing/
dispatcher, 165 Trophies, 65 Details and 72 Collection checks passed for this
change. No personal files or persistent Development Data were used as fresh
installation fixtures. An initial startup-test attempt correctly refused while
the personal tray instance was running; the user exited it before the passing
qualification run.

Trophies 0.1.2 source `411864c` and catalog `02097ac` are published. Extension
package SHA-256 `0e7e8ea1de4d0dc9177d6eefa84b1d74d6921e49b96e0dae5448ada0a0531e27`,
59,374 bytes. Both uploaded asset digests/sizes were validated before promotion;
twelve catalog artifact records validate. Osiris Beta 0.0.56 is published as latest, source `5f38847`. Exactly two assets;
uploaded size/digests match the qualified files. The archive uploaded in 50s and
the manifest in under 1s. Anonymous latest endpoint, manifest and a byte-for-byte
archive prefix were verified. This is not a completed full anonymous ZIP download
hash claim. Trophies' complete anonymous package download was SHA-256 verified,
and the public catalog exposes 0.1.2.

Beta 0.0.55 qualification passed on 2 November 2026. Candidate SHA-256:
`322c628c948195f022f5d1bbfb9fec8b02f4502e4fdeff81ef7c5d2a113e5723`.
Clean installation loaded all twelve current extension fixtures. Real upgrade
from 0.0.54 preserved the Data sentinel and existing Stats files. Forced updater
failure rolled back without changing Data. Suffix:
`Beta_0.0.55-qualification-20261102-204004`. Package privacy, checksums, matched
tracking helper/core, identical theme DLL copies, shell branding and inherited
update/protocol guards passed. No extension packages/catalog changed.

Passed 55 isolated edition/profile/copy/metadata-dispatch checks, 46 native
action/lifecycle/UI checks, 687 host/settings, 65 Details, 72 Collection, 27
responsive and 33 legacy compatibility checks. Startup metadata's background
event now obtains MainWindow only on the application dispatcher; a regression
uses an unshown WPF window and a background task. Development completed normal
Steam/Xbox import and install-size scan with no fatal/unhandled/errors, without
the earlier `--nolibupdate` workaround. Its reusable Data was preserved. Personal
installation was not used or modified.

Beta 0.0.55 is published as latest, source commit `649cbd8`. Uploaded asset sizes
and GitHub SHA-256 digests matched the local qualified files before promotion.
Anonymous latest/manifest requests passed, and a public archive byte range
matches the qualified ZIP. Full anonymous archive downloads stalled on the local
connection and were stopped; a completed anonymous full-file hash check is not
claimed. The whole-asset GitHub digest does match the qualified package hash.
The initial VPN-bound upload was slow; the direct retry completed in about a
minute. No delta/CI transport was published. Development is reopened normally
with its original Data and updated 0.0.55 root/footer version. Extensions and
personal installation remain unchanged.

Beta 0.0.54 qualification passed on 25 October 2026. Candidate SHA-256:
`93b3145619ae3ff4719f370b5b661cc1fd9ec64495bd2ca0d0c1f4ecfb4273de`.
Clean installation loaded all 12 coordinated plugins. Upgrade from 0.0.53
preserved Data sentinel and old Stats extension files; forced rollback passed.
Suffix: `Beta_0.0.54-qualification-20261025-155009`. All shell icon aliases
match the executable icon byte-for-byte, and both engines' native icon groups
match all nine accepted frame sizes. Inherited updates remain disabled.
687 host checks, 65 Details layout checks, 72 collection checks and 27 responsive
layout checks passed against the Development runtime. Existing extension package
versions remain unchanged. Personal installation was closed by the user for
shared-IPC safety; its files were not modified.

Beta 0.0.54 is published as latest, source commit `bdafc90`. Both uploaded
asset sizes and GitHub SHA-256 digests were verified before draft promotion.
Development was reopened through its root wrapper with the original Data path;
startup completed without fatal/unhandled/plugin load failures. Extension
packages/catalog are unchanged. Anonymous manifest and full package downloads
both match the local SHA-256 checksums.

Beta 0.0.53 qualification passed on 22 October 2026. Candidate SHA-256:
`644e238e0adea5e06e1d1272a85853a23f6abd32585b31b4ce9539d458011fbe`.
Clean installation loaded all 12 coordinated extensions including Fun Games
0.3.2. Real 0.0.52 upgrade preserved the Data sentinel and existing Stats files;
forced updater failure restored the previous payload without changing Data.
Qualification directories: `Beta_0.0.53-qualification-20261022-171650` under
CleanInstall and UpgradeTest. Passed 685 theme/font/navigation checks, 52 Details
card editor checks, 27 responsive layout checks, Details lifecycle/artwork
cleanup and 1,436 Fun Games model/WPF checks. Package privacy/checksum tests
passed; inherited program updates remain disabled. Built from prepared
Development App while theme source remains in the legacy ThemeSource tree.
Fun Games is original MIT code with Lucide ISC notices; its five-file package
contains no live roulette files, local library artwork, profile or credentials.
No personal installation was used or modified.

Beta 0.0.53 and Fun Games 0.3.2 are published. GitHub uploaded asset sizes and
SHA-256 digests match the local artifacts, and the public latest app endpoint
points to 0.0.53. Anonymous Fun Games package download matches its checksum;
both immutable and raw-main catalogs expose all 12 public entries. The optional
live host suite hit GitHub's anonymous API rate limit after release verification;
the 685 isolated checks remain passing. Full application anonymous-download
verification subsequently completed and matches the candidate SHA-256.
Development was reopened with
its original Data and Fun Games 0.3.2; personal installation remains untouched.

Build candidates with `build/New-OsirisRelease.ps1` from the prepared Development
installation. Its persistent Data profile must never be cleared or included in
the release archive. The builder verifies disabled inherited program updates,
branding, privacy exclusions, release metadata and checksums.

`build/Test-ReleaseCandidate.ps1 -Version Beta_0.0.52 -PreviousVersion Beta_0.0.51`
creates fresh qualification directories under `Programming/Sandbox/CleanInstall`
and `Programming/Sandbox/UpgradeTest`. It checks the candidate archive, loads the
coordinated packages for all 11 catalogued extensions, verifies every expected
plugin version, tests root-wrapper
startup, and applies the real candidate through the updater while verifying
preservation of existing Data and extension files. Extension fixture versions
in the script must be updated when qualifying later coordinated releases.

Close the in-scope Development installation gracefully before startup tests.
The native IPC channel is shared: tests refuse to run when another engine is
active. Only root Osiris.exe wrappers launch the application. Startup logs are
under Data/logs. Reopen Development after testing; do not modify the personal
acceptance installation as part of public release qualification.

`updater/tests/Test-Updater.ps1` additionally exercises forced rollback. Its
isolated fixtures now default to a unique UpgradeTest directory and refuse to
overwrite existing directories. Neither test deletes an existing profile.

Upload an application draft first using `build/Publish-OsirisRelease.ps1` without
`-Publish`. Verify both uploaded assets' sizes and GitHub SHA-256 digests before
publishing the completed release as latest. Publish coordinated extensions
through their repository's verified draft-first publisher, then promote the
matching catalog entries. Confirm anonymous downloads against checksums.
GitHub's raw main catalog endpoint can cache the previous revision for up to
five minutes; an immutable commit URL verifies the published catalog immediately.

Beta 0.0.50 qualification passed: 231 theme checks, 92 Stats insight/settings
checks, 17 synthetic screenshot collector checks, 36 viewer presentation checks,
clean startup, real 0.0.49 upgrade with Data preservation, and forced rollback.

Beta 0.0.52 qualification passed on 2026-10-19: 583 theme/settings/update checks,
69 Exophase, 76 HowLongToBeat, 110 Stats insights, 160 Trophies,
23 synthetic screenshot collector, 39 screenshot presentation, 30 extension
navigation, 5 IGN fixtures, 5 Steam metadata matching (including read-only live
search), 11 time-only action tracking and 6 disposable uninstall checks.
Clean and real Beta 0.0.51 upgrade startup loaded all 11 catalogued extensions.
Existing Data and the old Stats extension survived the update; forced updater
failure restored the previous payload and retained Data. Qualification directories:
`Beta_0.0.52-qualification-20261019-152724` under CleanInstall and UpgradeTest.
Package SHA-256: `0f56dd6a70abdce57c122c95574d61d2c2c764a43d2e61b3ce59a17efdc0f9dc`.
The builder used the prepared Development runtime while theme source consolidation
remains incomplete; settings/font/navigation source is still in the workspace's
legacy ThemeSource tree. No private profile is part of the release.
The inherited IGN AngleSharp 0.9.9 NU1902 advisory remains unchanged.

Beta 0.0.52 and all eight coordinated extension releases are published. Both
application asset sizes and GitHub SHA-256 digests were checked before draft
promotion. Anonymous full application and extension package downloads match
their manifests. The public latest application endpoint and both immutable and
raw-main extension catalogues match all 11 expected versions/checksums. The
live host suite passes 586 checks. Development was reopened through its root
wrapper with the original persistent Data path; startup fatal/unhandled/plugin
error checks passed. The personal installation was not modified.

Beta 0.0.51 qualification passed: 231 theme/update checks, 33 edition/grid-options/
starting-page checks, 51 collection checks, 24 screenshot-folder/editor checks,
27 responsive Details checks, Details lifecycle/artwork policy, 156 Trophies
checks and 64 Exophase checks. Clean startup loaded all seven coordinated
extension versions. The real 0.0.50 -> 0.0.51 updater preserved the Data sentinel
and old Stats installation; forced apply failure restored the previous payload
without changing Data. Qualification directories use the suffix
`Beta_0.0.51-qualification-20261007-172219`. Xbox's read-only bridge builds cleanly;
its live-account trophy access remains acceptance-test work, not a qualification claim.

The four coordinated releases are published. GitHub asset sizes and digests,
anonymous extension downloads, the public latest app manifest, and both the
immutable and raw-main extension catalogues were verified. Live host update
validation passes with 234 checks and 11 public catalogue entries. Application
package SHA-256: `1fe454c047cce058c822791a52e5ed8962760d2c15c404c129a1f544599bfaa9`.
