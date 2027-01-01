# numb-form

> Tradução automática (Argos Translate) do [original em inglês](../../README.md). A versão em inglês é a que vale.

Preenche a seção A do formulário *Appendix A - Risk Assesment* para cada empresa na planilha geral que ainda não tem pasta.

Ele preenche o nome, formulário legal, sentença de registro, data e seu nome por si só, e pede o endereço e os representantes. Confirma todos os documentos. numb-form nunca muda a planilha; depois, `numb-date` escreve a data de cada novo formulário em sua célula *Report created*, depois que você concorda, e não muda mais nada.

Español: [docs/es/README.md](../es/README.md) · Deutsch: [docs/de/README.md](../de/README.md)

**New aqui? Leia o guia [ passo a passo](guide.md).** Não precisa de conhecimento técnico.

![Como usar numb-form: quatro programas, usados da esquerda para a direita no PowerShell aberto na pasta GWG. Uma vez, antes da primeira vez: instalar numb-form e salvar o seu nome ea linguagem das perguntas. 1, dormência-tipo, opcional, primeiro: corrige os lugares errados no final dos nomes das empresas na lista Excel; você vê cada correção e escolhe todos, um por um, ou nenhum. 2, numb-form, cada vez: faz uma pasta e um formulário preenchido para cada nova empresa; você digita o endereço e representantes, em seguida, aceitar, editar ou rejeitar o formulário. 3, data-dorm, após numb-form: escreve a data de cada novo formulário na coluna Report created; você aceita ou rejeita. 4, numb-commit, somente se você trabalhou em uma cópia: copia as novas pastas e remonta à verdadeira pasta GWG depois de verificar. Cada programa pergunta antes de manter uma mudança, e Ctrl+C pára a qualquer momento](../diagrams/how-to-use.svg)

Os quatro programas, na ordem que você usa:

1. **numb-typo** (Opcional) corrige os lugares errados nos nomes das empresas da lista Excel.
2. **numb-form** faz uma pasta e um formulário preenchido para cada nova empresa. Você digita o endereço e os representantes e aceita cada formulário.
3. **numb-date** escreve a data de cada novo formulário na lista do Excel.
4. **numb-commit** copia o resultado para a pasta de trabalho real, se trabalhou numa cópia.

* Instalar: [docs/install.md](install.md), também por trás de um proxy da empresa ou de uma pasta compartilhada
* Terminais, colagem e citação: [docs/shells.md](shells.md)
* Use: [numb-form](usage.md), [numb-commit](numb-commit.md), [numb-date](numb-date.md), [numb-typo](numb-typo.md)
* Configurar: [docs/configuration.md](configuration.md)
* Encontre o endereço e representantes com um assistente de IA: [docs/ai-prompt.md](ai-prompt.md)
* Suítes e formatos de escritório: [docs/formats.md](formats.md)
* Containers: [docs/containers.md](containers.md)
* Segurança: [SECURITY.md](SECURITY.md)
* Agentes de IA: [AGENTS.md](../../AGENTS.md)

Iniciar dentro da pasta de trabalho (a que contém `3. Übersichten` e o modelo).

**Unix- like** (macOS, Linux, BSD), no Terminal:

```
cd /path/to/GWG && numb-form
```

**Windows** (10, 11): abra a pasta em File Explorer, digite `powershell` na barra de endereços, pressione Enter e digite:

```
numb-form
```
