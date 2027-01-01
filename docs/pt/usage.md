# NUMB-FORM(1)

> Tradução automática (Argos Translate) do [original em inglês](../usage.md). A versão em inglês é a que vale.

## NAME

**numb-form** — preencher formulários de avaliação do risco (com **numb-commit**, **numb-date** e **numb-typo**)

## SYNOPSIS

```
numb-form [-f conf] [-y] [-offline] [-root dir] [-downloads dir] [-timeout duration]
numb-form [-f conf] check-template template [sample]
numb-form [-f conf] config [init | set key value]
numb-form [-f conf] update [stable | rolling | v1.2.3]
numb-form rollback
```

numb-commit, dormência-data e dormência-typo têm suas próprias páginas: [numb-commit.md](numb-commit.md), [numb-date.md](numb-date.md), [numb-typo.md](numb-typo.md).

## DESCRIPTION

**numb-form** é iniciado dentro da pasta de trabalho, a pasta que detém o modelo ea pasta de visão geral (por exemplo `GWG`). Também pode ser iniciado um nível acima dele: a pasta de trabalho é então a única pasta encontrada lá, ou a que contém uma pasta de visão geral, ou o usuário é perguntado. `-root` nomeia explicitamente a pasta de trabalho.

Pessoal do escritório: consulte o guia [step-by-step](guide.md).

A pasta de trabalho deve conter:

* uma pasta de visão geral cujo nome contém `overview_dir` (padrão `Übersicht`, correspondente `3. Übersichten`), com exatamente uma planilha;
* o modelo, chamado `template_name` (padrão `Appendix A - Risk Assesment`), em seu nível superior.

Formatos suportados estão listados em [formats.md](formats.md). As configurações são descritas em [configuration.md](configuration.md).

Uma execução procede do seguinte modo:

1. O modelo é verificado com um preenchimento experimental de cada campo. A execução pára se a secção A, ou qualquer outro rótulo que não *Commercial Registry Number*, não puder ser encontrada ou não estiver vazia.
2. A linguagem das perguntas e mensagens é retirada da configuração `language`, ou escolhida primeiro:

   ```
   Language / Idioma / Sprache:
     1) English
     2) Español
     3) Deutsch
   1, 2, 3 [1]:
   ```

   Enter toma a linguagem do sistema. A resposta também pode ser `en`, `es`, `de` ou o nome do idioma. Os formulários são escritos em inglês em cada idioma, e as cartas de resposta permanecem as mesmas (`a`, `e`, `r`, `y`, `n`). Em seguida, o nome da pessoa que processa o formulário é retirado da configuração, ou digitado uma vez.
3. Com `mode = review`, toda a pasta de trabalho é copiada para `Downloads/numb-form-runs/<date>_<time>_<id>/` e tudo depois desta etapa acontece na cópia. Com o `mode = direct` (o padrão), a pasta de trabalho em si é usada e o log vai para a pasta de estado por usuário.
4. Os nomes das empresas são lidos da coluna `Customer Name`, de cima para baixo. Todas as outras colunas são ignoradas, incluindo `Report created`. O numb-form nunca escreve a planilha; seu checksum SHA-256 é verificado antes e depois da execução.
5. Para cada empresa, as pastas na pasta de trabalho e todas as suas subpastas são pesquisadas. Nomes são comparados ignorando caso, acentos e umlauts (ü = u = ue), pontuação e espaços. Uma correspondência significa que o formulário já existe, e a empresa é ignorada. Uma correspondência próxima é mostrada ao usuário para confirmar. Pastas com uma forma jurídica diferente nunca combinam: `Foo GmbH` e `Foo S.A.` são empresas diferentes.
6. Para uma nova empresa, o usuário digita o endereço da sede e os representantes autorizados. Tudo o resto é preenchido sem perguntas.
7. Uma pasta com o nome da empresa é criada. O modelo é copiado para ele como `<template name> - <Company Name>.<ext>`, e a seção A é preenchida.
8. O documento é lido de volta do disco e mostrado. O usuário o aceita, edita um campo ou o rejeita; uma pasta rejeitada é excluída.

Apenas as linhas da seção A, *Information About the Contracting Party*, estão preenchidas. Seção B e tudo fora da seção A são deixados byte para byte inalterado, e nenhuma formatação é adicionada.

| Campo | Valor |
| --- | --- |
| Name / Company Name of the Contracting Party | a célula de planilha literal |
| Legal form | encontrado no nome: no fim, antes de uma nota de ramo ou país (`Foo GmbH (Wien)`), antes de uma cidade ou país (`Foo SAS, Bogotá, Colombia`, `Foo S.A.C.I. Paraguay`), ou primeiro (`Ets Foo`); acentos, pontos e espaços podem diferir (`SOCIEDAD ANONIMA`, `S A`); escrito como no nome com capitais convencionais (`GMBH` dá `GmbH`); perguntado apenas quando o nome não tem nenhum, onde Enter escreve o texto sem forma legal abaixo e `-` deixa em branco |
| Headquarters / Address | digitado pelo usuário; Enter escreve o texto sem endereço abaixo, `-` deixa em branco |
| Commercial Registry Number | sempre `No commercial registry number was found online consult internal sources for further information`; ele pode ser substituído pelo número com * edit* |
| Authorized Representatives | digitado pelo usuário como `Full Name (Role 1, Role 2), Full Name (Role)`, papéis em inglês; Enter escreve o texto sem representantes abaixo, `-` deixa em branco |
| Date of the evaluation | hoje, `date_format` (padrão `DD/MM/YYYY`) |
| Person Processing the Form | da configuração ou digitado no início |

numb-form não faz buscas online para empresas. Apenas contatos `numb-form update` GitHub.

Quando um valor é deixado em branco (entrar sozinho), o campo diz:

| Campo | Texto |
| --- | --- |
| Legal form | `No legal form was found online due to little to no information available` |
| Headquarters / Address | `No address was found online due to little to no information available` |
| Authorized Representatives | `No representatives were found online, please consult other internal sources for more accurate information` |

**numb-commit** copia os novos formulários para a pasta de trabalho real, a partir de uma cópia de trabalho ou uma execução de revisão, após mostrar e verificar exatamente o que muda: veja [numb-commit.md](numb-commit.md).

**numb-date** preenche a coluna *Report created* da planilha a partir dos formulários: veja [numb-date.md](numb-date.md).

**numb-typo** corrige cidades e países de erro ou de corte escritos após os nomes da empresa na planilha: consulte [numb-typo.md](numb-typo.md).

## COMMANDS

`check-template template [sample]`
: Verifique se um modelo pode ser preenchido e, opcionalmente, escreva uma amostra preenchida para *amostra*. O modelo só é lido.

`config`
: Mostrar os ficheiros de configuração e as definições eficazes.

`config init`
: Escreva um arquivo de configuração comentado por usuário com cada padrão.

`config set key value`
: Salve uma configuração no arquivo de configuração por usuário, por exemplo `numb-form config set person "Erika Mustermann"`. O valor é verificado antes de ser salvo.

`rollback`
: Volte para a versão que o último `update` substituiu. A versão rolada de volta é mantida em seu lugar, então um segundo `rollback` retorna para ele. Sem uma versão mantida, instale uma versão por número: `numb-form update v0.1.1`.

`man` [*topic*] [`en` | `es` | `de`]
: Mostrar este manual no terminal, como menos(1): as teclas agem de uma vez, sem o Enter. Espaço ou PáginaDown: página seguinte; b ou PageUp: página anterior; Enter, j ou Down: linha seguinte; k ou Up: linha anterior; g ou Home: start; G ou End: end; /text e Enter: pesquisa, n e N: próxima e partida anterior; h: help; q: sair. No macOS, Linux e BSDs o `less` instalado é usado quando há um. Sem um tópico todo o manual é mostrado, começando com o guia. Tópicos: `guide`, `usage`, `numb-commit`, `numb-date`, `numb-typo`, `configuration`, `install`, `formats`, `containers`, `security`; `numb-form man topics`. O idioma segue `LANG`, ou é dado. `numb-form man -install` faz `man numb-form` funcionar: em Linux, macOS e BSDs ele escreve a página de manual para `~/.local/share/man/man1` (refrescado por `numb-form update`); no Windows ele escreve `man.cmd` ao lado de `numb-form.exe`, para Command Prompt. Windows PowerShell mantém `man` para sua própria ajuda: lá, digite `numb-form man`.

`update` [`stable` | `rolling` | *v1.2.3*]
: Substitua o `numb-form` instalado e o `numb-commit`: **stable** com a última versão estável, **rolling** com a versão atual do `main` (reconstruída após cada mudança; `edge` é aceita como um nome antigo), ou *v1.2.3* com exatamente essa versão. A versão substituída é mantida ao lado dos programas como `numb-form.previous` e `numb-commit.previous` para `rollback`. Funciona como os comandos de instalação fazem: o arquivo e `SHA256SUMS` são baixados sobre HTTPS apenas do GitHub, a soma de verificação deve corresponder, e o novo `numb-form` deve começar antes de tudo ser substituído. Sem um argumento, o canal da compilação em execução é usado. As configurações são mantidas. Recusou-se com `-offline`, com `online = no`, e para construções a partir da fonte. No Windows o antigo programa é renomeado para `numb-form.old.exe` e removido no próximo início.

## OPTIONS

`-f file`
: Leia *file* após o sistema e arquivos de configuração por usuário.

`-y`
: Pegue uma pasta com um nome semelhante à pasta da empresa em vez de perguntar "É a pasta existente ... pasta desta empresa?". A pasta é nomeada na tela e no registro, e o resumo diz quantas pastas foram tomadas desta forma. Todos os documentos são ainda apresentados e devem ser aceites. `-Y` é o mesmo.

`-offline`
: Com `update`: recusar-se a contactar o GitHub.

`-root dir`
: Use *dir* como pasta de trabalho em vez de detectá-la.

`-downloads dir`
: Modo de revisão: coloque a cópia em *dir*.

`-timeout duration`
: Parar com segurança após *duração*, por exemplo `30m`; substitui um `timeout` mais longo na configuração. Sem ela não há limite de tempo.

`-allow-non-tty`
: Leia as respostas de um cachimbo. Apenas para testes automatizados.

`-version`
: Imprima a versão.

## ENVIRONMENT

`NUMBFORM_DOWNLOADS`
: pasta Downloads para usar, por exemplo, um volume montado em um recipiente.

`HTTPS_PROXY`, `NO_PROXY`
: Configurações de proxy para `numb-form update`.

`TZ`
: Fuso horário da data de avaliação.

## FILES

`<log folder>/<run>/numb-form.log`
: Registo de tudo o que a corrida fez.

`<log folder>/<run>/manifest.json`
: Registo de leitura automática da corrida.

`Downloads/numb-form-runs/<run>/<working folder>/`
: Modo de revisão: a cópia.

`Downloads/numb-form-runs/<run>/numb-commit.log`
: Modo de revisão: log do commit.

Os arquivos de numb-commit e data-dorm estão listados em suas páginas.

Nenhum cache ou arquivos temporários são deixados para trás. Os documentos são escritos através de um arquivo temporário que é renomeado ou removido, e os conversores funcionam em uma pasta temporária privada que é excluída.

## EXIT STATUS

0 no sucesso, 1 no erro, 2 no erro de uso ou configuração, e 3 quando parado pelo limite de tempo, pelo Ctrl+C ou pelo usuário.

## EXAMPLES

Os comandos são mostrados para ambos os tipos de sistema. Windows PowerShell 5.1 não tem `&&`: os comandos são separados com `;`, e `if ($?) { ... }` executa o próximo apenas quando o primeiro conseguiu.

Verifique o modelo real e escreva uma amostra, sem tocar no modelo (todos os sistemas):

```
numb-form check-template "Appendix A - Risk Assesment.docx" sample.docx
```

Preencha os formulários diretamente na pasta de trabalho, em seguida, as datas do relatório.

**Unix- like** (macOS, Linux, BSD), no Terminal:

```
cd /path/to/GWG && numb-form && numb-date
```

**Windows** (10, 11), in PowerShell:

```
cd "H:\GWG"; numb-form; if ($?) { numb-date }
```

Revisão primeiro, em seguida, commit (numb-commit espera confirmação), onde `review.conf` contém `mode = review`.

**Unix- like** (macOS, Linux, BSD), no Terminal:

```
cd /path/to/GWG && numb-form -f review.conf && numb-commit
```

**Windows** (10, 11), in PowerShell:

```
cd "H:\GWG"; numb-form -f review.conf; if ($?) { numb-commit }
```

## SEE ALSO

[numb-commit.md](numb-commit.md), [numb-date.md](numb-date.md), [numb-typo.md](numb-typo.md), [configuration.md](configuration.md), [formats.md](formats.md), [install.md](install.md), [containers.md](containers.md), [../SECURITY.md](SECURITY.md), [../AGENTS.md](../../AGENTS.md)
