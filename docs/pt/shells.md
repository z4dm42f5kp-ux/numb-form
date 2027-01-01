# Terminais e conchas

> Tradução automática (Argos Translate) do [original em inglês](../shells.md). A versão em inglês é a que vale.

Este capítulo explica as janelas em que você digita comandos para numb-form, e como eles se comportam. Leia se você nunca colou um comando, ou se um comando faz algo que você não esperava.

## Sinopse

Depois de ler este capítulo, você saberá:

* Qual é a janela que é: Windows PowerShell, PowerShell 7, Command Prompt, Windows Terminal, e os terminais do macOS e Linux.
* Como abrir cada um deles dentro de uma pasta.
* Como colar um comando, e porque colar difere entre eles.
* Como dizer que um comando terminou, e se funcionou.
* Como os comandos são unidos e citados em cada shell.

## Palavras usadas neste capítulo

**terminal**
: A janela que mostra texto e recebe comandos digitados.

**shell**
: O programa dentro do terminal que lê o seu comando e o executa. Windows PowerShell, PowerShell 7, Command Prompt (`cmd.exe`), `zsh` e `bash` são conchas.

**prompt**
: O texto no início da linha onde você digita. O shell mostra- o novamente quando um comando terminar.

## Qual janela é qual

| O que você vê | Shell | Como abri-lo |
| --- | --- | --- |
| Uma janela azul, alerta `PS C:\Users\you>` | Windows PowerShell 5.1, parte do Windows 10 e 11 | **Start** menu, tipo `PowerShell`, escolha **Windows PowerShell**. Em uma pasta: digite `powershell` na barra de endereço de File Explorer e pressione **Enter** |
| Uma janela preta, prompt `PS C:\Users\you>`, título * PowerShell 7* | PowerShell 7 (`pwsh`), instalado separadamente | Menu **Start**, tipo `pwsh` |
| Uma janela preta, `C:\Users\you>` sem `PS` | Command Prompt (`cmd.exe`) | **Start** menu, tipo `cmd`. Numa pasta: digite `cmd` na barra de endereços |
| Uma janela com abas no topo | Terminal Windows, que executa qualquer uma das shells acima | **Start** menu, tipo `Terminal`. Numa pasta (Windows 11): clique com o botão direito do mouse no espaço vazio no File Explorer e escolha **Open no Terminal** |
| macOS, fim imediato em `%` | `zsh` no Terminal | **Finder**, **Aplicações**, **Utilities**, **Terminal**. Em uma pasta: clique com o botão direito na pasta, **Services**, **New Terminal at Folder** |
| Linux ou BSD, fim do prompt em `$` | geralmente `bash` ou `sh` | depende da área de trabalho, frequentemente **Ctrl+Alt+T** |

O guia usa Windows PowerShell 5.1, porque cada computador Windows 10 e 11 tem. Cada comando numb-form funciona em todas essas shells. Apenas os comandos associados da instalação diferem (veja [Joining commands](#joining-commands)).

Para verificar a versão do PowerShell, digite:

```
$PSVersionTable.PSVersion
```

Mostra `5` na coluna *Major* para Windows PowerShell e `7` para PowerShell 7.

## Colando um comando

![Como colar em cada terminal: clique com o botão direito do mouse em Windows PowerShell e Command Prompt, Ctrl+V no Terminal Windows, Cmd+V no macOS, Ctrl+Shift+V no Linux, então pressione Enter uma vez e aguarde pelo prompt](../diagrams/paste.svg)

Copie um comando da documentação com o ícone de cópia na borda direita da caixa cinza, ou selecione a linha inteira e pressione **Ctrl+C**. Em seguida, cole-o no terminal:

| Terminal | Colar com | Notas |
| --- | --- | --- |
| Windows PowerShell e Command Prompt (a janela de console clássica) | **right- click** | O texto é colado imediatamente, sem menu. **Ctrl+V** também funciona no Windows 10 e 11 |
| Terminal de Windows | **Ctrl+V** | Um botão direito do mouse cola ou abre um menu, dependendo de suas configurações |
| Terminal no macOS | **Cmd+V** | |
| Terminais Linux e BSD | **Ctrl+Shift+V** | **Ctrl+V** sozinho não cola. Um clique do meio cola o último texto selecionado |

O colar não executa o comando. Verifique se a linha inteira chegou e pressione **Enter** uma vez.

**Atenção:** Num terminal, o **Ctrl+C** não copia. Para o programa em execução. Parar numb-form com **Ctrl+C** é seguro: os formulários aceitos permanecem e o formulário em andamento é removido. Para copiar texto da janela clássica do console, selecione-o com o mouse e pressione **Enter**. No Windows Terminal, selecione-o e pressione **Ctrl+Shift+C**.

**Nota:** Windows Terminal pode avisar antes de colar várias linhas. Os comandos documentados são linhas únicas, então este aviso significa que mais do que o comando foi copiado. Copie- o novamente com o ícone de cópia.

## Saber que um comando terminou

Um comando terminou quando o prompt aparece novamente em uma nova linha. Os comandos longos, como a instalação, podem demorar um minuto. Não pressione **Enter** novamente enquanto espera.

Um comando funcionou quando imprime o que a documentação diz que imprime, por exemplo `OK, open a new PowerShell window`. Um comando falhou quando imprime texto vermelho em PowerShell, ou uma linha começando com `error:` ou o nome do programa. Leia a mensagem e pesquise no [Quando algo der errado](guide.md#when-something-goes-wrong). Executar o mesmo comando novamente sem uma alteração dá o mesmo erro.

## Juntar comandos

Vários comandos numa linha correm um após o outro. A documentação pára no primeiro comando que falha, de modo que o comando depois que ele não roda em um estado quebrado. Como isso é escrito depende da concha:

| Shell | Executar o próximo comando apenas se o anterior funcionar |
| --- | --- |
| Windows PowerShell 5.1 | `first; if ($?) { second }`, ou um bloco `& { ... }` com `$ErrorActionPreference = 'Stop'` |
| PowerShell 7, Command Prompt, `zsh`, `bash`, `sh` | `first && second` |

Windows PowerShell 5.1 não conhece `&&`. Responde `The token '&&' is not a valid statement separator`. Use a linha chamada **Windows** na documentação, não a chamada **Unix-like**.

## Citando caminhos e nomes

Um caminho com espaços é um valor apenas dentro das citações:

```
numb-form -root "H:\14. GWG"
```

Em PowerShell, aspas duplas `"..."` substituem `$name` pelo valor de uma variável, e aspas simples `'...'` mantêm o texto como ele é. Um nome com um `$` nele, como um nome de empresa, pertence em aspas individuais. No `cmd.exe`, apenas aspas duplas funcionam. Em `zsh`, `bash` e `sh`, as citações simples mantêm o texto como ele é, e as aspas duplas substituem `$name`.

Para executar um programa cujo caminho tenha espaços, o PowerShell precisa do `&` antes do caminho citado:

```
& "$env:LOCALAPPDATA\Programs\numb-form\numb-form.exe" -version
```

Letras como `ü`, `ß`, `é` ou `ł` em caminhos e nomes funcionam em cada shell listado aqui.

## Programas bloqueados pela empresa

Comandos colados não são scripts, então o PowerShell *execution policy* não os bloqueia. Uma empresa ainda pode bloquear programas nas pastas do usuário com AppLocker ou regras semelhantes. Em seguida, iniciar `numb-form` imprime `This program is blocked by group policy` ou uma mensagem semelhante. Peça ao departamento de TI para permitir `%LOCALAPPDATA%\Programs\numb-form\numb-form.exe`, ou para instalar numb-form em uma pasta permitida. Um download bloqueado é descrito em [Em uma rede da empresa](install.md#in-a-company-network).

## SEE ALSO

[ o guia passo a passo](guide.md), [installing](install.md), [ o manual de referência](usage.md)
