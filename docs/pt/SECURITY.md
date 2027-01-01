# Segurança

> Tradução automática (Argos Translate) do [original em inglês](../../SECURITY.md). A versão em inglês é a que vale.

## Relatar uma vulnerabilidade

Reporte em particular no GitHub: abra a aba *Segurança* do repositório e escolha *Relate uma vulnerabilidade* (<https://github.com/z4dm42f5kp-ux/numb-form/security/advisories/new>). Não abra uma questão pública para uma vulnerabilidade.

Mantenha o relatório curto:

* Qual é o problema, e qual programa e versão (`numb-form -version`) tem.
* Como pode ser explorado.
* Um pequeno ficheiro, comando ou teste que o mostre.

Envie um problema por relatório. Nunca anexar dados do cliente: descrever o problema com nomes inventados (`Foo GmbH`), e substituir arquivos reais por pequenos feitos.

Relatórios escritos por ferramentas de IA só são bem-vindos depois de uma pessoa ter verificado que cada achado é real e é um problema de segurança.

## O que acontece a seguir?

O processo segue o projeto [Go's](https://go.dev/doc/security/policy).

* O relatório é reconhecido no prazo de 7 dias.
* É fixado, ou tornado público, dentro de 90 dias após isso.
* Cada vulnerabilidade confirmada recebe um aviso de segurança GitHub e, se for qualificado, um CVE. O repórter é creditado a menos que peça para não ser.

Cada relatório é colocado em uma das três faixas:

| Faixa | Quando | Como é fixado |
| --- | --- | --- |
| **URGENT** | explorados, ou dados do cliente podem vazar ou ser destruídos sem qualquer ação pela pessoa que executa o programa | em privado, libertado imediatamente como uma libertação de patch |
| **PRIVATE** | explorável com um arquivo criado ou download, mas precisa da pessoa para usá-lo | em privado, liberado como uma liberação de patch |
| **PUBLIC** | difícil de explorar ou endurecer | em uma solicitação pública, na próxima versão |

Somente o último lançamento é suportado. A actualização é `numb-form update`.

## O que não é uma vulnerabilidade

Estes estão fora do modelo de ameaça:

* Alguém que já pode alterar os programas, os arquivos de configuração ou a pasta de trabalho no computador.
* A pessoa que executa os programas confirma um formulário errado ou uma data errada. Cada mudança é mostrada e deve ser aceita.
* Respostas de um assistente de IA usado com o prompt [AI](ai-prompt.md). O prompt pede uma verificação contra fontes internas.
* Software de escritório que numb-form começa para conversões se comportando como está documentado.

Erros que não são problemas de segurança vão para o formulário de relatório de erros (*Issues* → *Novo problema*).

## Codificação segura e auditorias

As regras que o código segue, a lista de verificação de revisão e a rotina de auditoria estão em [.github/SECURE-CODING.md](../../.github/SECURE-CODING.md).

## O que os programas prometem

numb-form lida com documentos do cliente, então as regras de design são rigorosas.

* **numb-form** apenas acrescenta: uma nova pasta por nova empresa, com um formulário preenchido nela. Ele nunca muda ou apaga um arquivo ou pasta existente, e remove apenas pastas que criou na mesma execução (em rejeição ou erro).
* Com `mode = review`, a verdadeira pasta de trabalho não é escrita: toda a árvore é copiada para Downloads primeiro e cada mudança é feita na cópia.
* **numb-commit** somente adiciona novas pastas e arquivos, e a partir de uma cópia de trabalho também substitui a planilha de visão geral quando data-adormecida adicionado relatórios datas; ele nunca apaga, nunca substitui nada mais, e nunca copia o modelo, registros, arquivos de bloqueio, ou uma nova pasta de uma empresa que a pasta real já tem. Ele primeiro escreve a lista completa de alterações (`numb-commit-request.txt`) na cópia de trabalho e revê-la: cada arquivo SHA-256, que a pasta real não mudou enquanto isso, e que a planilha só ganha datas de relatório. Novas pastas são copiadas sob um nome temporário, verificadas com SHA-256 e renomeadas; a planilha substituída é mantida na pasta de log.
* numb-form e numb-commit abram a planilha em `3. Übersichten` somente para leitura e nunca escrevam. Seu checksum SHA-256 é comparado antes da cópia, após a cópia e no final da execução; uma diferença para a execução.
* **numb-date** é o único programa que escreve a planilha, e apenas `.xlsx` e `.xlsm`. Ele escreve apenas células vazias ou livres de dígitos da coluna *Report created*, depois que o usuário concorda com a lista de datas. As células são divididas no XML da planilha, manter seu próprio estilo e obter nenhuma nova formatação; cada outra parte da pasta de trabalho é copiado byte para byte, e células com fórmulas são deixadas sozinhas. Antes de escrevê-lo compara cada célula de cada folha do novo caderno com o original: qualquer outra coisa que difere pára-lo. SHA-256 protege cada passo: o arquivo ainda deve ter o checksum que tinha quando foi lido, a cópia temporária ao lado deve corresponder à nova pasta de trabalho antes de ser renomeada sobre o arquivo, e o arquivo deve corresponder depois. O original é mantido na pasta de log até que o usuário aceite o resultado lido de volta do disco; *undo* restaura-o, verificado com SHA-256. Ele se recusa a executar enquanto Excel ou LibreOffice tem o arquivo aberto. Os formulários são apenas lidos.
* **numb-typo** escreve da mesma forma, apenas para as células da coluna de nome da empresa: corrige uma cidade ou país de corte de erros ("..., Ciudad de Me" para "..., Ciudad de México") a partir de uma lista integrada de lugares, nunca o nome antes da primeira vírgula ou uma forma legal, deixa nomes de empresas que já têm uma pasta sozinha, e escreve apenas as correções que o usuário toma.
* Os documentos não são reserializados. O XML só é digitalizado para deslocamentos de bytes e os valores são divididos nos bytes originais; todas as outras partes do `.docx` são copiados bytes para bytes. Após cada preenchimento, o resultado é analisado novamente e comparado com o parágrafo do modelo por parágrafo. Os valores são escalonados em XML e despojados de caracteres não permitidos em XML. Modelos com macros são recusados.
* Nenhuma formatação é sempre adicionada. Os valores juntam-se à execução de texto da própria etiqueta, ou uma cópia das propriedades existentes dessa execução quando a etiqueta é seguida por uma aba.
* Cada documento é lido de volta do disco após a escrita. Uma pessoa vê e aceita, e os programas se recusam a correr sem um terminal interativo.
* Uma execução não tem limite de tempo a menos que `timeout` defina um; Ctrl+C ou o limite o detenha com segurança. Ele escreve no máximo 100 MB de documentos além da cópia, e não deixa nenhum cache ou arquivos temporários: os arquivos temporários são renomeados ou removidos, e os conversores são executados em uma pasta temporária privada com um perfil de escritório descartável, excluído depois.

## Configuração e formatos

* O analisador de configuração rejeita chaves desconhecidas e valores inválidos.
* Chaves que ampliam o que numb-form aceita (`legacy_formats`) são honradas apenas no arquivo do sistema. No Unix esse arquivo é ignorado, a menos que ele pertença ao root e não seja gravável pelo grupo ou outros; no Windows ele vive em arquivos de programa.
* Formatos binários legados (.doc, .xls) estão desligados por padrão. O leitor .xls (arquivo composto e BIFF8) é o próprio numb-form, limita-se a verificar cada deslocamento e cadeia, e é fuzzed continuamente.
* .doc, .pages e .números são convertidos por software de escritório já no computador (LibreOffice, Apache OpenOffice, Apple Pages ou Numbers), com argumentos fixos; nomes de arquivos são passados como argumentos, nunca como texto de script. Escrever .pages é experimental e desligado por padrão.
* Modelos com macros são recusados; planilhas com macros habilitados (.xlsm) são lidas apenas para valores de células.

## Rede

Uma execução de formulário não faz conexões de rede. Nomes das empresas, endereços e representantes nunca saem do computador.

`numb-form update` é o único comando que contata a rede. É executado apenas quando o usuário digita, e nunca durante uma execução de formulário.

* Downloads vem apenas de `github.com` e `*.githubusercontent.com`, sobre HTTPS, incluindo cada redirecionamento.
* O arquivo deve corresponder à sua linha no `SHA256SUMS` da versão; esta é a mesma confiança que os comandos de instalação (a assinatura Sigstore e a origem da compilação não são verificados pelo programa; verifique-os manualmente como descrito no [docs/install.md](install.md) se necessário).
* O arquivo (no máximo 64 MB) é mantido em memória; apenas `numb-form`, `numb-commit`, `numb-date` e `numb-typo` em seu nível superior são retirados dele.
* O novo `numb-form` deve iniciar e relatar sua versão antes de qualquer coisa é substituído; em qualquer falha os programas instalados permanecem como estavam e os arquivos encenados são removidos.
* Ele é recusado com `-offline`, com `online = no` (que um administrador pode definir na configuração do sistema), e para compilações a partir da fonte.

## Cadeia de abastecimento

**Sem módulos Go de terceiros.** Os programas usam apenas a biblioteca padrão Go. `go.mod` não tem linhas `require`, e `scripts/check-deps.sh` falha a compilação se uma dependência, `go.sum` ou `vendor/` aparecer, ou se qualquer importação não padrão for usada. Sem nada para baixar, não há nada para alucinar, digitar ou adulterar.

**PGP e suas substituições.** A autenticidade é verificada com os mecanismos que cada ecossistema realmente suporta. PGP não é usado para dependências porque os ecossistemas envolvidos já não dependem dele (PyPI removido PGP assinatura suporte em 2023). Para versões, o PGP é opcional: XA-256 checksums provam que um download está intacto, mas não quem o fez, e a assinatura Sigstore já prova isso; uma assinatura PGP ajuda apenas onde GnuPG está na mão e cosign não está. Assim, o fluxo de trabalho de lançamento assina `SHA256SUMS` com PGP apenas quando o proprietário tiver configurado uma chave de lançamento, e apenas esse arquivo: ele detém o SHA-256 de cada arquivo, então assinar cada arquivo também não adicionaria nada.

| Componente | Verificação |
| --- | --- |
| Ir cadeia de ferramentas em CI | o mais novo stable Go, baixado pelo `actions/setup-go` da go.dev e verificado com o SHA-256; uma verificação diária propõe uma reconstrução da versão mais recente quando um mais novo Ir corrige uma vulnerabilidade em seus binários |
| Ir ferramentas em CI (staticcheck, govulncheck, gosec) | versões exatas, verificadas pelo `go run` contra o banco de dados Go checksum, um registro de transparência pública; uma verificação diária propõe novas versões estáveis após 14 dias |
| Acções do GitHub | commit completo SHAs; Dependabot verifica diariamente e propõe atualizações estáveis após um resfriamento de 14 dias, atualizações de segurança ao mesmo tempo |
| Ferramentas Python em Argos Translate | cada pacote fixado com SHA-256 (`--require-hashes`), rodas apenas (`--only-binary :all:`), sem resolução de dependência no tempo de instalação (`--no-deps`) |
| Modelos Argos Translate | índice lido em um commit fixado; SHA-256 de cada modelo é fixado em `.github/translate/models.sha256`, gravado no primeiro uso e forçado depois |
| Imagem base do recipiente | nenhum: as imagens são construídas `FROM scratch` |
| Sistemas de teste (container images of the Linux distributions, the BSD virtual machines) | imagens fixadas por digest; uma verificação diária propõe novas digests (atualizações de segurança das distribuições) e reporta versões mais recentes (`scripts/check-systems.sh`) |

**Lançases.** Binários de lançamento são construídos pelo GitHub Actions a partir de uma tag, com `-trimpath` e um timestamp fixo, então eles são reprodutíveis. Uma versão é publicada apenas após o proprietário a aprovar no ambiente `release` (veja [.github/RELEASING.md](../../.github/RELEASING.md)). Cada versão tem:

* As somas de verificação `SHA256SUMS` (formato GNU) e `SHA256` (formato BSD);
* `SHA256SUMS.sigstore.json`, uma assinatura Sigstore sem chave dos checksums, ligada à identidade do fluxo de trabalho de liberação;
* `SHA256SUMS.asc`, uma assinatura PGP dos checksums, uma vez que o proprietário tenha configurado uma chave de lançamento (`.github/release-key.asc`);
* Certificados de origem de compilação SLSA para cada arquivo e binário (`gh attestation verify`);
* uma imagem do recipiente em ghcr.io, assinada com cosign e atestada.

[docs/install.md](install.md) mostra como verificar cada um deles. Seus comandos de instalação nomeiam uma versão estável e carregam os checksums SHA-256 da versão, retirados do `SHA256SUMS` depois que sua assinatura Sigstore foi verificada (`.github/workflows/install-docs.yml`), então um arquivo substituído no servidor de download falha na verificação.

## Oleoduto de ensaio de segurança

Cada solicitação de pull, cada push para `main` ou um ramo de agente, e uma programação noturna executar tudo abaixo; pull requests também executar a revisão de dependência. Uma versão lançada como parte de um marco deve ter passado ci e segurança em seu próprio commit:

| Verificar | Ferramenta |
| --- | --- |
| Sem dependências, formatação, veterinário em seis sistemas operacionais | `scripts/check-deps.sh`, `gofmt`, `go vet` |
| Análise estática | verificação estática |
| Vulnerabilidades conhecidas em código e em binários construídos, para cada SO alvo | govulncheck |
| Fitting de segurança, reportado à varredura de código | gosec |
| Análise semântica de Go e dos fluxos de trabalho | CódigoQL (`security-extended`, `security-and-quality`) |
| Fuzzing de cada modelo de preenchimento e scanner (docx, odt, rtf), cada leitor de planilha (xlsx, ods, csv, legado xls), o analisador de configuração, o leitor de solicitação numb-commit, o correspondente de nome e o batedor de lugar | Ir nativo fuzzing, 2 minutos por alvo em cada puxar pedido e empurrar, 10 noite |
| Modelos e planilhas escritos pelo LibreOffice real (odt, fodt, rtf, docx, doc, xls, ods, fods) | workflow de formatos |
| Segurança do fluxo de trabalho (injecção, credenciais, permissões, pinos) | zizmor, pedante |
| Arquivos de clientes ou credenciais cometidas por engano | scan histórico |
| Testes com o detector de corrida no Linux, macOS e Windows, com o mais antigo e mais novo Go | `go test -race` |
| Testes em FreeBSD, OpenBSD e NetBSD | máquinas virtuais |
| A imagem do recipiente constrói e recusa-se a executar sem um terminal | Docker, podman |
| Novas dependências nas requisições | revisão de dependência |

OpenSSF Scorecard verifica as práticas do repositório todos os dias. O fluxo de trabalho de atualizações diárias também verifica os sistemas de teste, a janela de suporte de Go e os pacotes Python fixados contra o banco de dados OSV ([.github/RELEASING.md](../../.github/RELEASING.md) lista todas as verificações diárias). Requisições de pull, incluindo as de Dedicabot, nunca precisam de permissões de escrita: os resultados que as exigem são carregados apenas a partir do `main`.

Os fluxos de trabalho começam sem permissões e concedem a cada trabalho apenas o que ele precisa; checkouts não mantêm credenciais.

## Containers e Kubernetes

A imagem contém apenas os quatro programas, um pacote CA e o banco de dados de fuso horário, e é executado como UID 65532. Os comandos e manifestos documentados usam um sistema de arquivos root somente para leitura, largam todos os recursos, proíbem a escalada de privilégios, montam a pasta de trabalho somente para leitura para numb-form, montam nenhum token de conta de serviço e definem um prazo.

## Este repositório é público

Nunca cometa documentos do cliente, planilhas, logs ou execute pastas. `.gitignore` exclui-os e CI rejeita-os.
