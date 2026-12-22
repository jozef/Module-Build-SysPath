# Module::Build::SysPath install fixes

## Ticket Context

- Source: `jsss` packaging follow-up. Both failures were reported on
   2026-12-16 with Module::Build::SysPath 0.22 at `00cef8b`, Sys::Path 0.17,
   and Module::Build 0.4234. See [Reproduction](#reproduction).
- Goal: make installer destinations consistent and avoid the observed
   post-copy failures caused by an unavailable conffile checksum registry.
- Proposed design: reject conflicting overrides for managed install
   destinations, skip the registry for installs with zero selected
   conffiles, and check the registry directory early for real installs with
   selected conffiles. See [Decision Log](#decision-log) for alternatives.
- Acceptance under the proposed design:
   - `perl Build.PL` and `./Build install` reject conflicting `datadir` and
      `sysconfdir` overrides with a diagnostic naming the type, supplied
      destination, and configured destination. Rejection precedes install
      writes. A previously edited conffile stays intact.
   - A matching destination and ordinary Module::Build destinations such as
      `lib` still work. Staging uses `--destdir` and installed `SPc.pm`
      contains final runtime paths without the staging root.
   - A real install without selected conffiles completes without opening
      or creating the checksum registry or its lock.
   - If the directory preflight is approved, a missing or inaccessible
      registry directory fails before installed files, directories, or
      conffile backups change. The error names the directory. A staged
      install bypasses the registry, even when it contains conffiles.
   - With a usable registry, successful real installs record checksums and
      preserve existing conffile upgrade, mode, owner, and SPc behavior.
- Scope is this repository. The `jsss` documentation update depends on
   `jsss` requiring a release with the fix and is tracked below.

## Code Context

- `lib/Module/Build/SysPath.pm`, `new`. After `SUPER::new` consumes the
   configure options, the loop uses Sys::Path to set both the install
   destinations and `spc.path`. It also records `configuration_files`,
   `payload_destinations`, `writefiles_in_system`,
   `create_folders_in_system`, and `installed_file_modes` with that root.
   `prefix` and `localstatedir` supply SPc accessors but are skipped as
   copy destinations. The proposed guard covers the actual destinations
   managed by this loop.
- `ACTION_install`. Module::Build 0.4234 reloads saved properties in
   `resume`, then applies action arguments through `cull_args`. Its
   `install_destination` uses the effective `install_path` for the
   copy. Compare it to the saved roots before build dependencies or target
   mutations. Those roots also describe the notes in a build configured
   before the fix. Compare un-staged roots and handle empty overrides so
   they cannot silently fall through to a different copy destination.
- Under the rejection design, distinguish an absent configure option from
   an empty value. Compare nonempty paths using the existing `Path::Tiny`
   normalization in the distribution context. At install time, use the
   saved `spc.path` roots and `spc.path_types` list, excluding `prefix`
   and `localstatedir`. Reject an empty override. When an override matches,
   set the copy destination to the saved absolute spelling, including
   for an equivalent relative option and with staging enabled. Leave
   standard Module::Build destinations configurable.
- Sys::Path 0.17 `install_checksums` opens a persistent lock for both reads
   and writes. A read of an absent registry initializes the JSON file.
   `changed_since_install` calls that API. The canonical directory is
   `Sys::Path::SPc->sharedstatedir/syspath`, independent of the application's
   SPc paths and the staging root.
- Guard the final checksum write with the nonempty conffile map and retain
   the existing `destdir` condition. If approved, check the directory from
   the selected `configuration_files` notes before conffile comparisons
   or install writes. Check directory type, write permission, and search
   permission for the installer. The check is observational. Sys::Path
   still owns locking, decoding, and atomic replacement. Lock or JSON
   errors, filesystem changes between the check and write, and other I/O
   failures can still abort installation. The preflight makes no rollback
   guarantee for those cases.
- Use the installed sources for Module::Build 0.4234 (`new`, `resume`,
   `install_destination`, `install_map`) and Sys::Path 0.17
   (`changed_since_install`, `install_checksums`) as planning evidence.
   Verify the implementation uses APIs compatible with the minimum
   Module::Build declared in `Build.PL`.
- Existing worktree edits cover the agent skill's Dist::Zilla migration,
   `Changes`, `MANIFEST.SKIP`, and `AGENTS.md`. Preserve them. Update the
   module POD, regenerate `README`, and update the shipped skill's
   `SKILL.md` and `references/example.md` for the agreed behavior.

## Test Context

- Use the real `Build.PL` and `Build install` entry points with temporary
   copies of `t/tdirs/Acme-Test-SysPath`. Follow the subprocess,
   path-redirection, and read-only fixture patterns in `t/06-file-modes.t`.
   Use a focused integration test and add it to `MANIFEST` if it is new.
- The fixture selects conffiles in two ways. For the zero-conffile case,
   remove the fixture's explicit `conffiles` declaration and exclude the
   implicit `sysconfdir` payload in the copied fixture. Keep an ordinary
   payload and verify it and the rewritten SPc were installed.
- For each path type, exercise both configure-time and install-time
   options. Use fresh destinations for rejection, then cover a preexisting
   edited config on the alternate path, checking file contents, backups,
   and registry. Test an empty and an equivalent relative override at each
   entry point. For an accepted override, check the installed file and the
   runtime SPc path. Cover a standard `lib` override, plus staged copies
   with equivalent and conflicting managed overrides. Exercise a build
   configured without the new guard to confirm its saved paths still work.
- For registry tests, exercise a missing directory with and without
   conffiles, a staged install with conffiles and no registry directory,
   and a successful real install with a writable directory. Also install
   without conffiles into a fresh root with an empty registry directory.
   Assert that the JSON file and lock both remain absent. For an approved
   preflight, assert that the missing-directory failure leaves the target
   tree untouched. Test permission failure as an unprivileged user, or
   record the skip when effective permissions cannot reproduce it.
- Clear `PERL_MB_OPT`, set `MODULEBUILDRC=NONE`, bound the first harness
   run with `ulimit -v 1000000` and `timeout -s KILL 300`, and ensure
   forked children terminate via `exec` or `POSIX::_exit`. Run with a
   temporary hostile `PERL_MB_OPT=--install_base DIR` and verify that
   `DIR` stays empty. Existing regression coverage lives in
   `t/01_Module-Build-SysPath.t`, `t/02_path-handling.t`,
   `t/03-spc-rewrite.t`, `t/04-install-failure-detection.t`,
   `t/06-file-modes.t`, and `t/07-file-owners.t`.
- Planning validation uses `mdtidy --inplace TODO.md`, diff inspection,
   and `mdtidy TODO.md`. The integration results below are from the
   original report. Baseline, red, and green runs are pending.

## Decision Log

The owner approved both recommended policies with “sounds good, go”.
The scope and validation plan remain as reviewed.

1. **Managed destination overrides.** Reject a conflicting override at either
   entry point to close the conffile overwrite path. Relocation would require
   coordinating every consumer of the destination.
1. **Registry directory preflight.** Skip the registry for zero conffiles.
   Require a searchable, writable directory before real installs with
   conffiles, including when a distribution requests the directory with a
   marker. Creating the registry directory belongs with Sys::Path.

## Plan

- [x] Review the reproduction and trace how both entry points reach the
      copy, conffile, and checksum code.
- [x] Initial plan review with judge model on the proposed design.
      Incorporated the destination and registry test corrections.
      `(/plan-review)`
- [x] Consolidate the reviewed proposal and regression cases into this plan.
      `(/todo-driven-development)`
- [x] Record the owner's two policy choices and obtain approval of the
      resulting implementation plan. Replan and review any material change
      from the proposed design before approval.
- [x] Run the existing suite under the integration harness limits and
      record the baseline, including environment-dependent skips.
      `(/test-driven-development)`
- [x] Add failing destination regression cases from Test Context. Confirm
      the failures demonstrate the ignored or partially applied override.
      Add the configure-time guard before replacing any effective options
      and the install-time guard before the build dependency. Rerun the
      focused cases and the existing path, SPc, conffile, and mode tests.
      `(/test-driven-development)`
- [x] Add and run the zero-conffile regression against the current code.
      Guard the final registry update on a nonempty conffile map and rerun
      the focused tests plus existing conffile integration tests.
      `(/test-driven-development)`
- [x] Add failing cases for the approved directory preflight and early
      failure, with successful real and staged installs as controls. Add
      the pre-copy guard and confirm the failed preflight leaves installed
      targets and the registry untouched. Record any permission test skip.
      `(/test-driven-development)`
- [x] Review the changed tests for consolidation while preserving coverage
      of each distinct failure. Rerun focused tests, the hostile-option
      check, and `prove -l t` under the repository harness limits. Record
      commands, results, and remaining gaps.
      `(/test-driven-development)`
- [x] Document the approved behavior in the main module POD and regenerate
      `README` with `perl Build.PL && ./Build distmeta`. Update the local
      skill's `SKILL.md` and `references/example.md` against the green
      implementation. Add an entry to the existing Unreleased section in
      `Changes`. Run `podchecker`, the required Markdown checks, and
      focused behavioral checks of the updated skill. Inspect the full
      diff including metadata output and run bounded `./Build disttest`
      to verify the shipped test and documentation.
      `(/writing-documentation,/technical-writing,/writing-skills)`
- [x] Final review with judge model covering both entry points, saved
      configuration, staging, conffile integrity, dependency compatibility,
      documentation accuracy, and production risk. Evaluate test suite reduction
      while preserving distinct failure protection. Record and validate
      corrections.
      `(/code-review,/risk-assessment,/test-driven-development,/technical-writing,/writing-skills)`
- [x] Review the task history and Decision Log for durable documentation or
      workflow gaps. Record any validated documentation updates and
      skill-improvement handoffs.
      `(/writing-documentation,/technical-writing,/writing-skills,/prompt-writing)`

Implementation is sequential. Both fixes change `ACTION_install` and share
a subprocess fixture and verification runs. The documentation consumes the
final tested behavior. Independent reviews are warranted because the copy
path can overwrite user-edited configuration.

## Implementation evidence

- Baseline: `(ulimit -v 1000000; timeout -s KILL 300 prove -l t)` passed
   six files. `t/07-file-owners.t` alone failed at `chgrp 65534: Invalid
   argument`. The sandbox GID map contains only GID 1000. The bounded
   `prove -l t/07-file-owners.t` rerun outside the sandbox passed all eight
   top-level tests.
- Registry preflight red: bounded `prove -l t/08-install-options.t`
   failed both early-failure cases. Missing and non-writable directories
   failed at the lock open after copying, with `No such file or directory`
   and `Permission denied`, respectively.
- Registry preflight green: bounded `prove -l t/01_Module-Build-SysPath.t
   t/06-file-modes.t t/08-install-options.t` passed three files and 12
   top-level tests, including the non-writable directory case.
- Test review consolidated alternate-tree assertions into a directory
   comparison that detects both payloads and backup variants. Retained
   separate zero-conffile cases for post-copy errors and successful reads
   that would initialize the registry. Retained both entry points and the
   staged relative path case because they exercise different option
   consumption and staging behavior.
- After consolidation, bounded `prove -l t` passed outside the sandbox
   (eight files, 45 top-level tests). Bounded `prove -l t/08-install-options.t`
   with `PERL_MB_OPT="--install_base $hostile_install_dir"` passed six
   top-level tests and the temporary hostile install directory stayed empty.
- Module::Build 0.3800 as bundled with Perl 5.14.2 implements the same
   no-argument `install_path` map accessor and destination precedence.
   Integration runs used 0.4234.
   [Perl 5.14.2 source](https://github.com/Perl/perl5/blob/v5.14.2/cpan/Module-Build/lib/Module/Build/Base.pm#L4621)
- Skill behavioral check uses fresh GPT-6 Luna contexts for the baseline
   and revised packaging-diagnostics scenario. Baseline could not determine
   the managed override precedence and gave the wrong missing-registry
   outcome for a conffile install. The revised guidance passed both
   scenarios. The separate Dist::Zilla migration exercise did not complete
   on Luna and was repeated in a fresh Terra context.
- Saved build check: staged the HEAD copy of the builder in a temporary
   library, configured the real Acme fixture with that library and the
   temporary system root, then ran `Build install` with the revised
   library preloaded. The ordinary data file and checksum registry were
   both installed. Both subprocesses were bounded with `prlimit`.
- `podchecker lib/Module/Build/SysPath.pm` passed. The same three
   whitespace-only paragraph warnings occur in the HEAD source.
   `perl Build.PL && ./Build distmeta` regenerated the README without
   metadata changes. `mdtidy` passed for both updated skill files.
- The final Linux path comparison refactor passed bounded
   `prove -l t/08-install-options.t`. The final bounded
   `./Build disttest` outside the sandbox passed eight files and 45
   top-level tests.
- Final review found no installer defect. The review follow-up extended the
   existing permission test to exercise a writable, non-searchable
   directory separately. Removing just `-x` from a scratch module copy
   made only the new case fail, with late copy and lock failure. Bounded
   `./Build disttest` then passed eight files and 46 top-level tests with
   both permission cases run. The review's POD and skill clarifications
   were also applied and validated.
- The Dist::Zilla migration exercise is separate from the install
   diagnostic. GPT-6 Luna did not finish the migration. GPT-6.1 Terra
   produced a build, and the staged SPc paths, tarball contents, and
   metadata links checked out. Its unchanged `.gitignore` still hid
   `Build.PL` and `MANIFEST`, so the exercise did not pass its full
   grading criteria. No causal link to the install-guidance change was
   established.
- A first wording pass after final review led a fresh Luna candidate to
   infer that repeating the same override across commands made it valid.
   The final skill identifies Sys::Path as the reference for each check
   and explicitly covers repeating a conflicting value. A fresh Luna run
   passed both scenarios with that wording.
- Markdown tool finding: `mdtidy /tmp/syspath-mdtidy-link-repro.md`
   reports MD034 for a URL in an inline link whose label spans two
   lines. The expected result is no bare-URL report. Running
   `mdl /tmp/syspath-mdtidy-link-repro.md` returned success. The TODO
   uses a single-line link instead and passes `mdtidy`.
- Destination red: bounded `prove -l t/08-install-options.t` failed all
   three subtests. Configure accepted conflicting destinations, install
   copied to the alternate roots and overwrote the edited configuration,
   and a relative override copied outside the staging tree.
- Destination green: bounded `prove -l t/01_Module-Build-SysPath.t
   t/02_path-handling.t t/03-spc-rewrite.t t/06-file-modes.t
   t/08-install-options.t` passed five files and 30 top-level tests.
- Zero-conffile red: the first bounded focused run exposed a fixture edit
   matching the inner array bracket. After correcting that edit, the
   missing-directory case failed at the checksum lock after copying and
   the existing empty directory case created the registry.
- Zero-conffile green: bounded `prove -l t/01_Module-Build-SysPath.t
   t/06-file-modes.t t/08-install-options.t` passed three files and 10
   top-level tests.

## Deployment / Go-to-Production

When `jsss` requires the released fixed version, update its
`docs/jsss/development.md` note about `--install_path` to match the
released behavior. Its current `Build.PL` minimum is 0.20. The version
change and documentation follow-up belong to the `jsss` repository.

## Reproduction

The following setup is retained from the original report. It redirects
payloads and the checksum registry under a fresh temporary directory.
Run it from the repository root.

```sh
R=$PWD; T=$(mktemp -d); cp -r t/tdirs/Acme-Test-SysPath "$T/dist"
unset PERL_MB_OPT
export MODULEBUILDRC=NONE PERL_MM_USE_DEFAULT=1 SYSPATH_TEST_ROOT="$T/system"
cat > "$T/dist/TestPaths.pm" <<'PERL'
use Sys::Path::SPc; use File::Spec; no warnings 'redefine';
for my $type (Sys::Path::SPc->_path_types) {
    no strict 'refs';
    *{"Sys::Path::SPc::$type"} = sub {
        File::Spec->catdir($ENV{SYSPATH_TEST_ROOT}, $type);
    };
}
1;
PERL
run() { prlimit --as=2147483648 -- \
  perl -I"$R/lib" -I"$R/t/lib" -I"$T/dist" -MTestPaths "$@"; }
mkdir -p "$T/system/sharedstatedir/syspath"
cd "$T/dist" && run Build.PL --install_base="$T/system/perl"
```

### Destination overrides

Use fresh setup for separate cases. For the configure-time case, add
`--install_path "datadir=$T/alt"` to the last setup command, then run
`run Build install`. For the action-time case, use the unmodified setup.

```sh
run Build install --install_path "datadir=$T/alt"
find "$T/alt" -type f
rg 'sub datadir' "$T/system/perl/lib/perl5/Acme/Test/SysPath/SPc.pm"
```

| Call | Copy destination | Installed SPc path | Exit |
| --- | --- | --- | --- |
| `Build.PL`, `datadir` | Default | Default | 0 |
| `Build install`, `datadir` | `$T/alt` | Default | 0 |
| `Build install`, `sysconfdir` | `$T/altc` | Default | 2 |

For the third row, run
`run Build install --install_path "sysconfdir=$T/altc"`. The copy
succeeds before `_apply_install_modes` fails on the missing default
path. A file left at the default path by a normal install lets that
`chmod` succeed. Editing `$T/altc/acme-test-syspath.cfg` and repeating
the alternate install overwrote the edit without a prompt or an
`-old` backup.

### Checksum directory

Repeat setup without the `mkdir` line and run `run Build install`. For
the zero-conffile variant, apply the fixture changes in Test Context
before configuring. The missing-directory run failed after writing
modules, copying payload, and rewriting SPc.

| Selected conffiles | Registry directory exists | Exit |
| --- | --- | --- |
| Yes | Yes | 0 |
| Yes | No | 2 |
| No | Yes | 0 |
| No | No | 2 |

```text
failed to open checksum lock file "…/sharedstatedir/syspath/install-checksums.json.lock": No such file or directory
```

Sys::Path ships a marker for this directory in `varlib/syspath/.exists`.
The original report also observed a post-copy lock failure with
`Permission denied` and exit 13 when the conffile install ran without
write access to the registry directory.

## Initial plan review

**Verdict — SIMPLIFY.** Retain the proposed approach, tighten the
destination invariant and its tests, and resolve the two owner decisions
before approving implementation.

Reviewed SHA-256
`3bb51152eff4d5de1b4e2458aebc15ffe756dacd5de3e3f4129857efe39ceb66`
against the original report, the module, the existing staged-install
tests, and the installed Module::Build 0.4234 and Sys::Path 0.17 sources.
This review used source inspection. Integration cases and compatibility
with Module::Build 0.38 remain implementation-time validations.

The objective is to prevent a copy from diverging from the configured
conffile handling and to avoid the reported late registry failures.
Use the existing saved SPc roots as the reference for managed
destinations, gate checksum access on selected conffiles, and add an
early directory check if the owner accepts the prerequisite. Relocation
would change every destination consumer and requires a separate design.
The changes share an install action and test fixture, so sequential
implementation avoids overlapping writes and duplicated fixture work.

### Required corrections

- **Code Context and Test Context, destination overrides.** Pin the
   actual copy destination to the saved spelling after an override
   compares equal. Module::Build's `install_destination` uses truthiness
   and `install_map` consumes the result for every copy, including
   staged copies. An empty value can fall through, and an accepted
   relative value can still reach the copy or staging code in relative
   form. At configure time, distinguish an absent entry from a supplied
   empty entry. At install time, use the roots already serialized in
   `spc.path` and the saved list of managed types, excluding `prefix`
   and `localstatedir`. Make empty input and an equivalent relative
   input explicit cases through the real entry points. Assert the
   diagnostic and untouched destinations for rejection, and the actual
   copied path and installed SPc runtime path for acceptance.
- **Test Context, zero conffiles.** An install with a missing registry
   directory exercises the reported failure, but a silently caught
   registry error could also pass. Use the same zero-conffile fixture
   with an existing empty registry directory and assert that neither
   the JSON file nor the lock appears. Sys::Path 0.17 creates both on
   its first successful read. This covers the acceptance criterion
   that the install leaves the registry alone.

### Owner decisions

Confirm rejection versus relocation and whether conffile installs
require the registry directory to exist before the install creates
requested folders. The latter affects distributions that select
conffiles and request that directory with a marker. A directory check
addresses missing and inaccessible directories. It cannot guarantee
that a later lock open or JSON replacement succeeds.

### Follow-up

The reviewer verified both corrections in revision
`e6bfd25edbe48fa6111cd7b7703bdc2a9e6fc012583f01137eae0b2b6a6b97ad`
and reported no further changes to the proposed design. The owner
subsequently approved both recommended policies.

## Code-Review Plan

### Final review

- Reviewed the tracked diff against the verified `origin/master` merge base
  `00cef8b009287dc7889be022cc37d8d9d4074782` and the new integration test.
  No executable defect found within the approved scope.
- Both entry points check managed destinations. The install action restores
  canonical managed paths from saved SPc properties before invoking the build
  or touching install targets. The Module::Build accessor returns the live map.
  Baseline-generated state was exercised by the implementation validation.
  Managed path comparison accepts normalized absolute paths and the direct
  relative spelling. Physical aliases and arbitrary parent-directory detours
  are outside the verified forms.
- Staging and live installs without selected conffiles skip the registry.
  Real installs with conffiles check the directory before target changes.
  The existing checksum write remains after copying, SPc rewriting, ownership
  restoration, and mode application. Lock-file and JSON errors, space
  exhaustion, and permission changes after the check can still cause partial
  installs. This check is a directory prerequisite, rather than a transaction.
- Test subtraction assessment. Keep configuration and install rejection
  assertions because their guards run in different entry points. Keep both
  zero-conffile registry states because the absent case detects unexpected
  dependency and the present case detects initialization. Keep the staged
  matching/lib-override test because existing SPc tests do not exercise that
  combined path. Keep the missing-directory retry and checksum assertion
  because early refusal alone could pass if successful checksum writes were
  accidentally removed. No whole scenario can be dropped on this evidence.
- Test improvement for owner consideration at `t/08-install-options.t:180`.
  Parameterize the directory-permission scenario with mode 0500 and mode 0600
  under an identity for which those modes isolate `-w` and `-x` respectively.
  The present suite would pass after deleting the searchability check.
  Preserve the diagnostic and untouched-target assertions for both variants.
- Prose follow-up for owner integration at `lib/Module/Build/SysPath.pm:636`
  and `docs/skills/perl-module-build-syspath/SKILL.md:93`. Explicitly state that
  matching destinations are accepted and empty values are rejected. In the
  registry paragraph refer directly to the `syspath` directory. Regenerate
  README for any POD change and recheck skill behavior if skill text changes.
- Independent validation passed for the full POD rendering, module syntax,
  and bounded `prove -l t/08-install-options.t` (six top-level tests).
  The implementation validation reported both the full suite and disttest
  green outside the sandbox. The sandbox could not exercise real group
  preservation because gid 65534 was unmapped. No repository Perl::Critic
  configuration was found at `utils/perlcriticrc`.
- Focused skill diagnosis failed on the old text and passed on the revised
  text in fresh GPT-6 Luna contexts, per recorded validation. The separate
  Dist::Zilla migration rerun remains pending in this review's evidence.
- No new library dependency, complexity refactoring, reusable helper, or
  removed deferred-work marker identified. No production changes executed.
  The existing release-dependent jsss follow-up is the deployment handoff.
  Review used zero additional questioning probes.

## Risk Assessment

### Risk

Significant. A live conffile install can block on a missing or inaccessible
registry directory. A registry write failure after preflight can still leave
installed files and checksum state out of sync.

### Impact

One destination tree per install. Early refusal leaves install targets
untouched. A late registry failure requires repairing registry access or state
and checking the installed files and conffile backups before retrying.

### Likelihood

Unknown in production. Integration tests reproduce missing and read-only
directories. Production registry and lock health were not observed.

### Mitigation

Verified early refusal and successful retry with persisted checksums. Verified
staging and zero-conffile installs skip registry access. Existing Sys::Path
locking and atomic JSON writes remain in use.

### Residual risk

Low for staging and directory preflight. Unknown for late live registry
failures. The effective account's registry access and registry health determine
the remaining exposure.

## Documentation and skill retrospective

- The POD, generated README, shipped skill and its example now state the
   managed path and registry prerequisites. The approval confirmed the
   design for this task. The reasons for both recommendations are in
   Ticket Context and the source of truth for runtime behavior is the POD.
- Follow-up deployment remains conditional on `jsss` requiring a fixed
   release. No `jsss` files were edited.

## Skill Improvement Transfer Prompts

Investigate the Dist::Zilla migration guidance in
`docs/skills/perl-module-build-syspath/SKILL.md` using `writing-skills`.
The existing `exams/01_dzil-migration.results.md` requires `.gitignore`
to stop excluding `Build.PL` and `MANIFEST`. In a fresh regression run,
GPT-6.1 Terra generated both files but left the original ignore rules.
The installed-path and registry guidance was the only intended change
in the current task. Verify whether the ignore-rule omission recurs with
the prior skill and whether a targeted migration lookup clue prevents it.
Keep the exam criteria and the install behavior unchanged. A passing run
must produce both files, make them trackable, and still meet the existing
metadata, staged layout, and release-test criteria.
