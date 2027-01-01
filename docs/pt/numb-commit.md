# NUMB-COMMIT(1)

> Tradução automática (Argos Translate) do [original em inglês](../numb-commit.md). A versão em inglês é a que vale.

## NAME

**numb-commit** — copiar os novos formulários para a pasta de trabalho real, após a apresentação e verificação exactas das alterações

## SYNOPSIS

```
numb-commit [-f conf] [-from dir] [-to dir]
numb-commit [-f conf] [-from dir] [-to dir] review
numb-commit [-f conf] [-run dir] [-downloads dir]
```

## DESCRIPTION

numb-form e trabalho de data dormência em uma pasta em seu próprio computador ou na pasta de trabalho real em si. numb-commit traz o resultado para a pasta de trabalho real, geralmente em uma unidade de rede, e nada mais.

Existem duas maneiras de trabalhar; numb-commit manipula ambos.

**A cópia de trabalho** (recomendada para uma unidade de rede). Você copia a pasta real, por exemplo `F:\14. GWG`, para o seu computador, por exemplo `C:\Users\you\Downloads\14. GWG`, e executa numb-form e dormência-data lá. Então você inicia o numb-commit; ele pede as duas pastas:

```
Which directory should be committed (insert absolute path)?: C:\Users\you\Downloads\14. GWG
Which directory is the target?: F:\14. GWG
```

Caminhos copiados com * Copy as path* (com aspas) são aceitos. Para responder de uma vez por todas, defina-os na configuração:

```
numb-form config set commit_from "C:\Users\you\Downloads\14. GWG"
numb-form config set commit_to "F:\14. GWG"
```

`-from` e `-to` responder a eles para uma execução.

**A review run** (`mode = review`). numb-form faz a cópia em `Downloads\numb-form-runs`, e numb-commit copia as pastas aceitas do mais novo correr de volta para a pasta de trabalho real. Ele só adiciona novas pastas, nunca substitui ou exclui nada, e recusa pastas que apareceram na pasta real enquanto isso. Cada pasta é copiada para um nome temporário, verificada com SHA-256 e então renomeada. Os documentos editados durante a revisão são listados antes de confirmar. Depois ele oferece para excluir a cópia de revisão; os logs são mantidos. numb-commit faz isso quando `mode = review` é definido ou as execuções de revisão estão esperando, e nem `-from`, `-to`, `commit_from`, `commit_to` nem `review` nomeiam uma pasta; `-run` sempre faz isso.

## WHAT NUMB-COMMIT DOES WITH A WORKING COPY

1. Ele compara a cópia de trabalho com o alvo, arquivo por arquivo. Os arquivos com o mesmo tamanho e tempo são os mesmos; para os outros, o checksum SHA-256 decide.
2. Ele copia exatamente os arquivos que ele irá commit em um **staged copy** em sua pasta Downloads (`numb-commit staged copy <date> <time> <id>`), definida como no alvo, verifica cada checksum, e os torna somente para leitura. Ainda nada toca no alvo.
3. It writes **`numb-commit-request.txt`** into the working copy and shows it: the list of changes and the target's folder tree before and after (see THE REQUEST FILE).
4. Pergunta como rever:

   ```
   Review [m]anually, or let numb-commit [r]eview and correct it until it is right?
   ```

   `m`: numb-commit executa suas próprias verificações (veja REVISÃO) e se recusa a continuar quando uma falha; você olha para a cópia encenada e para o pedido.

   `r`: numb-commit revê o pedido, corrige o que pode por si só e revê novamente, rodada após rodada, até que a revisão passe, algo precisa de uma pessoa, ou cinco rodadas passaram.

5. Pergunta `Copy this into F:\14. GWG now? [y/N]`. Apenas o `y` copia.
6. Ele copia os arquivos encenados para o alvo, verificando cada checksum novamente, e marca o pedido como aplicado.
7. Revê o alvo mais uma vez: cada arquivo deve estar lá com seu checksum.
8. Ele remove a cópia encenada, também quando você responde não, quando uma verificação falha, quando você pressiona Ctrl+C ou quando você fecha a janela. Uma cópia encenada deixada por um numb-commit que foi morto (por exemplo, por um corte de energia) é removida pelo numb-commit seguinte após um dia.

O que é copiado:

* **Novas pastas** (normalmente um por nova empresa): construído sob um nome temporário no alvo e renomeado quando completo, então uma pasta aparece inteira ou não.
* **Novos arquivos** em pastas que já existem.
* **A planilha de visão geral**, quando data-dorm adicionada data relatório. Sua versão antiga é mantida na pasta de log primeiro.

O que nunca é copiado:

* **Uma nova pasta de uma empresa que o alvo já tem.** No alvo, as pastas da empresa muitas vezes começam com o ID do cliente, por exemplo `D10629 Foo S.A.`. Quando a cópia de trabalho falta essa pasta, numb-form faz uma nova `Foo S.A.` com apenas a avaliação de risco. numb-commit não copia quando o alvo tem uma pasta que começa com o ID do cliente da empresa (da lista Excel), ou cujo nome após um ID do cliente é da empresa, ou que tem o nome da empresa em outra ortografia (caso, acentos, pontuação). Se tal pasta possui mais do que o formulário do numb-form, a revisão pede que você copie esses arquivos à mão.
* **A arquivo que existe no alvo com outro conteúdo**: numb-commit nunca substitui um arquivo, exceto a planilha. Ele lista estes como diferentes, então você vê o que mudou na cópia de trabalho.
* o modelo (`Appendix A - Risk Assesment.docx`), mesmo que tenha sido alterado;
* logs, `manifest.json`, pastas `numb-form-runs` e o arquivo de solicitação;
* Arquivos de bloqueio do Office e LibreOffice (`~$…`, `.~lock.…#`), arquivos ocultos e temporários, `Thumbs.db`, `desktop.ini`.

Nunca nada no alvo é apagado.

## FORMS MADE BY NUMB-FORM

numb-commit diz quais formas numb-form fez e ninguém mudou desde então. numb-form não escreve nenhuma marca nos documentos. Ele registra o checksum SHA-256 de cada formulário que ele escreve no `manifest.json` de sua execução: no `Downloads/numb-form-runs` para uma execução de revisão, na pasta de log para uma execução direta. numb-commit compara o checksum de cada formulário com esses registros. Um formulário é rotulado:

* `made by numb-form, unchanged` quando uma execução gravou o seu checksum;
* `a form edited after filling, made by hand or filled on another computer` de outra forma;
* Nada, para outros ficheiros.

Isto funciona para cada formato de modelo.

## THE REQUEST FILE

`numb-commit-request.txt` está na cópia de trabalho, nunca no alvo. Diz, em palavras simples, exatamente o que muda:

```
numb-commit request: what numb-commit copies into the real folder

From:   C:\Users\you\Downloads\14. GWG
To:     F:\14. GWG
Staged: C:\Users\you\Downloads\numb-commit staged copy 2026-10-23 14.05.12 3fa1
Made:   23/10/2026 14:05
Status: waiting

New folder  Bar Ltda
  + Bar Ltda\Appendix A - Risk Assesment - Bar Ltda.docx  (18 KB, made by numb-form, unchanged, sha256 4be1…)

Replaced  3. Übersichten\Kundenliste.xlsx
  sha256 9f02… in the real folder now
  sha256 c771… afterwards
  the replaced version is kept in the log folder

Left alone
  - Appendix A - Risk Assesment.docx  (not copied: the template)
  - Foo S.A\Appendix A - Risk Assesment - Foo S.A.docx  (not copied: the real folder already has "D10629 Foo S.A." for Foo S.A. (it starts with the customer id D10629); made by numb-form, unchanged)

Nothing in the real folder is deleted, and no file there is overwritten except the ones under Replaced.

Before: F:\14. GWG
├── 3. Übersichten
│   └── Kundenliste.xlsx
├── D10629 Foo S.A.
└── … 1204 more, unchanged

After the commit:
├── 3. Übersichten
│   └── Kundenliste.xlsx                                ~ replaced
├── Bar Ltda                                            + new folder
│   └── Appendix A - Risk Assesment - Bar Ltda.docx     + new, made by numb-form, unchanged
├── D10629 Foo S.A.                                     = unchanged; "Foo S.A" of the working copy is the same company, not copied
└── … 1204 more, unchanged
```

As árvores mostram apenas o que a solicitação toca; a última linha conta as outras pastas e arquivos no topo do alvo. Na árvore após o commit:

| Marcar | Significado |
| --- | --- |
| `+` | novo: copiado para o alvo |
| `~` | substituído: a planilha com suas novas datas de relatório |
| `≠` | difere na cópia de trabalho; a versão do alvo permanece |
| `=` | a pasta do alvo de uma empresa cuja nova pasta não é copiada |

* Status* é `waiting` até que a cópia seja feita, em seguida, `applied`. Abaixo da parte legível, uma seção de dados repete a lista para numb-commit; não edite. Uma cópia do pedido aplicado é mantida na pasta de log.

## REVIEW

A revisão verifica que:

* cada arquivo para copiar tem o checksum no pedido, na cópia encenada e na cópia de trabalho (nada foi editado desde então);
* Nenhum deles ainda existe no alvo;
* a planilha do alvo ainda tem o checksum no pedido (ninguém o alterou entretanto);
* a planilha só ganha datas de relatório: apenas células vazias ou livres de dígitos da mudança da coluna *Report created*, e cada novo valor se parece com `DD-MM-YYYY`; a única outra alteração permitida é a correção de uma cidade ou país com erro de cálculo ou corte após um nome da empresa (`Foo SAS, Bogta` para `Foo SAS, Bogotá`), nunca o nome antes da primeira vírgula;
* cada nova pasta pertence a uma empresa na lista Excel e possui um formulário de avaliação de risco cuja seção A nomes que empresa e não tem linha em branco, e o alvo não tem pasta semelhante para ele;
* nada que deve ficar para trás (template, logs, arquivos de bloqueio) está listado.

Após a aplicação do pedido, verifica que cada arquivo listado está no alvo com o seu checksum.

Cada linha está marcada `ok`, `check` (olhe para ele antes de cometer) ou `FAIL`, seguido do veredicto:

| Veredito | Significado |
| --- | --- |
| `OK to commit.` | Todos os cheques passaram. |
| `commit after checking the lines marked check.` | Nada está errado com os arquivos, mas algo merece uma olhada, por exemplo, um endereço em branco. |
| `do not commit.` | Algo mudou ou não pertence; numb-commit se recusa a copiar. |

Com `r`, numb-commit corrige estas falhas por si só e revê novamente:

| Falha | Correcção |
| --- | --- |
| um ficheiro alterado na cópia de trabalho ou na cópia encenada | comparar e palco novamente |
| um arquivo apareceu no alvo entretanto | deixar de fora: nunca é sobrescrito |
| um arquivo que deve ficar para trás está listado | Deixa isso para lá. |

Ele para, sem copiar, em qualquer outra coisa, por exemplo, uma célula de planilha fora das datas do relatório ou uma planilha de destino que alguém mudou: aqueles precisam de uma pessoa.

`numb-commit review` executa a revisão sobre o pedido na cópia de trabalho a qualquer momento, sem copiar, por exemplo, em um pedido que um colega preparou.

## OPTIONS

`-from dir`
: A cópia de trabalho. Por omissão: `commit_from` na configuração; quando esta estiver vazia, o numb-commit pergunta.

`-to dir`
: O alvo, a verdadeira pasta de trabalho. Por omissão: `commit_to` na configuração; quando esta estiver vazia, o numb-commit pergunta.

`review`
: Apenas reveja o pedido na cópia de trabalho; não copie nada.

`-run dir`
: A revisão corre: commit this run folder instead of the newest uncommited one.

`-downloads dir`
: Onde `numb-form-runs` e a cópia encenada estão. Padrão: `downloads` na configuração, caso contrário, sua pasta Downloads.

`-f file`
: Leia *file* após o sistema e arquivos de configuração por usuário.

`-allow-non-tty`
: Leia as respostas de um cachimbo. Apenas para testes automatizados.

`-version`
: Imprima a versão.

## FILES

`<working copy>/numb-commit-request.txt`
: A solicitação: o que é (ou foi) copiado. UTF-8 com uma marca de ordem de byte, então Notepad e Windows PowerShell 5.1 (`Get-Content`) mostram a árvore corretamente.

`<Downloads>/numb-commit staged copy <date> <time> <id>/`
: Os arquivos a copiar, enquanto o numb-commit é executado. Removido no final.

`<log folder>/<date>_<time>_<id>_commit/numb-commit.log`
: Registo da cópia, com todos os cheques.

`<log folder>/<date>_<time>_<id>_commit/replaced/`
: A versão anterior do alvo de cada arquivo substituído.

`<log folder>/<date>_<time>_<id>_commit/numb-commit-request.txt`
: O pedido aplicado.

A pasta de log é `log_dir`, por padrão `%LOCALAPPDATA%\numb-form\runs` (Windows), `~/Library/Logs/numb-form` (macOS) ou `~/.local/state/numb-form/runs` (Linux, BSD).

## EXIT STATUS

0 quando a cópia é feita, não há nada a fazer ou você respondeu não; 1 em um erro ou uma revisão falhada; 2 em um erro de uso; 3 quando parou com Ctrl+C ou fechando a janela.

## EXAMPLES

Uma vez: diga onde ambas as pastas estão (todos os sistemas):

```
numb-form config set commit_from "C:\Users\you\Downloads\14. GWG"; numb-form config set commit_to "F:\14. GWG"
```

Sempre.

**Windows** (10, 11), in PowerShell:

```
cd "$env:USERPROFILE\Downloads\14. GWG"; numb-form; if ($?) { numb-date }; if ($?) { numb-commit }
```

**Unix- like** (macOS, Linux, BSD), no Terminal:

```
cd ~/Downloads/14.\ GWG && numb-form && numb-date && numb-commit
```

Deixe numb-commit verificar um pedido, por exemplo um colega preparado, sem copiar (todos os sistemas):

```
numb-commit review
```

## WHEN SOMETHING GOES WRONG

**`F:\14. GWG is not reachable (is the drive connected?)`**
: Conecte a unidade de rede (abra-a uma vez no File Explorer) e digite o caminho novamente.

**`… changed after the request was made`**
: Um arquivo foi editado depois de encenado. Com `r`, numb-commit o encena novamente sozinho; com `m`, execute numb-commit novamente.

**`… in the real folder changed after the request was made`**
: Alguém mudou a folha de cálculo da unidade de rede. O numb-commit não substitui o seu trabalho. Copie a planilha real para a cópia de trabalho novamente, execute a data-dorm lá, depois numb-commit.

**`… already exists in the real folder and is never overwritten`**
: Entretanto, um colega criou o mesmo ficheiro. Com `r`, numb-commit deixa de fora; compare os dois à mão.

**`spreadsheet cell … changed; only report dates and place corrections may change`**
: A planilha da cópia de trabalho foi editada à mão. numb-commit só carrega datas de relatório da data-dorm e correções de lugar do dorm-typo; faça outras alterações na planilha real.

**`… is not a working folder: it has no template and "Übersicht" folder`**
: Dê a pasta que contém o modelo e a pasta de visão geral, não uma pasta dentro dela.

**`no request to review`**
: Executar `numb-commit` primeiro; `numb-commit review` verifica o pedido que escreve.

## SEE ALSO

[numb-form](usage.md), [numb-date](numb-date.md), [numb-typo](numb-typo.md), [configuration.md](configuration.md), [the guide](guide.md)
