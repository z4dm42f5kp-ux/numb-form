# Installing numb-form

Not a programmer?
The [step-by-step guide](guide.md) has the install line for Windows and
explains what to do after installing.

numb-form is four static programs, `numb-form`, `numb-commit`,
`numb-date` and `numb-typo`, with no dependencies.
Every system gets the same programs and the same behaviour.

There are two ways to install them:

* Download a release binary.
  This never needs administrator rights.
* Build from source with Go 1.21 or later, with or without administrator
  rights.

Every command below is a single line.
Copy it whole.
It stops at the first step that fails.

## Release binaries (no administrator rights)

Each command installs one stable release, named in the command, and
checks its SHA-256 checksum against the value written in the command
itself.
A changed or damaged download stops with an error before anything is
installed.
The checksum comes from this page, not from the server the files come
from, so a file replaced on the server cannot pass.
The commands download over HTTPS only, install into a folder you own
and clean up after themselves.

The commands on this page are written by a program from the release's
signed checksums (`scripts/install`).
After every stable release, a workflow checks the release's Sigstore
signature and proposes the new commands; a daily check catches a
missed release.
`numb-form update` installs newer releases the same way.

Archives are named `numb-form_<os>_<arch>`, where *os* is `linux`,
`darwin` (macOS), `windows`, `freebsd`, `openbsd` or `netbsd`, and *arch*
is `amd64` or `arm64` (Linux and Windows also have `386`; Linux has
`armv7`).
For another archive, replace its name in both places of the command and
take its checksum from [the table](#checksums).

### Linux

One command works on every distribution; it needs `curl`, `tar`,
`gzip` and `sha256sum`.

<!-- install:linux -->
```
cd "$(mktemp -d)" && curl --proto '=https' --tlsv1.2 -fsSLO https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.7.10/numb-form_linux_amd64.tar.gz && echo 'd50bad632257e37ae69ab5861447675c062fabe329fa327c2b6343dd973a93ac  numb-form_linux_amd64.tar.gz' | sha256sum -c - && tar -xzf numb-form_linux_amd64.tar.gz && mkdir -p "$HOME/.local/bin" && install -m 0755 numb-form numb-commit numb-date numb-typo "$HOME/.local/bin/" && cd / && rm -rf "$OLDPWD" && "$HOME/.local/bin/numb-form" -version
```
<!-- /install:linux -->

On ARM computers (arm64):

<!-- install:linux-arm64 -->
```
cd "$(mktemp -d)" && curl --proto '=https' --tlsv1.2 -fsSLO https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.7.10/numb-form_linux_arm64.tar.gz && echo '8af262cd1d711e4ec9268d05cf49d9dfdbfd3c59bf46e708792e7974c4323087  numb-form_linux_arm64.tar.gz' | sha256sum -c - && tar -xzf numb-form_linux_arm64.tar.gz && mkdir -p "$HOME/.local/bin" && install -m 0755 numb-form numb-commit numb-date numb-typo "$HOME/.local/bin/" && cd / && rm -rf "$OLDPWD" && "$HOME/.local/bin/numb-form" -version
```
<!-- /install:linux-arm64 -->

If the command reports that `curl` or another program is missing,
install it first:

<!-- install:linux-tools -->
| Distribution | Install what the command needs (once) |
| --- | --- |
| Debian 13 and systems based on it | `sudo apt-get update && sudo apt-get install -y curl ca-certificates` |
| Fedora 44 (curl is installed) | `sudo dnf install -y tar gzip` |
| Arch Linux | `sudo pacman -S --needed curl tar gzip` |
| Gentoo | `sudo emerge --ask --noreplace net-misc/curl` |
| Void Linux | `sudo xbps-install -Sy curl` |
| openSUSE Tumbleweed and Leap 16 | `sudo zypper install -y curl tar gzip` |
| Alpine Linux | `doas apk add curl` |
| NixOS | `nix-shell -p curl` (a shell with curl; run the command inside it) |
| Guix System | `guix shell curl tar gzip coreutils` (a shell with them; run the command inside it) |
<!-- /install:linux-tools -->

These distributions are tested before every minor release (vX.Y.0):
Debian 13, Fedora 44, Arch Linux, Gentoo, Void Linux, openSUSE
Tumbleweed and Leap 16, Alpine Linux, NixOS and Guix.

### macOS

Apple silicon (M1 and later):

<!-- install:macos -->
```
cd "$(mktemp -d)" && curl --proto '=https' --tlsv1.2 -fsSLO https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.7.10/numb-form_darwin_arm64.tar.gz && echo 'd3202bfe5aeb575af324ef4dce1195552409647f50c5ee98d61eae0e87be9b56  numb-form_darwin_arm64.tar.gz' | shasum -a 256 -c - && tar -xzf numb-form_darwin_arm64.tar.gz && { xattr -d com.apple.quarantine numb-form numb-commit numb-date numb-typo 2>/dev/null || true; } && mkdir -p "$HOME/.local/bin" && install -m 0755 numb-form numb-commit numb-date numb-typo "$HOME/.local/bin/" && cd / && rm -rf "$OLDPWD" && "$HOME/.local/bin/numb-form" -version
```
<!-- /install:macos -->

Intel Macs:

<!-- install:macos-intel -->
```
cd "$(mktemp -d)" && curl --proto '=https' --tlsv1.2 -fsSLO https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.7.10/numb-form_darwin_amd64.tar.gz && echo '32e47576688047bb08ac257c8dc5af480de44f5592ee8e56392e5f96c4896895  numb-form_darwin_amd64.tar.gz' | shasum -a 256 -c - && tar -xzf numb-form_darwin_amd64.tar.gz && { xattr -d com.apple.quarantine numb-form numb-commit numb-date numb-typo 2>/dev/null || true; } && mkdir -p "$HOME/.local/bin" && install -m 0755 numb-form numb-commit numb-date numb-typo "$HOME/.local/bin/" && cd / && rm -rf "$OLDPWD" && "$HOME/.local/bin/numb-form" -version
```
<!-- /install:macos-intel -->

The binaries are not notarised by Apple; the `xattr` step removes the
download quarantine flag after the checksum has been verified.

### Windows 10 and 11

Commands for both shells follow.
Use the one that matches the window you have open: Windows PowerShell
(blue, prompt `PS C:\>`) or Command Prompt (black, prompt `C:\>`).
They install into `%LOCALAPPDATA%\Programs\numb-form` and add it to your
own `PATH`; no administrator rights are needed.

Windows PowerShell 5.1 has no `&&`.
The PowerShell commands therefore stop at the first error with
`$ErrorActionPreference = 'Stop'` instead, which has the same effect.

Windows PowerShell:

<!-- install:windows -->
```
& { $ErrorActionPreference = 'Stop'; [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; $z = 'numb-form_windows_amd64.zip'; $d = Join-Path $env:LOCALAPPDATA 'Programs\numb-form'; New-Item -ItemType Directory -Force $d | Out-Null; Set-Location $d; try { Invoke-WebRequest -UseBasicParsing "https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.7.10/$z" -OutFile $z; if ((Get-FileHash $z -Algorithm SHA256).Hash.ToLower() -ne '959f801a2d7b13be6fdcc808b798336ed40b674346aaeaaadf736850953f14d1') { throw 'CHECKSUM MISMATCH' }; Expand-Archive -Force $z -DestinationPath $d } finally { Remove-Item -ErrorAction SilentlyContinue $z }; $p = [Environment]::GetEnvironmentVariable('Path', 'User'); if (-not $p) { $p = '' }; if (($p -split ';') -notcontains $d) { [Environment]::SetEnvironmentVariable('Path', ($p.TrimEnd(';') + ';' + $d).TrimStart(';'), 'User') }; & (Join-Path $d 'numb-form.exe') -version; 'OK, open a new PowerShell window' }
```
<!-- /install:windows -->

Command Prompt:

<!-- install:windows-cmd -->
```
(if not exist "%LOCALAPPDATA%\Programs\numb-form" mkdir "%LOCALAPPDATA%\Programs\numb-form") && cd /d "%LOCALAPPDATA%\Programs\numb-form" && curl.exe --proto =https --tlsv1.2 -fsSLO https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.7.10/numb-form_windows_amd64.zip && powershell -NoProfile -Command "if ((Get-FileHash numb-form_windows_amd64.zip -Algorithm SHA256).Hash.ToLower() -ne '959f801a2d7b13be6fdcc808b798336ed40b674346aaeaaadf736850953f14d1') { Write-Error 'CHECKSUM MISMATCH'; exit 1 }; $d=$env:LOCALAPPDATA+'\Programs\numb-form'; $p=[Environment]::GetEnvironmentVariable('Path','User'); if (-not $p) { $p='' }; if (($p -split ';') -notcontains $d) { [Environment]::SetEnvironmentVariable('Path', ($p.TrimEnd(';')+';'+$d).TrimStart(';'), 'User') }" && tar -xf numb-form_windows_amd64.zip && del numb-form_windows_amd64.zip && numb-form.exe -version && echo OK, open a new Command Prompt
```
<!-- /install:windows-cmd -->

### Reinstalling or updating on Windows

`numb-form update` does this by itself (see [usage](usage.md)); it works
the same on every system.
If it cannot connect, close every numb-form window, then run this in
Windows PowerShell.
It replaces the programs, keeps your settings and prints the installed
version.

<!-- install:windows-reinstall -->
```
& { $ErrorActionPreference = 'Stop'; if (Get-Process numb-form, numb-commit, numb-date, numb-typo -ErrorAction SilentlyContinue) { throw 'Close every numb-form window first, then run this again' }; [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; $z = 'numb-form_windows_amd64.zip'; $d = Join-Path $env:LOCALAPPDATA 'Programs\numb-form'; New-Item -ItemType Directory -Force $d | Out-Null; Push-Location $d; try { Invoke-WebRequest -UseBasicParsing "https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.7.10/$z" -OutFile $z; if ((Get-FileHash $z -Algorithm SHA256).Hash.ToLower() -ne '959f801a2d7b13be6fdcc808b798336ed40b674346aaeaaadf736850953f14d1') { throw 'CHECKSUM MISMATCH' }; Remove-Item -Force -ErrorAction SilentlyContinue numb-form.exe, numb-commit.exe, numb-date.exe, numb-typo.exe; Expand-Archive -Force $z -DestinationPath $d } finally { Remove-Item -ErrorAction SilentlyContinue $z; Pop-Location }; $p = [Environment]::GetEnvironmentVariable('Path', 'User'); if (-not $p) { $p = '' }; if (($p -split ';') -notcontains $d) { [Environment]::SetEnvironmentVariable('Path', ($p.TrimEnd(';') + ';' + $d).TrimStart(';'), 'User') }; & (Join-Path $d 'numb-form.exe') -version; 'OK, reinstalled. Your settings are kept. Open a new PowerShell window' }
```
<!-- /install:windows-reinstall -->

### FreeBSD

<!-- install:freebsd -->
```
cd "$(mktemp -d)" && fetch https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.7.10/numb-form_freebsd_amd64.tar.gz && sha256 -c f0a98cdce951d09da557031e63ae302d49f628b610b2c3550a53e9b35aa64e8b numb-form_freebsd_amd64.tar.gz && tar -xzf numb-form_freebsd_amd64.tar.gz && mkdir -p "$HOME/.local/bin" && install -m 0755 numb-form numb-commit numb-date numb-typo "$HOME/.local/bin/" && cd / && rm -rf "$OLDPWD" && "$HOME/.local/bin/numb-form" -version
```
<!-- /install:freebsd -->

### OpenBSD

<!-- install:openbsd -->
```
cd "$(mktemp -d)" && ftp https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.7.10/numb-form_openbsd_amd64.tar.gz && test "$(sha256 -q numb-form_openbsd_amd64.tar.gz)" = e8c6c32b96627aa459316b50498f0bf903dd94474a6652ffe6fbfcfbd09675b6 && tar -xzf numb-form_openbsd_amd64.tar.gz && mkdir -p "$HOME/.local/bin" && install -m 0755 numb-form numb-commit numb-date numb-typo "$HOME/.local/bin/" && cd / && rm -rf "$OLDPWD" && "$HOME/.local/bin/numb-form" -version
```
<!-- /install:openbsd -->

### NetBSD

<!-- install:netbsd -->
```
cd "$(mktemp -d)" && ftp https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.7.10/numb-form_netbsd_amd64.tar.gz && test "$(cksum -a SHA256 numb-form_netbsd_amd64.tar.gz)" = 'SHA256 (numb-form_netbsd_amd64.tar.gz) = 2a8735bc3a76d5518de0ca34ca383ed62fd04e66d24d2a0a5530391ad4552cf3' && tar -xzf numb-form_netbsd_amd64.tar.gz && mkdir -p "$HOME/.local/bin" && install -m 0755 numb-form numb-commit numb-date numb-typo "$HOME/.local/bin/" && cd / && rm -rf "$OLDPWD" && "$HOME/.local/bin/numb-form" -version
```
<!-- /install:netbsd -->

On Linux, macOS and the BSDs, make sure `~/.local/bin` is in `PATH`:

```
echo 'export PATH="$HOME/.local/bin:$PATH"' >> "$HOME/.profile" && . "$HOME/.profile"
```

### Checksums

<!-- install:checksums -->
| File of v1.7.10 | SHA-256 |
| --- | --- |
| `ai-prompt.txt` | `bc6b7fd4570a9070b3d0c424a8b9dc255fe1e703e3397e2e4e49d140f0e4847d` |
| `numb-form_darwin_amd64.tar.gz` | `32e47576688047bb08ac257c8dc5af480de44f5592ee8e56392e5f96c4896895` |
| `numb-form_darwin_arm64.tar.gz` | `d3202bfe5aeb575af324ef4dce1195552409647f50c5ee98d61eae0e87be9b56` |
| `numb-form_freebsd_amd64.tar.gz` | `f0a98cdce951d09da557031e63ae302d49f628b610b2c3550a53e9b35aa64e8b` |
| `numb-form_freebsd_arm64.tar.gz` | `71e4e9b32421d210c4e6632857967038abf93f0e86f691c874bfc57fedfd61c7` |
| `numb-form_linux_386.tar.gz` | `b9a0e37fe7719c1f056d48b05288235364f2b6644b64b3b377ba956a7e6faffc` |
| `numb-form_linux_amd64.tar.gz` | `d50bad632257e37ae69ab5861447675c062fabe329fa327c2b6343dd973a93ac` |
| `numb-form_linux_arm64.tar.gz` | `8af262cd1d711e4ec9268d05cf49d9dfdbfd3c59bf46e708792e7974c4323087` |
| `numb-form_linux_armv7.tar.gz` | `d92426ed77fc2f8fd7dccf56d7df7d8bd750fa156244c9a3d2b5a3fb5ce03168` |
| `numb-form_netbsd_amd64.tar.gz` | `2a8735bc3a76d5518de0ca34ca383ed62fd04e66d24d2a0a5530391ad4552cf3` |
| `numb-form_netbsd_arm64.tar.gz` | `a9e6b14ce3d0f11b3c97a84ffe03d4a54a1e15beebd285ec74b5036c89790c5b` |
| `numb-form_openbsd_amd64.tar.gz` | `e8c6c32b96627aa459316b50498f0bf903dd94474a6652ffe6fbfcfbd09675b6` |
| `numb-form_openbsd_arm64.tar.gz` | `860a2d26127512b8d6c60fb97918d86193f7efa871efd59237ee18106291fb55` |
| `numb-form_windows_386.zip` | `68742e240660931d514a7fcb68958b83c2f05f4a8d858e8f00bcf800de1d8692` |
| `numb-form_windows_amd64.zip` | `959f801a2d7b13be6fdcc808b798336ed40b674346aaeaaadf736850953f14d1` |
| `numb-form_windows_arm64.zip` | `478f21be110776775972458e4af960c39912cfed68f3c6bfc8319431ef3d0eda` |
<!-- /install:checksums -->

### Rolling builds

After every change to `main`, GitHub Actions runs the tests, rebuilds all
archives and replaces the files of the rolling pre-release (release tag
`edge`).
Its archives are checksummed, signed and attested like a stable release.
`releases/latest` always means the newest stable release; the rolling
build is never marked latest.
`numb-form update rolling` switches to it, `numb-form update stable`
back.

The rolling build changes after every change to `main`, so its
checksum cannot be written on this page.
Its commands check the downloaded file against the rolling build's own
`SHA256SUMS` instead, which protects against damaged downloads but not
against a file replaced on the server.
Use stable releases for real work.
On Linux:

```
cd "$(mktemp -d)" && curl -fLO https://github.com/z4dm42f5kp-ux/numb-form/releases/download/edge/numb-form_linux_amd64.tar.gz && curl -fLO https://github.com/z4dm42f5kp-ux/numb-form/releases/download/edge/SHA256SUMS && grep ' numb-form_linux_amd64.tar.gz$' SHA256SUMS | sha256sum -c - && tar -xzf numb-form_linux_amd64.tar.gz && mkdir -p "$HOME/.local/bin" && install -m 0755 numb-form numb-commit numb-date numb-typo "$HOME/.local/bin/" && cd / && rm -rf "$OLDPWD" && numb-form -version
```

Running an install command again is also how to reinstall: it
overwrites the programs and leaves the configuration alone.
`numb-form -version` shows `rolling-<commit>` for a rolling build
(`edge-<commit>` for older ones).

### Verifying who built a release

Checksums prove the download is intact.
To prove it was built by this repository's release workflow, check the
build provenance attestation with the GitHub CLI:

```
gh attestation verify numb-form_linux_amd64.tar.gz --repo z4dm42f5kp-ux/numb-form
```

or the Sigstore signature of the checksum file with cosign:

```
cosign verify-blob --bundle SHA256SUMS.sigstore.json --certificate-identity-regexp '^https://github.com/z4dm42f5kp-ux/numb-form/\.github/workflows/release\.yml@refs/tags/v' --certificate-oidc-issuer https://token.actions.githubusercontent.com SHA256SUMS
```

A release can also have `SHA256SUMS.asc`, a PGP signature of the
checksum file, for systems that have GnuPG but not cosign.
It is made only once the owner has set up a release key; its public key
is `.github/release-key.asc` in the repository.
Check it with GnuPG, in the folder with the downloads:

```
curl -fLO https://raw.githubusercontent.com/z4dm42f5kp-ux/numb-form/main/.github/release-key.asc && gpg --import release-key.asc && gpg --verify SHA256SUMS.asc SHA256SUMS
```

A good signature and a matching checksum together prove the archive
is the one the release workflow built.

## In a company network

Company networks often send every connection through a proxy, inspect
encrypted connections, or allow only listed hosts.
numb-form needs only these hosts, over HTTPS (port 443), and only to
install or update:

| Host | Used for |
| --- | --- |
| `github.com` | the release pages and downloads |
| `objects.githubusercontent.com`, `release-assets.githubusercontent.com` | the files GitHub sends a download on to |

Filling forms, numb-commit, numb-date and numb-typo never use the
network.
`numb-form update` refuses every other host.

### A proxy

**Windows** (10, 11): the install lines use `Invoke-WebRequest`, which
uses the proxy set in Windows.
If the proxy asks for your Windows sign-in, the download stops with
`(407) Proxy Authentication Required`.
Then paste this line first, in the same window, and the install line
after it:

```
[Net.WebRequest]::DefaultWebProxy.Credentials = [Net.CredentialCache]::DefaultNetworkCredentials; if ($?) { 'OK, the proxy gets your Windows sign-in in this window' }
```

`numb-form update` reads the proxy from the environment variable
`HTTPS_PROXY` only, not from the Windows settings.
Ask the IT department for the proxy address, then, for example:

```
$env:HTTPS_PROXY = 'http://proxy.example.com:8080'; if ($?) { numb-form update stable }
```

The variable holds for that window only.
`numb-form update` cannot answer a proxy that asks for the Windows
sign-in (NTLM or Kerberos).
Use the install line with the line above, or a shared folder (below).

**Unix-like** (macOS, Linux, BSD): `curl` and `numb-form update` both
read `HTTPS_PROXY`:

```
export HTTPS_PROXY=http://proxy.example.com:8080 && numb-form update stable
```

### Inspected connections

Some proxies decrypt and re-encrypt HTTPS with a certificate of the
company.
numb-form trusts it when the company has installed it on the computer:
on Windows and macOS numb-form uses the certificates of the system, and
on Linux and BSD the system's certificate file (`SSL_CERT_FILE` names
another one).
The checksums still protect the download: a file changed on its way
does not match and is not installed.

### Installing from a shared folder

Where the computers cannot reach GitHub at all, an administrator
downloads a release once and puts it in a shared folder:

1. Download `numb-form_windows_amd64.zip` and `SHA256SUMS` of the
   release from the
   [releases page](https://github.com/z4dm42f5kp-ux/numb-form/releases)
   on a computer that can reach GitHub.
2. Compare the checksum of the archive with the table under
   [Checksums](#checksums), or verify it as in
   [Verifying who built a release](#verifying-who-built-a-release).
3. Copy both files into a folder that users can read and only
   administrators can change, for example
   `\\server\software\numb-form`.

Every user then installs from that folder, without network access to
GitHub.
Replace `\\server\software\numb-form` with the real folder:

```
& { $ErrorActionPreference = 'Stop'; $s = '\\server\software\numb-form'; $z = 'numb-form_windows_amd64.zip'; $d = Join-Path $env:LOCALAPPDATA 'Programs\numb-form'; New-Item -ItemType Directory -Force $d | Out-Null; Push-Location $d; try { Copy-Item (Join-Path $s $z) $z; $h = (Get-FileHash $z -Algorithm SHA256).Hash.ToLower(); if (-not (Select-String -Path (Join-Path $s 'SHA256SUMS') -SimpleMatch "$h  $z" -Quiet)) { throw 'CHECKSUM MISMATCH' }; Expand-Archive -Force $z -DestinationPath $d } finally { Remove-Item -ErrorAction SilentlyContinue $z; Pop-Location }; $p = [Environment]::GetEnvironmentVariable('Path', 'User'); if (-not $p) { $p = '' }; if (($p -split ';') -notcontains $d) { [Environment]::SetEnvironmentVariable('Path', ($p.TrimEnd(';') + ';' + $d).TrimStart(';'), 'User') }; & (Join-Path $d 'numb-form.exe') -version; 'OK, open a new PowerShell window' }
```

It prints the version and `OK, open a new PowerShell window`.
`CHECKSUM MISMATCH` means the archive in the shared folder is damaged
or does not belong to its `SHA256SUMS`: tell the administrator.
To update, the administrator replaces both files and every user runs
the line again.
Settings are kept.

## Building from source

The project has no third-party modules: `go.mod` has no `require` lines
and the build downloads nothing but Go itself.
The commands below build the same stable release as the binaries above,
from its tag, with Go 1.21 or later.
They use a temporary build cache that is deleted afterwards, set
`GOTOOLCHAIN=local` so that Go never downloads another toolchain, and
install into `~/.local/bin` (Windows: `%LOCALAPPDATA%\Programs\numb-form`).
A program built from source prints `dev` as its version, and
`numb-form update` does not replace it.

1. Install Go and git, with or without administrator rights (below).
2. Run the build command of your system.
3. Check the result: `numb-form -version` prints `dev`.

### Go with administrator rights

<!-- install:go-packages -->
| System | Install Go and git |
| --- | --- |
| Debian 13 and systems based on it | `sudo apt-get update && sudo apt-get install -y golang-go git ca-certificates` |
| Fedora 44 | `sudo dnf install -y golang git` |
| Arch Linux (official repositories, no AUR) | `sudo pacman -S --needed go git` |
| Gentoo | `sudo emerge --ask --noreplace dev-lang/go dev-vcs/git` |
| Void Linux | `sudo xbps-install -Sy go git` |
| openSUSE Tumbleweed and Leap 16 | `sudo zypper install -y go git` |
| Alpine Linux | `doas apk add go git` |
| NixOS | none: the NixOS command below brings Go and git |
| Guix System | none: the Guix command below brings Go and git |
| macOS | `brew install go git` |
| FreeBSD | `su -m root -c 'pkg install -y go git'` |
| OpenBSD | `doas pkg_add go git` |
| NetBSD | `su -m root -c 'pkgin -y install go git' && PATH=$(ls -d /usr/pkg/go1*/bin \| tail -n 1):$PATH && export PATH` |
| Windows (Command Prompt or PowerShell 7) | `winget install --id GoLang.Go -e && winget install --id Git.Git -e` |
| Windows PowerShell 5.1 | `winget install --id GoLang.Go -e; if ($?) { winget install --id Git.Git -e }` |
<!-- /install:go-packages -->

On NetBSD, pkgsrc installs Go in a versioned folder such as
`/usr/pkg/go126/bin`; the table entry adds the newest one to `PATH`.
If the installed Go is older than 1.21, the build stops with an error;
install a newer Go.

### Go without administrator rights

Go's official archives unpack into your home folder.
Replace `go1.27.2` with the newest release listed at https://go.dev/dl/.
The checksum is taken from go.dev's release list.

Linux (use `sha256sum`) and macOS (use `shasum -a 256`; file
`go1.27.2.darwin-arm64.tar.gz`):

```
cd "$(mktemp -d)" && f=go1.27.2.linux-amd64.tar.gz && curl -fLO "https://go.dev/dl/$f" && sum=$(curl -fsSL 'https://go.dev/dl/?mode=json&include=all' | grep -A8 "\"$f\"" | sed -n 's/.*"sha256": *"\([0-9a-f]\{64\}\)".*/\1/p' | head -n 1) && test -n "$sum" && echo "$sum  $f" | sha256sum -c - && rm -rf "$HOME/.local/go" && mkdir -p "$HOME/.local" && tar -C "$HOME/.local" -xzf "$f" && cd / && rm -rf "$OLDPWD" && echo 'export PATH="$HOME/.local/go/bin:$HOME/.local/bin:$PATH"' >> "$HOME/.profile" && . "$HOME/.profile" && go version
```

Windows PowerShell:

```
& { $ErrorActionPreference = 'Stop'; [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; $f = 'go1.27.2.windows-amd64.zip'; $d = Join-Path $env:LOCALAPPDATA 'Programs'; New-Item -ItemType Directory -Force $d | Out-Null; Set-Location $d; try { Invoke-WebRequest -UseBasicParsing "https://go.dev/dl/$f" -OutFile $f; $j = Invoke-RestMethod -UseBasicParsing 'https://go.dev/dl/?mode=json&include=all'; $s = ($j | ForEach-Object { $_.files } | Where-Object { $_.filename -eq $f } | Select-Object -First 1).sha256; if (-not $s -or (Get-FileHash $f -Algorithm SHA256).Hash.ToLower() -ne $s) { throw 'CHECKSUM MISMATCH' }; Expand-Archive -Force $f -DestinationPath $d } finally { Remove-Item -ErrorAction SilentlyContinue $f }; $b = Join-Path $d 'go\bin'; $p = [Environment]::GetEnvironmentVariable('Path', 'User'); if (-not $p) { $p = '' }; if (($p -split ';') -notcontains $b) { [Environment]::SetEnvironmentVariable('Path', ($p.TrimEnd(';') + ';' + $b).TrimStart(';'), 'User') }; 'OK, open a new PowerShell window' }
```

Command Prompt:

```
(if not exist "%LOCALAPPDATA%\Programs" mkdir "%LOCALAPPDATA%\Programs") && cd /d "%LOCALAPPDATA%\Programs" && curl.exe -fLO https://go.dev/dl/go1.27.2.windows-amd64.zip && powershell -NoProfile -Command "$f='go1.27.2.windows-amd64.zip'; $j=Invoke-RestMethod -UseBasicParsing 'https://go.dev/dl/?mode=json&include=all'; $s=($j | ForEach-Object { $_.files } | Where-Object { $_.filename -eq $f } | Select-Object -First 1).sha256; if (-not $s -or (Get-FileHash $f -Algorithm SHA256).Hash.ToLower() -ne $s) { Write-Error 'CHECKSUM MISMATCH'; exit 1 }; $b=$env:LOCALAPPDATA+'\Programs\go\bin'; $p=[Environment]::GetEnvironmentVariable('Path','User'); if (-not $p) { $p='' }; if (($p -split ';') -notcontains $b) { [Environment]::SetEnvironmentVariable('Path', ($p.TrimEnd(';')+';'+$b).TrimStart(';'), 'User') }" && tar -xf go1.27.2.windows-amd64.zip && del go1.27.2.windows-amd64.zip && echo OK, open a new Command Prompt
```

On the BSDs, use the release binary when you have no administrator
rights; Go's archives for them need the system's own packages anyway.

### Build and install

Linux, macOS and the BSDs:

<!-- install:source-unix -->
```
t="$(mktemp -d)" && cd "$t" && git clone --depth 1 --branch v1.7.10 https://github.com/z4dm42f5kp-ux/numb-form.git && cd numb-form && export GOCACHE="$t/cache" GOFLAGS="-trimpath -mod=readonly" CGO_ENABLED=0 GOTOOLCHAIN=local && go build -o bin/ ./cmd/... && mkdir -p "$HOME/.local/bin" && install -m 0755 bin/* "$HOME/.local/bin/" && cd / && rm -rf "$t" && "$HOME/.local/bin/numb-form" -version
```
<!-- /install:source-unix -->

NixOS (brings Go and git for this command only):

<!-- install:source-nixos -->
```
nix-shell -p go git cacert --run 't="$(mktemp -d)" && cd "$t" && git clone --depth 1 --branch v1.7.10 https://github.com/z4dm42f5kp-ux/numb-form.git && cd numb-form && export GOCACHE="$t/cache" GOFLAGS="-trimpath -mod=readonly" CGO_ENABLED=0 GOTOOLCHAIN=local && go build -o bin/ ./cmd/... && mkdir -p "$HOME/.local/bin" && install -m 0755 bin/* "$HOME/.local/bin/" && cd / && rm -rf "$t" && "$HOME/.local/bin/numb-form" -version'
```
<!-- /install:source-nixos -->

Guix System (brings Go and git for this command only):

<!-- install:source-guix -->
```
guix shell go git nss-certs coreutils -- sh -c 'export SSL_CERT_DIR="$GUIX_ENVIRONMENT/etc/ssl/certs" GIT_SSL_CAINFO="$GUIX_ENVIRONMENT/etc/ssl/certs/ca-certificates.crt" && t="$(mktemp -d)" && cd "$t" && git clone --depth 1 --branch v1.7.10 https://github.com/z4dm42f5kp-ux/numb-form.git && cd numb-form && export GOCACHE="$t/cache" GOFLAGS="-trimpath -mod=readonly" CGO_ENABLED=0 GOTOOLCHAIN=local && go build -o bin/ ./cmd/... && mkdir -p "$HOME/.local/bin" && install -m 0755 bin/* "$HOME/.local/bin/" && cd / && rm -rf "$t" && "$HOME/.local/bin/numb-form" -version'
```
<!-- /install:source-guix -->

Windows PowerShell (no git needed):

<!-- install:source-windows -->
```
& { $ErrorActionPreference = 'Stop'; [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; $t = Join-Path $env:TEMP ('numb-form-' + [guid]::NewGuid()); $d = Join-Path $env:LOCALAPPDATA 'Programs\numb-form'; New-Item -ItemType Directory -Force $t, $d | Out-Null; try { Set-Location $t; Invoke-WebRequest -UseBasicParsing 'https://github.com/z4dm42f5kp-ux/numb-form/archive/refs/tags/v1.7.10.zip' -OutFile src.zip; Expand-Archive src.zip -DestinationPath $t; Set-Location (Join-Path $t 'numb-form-1.7.10'); $env:GOCACHE = Join-Path $t 'cache'; $env:GOFLAGS = '-trimpath -mod=readonly'; $env:CGO_ENABLED = '0'; $env:GOTOOLCHAIN = 'local'; go build -o $d ./cmd/...; if ($LASTEXITCODE -ne 0) { throw 'the build failed' } } finally { Set-Location $env:TEMP; Remove-Item -Recurse -Force -ErrorAction SilentlyContinue $t; Remove-Item Env:GOCACHE, Env:GOFLAGS, Env:CGO_ENABLED, Env:GOTOOLCHAIN -ErrorAction SilentlyContinue }; $p = [Environment]::GetEnvironmentVariable('Path', 'User'); if (-not $p) { $p = '' }; if (($p -split ';') -notcontains $d) { [Environment]::SetEnvironmentVariable('Path', ($p.TrimEnd(';') + ';' + $d).TrimStart(';'), 'User') }; & (Join-Path $d 'numb-form.exe') -version; 'OK, open a new PowerShell window' }
```
<!-- /install:source-windows -->

## Office software

numb-form edits .docx, .odt, .fodt and .rtf templates itself.
.doc, .pages and .numbers files need LibreOffice, Apache OpenOffice or
Apple Pages/Numbers on the same computer; see [formats.md](formats.md).

## Containers

See [containers.md](containers.md) for Docker, Podman (rootless, no
administrator rights) and Kubernetes.

## After installing

Save your name once, then start numb-form inside the working folder.

**Unix-like** (macOS, Linux, BSD), in Terminal:

```
numb-form config set person "Your Name" && cd /path/to/GWG && numb-form
```

**Windows** (10, 11), in PowerShell:

```
numb-form config set person "Your Name"; cd "H:\GWG"; numb-form
```

The [step-by-step guide](guide.md) explains every question it asks.
