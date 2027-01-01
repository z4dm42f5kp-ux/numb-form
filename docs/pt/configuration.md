# NUMB-FORM.CONF(5)

> Tradução automática (Argos Translate) do [original em inglês](../configuration.md). A versão em inglês é a que vale.

## NAME

**numb-form.conf** — Ficheiro de configuração numb-form

## DESCRIPTION

numb-form funciona sem um arquivo de configuração; os padrões abaixo são o comportamento documentado. Os arquivos são lidos nesta ordem, cada um substituindo o anterior:

1. O ficheiro do sistema, escrito por um administrador:

   | Sistema | Localização |
   | --- | --- |
   | Linux | `/etc/numb-form.conf` |
   | FreeBSD, OpenBSD, NetBSD | `/usr/local/etc/numb-form.conf`, senão `/etc/numb-form.conf` |
   | macOS | `/Library/Application Support/numb-form/numb-form.conf` |
   | Janelas | `%ProgramFiles%\numb-form\numb-form.conf` |

   Nos sistemas Unix é ignorado a menos que pertença ao root e não seja escrito por grupo ou outros.
2. O ficheiro por utilizador:

   | Sistema | Localização |
   | --- | --- |
   | Linux, BSD | `$XDG_CONFIG_HOME/numb-form/numb-form.conf` (`~/.config/numb-form/`) |
   | macOS | `~/Library/Application Support/numb-form/numb-form.conf` |
   | Janelas | `%APPDATA%\numb-form\numb-form.conf` |

3. Um ficheiro dado com o `-f file`.

Cada linha é `key = value`. Linhas começando com `#` são comentários, e ` #` começa um comentário após um valor. Os valores podem ser citados com `"`. Chaves desconhecidas e valores inválidos são erros, então erros de digitação são encontrados de uma vez. As chaves das versões mais antigas (`confirm`, `address_sources`, `address_fallback`, `reps_sources`, `reps_min_trust`, `reps_fallback`, `caution`, `website`, `search`, `browser`, `guess_domains`) são ignoradas com uma nota.

Gravar uma única configuração sem editar o ficheiro:

```
numb-form config set person "Erika Mustermann"
```

Crie um arquivo comentado por usuário com cada padrão e mostre as configurações efetivas.

**Unix- like** (macOS, Linux, BSD), no Terminal:

```
numb-form config init && numb-form config
```

**Windows** (10, 11), in PowerShell:

```
numb-form config init; numb-form config
```

## KEYS

The programs that use a key are named in brackets: **form** (numb-form), **commit** (numb-commit), **date** (numb-date), **update** (numb-form update). `numb-form config` lists every key with its effective value and the file that set it.

### Encontrando os arquivos

`overview_dir = Übersicht` [form, date]
: Padrão da pasta que detém a planilha. Case, acentos e pontuação são ignorados, e umlauts correspondem às duas ortografias, então `Übersicht` corresponde `3. Übersichten` e `Uebersicht`.

`header = Customer Name` [form, date]
: Rubrica da coluna nome da empresa. A data-dorm também tenta nomes comuns (`Customer`, `Company Name`, `Kunde`, `Cliente` e outros) e encontra a coluna *Report created* por si só.

`id_header = Customer ID` [form, date]
: Cabeçalho da coluna número do cliente, mostrado ao lado de cada empresa.

`template_name = Appendix A - Risk Assesment` [form, date]
: O nome do arquivo do modelo sem extensão; `Assessment` também corresponde.

### Valores escritos no formulário

`person =` [form]
: Nome da pessoa que processa o formulário; vazio significa perguntar uma vez por execução.

`language =`
: Língua das perguntas e mensagens de numb-form: `en` (inglês), `es` (espanhol) ou `de` (alemão). Vazio significa perguntar no início de cada execução, com a linguagem do sistema (`LC_ALL`, `LC_MESSAGES`, `LANG`, `LANGUAGE`) como o padrão. O texto escrito nos formulários é o inglês em cada idioma.

`date_format = DD/MM/YYYY` [form]
: Data de avaliação; fichas `DD`, `MM`, `YYYY`, `YY`. A data-dorm escreve sempre `DD-MM-YYYY`.

### Como funciona uma corrida

`mode = direct` | `review` [form, commit]
: **direct** (padrão): pastas e formulários são criados na pasta de trabalho em si. **review**: toda a pasta de trabalho é copiada pela primeira vez para Downloads, todo o trabalho acontece na cópia, e `numb-commit` copia as pastas aceitas de volta.

`fuzzy_threshold = 0.85` [form, date]
: Quão similar um nome de pasta deve ser oferecido como um par (0.5-1).

`unicode = basic` | `full` [form, date]
: Como os nomes das empresas e pastas são comparados. **basic** (padrão): caso, espaçamento, pontuação e os acentos das línguas da Europa Ocidental e Central (`é`, `ç`, `ł`, `ü` como `u` ou `ue`) são ignorados. **full**: também os acentos e formas especiais de cada outro alfabeto, por exemplo `ș`, `ğ`, `ǎ`, `ά` grego, ligaduras como `ﬁ` e letras de largura total como `Ａ`. A tabela extra é lida somente quando **full** está definido, então o padrão adiciona nenhum trabalho.

`timeout = none` [form, commit, date]
: Stop safely after this long, for example `30m` or `2h`; **none** (default) means no time limit.

`max_write_mb = 100` [form]
: A maioria dos megabytes de documentos que uma execução pode escrever (1-100).

`downloads =` [form, commit]
: Modo de revisão: pasta para a cópia; vazio significa sua pasta Downloads.

`log_dir =` [form, date]
: Pasta para logs; vazia significa a pasta de estado por usuário (`%LOCALAPPDATA%\numb-form\runs`, `~/Library/Logs/numb-form` ou `~/.local/state/numb-form/runs`). Registros de modo de revisão permanecem com a cópia em Downloads.

`commit_from =` [commit]
: A cópia de trabalho que o numb-commit commits, por exemplo `C:\Users\you\Downloads\14. GWG`; veja [numb-commit.md](numb-commit.md). Vazio: Pergunta numb-commit.

`commit_to =` [commit]
: A verdadeira pasta de trabalho em que o numb-commit copia a cópia de trabalho, por exemplo `F:\14. GWG`. Vazio: O numb-commit pede.

`online = yes` | `no` [update]
: Deixe `numb-form update` contatar o GitHub. Nada mais fica online.

### Formatos

`soffice =` [form]
: Caminho para LibreOffice ou Apache OpenOffice; em branco significa pesquisa.

`pages_converter = auto` | `pages-app` | `libreoffice`, `numbers_converter = auto` | `numbers-app` | `libreoffice` [form]
: Como os arquivos `.pages` e `.numbers` são convertidos. **auto** usa o aplicativo da Apple no macOS quando instalado, caso contrário LibreOffice.

`pages_write = no` [form]
: EXPERIMENTAL, macOS somente: salvar formulários preenchidos como `.pages` através de Apple Pages.

`legacy_formats = no` [form]
: SYSTEM FILE SOMENTE: permitir modelos `.doc` e planilhas `.xls`.

`legacy_output = docx` | `same` [form]
: Formulários preenchidos de um modelo `.doc` são `.docx`, ou `.doc` novamente.

## EXAMPLES

Salve seu nome para que não seja perguntado em cada execução:

```
person = Max Muster
```

Seu fluxo de trabalho anterior, com uma cópia de revisão em Downloads:

```
mode = review
```

Uma planilha alemã:

```
overview_dir = Übersicht
header = Firmenname
id_header = Kundennummer
```

## SEE ALSO

[usage.md](usage.md), [formats.md](formats.md)
