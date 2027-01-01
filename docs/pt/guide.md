# Guia passo a passo

> Tradução automática (Argos Translate) do [original em inglês](../guide.md). A versão em inglês é a que vale.

This guide is for everyone who fills in the risk assessment forms on **Windows** (10, 11). You do not need any technical knowledge. You only copy, paste and press Enter. On **macOS, Linux or BSD**, install with [install.md](install.md); the questions and answers are the same, and commands joined with `;` here are joined with `&&` there.

## Sinopse

Depois de ler este guia, você saberá:

* Como instalar numb-form e verificar se a instalação funcionou.
* Como salvar o seu nome e a linguagem das perguntas.
* Como iniciar o numb-form na pasta certa, e como dizer que é a pasta certa.
* O que cada pergunta significa e o que responder.
* Como verificar um formulário acabado.
* O que fazer quando uma mensagem aparece que você não espera.

Antes de ler este guia, deve saber:

* Onde está a pasta de trabalho da sua equipe (GWG).
* Como abrir uma pasta no File Explorer.

Se você nunca colou um comando em uma janela, leia [Terminals e shells](shells.md) primeiro.

Todo o procedimento, desde a instalação até a verificação de um formulário:

![ Todo o procedimento: instalar, salvar seu nome e idioma, abrir a pasta GWG, iniciar numb-form, responder às perguntas, verificar o resumo e um formulário, e depois preencher as datas do relatório](../diagrams/pipeline.svg)

Caixas azuis são o que você faz, caixas verdes são o que você deve ver antes de continuar, ea caixa vermelha significa parar. As seções numeradas abaixo dizem o mesmo em palavras.

## Palavras usadas neste guia

Pasta de trabalho **Z**
: A pasta da equipe com o formulário vazio, a lista Excel e uma pasta por empresa, por exemplo `F:\14. GWG`. O guia chama-lhe GWG.

**template**
: O formulário vazio, `Appendix A - Risk Assesment.docx`, diretamente em GWG.

Lista **Excel**
: A planilha na pasta `3. Übersichten`, com uma empresa por linha na coluna *Nome do Cliente*.

**PowerShell**
: A janela azul onde você digita comandos. Abra-o em uma pasta digitando `powershell` na barra de endereço do File Explorer e pressionando **Enter**.

**command**
: Uma linha que você digita ou cola em PowerShell e confirma com **Enter**, por exemplo `numb-form`.

**path**
: Onde um arquivo ou pasta está, escrito na íntegra, por exemplo `C:\Users\you\Downloads\14. GWG`. Em File Explorer, segure **Shift**, clique com o botão direito do mouse na pasta e selecione *Copiar como caminho*.

**log**
: Um arquivo de texto no qual os programas notam o que eles fizeram. Eles imprimem onde está no final, após `Log:`.

## O que numb-form faz

Sua equipe mantém uma pasta de trabalho, por exemplo **GWG**. Parece isto:

```
GWG
├── 3. Übersichten
│   └── the Excel list of companies
├── Appendix A - Risk Assesment.docx      (the empty form)
├── Foo GmbH                              (one folder per company
└── Bar S.A.                               that already has a form)
```

numb-form passa pela lista do Excel de cima para baixo. Para cada empresa que ainda não tem uma pasta, ela:

1. cria uma pasta com o nome da empresa,
2. coloca uma cópia do formulário nele, chamado `Appendix A - Risk Assesment - <company>.docx`,
3. preenche a parte A do formulário: o nome, o formulário legal, a frase de registo, a data e o seu nome por si só, bem como o endereço e os representantes que digitou,
4. mostra-lhe o que escreveu e espera pelo seu OK.

Empresas que já têm uma pasta são ignoradas. A lista do Excel nunca é alterada. A parte B do formulário nunca é tocada.

## 1. Instale-o (uma vez)

1. Abra o menu **Start**, tipo `PowerShell` e aberto **Windows PowerShell**. Aparece uma janela azul.
2. Copie esta linha inteira, cole-a na janela azul (pastas do botão direito) e pressione **Enter**:

   <!-- install:windows -->
   ```
   & { $ErrorActionPreference = 'Stop'; [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; $z = 'numb-form_windows_amd64.zip'; $d = Join-Path $env:LOCALAPPDATA 'Programs\numb-form'; New-Item -ItemType Directory -Force $d | Out-Null; Set-Location $d; try { Invoke-WebRequest -UseBasicParsing "https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.2.1/$z" -OutFile $z; if ((Get-FileHash $z -Algorithm SHA256).Hash.ToLower() -ne '26f893d6306babb42a2b2a801519e9136f1c91850233cf02206706c7701d8a91') { throw 'CHECKSUM MISMATCH' }; Expand-Archive -Force $z -DestinationPath $d } finally { Remove-Item -ErrorAction SilentlyContinue $z }; $p = [Environment]::GetEnvironmentVariable('Path', 'User'); if (-not $p) { $p = '' }; if (($p -split ';') -notcontains $d) { [Environment]::SetEnvironmentVariable('Path', ($p.TrimEnd(';') + ';' + $d).TrimStart(';'), 'User') }; & (Join-Path $d 'numb-form.exe') -version; 'OK, open a new PowerShell window' }
   ```
   <!-- /install:windows -->

3. Espera até dizer `OK, open a new PowerShell window`. Fecha a janela.
4. Verifica a instalação. Abra uma nova janela Windows PowerShell, digite `numb-form -version` e pressione **Enter**. Ele responde com a versão, por exemplo `numb-form v1.8.0`.

Você não precisa de direitos de administrador.

**Nota:** Em uma rede da empresa, o download pode ser bloqueado por um proxy ou um firewall. Se a linha terminar com uma mensagem vermelha como `Unable to connect to the remote server` ou `(407) Proxy Authentication Required`, veja [Em uma rede de empresas](install.md#in-a-company-network). Se ele diz `CHECKSUM MISMATCH`, o download foi danificado ou alterado: não continue, e diga a quem cuida da ferramenta.

Para atualizar numb-form mais tarde, consulte [Reinstall ou update](#reinstall-or-update).

## 2. Salve seu nome e sua língua (uma vez)

Seu nome vai para o campo *Person Processing the Form*. Abra o Windows PowerShell novamente e digite, com seu próprio nome:

```
numb-form config set person "Erika Mustermann"
```

Responde `Saved person = Erika Mustermann`. Se você pular este passo, numb-form pede seu nome todas as vezes.

numb-form pode fazer suas perguntas em inglês, espanhol ou alemão. Os formulários são sempre escritos em inglês. Para salvar seu idioma, digite uma dessas linhas e pressione **Enter**:

```
numb-form config set language en
```

```
numb-form config set language es
```

```
numb-form config set language de
```

Ele responde, por exemplo, `Saved language = de`. Se você pular isso, numb-form pede o idioma primeiro, sempre.

## 3. Preencha os formulários (toda vez)

1. Open the **GWG** folder in File Explorer, the folder that contains `3. Übersichten`.
2. Click once into the **address bar** at the top of the window (where the folder's path is shown), type `powershell` and press **Enter**. A blue window opens that is already "in" the GWG folder.
3. Verifique se a janela está na pasta certa. A linha onde você digita termina com o caminho de GWG e `>`, por exemplo `PS H:\GWG>`. Se mostrar outra pasta, feche a janela e repita o passo 2.
4. Tipo `numb-form` e pressione **Enter**.

numb-form primeiro pede o idioma, a menos que você salvou um no passo 2. Depois mostra o que encontrou:

```
Working folder: H:\GWG
Spreadsheet:    3. Übersichten\Kundenliste.xlsx (read only)
Template:       Appendix A - Risk Assesment.docx
```

Check all three lines. If one of them is wrong, press **Ctrl+C** to stop: nothing has been written yet. If they are right, it goes through the companies one by one.

**Tip:** `numb-form` também pode ser iniciado a partir de qualquer pasta com `numb-form -root "H:\GWG"`.

## 4. As perguntas e o que responder

Muitas perguntas mostram uma sugestão entre parênteses, como `[GmbH]` ou `[y/N]`. **Pressing Enter aceita a sugestão** (para `[y/N]` que é * não *, para `[Y/n]` é * sim *). Para dar uma resposta diferente, digite-a e pressione Enter.

Cada empresa começa com uma linha como `[3/11] Foo GmbH  (Customer ID D1001, row 5)`: a terceira de onze empresas, seu número de cliente e sua linha na lista Excel.

![As perguntas para uma empresa: uma pasta que existe é ignorada, uma pasta semelhante é perguntado sobre, em seguida, o formulário legal se o nome não tem nenhum, o endereço, os representantes, e a verificação do formulário escrito](../diagrams/company.svg)

A forma jurídica é tomada do nome da empresa sem pedir. numb-form, em seguida, pede-lhe o endereço e os representantes; ele não procurar nada on-line. Para encontrá-los, dê um assistente de IA [the Ai prompt](ai-prompt.md) e o nome da empresa, e verifique sua resposta com suas fontes internas. *Commercial Registry Number* sempre recebe a frase "Nenhum número de registro comercial foi encontrado on-line consultar fontes internas para mais informações"; para colocar o número em vez disso, escolha `e` (edit) e campo 4 no final.

| Pergunta numb-form | O que significa | O que costumas fazer |
| --- | --- | --- |
| `Language / Idioma / Sprache:` e `1, 2, 3 [1]:` | Apenas perguntou se você não salvou um idioma no passo 2 | Tipo `1` (Português), `2` (Español) ou `3` (Deutsch); Digite leva o idioma mostrado entre os parênteses. As próximas perguntas aparecem nessa língua; as letras de resposta permanecem `a`, `e`, `r`, `y` e `n` |
| `Full name of the person processing the form:` | Só perguntou se você pulou o passo 2 | Digite seu nome; Digite na pergunta seguinte o usa para cada formulário nesta execução |
| `Is the existing folder "Foo Gmbh" this company's folder? (...) [y/N]` | Já existe uma pasta com um nome muito semelhante | `y` se for a mesma empresa (nada é criado), caso contrário Enter. Comece com `numb-form -y` para responder `y` a todos estes: cada um é mostrado como `already has a folder: … (similar name, -y)` |
| `Legal form (the name has none; Enter = "No legal form was found…", '-' = blank):` | Perguntado apenas quando o nome da empresa não tem forma legal, como `GmbH` ou `S.A.` | Digite-o; Enter sozinho escreve "Nenhum formulário legal foi encontrado on-line ..."; `-` deixa em branco |
| `Headquarters / Address (one line, Enter = "No address was found…", '-' = blank):` | A morada da empresa, das suas próprias fontes. | Digite ou cole em uma linha; Enter sozinho escreve "Nenhum endereço foi encontrado online ..."; `-` deixa em branco |
| `Representatives (Enter = "No representatives were found…", '-' = blank):` | As pessoas que podem assinar para a empresa, escreveu `Full Name (Role 1, Role 2), Full Name (Role)` com os papéis em inglês | Digite ou cole-os; Enter sozinho escreve "Nenhum representante foi encontrado online ..."; `-` deixa o campo em branco |
| `Is this correct? [a]ccept, [e]dit a field, [r]eject:` | O formulário foi escrito; numb-form mostra a parte A como o formulário agora é lido | Tipo `a` se estiver certo; `e` para mudar uma linha; `r` para jogá-la fora. Não existe um padrão aqui: você deve digitar uma letra |

No final numb-form mostra um resumo, por exemplo `Done: 3 accepted, 8 already had a folder, 0 rejected, 0 skipped, 0 errors.` e onde o log está.

Para verificar o resultado:

1. Conte as novas pastas no GWG. Há uma para cada companhia aceite.
2. Abra um novo formulário no Word. Seção A tem o nome, formulário legal, sentença de registro, endereço, representantes, a data de hoje e seu nome. A secção B é exactamente como na forma vazia.
3. Se algo estiver errado, o log (o caminho após `Log:`) diz o que numb-form fez por cada empresa.

**Atenção:** Não edite a lista do Excel enquanto o numb-form é executado. numb-form verifica que a lista está inalterada no final e relata se ela mudou.

Você pode parar a qualquer momento com **Ctrl+C**. Formulários que você já aceitou ficar; o que você estava trabalhando em é removido.

## 5. O que mudou na unidade

* Uma nova pasta por empresa aceita, com um formulário preenchido nela.
* Mais nada. Nenhum arquivo ou pasta existente é alterado ou excluído, e a lista do Excel nunca é alterada pelo numb-form (veja o passo 7 para dormência-data).
* Uma forma rejeitada não deixa nada para trás.

Para desfazer um formulário aceito, apague sua pasta da empresa.

Um registro de tudo que numb-form fez (o registro) é mantido em sua própria pasta de usuário, não em GWG: `%LOCALAPPDATA%\numb-form\runs`. A última linha de cada execução mostra o arquivo exato.

## 6. Verifique seu modelo de formulário (uma vez, recomendado)

Antes da primeira execução real, deixe numb-form testar o modelo. Numa janela PowerShell aberta no GWG (ver passo 3), digite:

```
numb-form check-template "Appendix A - Risk Assesment.docx" "$env:USERPROFILE\Desktop\sample.docx"
```

Ele lê o modelo sem alterá- lo e salva um exemplo preenchido em seu desktop. Abra `sample.docx` e verifique se os valores estão nos lugares certos. Apaga-o depois.

## 7. Preencha as datas do relatório (após numb-form)

A lista do Excel tem uma coluna como *Report created AB*. `numb-date` preenche para você. Na mesma janela PowerShell no GWG, digite:

```
numb-date
```

Passa pela lista. As empresas cuja célula *Report created* já contém uma data são ignoradas. Para os outros, abre a forma da empresa (apenas para lê-la), pega o *Date of the evaluation* e lista, por exemplo:

```
Dates to write into Kundenliste.xlsx (column "Report created AB"):
  1  F13    16-10-2026  Foo Ltda  (Foo Ltda\Appendix A - Risk Assesment - Foo Ltda.docx)
```

Nunca te pede um encontro. Empresas sem uma pasta, um formulário ou uma data no formulário são ignoradas, e listadas com o motivo, por exemplo `Foo GmbH — no form in the folder Foo GmbH`, para que você possa preenchê-los à mão.

| dorm-date pede | O que fazes? |
| --- | --- |
| `Is the folder "Fooo Inc" this company's folder? (...) [y/N]` | `y` se for a mesma empresa, caso contrário Enter. Comece com `numb-date -y` para responder `y` a todos estes |
| `Write these 1 date(s)? Nothing else in the spreadsheet changes. [a]ccept, [e]dit a date, [r]eject:` | `a` as escreve; `e` muda uma data (ou deixa uma empresa de fora com `-`); `r` não escreve nada |
| `Is this correct? [a]ccept, [u]ndo:` | number-date mostra as células como o arquivo agora lê; `a` para mantê-las, `u` para colocar o arquivo de volta exatamente como era |

**Feche a lista do Excel primeiro. ** para a data- dormência se o arquivo estiver aberto. Apenas as células *Report created* mudam: nenhuma outra célula, nenhuma formatação.

## Erro correto coloca na lista Excel (opcional, antes de numb-form)

Nomes na lista às vezes terminam em um local de corte ou erro, como `Foo S.A. de C.V., Ciudad de Me`. Antes do numb-form, com a lista do Excel fechada, digite:

```
numb-typo
```

Ele mostra cada correção (`→ Foo S.A. de C.V., Ciudad de México`), pergunta se deve escrever tudo, um por um ou nenhum, e permite desfazer. Só o lugar depois da vírgula muda, nunca o nome da própria empresa, e as empresas que já têm uma pasta são deixadas sozinhas. Ver o manual [numb-typo](numb-typo.md).

## 8. GWG em uma unidade de rede: trabalhar em uma cópia, em seguida, commit

Quando GWG vive em uma unidade de rede, por exemplo `F:\14. GWG`, trabalhe em uma cópia em seu computador e deixe numb-commit trazer o resultado de volta.

Uma vez, no PowerShell, diga ao numb-commit onde está a pasta real:

```
numb-form config set commit_to "F:\14. GWG"
```

Sempre:

1. In File Explorer, copy `F:\14. GWG` into your **Downloads** folder.
2. Abra a cópia (`Downloads\14. GWG`), digite `powershell` na barra de endereços e pressione Enter.
3. Executar numb-form e dormência-data lá como de costume.
4. Digite `numb-commit` e pressione Enter.

numb-commit pede as duas pastas (a menos que `commit_from` e `commit_to` estejam definidas), compara a cópia com `F:\14. GWG`, encena os arquivos para copiar em Downloads e escreve **`numb-commit-request.txt`** na cópia: a lista exatamente do que ele irá adicionar, com a árvore de pastas antes e depois. Novas pastas de empresas que `F:\14. GWG` já tem (por exemplo, como `D10629 Foo S.A.`) não são copiadas, e nenhum arquivo existente é substituído. Responda `r` para deixar numb-commit rever e corrigir a lista por si só, ou `m` para olhar para ele você mesmo. A revisão termina com um veredicto:

* `Verdict: OK to commit.` Tipo `y` para copiar.
* `Verdict: commit after checking the lines marked check.` Leia as linhas marcadas `check` (por exemplo, um formulário com um endereço em branco), em seguida, `y` ou Enter.
* `Verdict: do not commit.` Nada pode ser copiado; as linhas marcadas `FAIL` dizem o porquê.

Somente as novas pastas da empresa e as datas do relatório na lista Excel são copiadas. O modelo, registros e arquivos de bloqueio do Office ficam para trás, nada na unidade de rede é excluído, e a antiga lista Excel é mantida em sua pasta de registro. `numb-commit review` repete a verificação a qualquer momento sem copiar, por exemplo em uma cópia que um colega preparou. O manual [numb-commit](numb-commit.md) explica cada mensagem.

## Prefere rever tudo antes de pousar em GWG?

Mudar para o modo de revisão uma vez:

```
numb-form config set mode review
```

A partir daí, numb-form copia GWG em sua pasta **Downloads** e funciona apenas na cópia. Veja as novas pastas ali. Quando tudo estiver certo, digite `numb-commit`: ele copia as novas pastas para a verdadeira pasta GWG depois de perguntar mais uma vez. Volte para `numb-form config set mode direct`.

## Reinstalar ou atualizar

A maneira fácil: abrir Windows PowerShell e tipo um destes:

| Tipo | O que você ganha |
| --- | --- |
| `numb-form update stable` | a última versão estável (use isto para trabalho real) |
| `numb-form update rolling` | a compilação de rolamento atual: as alterações mais recentes, reconstruídas automaticamente após cada atualização no GitHub |
| `numb-form update` | a versão mais recente do tipo que você já tem |
| `numb-form update v0.1.1` | exatamente esse lançamento (qualquer número da página Releases) |
| `numb-form rollback` | voltar para a versão que você tinha antes da última atualização; digite novamente para retornar |

Ele baixa a versão, verifica, substitui o programa e imprime a nova versão, por exemplo `Updated to numb-form v0.1.2 (stable)`. Suas configurações salvas (seu nome, o cabeçalho, o modo) são mantidas.

As versões 0.1.1 e mais antigas não têm `numb-form update`. Para esses, ou se `numb-form update` não pode se conectar, use uma das duas linhas abaixo. Não digite: abra esta página em seu navegador, clique no ícone de cópia na borda direita da caixa cinza e clique com o botão direito na janela PowerShell para colar. Feche cada janela numb-form primeiro.

**Stable version** (o mais novo lançamento publicado; use isto para trabalho real):

<!-- install:windows-reinstall -->
```
& { $ErrorActionPreference = 'Stop'; if (Get-Process numb-form, numb-commit, numb-date, numb-typo -ErrorAction SilentlyContinue) { throw 'Close every numb-form window first, then run this again' }; [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; $z = 'numb-form_windows_amd64.zip'; $d = Join-Path $env:LOCALAPPDATA 'Programs\numb-form'; New-Item -ItemType Directory -Force $d | Out-Null; Push-Location $d; try { Invoke-WebRequest -UseBasicParsing "https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.2.1/$z" -OutFile $z; if ((Get-FileHash $z -Algorithm SHA256).Hash.ToLower() -ne '26f893d6306babb42a2b2a801519e9136f1c91850233cf02206706c7701d8a91') { throw 'CHECKSUM MISMATCH' }; Remove-Item -Force -ErrorAction SilentlyContinue numb-form.exe, numb-commit.exe, numb-date.exe; Expand-Archive -Force $z -DestinationPath $d } finally { Remove-Item -ErrorAction SilentlyContinue $z; Pop-Location }; $p = [Environment]::GetEnvironmentVariable('Path', 'User'); if (-not $p) { $p = '' }; if (($p -split ';') -notcontains $d) { [Environment]::SetEnvironmentVariable('Path', ($p.TrimEnd(';') + ';' + $d).TrimStart(';'), 'User') }; & (Join-Path $d 'numb-form.exe') -version; 'OK, reinstalled. Your settings are kept. Open a new PowerShell window' }
```
<!-- /install:windows-reinstall -->

**Rolling version** (as alterações mais recentes, reconstruídas automaticamente após cada atualização no GitHub; use isto para tentar uma correção imediatamente):

```
& { $ErrorActionPreference = 'Stop'; if (Get-Process numb-form, numb-commit, numb-date, numb-typo -ErrorAction SilentlyContinue) { throw 'Close every numb-form window first, then run this again' }; [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; $u = 'https://github.com/z4dm42f5kp-ux/numb-form/releases/download/edge'; $z = 'numb-form_windows_amd64.zip'; $d = Join-Path $env:LOCALAPPDATA 'Programs\numb-form'; New-Item -ItemType Directory -Force $d | Out-Null; Push-Location $d; try { Invoke-WebRequest -UseBasicParsing "$u/$z" -OutFile $z; Invoke-WebRequest -UseBasicParsing "$u/SHA256SUMS" -OutFile SHA256SUMS; $h = (Get-FileHash $z -Algorithm SHA256).Hash.ToLower(); if (-not (Select-String -Path SHA256SUMS -SimpleMatch "$h  $z" -Quiet)) { throw 'CHECKSUM MISMATCH' }; Remove-Item -Force -ErrorAction SilentlyContinue numb-form.exe, numb-commit.exe, numb-date.exe, numb-typo.exe; Expand-Archive -Force $z -DestinationPath $d } finally { Remove-Item -ErrorAction SilentlyContinue $z, SHA256SUMS; Pop-Location }; $p = [Environment]::GetEnvironmentVariable('Path', 'User'); if (-not $p) { $p = '' }; if (($p -split ';') -notcontains $d) { [Environment]::SetEnvironmentVariable('Path', ($p.TrimEnd(';') + ';' + $d).TrimStart(';'), 'User') }; & (Join-Path $d 'numb-form.exe') -version; 'OK, reinstalled. Your settings are kept. Open a new PowerShell window' }
```

Ambos imprimem a versão que eles instalaram, por exemplo `v0.1.1` (estável) ou `rolling-3f976cc` (rolagem; construções de rolamento mais antigas dizem `edge-…`), e terminam com `OK, reinstalled`. Abra uma nova janela PowerShell depois.

Se PowerShell responde `Unexpected token` ou `Missing ...` em vermelho, a linha foi alterada enquanto copiava (geralmente um caractere foi perdido): copie-o novamente com o ícone de cópia.

Se a linha de rolamento diz `CHECKSUM MISMATCH`, uma nova compilação estava sendo enviada naquele momento: espere cinco minutos e execute-a novamente. Se acontecer novamente, ou com a linha estável, pare e diga a quem cuida da ferramenta.

## Leia este manual na janela

Type `numb-form man` to read everything in the blue window. Keys work at once, without Enter: **Space** next page, **b** previous page, **↑ ↓** one line, **/** search, **q** quit, **h** all keys. `numb-form man guide` shows only this guide; add `de` or `es` for German or Spanish: `numb-form man guide de`. In Command Prompt (the black window) `man numb-form` works too, after running `numb-form man -install` once.

## Quando algo corre mal

**`numb-form` não é reconhecido**
: Fecha a janela e abre uma nova. Se ainda acontecer, instale novamente (passo 1).

**`... is not a working folder`** or **`several folders could be the working folder`**
: A janela azul não foi aberta no GWG. Repita o passo 3 de dentro da pasta GWG. Você também pode nomear a pasta diretamente, por exemplo `numb-form -root "H:\GWG"`.

**`template "Appendix A - Risk Assesment" ... not found`**
: O formulário vazio deve estar diretamente em GWG, não em uma subpasta, e seu nome deve começar com `Appendix A - Risk Assesment`.

**`no folder whose name contains "Übersicht" found`**
: GWG deve conter a pasta `3. Übersichten` (qualquer nome que contenha `Übersicht` funciona).

**`2 spreadsheets in ...; expected exactly one`**
: `3. Übersichten` deve conter exatamente um arquivo Excel. Levem os outros para outro lado.

**`no sheet has a "Customer Name" header cell`**
: numb-form procura o título `Customer Name` e leva os nomes abaixo dele. A mensagem lista os cabeçalhos que encontrou. Se sua lista usar outro cabeçalho, por exemplo `Firmenname`, salve-o uma vez com `numb-form config set header "Firmenname"`. As versões 0.1.1 e mais antigas procuram `Company Name`; lá, execute `numb-form config set header "Customer Name"` uma vez.

**`Time limit of 30m0s reached`**
: Um limite de tempo foi definido com `timeout` nas configurações ou com `-timeout`; não há nenhum por padrão. Iniciar novamente; as empresas já feitas são ignoradas.

**Versão 0. 1. 0 não inicia dentro do GWG**
: Atualizar (veja [Reinstalar ou atualizar](#reinstall-or-update)), ou usar `numb-form -root "H:\GWG"`.

**Running scripts ou programas é bloqueado por sua empresa**
: Peça ao seu departamento de TI para permitir `%LOCALAPPDATA%\Programs\numb-form\numb-form.exe`.

Para todo o resto, consulte o manual [reference](usage.md) e o [settings](configuration.md).

## Comunicar um problema

Se algo der errado e este guia não ajudar, informe no GitHub: *Issues*, *New issue*, *Bug report*. Uma frase errada ou pouco clara neste guia também é um problema: escolha *Erro de documentação*.

O formulário solicita:

1. a versão: digite `numb-form -version` e copie o que imprime,
2. Cada passo que deu, com o que digitou,
3. o texto na janela, copiado, incluindo todas as mensagens de erro,
4. o que esperavas,
5. o fim do log, se o programa impresso um.

Os relatórios são públicos. Antes de enviar um, substitua cada nome de cliente, nome e endereço da pessoa por um feito, por exemplo `Foo GmbH`. Nunca anexe um formulário ou a lista Excel.

Um problema que poderia expor ou danificar dados do cliente é um problema de segurança: relate-o em particular, como diz [SECURITY.md](SECURITY.md).
