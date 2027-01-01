# Executando numb-form em recipientes

> Tradução automática (Argos Translate) do [original em inglês](../containers.md). A versão em inglês é a que vale.

A imagem contém apenas os quatro programas estáticos (numb-form, numb-commit, dormência-data e dormência-typo, cada um com o banco de dados de fuso horário incorporado) e um pacote CA. Nenhuma imagem base é usada. Ele é executado como um usuário sem privilégios (UID 65532).

São necessários dois volumes:

* `/data`: the folder *above* the working folder. In the default direct mode numb-form writes the new folders into it. In review mode numb-form only reads it, so it can be mounted read-only, and numb-commit later writes the accepted folders into it.
* `/downloads`: registros e manifestos (modo direto, via `log_dir`) ou a cópia de revisão (modo de revisão).

Com `confirm = each` (o padrão) cada documento deve ser confirmado, de modo que o contêiner é executado interativamente (`-it`). Um arquivo de configuração é passado com `-f`, por exemplo a partir de um terceiro volume. No modo de revisão, execute numb-commit da mesma forma que você executou numb-form, com as mesmas montagens, porque o manifesto registra caminhos de container.

Defina `TZ` para que a data de avaliação use a hora local.

## Obtendo a imagem

Puxe a imagem de liberação assinada:

```
docker pull ghcr.io/z4dm42f5kp-ux/numb-form:latest && cosign verify ghcr.io/z4dm42f5kp-ux/numb-form:latest --certificate-identity-regexp '^https://github.com/z4dm42f5kp-ux/numb-form/\.github/workflows/release\.yml@refs/tags/v' --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

Ou compilá-lo localmente a partir de um checkout (necessita ir e docker ou podman):

```
git clone --depth 1 https://github.com/z4dm42f5kp-ux/numb-form.git && cd numb-form && container/build.sh numb-form:local
```

## Docker

**Unix-like** (macOS, Linux, BSD), em Terminal, começou dentro da pasta de trabalho (ou da pasta acima):

```
mkdir -p "$HOME/Downloads/numb-form-logs" && docker run --rm -it --user "$(id -u):$(id -g)" --read-only --cap-drop ALL --security-opt no-new-privileges -e TZ=Europe/Berlin -e XDG_STATE_HOME=/downloads/numb-form-logs -v "$PWD:/data" -v "$HOME/Downloads:/downloads" ghcr.io/z4dm42f5kp-ux/numb-form:latest
```

**Windows** (10, 11) com Docker Desktop, em Command Prompt (em PowerShell, escreva `${PWD}` para `%cd%` e `$env:USERPROFILE` para `%USERPROFILE%`):

```
docker run --rm -it --read-only --cap-drop ALL --security-opt no-new-privileges -e TZ=Europe/Berlin -e XDG_STATE_HOME=/downloads/numb-form-logs -v "%cd%:/data" -v "%USERPROFILE%\Downloads:/downloads" ghcr.io/z4dm42f5kp-ux/numb-form:latest
```

## Podman

O Rootless; `--userns=keep-id` mantém sua própria propriedade de arquivos e o `:Z` remarca os volumes em sistemas SELinux, como o Fedora. **Unix- like** (Linux, macOS, BSD), no Terminal:

```
mkdir -p "$HOME/Downloads/numb-form-logs" && podman run --rm -it --userns=keep-id --user "$(id -u):$(id -g)" --read-only --cap-drop ALL --security-opt no-new-privileges -e TZ=Europe/Berlin -e XDG_STATE_HOME=/downloads/numb-form-logs -v "$PWD:/data:Z" -v "$HOME/Downloads:/downloads:Z" ghcr.io/z4dm42f5kp-ux/numb-form:latest
```

## Modo de revisão em um recipiente

Monte a pasta de trabalho somente leitura para a execução, leitura-escrita para o commit e passe `mode = review` em um arquivo de configuração. **Unix- like** (Linux, macOS, BSD), no Terminal:

```
mkdir -p "$HOME/Downloads" && printf 'mode = review\n' > "$HOME/Downloads/review.conf" && docker run --rm -it --user "$(id -u):$(id -g)" --read-only --cap-drop ALL --security-opt no-new-privileges -e TZ=Europe/Berlin -v "$PWD:/data:ro" -v "$HOME/Downloads:/downloads" ghcr.io/z4dm42f5kp-ux/numb-form:latest -f /downloads/review.conf && docker run --rm -it --user "$(id -u):$(id -g)" --read-only --cap-drop ALL --security-opt no-new-privileges -v "$PWD:/data" -v "$HOME/Downloads:/downloads" --entrypoint /numb-commit ghcr.io/z4dm42f5kp-ux/numb-form:latest
```

Podman toma as mesmas opções mais `--userns=keep-id` e `:Z`.

## entorpecimento-data num recipiente

number-date escreve a planilha, então a pasta de trabalho é montada read-write. **Unix- like** (Linux, macOS, BSD), no Terminal:

```
docker run --rm -it --user "$(id -u):$(id -g)" --read-only --cap-drop ALL --security-opt no-new-privileges -e TZ=Europe/Berlin -e XDG_STATE_HOME=/downloads/numb-form-logs -v "$PWD:/data" -v "$HOME/Downloads:/downloads" --entrypoint /numb-date ghcr.io/z4dm42f5kp-ux/numb-form:latest
```

Podman toma as mesmas opções mais `--userns=keep-id` e `:Z`.

## Kubernetes

[`k8s/`](../../k8s) tem reivindicações de volume de exemplo e duas cápsulas interativas. Preencha o `numb-form-data` com a pasta de trabalho (ou a pasta acima dela), então:

```
kubectl apply -f k8s/pvc.yaml && kubectl apply -f k8s/numb-form-pod.yaml && kubectl wait --for=condition=Ready pod/numb-form --timeout=120s && kubectl attach -it numb-form && kubectl delete pod numb-form
```

No modo de revisão, reveja a cópia no volume `numb-form-downloads`, em seguida, commit:

```
kubectl apply -f k8s/numb-commit-pod.yaml && kubectl wait --for=condition=Ready pod/numb-commit --timeout=120s && kubectl attach -it numb-commit && kubectl delete pod numb-commit
```

Se o primeiro prompt foi impresso antes de você anexar, pressione Enter para vê-lo novamente. Os pods usam um sistema de arquivos root somente para leitura, soltam todas as capacidades, montam nenhum token de conta de serviço e param após 30 minutos.

## Prisão FreeBSD

O Docker não é executado nos BSDs. No FreeBSD, o script `numb-form-jail` executa os programas instalados em uma cadeia, o próprio container do FreeBSD, que faz parte do sistema base; nenhum software de container é necessário. A cadeia está vazia e somente para leitura, exceto duas pastas: a pasta atual como `/data` e sua pasta Downloads como `/downloads`. Ele não tem rede, executa o programa como você, não como root, e é removido com cada montagem quando o programa termina, também após Ctrl+C. Criar uma cadeia precisa de raiz, então o script é iniciado com `doas` (ou `sudo`). O script vem no arquivo de lançamento do FreeBSD, verificado como os programas. Instale os programas primeiro ([install.md](install.md)), depois instale o script uma vez, de propriedade do root (no arm64, escreva `arm64` para `amd64`).

**Unix- like** (FreeBSD), no Terminal:

<!-- install:freebsd-jail -->
```
cd "$(mktemp -d)" && fetch https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.2.1/numb-form_freebsd_amd64.tar.gz && sha256 -c a535bdcbf5f93320ad0bfae865dd9100dc5f9c95b58591aaa565c5c34458c932 numb-form_freebsd_amd64.tar.gz && tar -xzf numb-form_freebsd_amd64.tar.gz jail.sh && doas install -o root -g wheel -m 0555 jail.sh /usr/local/sbin/numb-form-jail && cd / && rm -rf "$OLDPWD" && echo OK
```
<!-- /install:freebsd-jail -->

Em seguida, dentro da pasta de trabalho (ou da pasta acima):

```
doas numb-form-jail numb-form
```

Escreva `numb-commit`, `numb-date` ou `numb-typo` em vez de `numb-form` para executar essas opções; as opções seguem o nome do programa. Os programas são retirados do `~/.local/bin`; para outra pasta, ou outra pasta Downloads, inicie-a como `doas env NUMBFORM_BIN=folder NUMBFORM_DOWNLOADS=folder numb-form-jail numb-form`.

## OpenBSD e NetBSD

O OpenBSD e o NetBSD não têm nenhum sistema de contêiner que execute esses programas. Nenhum é necessário: os programas são arquivos estáticos únicos que não usam nenhum outro software, ler apenas a pasta de trabalho, a planilha e o modelo, e entrar em contato com a rede apenas para `numb-form update`. Instale-os como descrito em [install.md](install.md), defina `online = no` no arquivo de configuração do sistema para desligar `numb-form update`, e execute-os como um usuário comum, nunca como root.
