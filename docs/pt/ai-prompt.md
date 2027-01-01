# O prompt de IA

> Tradução automática (Argos Translate) do [original em inglês](../ai-prompt.md). A versão em inglês é a que vale.

numb-form não faz buscas online. Pede-lhe a forma jurídica, o endereço e os representantes. Para encontrá-los, dê a um assistente de IA com web procurar este prompt e o nome da empresa. Verifique a resposta contra suas fontes internas antes de digitá-la em numb-form.

O prompt é o arquivo [ai-prompt.txt](../ai-prompt.txt). É texto simples e não faz parte dos programas.

## Usando-o

1. Abra o prompt e copie tudo.
2. Colar em um assistente de IA que pode pesquisar na web.
3. No final, depois do `Company name:`, adicione o nome da empresa exatamente como a planilha escreve. Depois de `Country`, adicione o país se você sabe disso.
4. Manda-o. A resposta é três linhas:

   ```
   Legal Form: S.A. de C.V.
   Headquarters/Address: Calle Foo 12, 06600, Ciudad de México, CDMX, Mexico
   Authorized Representatives: Ana María Pérez Gómez (Legal Representative)
   ```

5. Verifique cada linha com as suas fontes internas.
6. Colar cada valor em numb-form quando ele pedir.

O prompt diz ao assistente:

* a entidade que conta (nome jurídico e forma jurídica exatos, nunca uma empresa-mãe, subsidiária ou nome similar),
* quais as fontes de confiança, por ordem: registos oficiais, avisos jurídicos próprios da empresa, índice ILE, depois sítios de informação comercial e notícias, com os registos que funcionam para cada país,
* como escrever cada campo: a forma jurídica como o nome escreve-lo (`GmbH`, `S.A.`, `Ltda.`), o endereço em uma linha, os representantes como `Full Name (Role 1, Role 2)` com cada papel em Inglês (`General Director`, nunca `Director General`) e nenhuma explicação do porquê uma pessoa o detém,
* terminar um campo com `Caution: This field might differ from internal sources or be inaccurate due to insufficient information online` quando nenhuma fonte oficial o confirmar,
* para escrever o texto padrão do numb-form quando nada é encontrado,
* escrever texto simples sem traços, traços ou pontos e vírgulas.

Uma linha com `Caution:` precisa de uma verificação contra fontes internas antes de usá-lo.

## Baixando- o

Cada versão tem o prompt como um download separado, `ai-prompt.txt`, com seu checksum em `SHA256SUMS`.

**Same em todos os sistemas**: abra <https://github.com/z4dm42f5kp-ux/numb-form/releases/latest/download/ai-prompt.txt> em um navegador e salve a página.

**Unix-like** (macOS, Linux, BSD): baixe-o para o Downloads e verifique seu checksum.

```
cd "$HOME/Downloads" && curl -fLO https://github.com/z4dm42f5kp-ux/numb-form/releases/latest/download/ai-prompt.txt && curl -fL -o ai-prompt.SHA256SUMS https://github.com/z4dm42f5kp-ux/numb-form/releases/latest/download/SHA256SUMS && grep ' ai-prompt.txt$' ai-prompt.SHA256SUMS | { sha256sum -c - 2>/dev/null || shasum -a 256 -c -; } && rm ai-prompt.SHA256SUMS && echo OK
```

No FreeBSD e OpenBSD, use `fetch` ou `ftp` em vez de `curl`, e `sha256 -C ai-prompt.SHA256SUMS ai-prompt.txt` para a verificação.

**Windows** (10, 11; PowerShell 5.1): baixe-o para o Downloads, verifique seu checksum e abra-o no Notepad.

```
& { $ErrorActionPreference = 'Stop'; [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; $u = 'https://github.com/z4dm42f5kp-ux/numb-form/releases/latest/download'; $d = Join-Path $env:USERPROFILE 'Downloads'; $f = Join-Path $d 'ai-prompt.txt'; $s = Join-Path $d 'ai-prompt.SHA256SUMS'; try { Invoke-WebRequest -UseBasicParsing "$u/ai-prompt.txt" -OutFile $f; Invoke-WebRequest -UseBasicParsing "$u/SHA256SUMS" -OutFile $s; $h = (Get-FileHash $f -Algorithm SHA256).Hash.ToLower(); if (-not (Select-String -Path $s -SimpleMatch "$h  ai-prompt.txt" -Quiet)) { Remove-Item $f; throw 'CHECKSUM MISMATCH' } } finally { Remove-Item -ErrorAction SilentlyContinue $s }; notepad $f }
```

## SEE ALSO

[the guide](guide.md), [usage.md](usage.md), [install.md](install.md)
