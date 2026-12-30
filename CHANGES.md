# Changes

What changed in each release, newest first.
Every pull request that changes the programs adds its lines here, under
the version it will be released as
([.github/DOCUMENTATION.md](.github/DOCUMENTATION.md)).
**Action needed** lists what users must do after updating.
Releases up to v1.2.1 are described on the
[releases page](https://github.com/z4dm42f5kp-ux/numb-form/releases).

## v1.8.1

* The documentation is also translated to Portuguese, in `docs/pt`,
  by the same machine translation (Argos Translate) as Spanish and
  German. `numb-form man`, the README's language links and the
  questions of numb-form stay in English, Spanish and German until
  `docs/pt` exists on `main`.

## v1.8.0

* numb-form asks first for the language of its questions and messages:
  English, Spanish or German.
  `numb-form config set language en|es|de` saves the choice, like the
  name of the person.
  The forms are written in English in every language, and the answer
  letters stay the same.
* The legacy `.xls` reader no longer crashes on a hostile file in the
  32-bit programs (386, armv7): sector numbers near 2^31 overflowed.
  The tests and the fuzzing now also run as 32-bit programs, and four
  more readers are fuzzed: the numb-date table reader and cell writer,
  the report date reader, the update archive, and `.docx` templates.
* `numb-form config set` writes through a new temporary file with a
  random name.
* The guide follows the chapter layout of the FreeBSD Handbook: a
  synopsis, numbered procedures that say what you see when a step
  worked, a check after each procedure, and notes and warnings.
  Diagrams show the whole procedure, the questions for one company, and
  how to paste.
* New manual page *Terminals and shells* (`numb-form man shells`):
  which window is which, pasting with a right-click and the other keys,
  knowing that a command finished, joining and quoting commands.
* `docs/install.md` explains installing and updating behind a company
  proxy, with inspected connections, and from a shared folder without
  access to GitHub.
* `numb-form man` shows the description of a diagram in its place.
* Dependabot updates every action, and Argos Translate, as soon as a
  version is 14 days old, and security updates at once.
  Each update is merged into `main` without approval once every check
  has passed.
* CI fails when a Go, shell or Python file has more than 300 lines or a
  Go function more than 100, and when a pull request changes the
  programs without changing their manual page.

**Action needed:** none.
To be asked no language question, run
`numb-form config set language en` (or `es`, `de`) once.

## v1.7.10

* Security: the translation tooling installs filelock 4.7.0 (47
  advisories) and no longer installs orjson, which has unpatched
  advisories; the documentation translator stands in for it with the
  json module.

## v1.7.9

* OpenSSF Scorecard runs every day instead of every week.
* `.github/RELEASING.md` lists every daily check with its time.

## v1.7.8

* CI checks the languages every day: the newest Go is proposed for the
  build instructions, and a Go minimum or CI Go that no longer gets
  security fixes, or a known vulnerability in a pinned Python package
  (OSV database), is reported in an issue.

## v1.7.7

* CI: every day, the updates workflow proposes new digests of the test
  systems' container images (the distributions' security updates) and
  reports newer releases of the distributions and of FreeBSD, OpenBSD
  and NetBSD (`scripts/check-systems.sh`).

## v1.7.6

* CI: the tests run on OpenBSD 8.0 and NetBSD 11.0, the newest
  releases, instead of OpenBSD 7.9 and NetBSD 10.1. FreeBSD stays at
  15.1.

## v1.7.5

* CI: before every minor release, the tests and the documented install
  commands run on Debian 13, Fedora 44, Arch Linux, Gentoo, Void Linux,
  openSUSE Tumbleweed and Leap 16, Alpine Linux, NixOS and Guix, each
  with its own Go (`.github/workflows/linux.yml`).

## v1.7.4

* Install: what each Linux distribution needs for the install command
  (Debian 13 and systems based on it, Fedora 44, Arch Linux with
  pacman only, Gentoo, Void Linux, openSUSE, Alpine Linux, NixOS and
  Guix).
* Building from source builds the pinned stable release from its tag,
  never downloads another Go toolchain (`GOTOOLCHAIN=local`), removes
  its build cache, and has commands for NixOS and Guix.
  Debian 12 and the Ubuntu-specific lines are gone: Debian 13 covers
  the systems based on it.

## v1.7.3

* Install: every install command in [docs/install.md](docs/install.md)
  and the guide names one stable release and checks the download
  against the SHA-256 checksum written in the command itself, instead
  of a checksum file from the same server.
  A table lists the checksums of every archive.
  The commands are generated (`scripts/install`) and follow each stable
  release.
  So does the command that installs `numb-form-jail` on FreeBSD
  ([docs/containers.md](docs/containers.md)).

**Action needed:** none. Commands copied from an earlier version of
the documentation still work.

## v1.7.2

* Releases: after each stable release, and daily, the install-docs
  workflow checks the newest release's Sigstore signature, pins it in
  `scripts/install/pins.txt` and proposes the change as a pull request.

## v1.7.1

* `numb-form man` no longer shows comment lines of the documentation.
* Internal: a generator that writes the install commands of the
  documentation from templates and one pinned release with its SHA-256
  checksums (`scripts/install`, `internal/installdoc`).
  No document uses it yet.

## v1.7.0

* New program **numb-typo**: it corrects misspelt or cut-off places at
  the end of company names in the overview spreadsheet, for example
  "Ciudad de Me" to "Ciudad de México", after you agree to each one.
  It leaves the names of companies that already have a folder alone,
  and writes only the name cells, with the same checks and undo as
  numb-date.
  See [docs/numb-typo.md](docs/numb-typo.md) or
  `numb-form man numb-typo`.
* `numb-form update`, the release archives, the container image and
  `numb-form-jail` (FreeBSD) include numb-typo.

**Action needed:** none. The next `numb-form update` installs numb-typo.

## v1.6.5

* Internal: the dialogue of a program that corrects misspelt or cut-off
  places in the company names of the Excel list, after you agree to
  each one, and writes them as numb-date writes dates.
  Names of companies that already have a folder are left alone.
  No program runs it yet. No change in behaviour.

## v1.6.4

* numb-commit's review accepts the correction of a misspelt or cut-off
  city or country after a company name in the Excel list, for example
  `Foo SAS, Bogta` to `Foo SAS, Bogotá`.
  Any other change to a name still fails the review with
  `… only report dates and place corrections may change`.

## v1.6.3

* Internal: reading the company names of the overview spreadsheet with
  each cell's position and exact text, without needing a report-date
  column, for a later program.
  Nothing uses it yet. No change in behaviour.

## v1.6.2

* numb-form knows nearly 600 spellings of cities and countries that are
  written after company names, up from about 200, so it finds the legal
  form in more names such as `Foo S.A. Machala` or `Foo S.A. Cartago`.
* Internal: finding misspelt or cut-off places after a company name
  (`Foo SAS, Bogta, Colomiba`, `Foo S.A. de C.V., Ciudad de Me`), for a
  later program.
  Names longer than 400 characters or with more than 12 parts are left
  alone.
  Nothing uses it yet.

## v1.6.1

* numb-date: the check after writing lists each cell with the company
  and where its date came from (the form, or `typed` when you edited
  it), for example
  `F3  16-10-2026  (Foo Ltd, typed)`.
  The message for an open spreadsheet now reads `… is open in Excel or
  LibreOffice; close it and start again`.
* Internal: the checked spreadsheet writer of numb-date (self-check,
  SHA-256, original kept until you accept, undo) is shared, so that a
  later program can write other cells the same way.

## v1.6.0

* numb-commit does not copy a new folder of a company the real folder
  already has, for example `Foo S.A.` when the real folder has
  `D10629 Foo S.A.`: it starts with the company's customer ID, has the
  company's name after a customer ID, or has the company's name in
  another spelling.
  The request lists it under *Left alone*, the tree marks the real
  folder with `=`, and the review asks you to copy other files from it
  by hand.
* numb-commit asks `Review [m]anually, or let numb-commit [r]eview and
  correct it until it is right?`.
  `r` stages changed files again and leaves out files that must not be
  copied, reviewing again until the review passes, at most five rounds.

## v1.5.3

* Internal: numb-commit's automatic review, which corrects what it can
  by itself (stages a file again when it changed, leaves out a file
  that must not be copied) and reviews again, at most five rounds, and
  stops at once on what needs a person.
  Nothing uses it yet. No change in behaviour.

## v1.5.2

* Internal: numb-commit can mark the new folder of a company that the
  real folder already has as not to be copied, and its review explains
  each such folder and asks for a look when it holds more than
  numb-form's form.
  Nothing marks folders yet. No change in behaviour.

## v1.5.1

* Internal: finding the folder that the real working folder already has
  for a company: one that starts with its customer ID (for example
  `D10629 Foo S.A.`), one with its name after a customer ID, or one with
  its name in another spelling.
  Nothing uses it yet. No change in behaviour.

## v1.5.0

* numb-commit copies a working copy into the real working folder.
  It stages the files to copy in Downloads, writes
  `numb-commit-request.txt`, reviews it, and asks
  `Copy this into F:\14. GWG now? [y/N]`; only `y` copies.
  New folders appear whole, every file is checked with SHA-256, no
  existing file is overwritten, and the replaced Excel list is kept in
  the log folder.
  The real folder is reviewed again afterwards.
* numb-commit removes its staged copy at the end, and staged copies
  that a killed numb-commit left in Downloads more than a day ago.

## v1.4.5

* numb-commit stops cleanly when its window is closed, as with Ctrl+C,
  instead of being killed in the middle of a step.
* Internal: removing staged copies that a killed numb-commit left in
  Downloads more than a day ago.
  Nothing uses it yet.

## v1.4.4

* Internal: numb-commit's replacement of the overview spreadsheet in the
  real folder: only when the real spreadsheet still has the checksum it
  had when the request was made, after keeping the old version in the
  log folder, through a checked temporary copy.
  Both versions of the spreadsheet are read with the 256 MB limit.
  Nothing uses it yet. No change in behaviour.
* numb-date's temporary copy beside the spreadsheet is now named
  `.numb-replace-…` instead of `.numb-date-tmp-…`, as numb-commit will
  use the same code.

## v1.4.3

* Internal: numb-commit's copy of new folders and files from the staged
  copy into the real folder.
  A new folder is built under a temporary name and renamed when
  complete, every file is checked with SHA-256, and nothing is
  overwritten.
  Nothing uses it yet. No change in behaviour.

## v1.4.2

* Internal: numb-commit's staged copy, a folder in Downloads that holds
  exactly the files to copy, each checked with SHA-256 and read-only,
  and that numb-commit removes again.
  Nothing uses it yet. No change in behaviour.

## v1.4.1

* numb-commit: `numb-commit-request.txt` starts with a UTF-8 byte order
  mark, so Windows PowerShell 5.1 (`Get-Content`) and Notepad show the
  folder tree's lines and umlauts correctly instead of `â”œâ”€â”€`.

## v1.4.0

* numb-commit compares a working copy with the real working folder:
  `numb-commit` asks "Which directory should be committed (insert
  absolute path)?" and "Which directory is the target?", or reads
  `-from` and `-to`, or `commit_from` and `commit_to` in the
  configuration.
  It writes `numb-commit-request.txt` into the working copy, with every
  file it would add or replace and the real folder's tree before and
  after, and reviews it.
  It copies nothing yet.
  See [docs/numb-commit.md](docs/numb-commit.md).
* `numb-commit review` reviews the request again.
* numb-commit commits a review run as before when `mode = review` is
  set, review runs are waiting in Downloads, or `-run` is given.
* New configuration keys `commit_from` and `commit_to`.
* numb-commit prints the notes about the configuration, as numb-form
  does.
* numb-commit has its own manual page: `numb-form man numb-commit`.

**Action needed:** in direct mode with no review runs waiting,
`numb-commit` now asks for the two folders instead of saying "There is
nothing to commit."
Press **Ctrl+C** to leave.

## v1.3.7

* `unicode = full` in the configuration also folds the accents and
  special letters of every alphabet when company and folder names are
  compared, for example `ș`, `ğ`, `ǎ`, `ﬁ` and full-width letters.
  The default, `unicode = basic`, compares as before and does no extra
  work.
* Fix: a folder name written with a decomposed umlaut, as macOS may
  save it (`u` followed by a combining mark instead of `ü`), now also
  matches the `ue` spelling of the company name.
* Fix: a new folder for a company named like a Windows device (`COM0`,
  `LPT0`, and `COM¹` to `LPT³`) gets a leading `_`, as `CON` and `NUL`
  already did.
* FreeBSD: `numb-form-jail` runs the programs in a read-only jail
  without network, for machines without Docker; the FreeBSD archives
  contain it as `jail.sh` ([docs/containers.md](docs/containers.md)).
* Releases can carry `SHA256SUMS.asc`, a PGP signature of the checksum
  file, once the owner has set up a release key
  ([docs/install.md](docs/install.md)).
* The note for a converted `.doc` template no longer says that online
  lookups are off; numb-form makes none.
* Documentation: running numb-date in a container; the image holds
  three programs, not two.
* Maintenance: every part of the code starts with a description in
  plain words; `.gitignore` covers every document and spreadsheet
  format, so customer files cannot be committed by mistake.

## v1.3.6

* Internal: numb-commit's questions for the two folders, "Which
  directory should be committed (insert absolute path)?" and "Which
  directory is the target?".
  They accept paths copied with "Copy as path" and ask again until both
  are different working folders that are not inside each other.
  Nothing uses them yet. No change in behaviour.

## v1.3.5

* numb-date never asks you to type a date.
  A company without a folder, without a form or without a date in its
  form is skipped with the reason (`skipped: no form in the folder Foo
  GmbH`), and the skipped companies are listed again before the dates.
* numb-date lists the dates numbered, with the form each came from, and
  asks `[a]ccept, [e]dit a date, [r]eject` instead of `[y/N]`: `e`
  changes one date or, with `-`, leaves that company out.
* Internal: numb-commit's review of a request: every file to copy still
  has its checksum and is not in the real folder yet, the spreadsheet
  only gains report dates in cells without one, every new company
  folder holds a filled form, and residue and the template stay behind.
  Nothing uses it yet. No change in behaviour.
* Internal: the request reader refuses files to copy without a SHA-256
  checksum and paths with empty, `.` or `..` parts or a backslash; the
  comparison refuses file names with a backslash; forms and the
  spreadsheet are read with a size limit (50 MB and 256 MB).

## v1.3.4

* Internal: the numb-commit request file, `numb-commit-request.txt`:
  the list of changes and the real folder's tree before and after, for
  people, followed by the same data for numb-commit.
  The reader refuses files over 16 MB and paths that leave the folder,
  and is fuzzed.
  Nothing uses it yet. No change in behaviour.

## v1.3.3

* Internal: numb-commit's comparison of a working copy with the real
  working folder: which files are new, whether the spreadsheet changed,
  what is never copied (residue, the template, changed existing files)
  and which forms are exactly as numb-form wrote them: their checksum
  is in the record (`manifest.json`) of a numb-form run on this
  computer, in Downloads or in the log folder.
  Nothing uses it yet. No change in behaviour.

## v1.3.2

* Security: every file is read with a size limit
  ([.github/SECURE-CODING.md](.github/SECURE-CODING.md), rule 3).
  numb-date reads a form only up to 50 MB, the template is refused
  before it is read when it is larger than 50 MB, and a `.numbers`
  spreadsheet when it is larger than 40 MB, the limit of the
  conversion.
* Maintenance: removed two functions that nothing called.

## v1.3.1

* Documentation: numb-date has its own manual page,
  [docs/numb-date.md](docs/numb-date.md), shown by
  `numb-form man numb-date` (or `numb-form man date`).
  It lists every question, the files it writes and what to do when
  something goes wrong.

## v1.3.0

* numb-form: Enter on an empty address writes "No address was found
  online due to little to no information available", and Enter on the
  legal form of a name without one writes "No legal form was found
  online due to little to no information available".
  `-` still leaves the field blank.

## v1.2.8

* numb-form: `-` leaves the address and the legal form blank, as it
  already did for the representatives; Enter still leaves them blank.
  Before, `-` was written into the form.

## v1.2.7

* Internal: the standard texts for a missing address and legal form, and
  one helper for questions where Enter writes a standard text and `-`
  leaves the field blank, used for the representatives as before.
  No change in behaviour.

## v1.2.6

* CI: the LibreOffice format tests run side by side in Alpine Linux
  3.24 (LibreOffice 25.8) and Debian 13 (LibreOffice 25.2), the two
  release lines people install. Both install from their project's CDN,
  once per change, instead of waiting up to 45 minutes for a slow Ubuntu
  mirror twice.

## v1.2.5

* Problem reports: GitHub forms for bugs and for documentation errors,
  and a section of the guide on reporting a problem without customer
  data.
* Security: a disclosure process after the Go project's (tracks,
  response times, what is not a vulnerability), secure coding rules and
  an audit checklist in [.github/SECURE-CODING.md](.github/SECURE-CODING.md).
  `scripts/check-deps.sh` now also refuses `math/rand`, cgo, and
  `unsafe` outside the Windows system calls.
* The guide explains the words it uses.

## v1.2.4

* Documentation standard after OpenBSD and FreeBSD: a change to what a
  person sees updates its manual page in the same pull request, and is
  listed here.
  Tests fail when a flag or a configuration key is undocumented or a link
  in the documentation points nowhere.
* `numb-form man changes` shows this file.

## v1.2.3

* The AI prompt is rewritten so that it leaves nothing to interpret:
  the exact entity, sources ranked by trust with the registers that work
  for little-known companies by country, the format of every field,
  numb-form's standard texts, and no em dashes or semicolons.

## v1.2.2

* The AI prompt for finding a company's legal form, address and
  representatives is a separate download, `ai-prompt.txt`, with every
  release ([docs/ai-prompt.md](docs/ai-prompt.md)).
