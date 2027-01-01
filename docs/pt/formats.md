# Suítes de escritório e formatos de arquivo

> Tradução automática (Argos Translate) do [original em inglês](../formats.md). A versão em inglês é a que vale.

numb-form funciona da mesma forma com cada suíte de escritório. Ele edita os formatos abertos comuns em si e usa software de escritório já no computador apenas para formatos que não pode editar com segurança.

## Modelos

| Formato | Escrito por | Como o numb-form o preenche | Ficheiro preenchido |
| --- | --- | --- | --- |
| `.docx` | Microsoft Word, LibreOffice, Apache OpenOffice, Proton Docs, Apple Pages (exportação) | diretamente | `.docx` |
| `.odt` | LibreOffice, Apache OpenOffice, Colaboração, Microsoft Word | diretamente | `.odt` |
| `.fodt` | LibreOffice ( XML plano) | diretamente | `.fodt` |
| `.rtf` | cada processador de texto | diretamente | `.rtf` |
| `.pages` | Apple Pages | convertido, então preenchido | `.docx` (ver abaixo) |
| `.doc` | Palavra 97-2003 | legado: convertido, então preenchido | `.docx`, ou `.doc` com `legacy_output = same` |

"Diretamente" significa que o arquivo nunca é re-saved por outro programa: os valores são inseridos no próprio texto da etiqueta, e tudo mais permanece byte para byte como era. O resultado é lido de volta e verificado após cada preenchimento.

Quando a pasta de trabalho mantém o modelo em vários formatos, a primeira na tabela ganha.

## Folhas de cálculo

| Formato | Escrito por | Como numb-form o lê |
| --- | --- | --- |
| `.xlsx`, `.xlsm` | Microsoft Excel, LibreOffice Calc, Proton Sheets, Apple Numbers (exportação) | diretamente; macros nunca são executadas |
| `.ods`, `.fods` | LibreOffice Calc, Apache OpenOffice | diretamente |
| `.csv`, `.tsv` | cada programa de planilha | diretamente; UTF-8 ou Windows-1252, `;` `,` ou aba |
| `.numbers` | Apple Numbers | convertido em memória |
| `.xls` | Excel 97-2003 | legado: diretamente, com o próprio leitor do numb-form |

A planilha só é lida, nunca escrita.

## Formatos convertidos

`.doc`, `.pages` e `.numbers` são convertidos com software já no computador:

* LibreOffice ou Apache OpenOffice, em cada sistema. O numb-form pesquisa os locais de instalação habituais; defina o `soffice = <path>` se estiver noutro lugar.
* No macOS, Apple Pages e Numbers, quando instalado (`pages_converter` e `numbers_converter`, `auto` padrão).

A conversão é executada em uma pasta temporária privada com um perfil de escritório descartável, e tudo é excluído depois. Nada é descarregado.

### Apple Pages

Pages files use an undocumented format. numb-form therefore reads a `.pages` template by converting it to Word format, fills that, and saves the filled forms as `.docx`, which Pages opens. Check the layout of the first filled form.

No macOS com Pages instalado, `pages_write = yes` salva os formulários preenchidos como `.pages` através do próprio Pages. Este é **experimental**: é testado, mas desligado por padrão, e cada arquivo é convertido de volta e verificado após a gravação. Se você não precisa de arquivos `.pages`, deixe-o fora.

### Formatos legados (.doc, .xls)

Formatos binários legados são desativados por padrão. Um administrador os habilita no arquivo de configuração do sistema (veja [configuration.md](configuration.md)):

```
legacy_formats = yes
```

As execuções que usam um formato legado estão sempre totalmente offline. O leitor `.xls` é próprio de numb-form e é testado continuamente.

## Suítes de escritório

* **Microsoft 365 / Office**: save the template as `.docx` and the overview as `.xlsx` (the defaults).
* **LibreOffice** e **Apache OpenOffice**: `.odt` e `.ods` funcionam diretamente; assim como `.docx` e `.xlsx`.
* **Proton Drive (Docs and Sheets)**: baixe o modelo como `.docx` e a visão geral como `.xlsx` para a pasta de trabalho. Isso também funciona em sistemas sem uma suíte de escritório desktop, incluindo os BSDs, de um navegador web.
* **Apple Pages e Numbers**: usar `.pages` e `.numbers` como descrito acima, ou exportar para `.docx` e `.xlsx` (Arquivo → Exportação para).
* **O BSDs**: LibreOffice está disponível como um pacote (`pkg install libreoffice`, `pkg_add libreoffice`, `pkgin install libreoffice`); Proton Docs em um navegador não precisa de instalação.
