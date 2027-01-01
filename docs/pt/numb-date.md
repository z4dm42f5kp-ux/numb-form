# NUMB-DATE(1)

> Tradução automática (Argos Translate) do [original em inglês](../numb-date.md). A versão em inglês é a que vale.

## NAME

**numb-date** — preencha a coluna *Report created* da planilha geral dos formulários das empresas

## SYNOPSIS

```
numb-date [-f conf] [-y] [-root dir] [-timeout duration]
```

## DESCRIPTION

dorm-date é iniciado como numb-form, dentro da pasta de trabalho (ou um nível acima dela), geralmente logo após numb-form. É o único programa que escreve para a planilha de visão geral, e não escreve nada além de datas de relatório. A planilha deve ser `.xlsx` ou `.xlsm`, e fechada em Excel e LibreOffice.

1. A coluna da empresa é encontrada por `header`, em seguida, por nomes comuns (`Customer Name`, `Customer`, `Company Name`, `Kunde`, `Cliente` e outros, ignorando o caso); a coluna de data na mesma linha de cabeçalho por `Report created AB`, `Report created`, `Report date`, `Created` e nomes semelhantes, ou qualquer cabeçalho que menciona um relatório e sua criação ou data.
2. Linhas cuja célula de data contém um dígito são ignoradas: elas já têm uma data.
3. Para as outras linhas, a pasta da empresa é encontrada como numb-form encontra-a (quase correspondências são pedidas, ou tomadas com `-y`). Os formulários `.docx`, `.odt`, `.fodt` ou `.rtf` na pasta (e um nível abaixo) são lidos, o formulário de avaliação de risco primeiro: o *Date of the evaluation* da seção A, ou, em formulários dispostos de forma diferente, a data escrita após um rótulo de data. São compreendidas datas como `16/10/2026`, `16.10.2026`, `2026-10-16` e `16 October 2026`. Um encontro dormente nunca pede um encontro. Uma empresa sem uma pasta, sem um formulário ou sem uma data em seu formulário é ignorada com a razão, por exemplo `skipped: no form in the folder Foo GmbH`, e listado novamente antes das datas, para que você possa preenchê-lo à mão.
4. As datas são listadas, numeradas, com o formulário de cada veio. Aceita-os, edita um, ou não escreve nada. Eles são escritos como `DD-MM-YYYY`, ler de volta do disco e mostrado; você aceitá-los ou desfazer a escrita.

Os formulários são apenas lidos.

## WHAT CHANGES IN THE SPREADSHEET

Apenas as células listadas mudam. Eles mantêm seu próprio estilo celular e não recebem nenhuma nova formatação; cada outra parte da pasta de trabalho é copiado byte para byte, e as células com fórmulas são deixadas sozinhas. Antes de escrever, cada célula de cada folha da nova pasta de trabalho é comparada com o original: qualquer outra coisa que difere impede a dormência-data. SHA-256 guarda cada passo: o arquivo ainda deve ter o checksum que tinha quando foi lido, a cópia temporária ao lado deve corresponder antes de substituir o arquivo, e o arquivo deve corresponder depois. O original é mantido na pasta de log até que você aceite; *undo* coloca de volta exatamente.

| dorm-date pede | O que fazes? |
| --- | --- |
| `Is the folder "…" this company's folder? (...) [y/N]` | `y` se for a mesma empresa, caso contrário Enter |
| `Write these … date(s)? Nothing else in the spreadsheet changes. [a]ccept, [e]dit a date, [r]eject:` | `a` escreve- as; `e` muda uma data; `r` não escreve nada |
| `Number to change (1-…, Enter to go back):` | O número da data na lista |
| `New date for … (DD-MM-YYYY, Enter = keep …, '-' = leave it out):` | Digite a data, Enter para mantê-la, ou `-` para deixar essa empresa de fora |
| `Is this correct? [a]ccept, [u]ndo:` | `a` os mantém, `u` restaura o arquivo exatamente |

## OPTIONS

`-y`
: Pegue uma pasta com um nome semelhante à pasta da empresa sem perguntar.

`-root dir`
: Use *dir* como pasta de trabalho em vez de detectá-la.

`-timeout duration`
: Pare com segurança após *duração*, por exemplo `30m`.

`-f file`
: Leia *file* após o sistema e arquivos de configuração por usuário.

`-allow-non-tty`
: Leia as respostas de um cachimbo. Apenas para testes automatizados.

`-version`
: Imprima a versão.

## FILES

`<log folder>/<date>_<time>_<id>_date/numb-date.log`
: Log da execução, com o SHA-256 da planilha antes e depois.

`<log folder>/<date>_<time>_<id>_date/before-<spreadsheet>`
: A planilha original, mantida até você aceitar ou desfazer.

## EXIT STATUS

0 no sucesso ou quando não há nada para escrever, 1 em um erro, 2 em um erro de uso, 3 quando parado com Ctrl+C ou pelo usuário.

## EXAMPLES

**Windows** (10, 11), in PowerShell, inside the working folder:

```
numb-form; if ($?) { numb-date }
```

**Unix- like** (macOS, Linux, BSD), no Terminal:

```
numb-form && numb-date
```

## WHEN SOMETHING GOES WRONG

**`… is open in Excel or LibreOffice`**
: Feche o arquivo e execute a data-dorm novamente.

**`numb-date writes only .xlsx and .xlsm spreadsheets`**
: Salve a visão geral como `.xlsx` uma vez.

**`no "Report created" column next to the company names`**
: A mensagem lista os cabeçalhos encontrados. Renomear a coluna de data para `Report created` ou similar.

## SEE ALSO

[numb-form](usage.md), [numb-commit](numb-commit.md), [numb-form.conf](configuration.md), [../SECURITY.md](SECURITY.md)
