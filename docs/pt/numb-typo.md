# NUMB-TYPO(1)

> Tradução automática (Argos Translate) do [original em inglês](../numb-typo.md). A versão em inglês é a que vale.

## NAME

**numb-typo** - cidades e países com os nomes das empresas da planilha geral

## SYNOPSIS

```
numb-typo [-f conf] [-root dir] [-timeout duration]
```

## DESCRIPTION

Nomes de empresas na lista do Excel muitas vezes terminam em uma cidade ou país que é misspelt ou cortado, por exemplo `Foo S.A. de C.V., Ciudad de Me` ou `Foo SAS, Bogta, Colomiba`. dorm-typo encontra-os e, depois de concordar, escreve os nomes corrigidos: `Foo S.A. de C.V., Ciudad de México`, `Foo SAS, Bogotá, Colombia`.

Execute dentro da pasta de trabalho, como numb-form, antes de numb-form, para que as novas pastas e formulários obtenham os nomes corrigidos. A planilha deve ser `.xlsx` ou `.xlsm`, e fechada em Excel e LibreOffice.

## WHAT IS CORRECTED

Apenas as partes após uma vírgula (e depois ` - `) que parecem uma cidade ou um país:

* **Cut off**: a última parte de uma célula, quando é o início de um lugar conhecido: `Ciudad de Me` torna-se `Ciudad de México`, `Nairob` torna-se `Nairobi`.
* **Typo**: uma ou duas letras de distância de exatamente um lugar conhecido: `Colomiba` torna-se `Colombia`, `Medelin` torna-se `Medellín`, `Duabi` torna-se `Dubái`. Partes de menos de cinco letras nunca são corrigidas; uma letra extra é corrigida apenas a partir de sete letras, dois erros apenas de nove, ea primeira letra deve corresponder.
* Quando vários lugares cabem (`Santa` poderia ser Santa Cruz, Santa Marta, ...), dormência-tipo pergunta qual, ou você deixá-lo.

Os capitais são mantidos como escritos: `GUAYAQIL` torna-se `GUAYAQUIL`.

O que nunca mudou:

* O próprio nome da empresa, antes da primeira vírgula;
* formas legais (`S.A.`, `Ltda`, `LLC`), números e palavras que não são lugares;
* um lugar que já está certo; os acentos faltando (`Bogota`) são deixados como escritos;
* os nomes das empresas que já possuem uma pasta: renomeá-los seria separá-los de sua pasta e formulário, então eles estão listados apenas no log.

A lista de lugares abrange os países em espanhol, inglês, português, francês e alemão, e as principais cidades da América Latina, África, Golfo, Europa e América do Norte.

## WHAT HAPPENS

1. dorm-typo passa pelos nomes da empresa e mostra cada correção:

   ```
   Foo S.A. de C.V., Ciudad de Me  (Customer ID D1001, row 315)
     → Foo S.A. de C.V., Ciudad de México
   ```

2. Ele lista todos eles e pergunta `Write these 3 correction(s)? [a]ll, [o]ne by one, [n]one:`. Com `o` ele pede para cada um.
3. Ele escreve-los, lê a planilha de volta do disco, mostra as células e pergunta `Is this correct? [a]ccept, [u]ndo:`.

Apenas as células da coluna nome da empresa mudam, com as mesmas verificações como data-dorm: todas as outras células de cada folha são comparadas antes de escrever, cada célula mantém seu estilo, SHA-256 guarda cada passo, e *undo* restaura o original exato, que é mantido na pasta de registro até que você aceite.

## OPTIONS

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

`<log folder>/<date>_<time>_<id>_typo/numb-typo.log`
: Log da execução: cada correção, cada nome deixado sozinho e porquê, e o SHA-256 da planilha antes e depois.

## EXIT STATUS

0 no sucesso ou quando não há nada a corrigir, 1 em um erro, 2 em um erro de uso, 3 quando parado com Ctrl+C, fechando a janela ou pelo usuário.

## EXAMPLES

Corrija os nomes, então preencha os formulários e as datas.

**Windows** (10, 11), in PowerShell, inside the working folder:

```
numb-typo; if ($?) { numb-form }; if ($?) { numb-date }
```

**Unix- like** (macOS, Linux, BSD), no Terminal:

```
numb-typo && numb-form && numb-date
```

## SEE ALSO

[numb-form](usage.md), [numb-date](numb-date.md), [numb-commit](numb-commit.md)
