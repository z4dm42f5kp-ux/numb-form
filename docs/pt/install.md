# Instalando o numb-form

> Tradução automática (Argos Translate) do [original em inglês](../install.md). A versão em inglês é a que vale.

Não é programador? O guia [step-by-step-step](guide.md) tem a linha de instalação para Windows e explica o que fazer após a instalação.

numb-form é quatro programas estáticos, `numb-form`, `numb-commit`, `numb-date` e `numb-typo`, sem dependências. Cada sistema tem os mesmos programas e o mesmo comportamento.

Existem duas maneiras de instalá-los:

* Baixe um binário de lançamento. Isto nunca precisa de direitos de administrador.
* Compila a partir do código fonte com Go 1.21 ou posterior, com ou sem direitos de administrador.

Cada comando abaixo é uma única linha. Entendido. Para no primeiro passo que falha.

## Binários de liberação (sem direitos de administrador)

Cada comando instala uma versão estável, nomeada no comando, e verifica seu checksum SHA-256 contra o valor escrito no próprio comando. Um download alterado ou danificado para com um erro antes de tudo ser instalado. A soma de verificação vem desta página, não do servidor de onde os arquivos vêm, então um arquivo substituído no servidor não pode passar. Os comandos baixam somente sobre HTTPS, instalam em uma pasta que você possui e limpam depois de si mesmos.

Os comandos nesta página são escritos por um programa a partir de checksums assinados da versão (`scripts/install`). Após cada lançamento estável, um fluxo de trabalho verifica a assinatura Sigstore da versão e propõe os novos comandos; uma verificação diária pega uma versão perdida. `numb-form update` instala versões mais recentes da mesma forma.

Arquivos são chamados `numb-form_<os>_<arch>`, onde *os* é `linux`, `darwin` (macOS), `windows`, `freebsd`, `openbsd` ou `netbsd`, e *arch* é `amd64` ou `arm64` (Linux e Windows também têm `386`; Linux tem `armv7`). Para outro arquivo, substitua seu nome em ambos os lugares do comando e pegue seu checksum do [the table](#checksums).

### Linux

Um comando funciona em cada distribuição; ele precisa de `curl`, `tar`, `gzip` e `sha256sum`.

<!-- install:linux -->
```
cd "$(mktemp -d)" && curl --proto '=https' --tlsv1.2 -fsSLO https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.2.1/numb-form_linux_amd64.tar.gz && echo 'e336d789a9e758ea1d919f2adc5521d14d159572b644ddc325174d01e0dcc6b8  numb-form_linux_amd64.tar.gz' | sha256sum -c - && tar -xzf numb-form_linux_amd64.tar.gz && mkdir -p "$HOME/.local/bin" && install -m 0755 numb-form numb-commit numb-date "$HOME/.local/bin/" && cd / && rm -rf "$OLDPWD" && "$HOME/.local/bin/numb-form" -version
```
<!-- /install:linux -->

Nos computadores ARM (arm64):

<!-- install:linux-arm64 -->
```
cd "$(mktemp -d)" && curl --proto '=https' --tlsv1.2 -fsSLO https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.2.1/numb-form_linux_arm64.tar.gz && echo 'c44b5089a40a6883e9a1531f0bcde6e9afaf9698f05e857f11f81475042405b0  numb-form_linux_arm64.tar.gz' | sha256sum -c - && tar -xzf numb-form_linux_arm64.tar.gz && mkdir -p "$HOME/.local/bin" && install -m 0755 numb-form numb-commit numb-date "$HOME/.local/bin/" && cd / && rm -rf "$OLDPWD" && "$HOME/.local/bin/numb-form" -version
```
<!-- /install:linux-arm64 -->

Se o comando reporta que `curl` ou outro programa está faltando, instale-o primeiro:

<!-- install:linux-tools -->
| Distribuição | Instalar o que o comando precisa (uma vez) |
| --- | --- |
| Debian 13 e sistemas baseados nele | `sudo apt-get update && sudo apt-get install -y curl ca-certificates` |
| Fedora 44 (curl está instalado) | `sudo dnf install -y tar gzip` |
| Arch Linux | `sudo pacman -S --needed curl tar gzip` |
| Gentoo | `sudo emerge --ask --noreplace net-misc/curl` |
| Void Linux | `sudo xbps-install -Sy curl` |
| Tumbleweed e Salto 16 | `sudo zypper install -y curl tar gzip` |
| Alpine Linux | `doas apk add curl` |
| NixOS | `nix-shell -p curl` (um shell com cacho; execute o comando dentro dele) |
| Sistema Guix | `guix shell curl tar gzip coreutils` (um shell com eles; execute o comando dentro dele) |
<!-- /install:linux-tools -->

Essas distribuições são testadas antes de cada versão menor (vX.Y.0): Debian 13, Fedora 44, Arch Linux, Gentoo, Void Linux, openSUSE Tumbleweed e Leap 16, Alpine Linux, NixOS e Guix.

### macOS

Silício de maçã (M1 e posterior):

<!-- install:macos -->
```
cd "$(mktemp -d)" && curl --proto '=https' --tlsv1.2 -fsSLO https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.2.1/numb-form_darwin_arm64.tar.gz && echo 'bb3284a2412fe68075be90e5f4df81284c536af9b304a10ffd5112cef21cb396  numb-form_darwin_arm64.tar.gz' | shasum -a 256 -c - && tar -xzf numb-form_darwin_arm64.tar.gz && { xattr -d com.apple.quarantine numb-form numb-commit numb-date 2>/dev/null || true; } && mkdir -p "$HOME/.local/bin" && install -m 0755 numb-form numb-commit numb-date "$HOME/.local/bin/" && cd / && rm -rf "$OLDPWD" && "$HOME/.local/bin/numb-form" -version
```
<!-- /install:macos -->

Macs Intel:

<!-- install:macos-intel -->
```
cd "$(mktemp -d)" && curl --proto '=https' --tlsv1.2 -fsSLO https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.2.1/numb-form_darwin_amd64.tar.gz && echo '54ea02b6c4e055aceed0fefce86677afc043a10cd0ee0cae2fe3532ce0260d0b  numb-form_darwin_amd64.tar.gz' | shasum -a 256 -c - && tar -xzf numb-form_darwin_amd64.tar.gz && { xattr -d com.apple.quarantine numb-form numb-commit numb-date 2>/dev/null || true; } && mkdir -p "$HOME/.local/bin" && install -m 0755 numb-form numb-commit numb-date "$HOME/.local/bin/" && cd / && rm -rf "$OLDPWD" && "$HOME/.local/bin/numb-form" -version
```
<!-- /install:macos-intel -->

Os binários não são autenticados pela Apple; a etapa `xattr` remove a bandeira de quarentena de download após a verificação do checksum.

### Janelas 10 e 11

Comandos para ambas as conchas seguem. Use o que corresponde à janela que você tem aberta: Windows PowerShell (azul, prompt `PS C:\>`) ou Command Prompt (preto, prompt `C:\>`). Eles instalam no `%LOCALAPPDATA%\Programs\numb-form` e adicionam ao seu próprio `PATH`; não são necessários direitos de administrador.

Windows PowerShell 5.1 não tem `&&`. Os comandos PowerShell param, portanto, no primeiro erro com `$ErrorActionPreference = 'Stop'`, que tem o mesmo efeito.

Windows PowerShell:

<!-- install:windows -->
```
& { $ErrorActionPreference = 'Stop'; [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; $z = 'numb-form_windows_amd64.zip'; $d = Join-Path $env:LOCALAPPDATA 'Programs\numb-form'; New-Item -ItemType Directory -Force $d | Out-Null; Set-Location $d; try { Invoke-WebRequest -UseBasicParsing "https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.2.1/$z" -OutFile $z; if ((Get-FileHash $z -Algorithm SHA256).Hash.ToLower() -ne '26f893d6306babb42a2b2a801519e9136f1c91850233cf02206706c7701d8a91') { throw 'CHECKSUM MISMATCH' }; Expand-Archive -Force $z -DestinationPath $d } finally { Remove-Item -ErrorAction SilentlyContinue $z }; $p = [Environment]::GetEnvironmentVariable('Path', 'User'); if (-not $p) { $p = '' }; if (($p -split ';') -notcontains $d) { [Environment]::SetEnvironmentVariable('Path', ($p.TrimEnd(';') + ';' + $d).TrimStart(';'), 'User') }; & (Join-Path $d 'numb-form.exe') -version; 'OK, open a new PowerShell window' }
```
<!-- /install:windows -->

Command Prompt:

<!-- install:windows-cmd -->
```
(if not exist "%LOCALAPPDATA%\Programs\numb-form" mkdir "%LOCALAPPDATA%\Programs\numb-form") && cd /d "%LOCALAPPDATA%\Programs\numb-form" && curl.exe --proto =https --tlsv1.2 -fsSLO https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.2.1/numb-form_windows_amd64.zip && powershell -NoProfile -Command "if ((Get-FileHash numb-form_windows_amd64.zip -Algorithm SHA256).Hash.ToLower() -ne '26f893d6306babb42a2b2a801519e9136f1c91850233cf02206706c7701d8a91') { Write-Error 'CHECKSUM MISMATCH'; exit 1 }; $d=$env:LOCALAPPDATA+'\Programs\numb-form'; $p=[Environment]::GetEnvironmentVariable('Path','User'); if (-not $p) { $p='' }; if (($p -split ';') -notcontains $d) { [Environment]::SetEnvironmentVariable('Path', ($p.TrimEnd(';')+';'+$d).TrimStart(';'), 'User') }" && tar -xf numb-form_windows_amd64.zip && del numb-form_windows_amd64.zip && numb-form.exe -version && echo OK, open a new Command Prompt
```
<!-- /install:windows-cmd -->

### Reinstalar ou atualizar no Windows

`numb-form update` faz isso por si só (veja [usage](usage.md)); ele funciona da mesma forma em todos os sistemas. Se não conseguir conectar, feche todas as janelas do numb-form, então execute isso no Windows PowerShell. Ele substitui os programas, mantém suas configurações e imprime a versão instalada.

<!-- install:windows-reinstall -->
```
& { $ErrorActionPreference = 'Stop'; if (Get-Process numb-form, numb-commit, numb-date, numb-typo -ErrorAction SilentlyContinue) { throw 'Close every numb-form window first, then run this again' }; [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; $z = 'numb-form_windows_amd64.zip'; $d = Join-Path $env:LOCALAPPDATA 'Programs\numb-form'; New-Item -ItemType Directory -Force $d | Out-Null; Push-Location $d; try { Invoke-WebRequest -UseBasicParsing "https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.2.1/$z" -OutFile $z; if ((Get-FileHash $z -Algorithm SHA256).Hash.ToLower() -ne '26f893d6306babb42a2b2a801519e9136f1c91850233cf02206706c7701d8a91') { throw 'CHECKSUM MISMATCH' }; Remove-Item -Force -ErrorAction SilentlyContinue numb-form.exe, numb-commit.exe, numb-date.exe; Expand-Archive -Force $z -DestinationPath $d } finally { Remove-Item -ErrorAction SilentlyContinue $z; Pop-Location }; $p = [Environment]::GetEnvironmentVariable('Path', 'User'); if (-not $p) { $p = '' }; if (($p -split ';') -notcontains $d) { [Environment]::SetEnvironmentVariable('Path', ($p.TrimEnd(';') + ';' + $d).TrimStart(';'), 'User') }; & (Join-Path $d 'numb-form.exe') -version; 'OK, reinstalled. Your settings are kept. Open a new PowerShell window' }
```
<!-- /install:windows-reinstall -->

### FreeBSD

<!-- install:freebsd -->
```
cd "$(mktemp -d)" && fetch https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.2.1/numb-form_freebsd_amd64.tar.gz && sha256 -c a535bdcbf5f93320ad0bfae865dd9100dc5f9c95b58591aaa565c5c34458c932 numb-form_freebsd_amd64.tar.gz && tar -xzf numb-form_freebsd_amd64.tar.gz && mkdir -p "$HOME/.local/bin" && install -m 0755 numb-form numb-commit numb-date "$HOME/.local/bin/" && cd / && rm -rf "$OLDPWD" && "$HOME/.local/bin/numb-form" -version
```
<!-- /install:freebsd -->

### OpenBSD

<!-- install:openbsd -->
```
cd "$(mktemp -d)" && ftp https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.2.1/numb-form_openbsd_amd64.tar.gz && test "$(sha256 -q numb-form_openbsd_amd64.tar.gz)" = dd0c3b9b04c614c0b1a634ee84fded10011b7b4abdef2539cb88237fa1ec42cb && tar -xzf numb-form_openbsd_amd64.tar.gz && mkdir -p "$HOME/.local/bin" && install -m 0755 numb-form numb-commit numb-date "$HOME/.local/bin/" && cd / && rm -rf "$OLDPWD" && "$HOME/.local/bin/numb-form" -version
```
<!-- /install:openbsd -->

### NetBSD

<!-- install:netbsd -->
```
cd "$(mktemp -d)" && ftp https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.2.1/numb-form_netbsd_amd64.tar.gz && test "$(cksum -a SHA256 numb-form_netbsd_amd64.tar.gz)" = 'SHA256 (numb-form_netbsd_amd64.tar.gz) = 949174f1434f2e3e529a4f55f5dcff4aaa314b507a1c7a4bf1ab1887134e1c8b' && tar -xzf numb-form_netbsd_amd64.tar.gz && mkdir -p "$HOME/.local/bin" && install -m 0755 numb-form numb-commit numb-date "$HOME/.local/bin/" && cd / && rm -rf "$OLDPWD" && "$HOME/.local/bin/numb-form" -version
```
<!-- /install:netbsd -->

No Linux, no macOS e nos BSDs, certifique-se de que o `~/.local/bin` está no `PATH`:

```
echo 'export PATH="$HOME/.local/bin:$PATH"' >> "$HOME/.profile" && . "$HOME/.profile"
```

### Somas de verificação

<!-- install:checksums -->
| Ficheiro v1.2.1 | SHA-256 |
| --- | --- |
| `numb-form_darwin_amd64.tar.gz` | `54ea02b6c4e055aceed0fefce86677afc043a10cd0ee0cae2fe3532ce0260d0b` |
| `numb-form_darwin_arm64.tar.gz` | `bb3284a2412fe68075be90e5f4df81284c536af9b304a10ffd5112cef21cb396` |
| `numb-form_freebsd_amd64.tar.gz` | `a535bdcbf5f93320ad0bfae865dd9100dc5f9c95b58591aaa565c5c34458c932` |
| `numb-form_freebsd_arm64.tar.gz` | `3d6f362be408cb282d862f4a442ef6663495fc5fdc15de6cd7ff87a3ba0ebf01` |
| `numb-form_linux_386.tar.gz` | `c1f4eeb5192169bdbb938abf6a55c4a9584b1ba3b78a4624719fee3874c151a8` |
| `numb-form_linux_amd64.tar.gz` | `e336d789a9e758ea1d919f2adc5521d14d159572b644ddc325174d01e0dcc6b8` |
| `numb-form_linux_arm64.tar.gz` | `c44b5089a40a6883e9a1531f0bcde6e9afaf9698f05e857f11f81475042405b0` |
| `numb-form_linux_armv7.tar.gz` | `633be78a65423d29c5b33c2c909801f080d86c78643d9539b041c0dfe2c32952` |
| `numb-form_netbsd_amd64.tar.gz` | `949174f1434f2e3e529a4f55f5dcff4aaa314b507a1c7a4bf1ab1887134e1c8b` |
| `numb-form_netbsd_arm64.tar.gz` | `c17809e0afbff7bafc78d53927d3dbc6a575557c43c0c4687e8aa50dae8f672f` |
| `numb-form_openbsd_amd64.tar.gz` | `dd0c3b9b04c614c0b1a634ee84fded10011b7b4abdef2539cb88237fa1ec42cb` |
| `numb-form_openbsd_arm64.tar.gz` | `8aff77e9100dad9708f7b5131162d2828d01ba7eceb78f2c24ab762b2b890e4e` |
| `numb-form_windows_386.zip` | `3a02f2809d5162e91ecd9ffc3282685e895217cecd97e0b2787a3ffa71bfb003` |
| `numb-form_windows_amd64.zip` | `26f893d6306babb42a2b2a801519e9136f1c91850233cf02206706c7701d8a91` |
| `numb-form_windows_arm64.zip` | `d7655c63e379bbd6d1cc1556a8be305cc42464730b5bc4fe0eb9c2fafbe8f40e` |
<!-- /install:checksums -->

### Construções de rolamentos

Depois de cada alteração para `main`, GitHub Actions executa os testes, reconstrói todos os arquivos e substitui os arquivos do pré-lançamento rolling (release tag `edge`). Seus arquivos são confirmados, assinados e atestados como uma liberação estável. `releases/latest` significa sempre a mais nova versão estável; a compilação de rolamentos nunca é marcada como a mais recente. `numb-form update rolling` muda para ele, `numb-form update stable` volta.

A compilação rolling muda após cada mudança para `main`, de modo que sua soma de verificação não pode ser escrita nesta página. Seus comandos verificam o arquivo baixado contra o próprio `SHA256SUMS` da compilação, que protege contra downloads danificados, mas não contra um arquivo substituído no servidor. Use versões estáveis para trabalho real. No Linux:

```
cd "$(mktemp -d)" && curl -fLO https://github.com/z4dm42f5kp-ux/numb-form/releases/download/edge/numb-form_linux_amd64.tar.gz && curl -fLO https://github.com/z4dm42f5kp-ux/numb-form/releases/download/edge/SHA256SUMS && grep ' numb-form_linux_amd64.tar.gz$' SHA256SUMS | sha256sum -c - && tar -xzf numb-form_linux_amd64.tar.gz && mkdir -p "$HOME/.local/bin" && install -m 0755 numb-form numb-commit numb-date numb-typo "$HOME/.local/bin/" && cd / && rm -rf "$OLDPWD" && numb-form -version
```

Executar um comando de instalação novamente também é como reinstalar: ele substitui os programas e deixa a configuração sozinha. `numb-form -version` mostra `rolling-<commit>` para uma construção de rolamento (`edge-<commit>` para os mais velhos).

### Verificando quem construiu uma versão

Os resultados provam que o download está intacto. Para provar que foi construído pelo fluxo de trabalho de lançamento deste repositório, verifique o certificado de procedência de compilação com o GitHub CLI:

```
gh attestation verify numb-form_linux_amd64.tar.gz --repo z4dm42f5kp-ux/numb-form
```

ou a assinatura Sigstore do ficheiro de validação com cosign:

```
cosign verify-blob --bundle SHA256SUMS.sigstore.json --certificate-identity-regexp '^https://github.com/z4dm42f5kp-ux/numb-form/\.github/workflows/release\.yml@refs/tags/v' --certificate-oidc-issuer https://token.actions.githubusercontent.com SHA256SUMS
```

Uma versão também pode ter `SHA256SUMS.asc`, uma assinatura PGP do arquivo checksum, para sistemas que têm GnuPG, mas não cosign. Ele é feito apenas uma vez que o proprietário tenha configurado uma chave de lançamento; sua chave pública é `.github/release-key.asc` no repositório. Verifique com o GnuPG, na pasta com os downloads:

```
curl -fLO https://raw.githubusercontent.com/z4dm42f5kp-ux/numb-form/main/.github/release-key.asc && gpg --import release-key.asc && gpg --verify SHA256SUMS.asc SHA256SUMS
```

Uma boa assinatura e uma combinação de checksum provam que o arquivo é o único que o fluxo de trabalho de liberação construiu.

## Numa rede de empresas

As redes da empresa geralmente enviam todas as conexões através de um proxy, inspecionam conexões criptografadas ou permitem apenas hosts listados. O numb-form só precisa desses hosts, sobre HTTPS (porto 443), e apenas para instalar ou atualizar:

| Máquina | Usado para |
| --- | --- |
| `github.com` | as páginas de lançamento e downloads |
| `objects.githubusercontent.com`, `release-assets.githubusercontent.com` | os arquivos do GitHub enviam um download para |

Formulários de preenchimento, numb-commit, data-dorm e tipo-dorm nunca usam a rede. O `numb-form update` recusa todas as outras máquinas.

### Um proxy

**Windows** (10, 11): the install lines use `Invoke-WebRequest`, which uses the proxy set in Windows. If the proxy asks for your Windows sign-in, the download stops with `(407) Proxy Authentication Required`. Then paste this line first, in the same window, and the install line after it:

```
[Net.WebRequest]::DefaultWebProxy.Credentials = [Net.CredentialCache]::DefaultNetworkCredentials; if ($?) { 'OK, the proxy gets your Windows sign-in in this window' }
```

`numb-form update` lê o proxy da variável de ambiente `HTTPS_PROXY` apenas, não das configurações do Windows. Pergunte ao departamento de TI o endereço proxy, então, por exemplo:

```
$env:HTTPS_PROXY = 'http://proxy.example.com:8080'; if ($?) { numb-form update stable }
```

A variável segura apenas para essa janela. `numb-form update` não pode responder a um proxy que solicita o login do Windows (NTLM ou Kerberos). Use a linha de instalação com a linha acima, ou uma pasta compartilhada (abaixo).

**Unix-like** (macOS, Linux, BSD): `curl` e `numb-form update` ambos leram `HTTPS_PROXY`:

```
export HTTPS_PROXY=http://proxy.example.com:8080 && numb-form update stable
```

### Conexões inspecionadas

Alguns proxies descriptografam e recriptam HTTPS com um certificado da empresa. numb-form confia nele quando a empresa o instalou no computador: no Windows e macOS numb-form usa os certificados do sistema, e no Linux e BSD o arquivo de certificado do sistema (`SSL_CERT_FILE` nomeia outro). Os checksums ainda protegem o download: um arquivo alterado em seu caminho não corresponde e não está instalado.

### Instalando de uma pasta compartilhada

Onde os computadores não conseguem alcançar o GitHub, um administrador baixa uma versão uma vez e coloca-a em uma pasta compartilhada:

1. Baixe `numb-form_windows_amd64.zip` e `SHA256SUMS` do lançamento da página [releases](https://github.com/z4dm42f5kp-ux/numb-form/releases) em um computador que pode chegar ao GitHub.
2. Compare a soma de verificação do arquivo com a tabela em [Checkssums](#checksums), ou verifique-o como em [Verifying quem construiu uma versão](#verifying-who-built-a-release).
3. Copie ambos os arquivos em uma pasta que os usuários podem ler e apenas administradores podem mudar, por exemplo `\\server\software\numb-form`.

Cada usuário então instala a partir dessa pasta, sem acesso de rede ao GitHub. Substituir o `\\server\software\numb-form` pela pasta real:

```
& { $ErrorActionPreference = 'Stop'; $s = '\\server\software\numb-form'; $z = 'numb-form_windows_amd64.zip'; $d = Join-Path $env:LOCALAPPDATA 'Programs\numb-form'; New-Item -ItemType Directory -Force $d | Out-Null; Push-Location $d; try { Copy-Item (Join-Path $s $z) $z; $h = (Get-FileHash $z -Algorithm SHA256).Hash.ToLower(); if (-not (Select-String -Path (Join-Path $s 'SHA256SUMS') -SimpleMatch "$h  $z" -Quiet)) { throw 'CHECKSUM MISMATCH' }; Expand-Archive -Force $z -DestinationPath $d } finally { Remove-Item -ErrorAction SilentlyContinue $z; Pop-Location }; $p = [Environment]::GetEnvironmentVariable('Path', 'User'); if (-not $p) { $p = '' }; if (($p -split ';') -notcontains $d) { [Environment]::SetEnvironmentVariable('Path', ($p.TrimEnd(';') + ';' + $d).TrimStart(';'), 'User') }; & (Join-Path $d 'numb-form.exe') -version; 'OK, open a new PowerShell window' }
```

Imprime a versão e `OK, open a new PowerShell window`. `CHECKSUM MISMATCH` significa que o arquivo na pasta compartilhada está danificado ou não pertence ao seu `SHA256SUMS`: diga ao administrador. Para atualizar, o administrador substitui ambos os arquivos e cada usuário executa a linha novamente. As configurações são mantidas.

## Construção a partir da origem

O projeto não tem módulos de terceiros: `go.mod` não tem linhas `require` e a compilação não baixa nada além de Go si mesmo. Os comandos abaixo constroem a mesma versão estável que os binários acima, a partir de sua tag, com Go 1.21 ou posterior. Eles usam um cache de compilação temporário que é excluído depois, definir `GOTOOLCHAIN=local` para que Go nunca baixa outra ferramenta, e instalar em `~/.local/bin` (Windows: `%LOCALAPPDATA%\Programs\numb-form`). Um programa construído a partir de fontes imprime `dev` como sua versão, e `numb-form update` não o substitui.

1. Instale Go e git, com ou sem direitos de administrador (abaixo).
2. Execute o comando de compilação do seu sistema.
3. Verifique o resultado: `numb-form -version` imprime `dev`.

### Ir com os direitos do administrador

<!-- install:go-packages -->
| Sistema | Instalar Go e git |
| --- | --- |
| Debian 13 e sistemas baseados nele | `sudo apt-get update && sudo apt-get install -y golang-go git ca-certificates` |
| Fedora 44 | `sudo dnf install -y golang git` |
| Arch Linux (repositórios oficiais, sem AUR) | `sudo pacman -S --needed go git` |
| Gentoo | `sudo emerge --ask --noreplace dev-lang/go dev-vcs/git` |
| Void Linux | `sudo xbps-install -Sy go git` |
| Tumbleweed e Salto 16 | `sudo zypper install -y go git` |
| Alpine Linux | `doas apk add go git` |
| NixOS | none: o comando NixOS abaixo traz Go e git |
| Sistema Guix | nenhum: o comando Guix abaixo traz Go e git |
| macOS | `brew install go git` |
| FreeBSD | `su -m root -c 'pkg install -y go git'` |
| OpenBSD | `doas pkg_add go git` |
| NetBSD | `su -m root -c 'pkgin -y install go git' && PATH=$(ls -d /usr/pkg/go1*/bin \| tail -n 1):$PATH && export PATH` |
| Windows (Command Prompt ou PowerShell 7) | `winget install --id GoLang.Go -e && winget install --id Git.Git -e` |
| Windows PowerShell 5.1 | `winget install --id GoLang.Go -e; if ($?) { winget install --id Git.Git -e }` |
<!-- /install:go-packages -->

No NetBSD, o pkgsrc instala Vá em uma pasta versionada como o `/usr/pkg/go126/bin`; o item tabela adiciona o mais novo ao `PATH`. Se o Go instalado for mais antigo do que 1.21, a compilação para com um erro; instale um Go mais novo.

### Ir sem direitos de administrador

Os arquivos oficiais da Go desempacotem na sua pasta pessoal. Substituir `go1.27.2` pela mais nova versão listada no https://go.dev/dl/. O checksum é retirado da lista de lançamentos do go.dev.

Linux (use `sha256sum`) e macOS (use `shasum -a 256`; arquivo `go1.27.2.darwin-arm64.tar.gz`):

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

Nos BSDs, use o binário de lançamento quando você não tiver direitos de administrador; Os arquivos do Go precisam dos pacotes do sistema.

### Compilar e instalar

Linux, macOS e os BSDs:

<!-- install:source-unix -->
```
t="$(mktemp -d)" && cd "$t" && git clone --depth 1 --branch v1.2.1 https://github.com/z4dm42f5kp-ux/numb-form.git && cd numb-form && export GOCACHE="$t/cache" GOFLAGS="-trimpath -mod=readonly" CGO_ENABLED=0 GOTOOLCHAIN=local && go build -o bin/ ./cmd/... && mkdir -p "$HOME/.local/bin" && install -m 0755 bin/* "$HOME/.local/bin/" && cd / && rm -rf "$t" && "$HOME/.local/bin/numb-form" -version
```
<!-- /install:source-unix -->

NixOS (brings Go e git apenas para este comando):

<!-- install:source-nixos -->
```
nix-shell -p go git cacert --run 't="$(mktemp -d)" && cd "$t" && git clone --depth 1 --branch v1.2.1 https://github.com/z4dm42f5kp-ux/numb-form.git && cd numb-form && export GOCACHE="$t/cache" GOFLAGS="-trimpath -mod=readonly" CGO_ENABLED=0 GOTOOLCHAIN=local && go build -o bin/ ./cmd/... && mkdir -p "$HOME/.local/bin" && install -m 0755 bin/* "$HOME/.local/bin/" && cd / && rm -rf "$t" && "$HOME/.local/bin/numb-form" -version'
```
<!-- /install:source-nixos -->

Sistema Guix (traga Go e git apenas para este comando):

<!-- install:source-guix -->
```
guix shell go git nss-certs coreutils -- sh -c 'export SSL_CERT_DIR="$GUIX_ENVIRONMENT/etc/ssl/certs" GIT_SSL_CAINFO="$GUIX_ENVIRONMENT/etc/ssl/certs/ca-certificates.crt" && t="$(mktemp -d)" && cd "$t" && git clone --depth 1 --branch v1.2.1 https://github.com/z4dm42f5kp-ux/numb-form.git && cd numb-form && export GOCACHE="$t/cache" GOFLAGS="-trimpath -mod=readonly" CGO_ENABLED=0 GOTOOLCHAIN=local && go build -o bin/ ./cmd/... && mkdir -p "$HOME/.local/bin" && install -m 0755 bin/* "$HOME/.local/bin/" && cd / && rm -rf "$t" && "$HOME/.local/bin/numb-form" -version'
```
<!-- /install:source-guix -->

Windows PowerShell (sem necessidade):

<!-- install:source-windows -->
```
& { $ErrorActionPreference = 'Stop'; [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; $t = Join-Path $env:TEMP ('numb-form-' + [guid]::NewGuid()); $d = Join-Path $env:LOCALAPPDATA 'Programs\numb-form'; New-Item -ItemType Directory -Force $t, $d | Out-Null; try { Set-Location $t; Invoke-WebRequest -UseBasicParsing 'https://github.com/z4dm42f5kp-ux/numb-form/archive/refs/tags/v1.2.1.zip' -OutFile src.zip; Expand-Archive src.zip -DestinationPath $t; Set-Location (Join-Path $t 'numb-form-1.2.1'); $env:GOCACHE = Join-Path $t 'cache'; $env:GOFLAGS = '-trimpath -mod=readonly'; $env:CGO_ENABLED = '0'; $env:GOTOOLCHAIN = 'local'; go build -o $d ./cmd/...; if ($LASTEXITCODE -ne 0) { throw 'the build failed' } } finally { Set-Location $env:TEMP; Remove-Item -Recurse -Force -ErrorAction SilentlyContinue $t; Remove-Item Env:GOCACHE, Env:GOFLAGS, Env:CGO_ENABLED, Env:GOTOOLCHAIN -ErrorAction SilentlyContinue }; $p = [Environment]::GetEnvironmentVariable('Path', 'User'); if (-not $p) { $p = '' }; if (($p -split ';') -notcontains $d) { [Environment]::SetEnvironmentVariable('Path', ($p.TrimEnd(';') + ';' + $d).TrimStart(';'), 'User') }; & (Join-Path $d 'numb-form.exe') -version; 'OK, open a new PowerShell window' }
```
<!-- /install:source-windows -->

## Software de escritório

numb-form edita os próprios modelos .docx, .odt, .fodt e .rtf. Os arquivos .doc, .pages e .numbers precisam de LibreOffice, Apache OpenOffice ou Apple Pages/Numbers no mesmo computador; veja [formats.md](formats.md).

## Recipientes

Ver [containers.md](containers.md) para Docker, Podman (sem raiz, sem direitos de administrador) e Kubernetes.

## Após a instalação

Salve seu nome uma vez e, em seguida, inicie numb-form dentro da pasta de trabalho.

**Unix- like** (macOS, Linux, BSD), no Terminal:

```
numb-form config set person "Your Name" && cd /path/to/GWG && numb-form
```

**Windows** (10, 11), in PowerShell:

```
numb-form config set person "Your Name"; cd "H:\GWG"; numb-form
```

O guia [step-by-step-step](guide.md) explica cada pergunta que ele faz.
