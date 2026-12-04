# Relatório de Auditoria Técnica e Operacional (v2)

**Objeto Auditado:** `B_relatorio_assistente_v2.md` (*Investigação operacional AS-IS — Seguro-Desemprego na URA do CAIXA Cidadão — Versão 2*)

**Referência de Controle:** `B_relatorio_auditoria_v1.md` (*Auditoria v1*) e `C_mapa_atores.md` (*Mapa de atores — Parte C*)

## Sumário Executivo da Segunda Auditoria

A segunda versão (`v2`) amplia de forma relevante a cobertura normativa e mapeia cenários financeiros de bastidor omitidos na `v1`, mas **não sustenta o placar autodeclarado de 15 falhas corrigidas em 18**. Uma auditoria rigorosa revela três problemas centrais:

1. **Inflação de status na Seção 6:** Itens cujo núcleo operacional permanece em aberto foram classificados como `(a) Corrigida` apenas pela inclusão de contexto normativo genérico.
2. **Regressão metodológica na Seção 3:** O relatório fundiu camadas distintas do *Service Blueprint* presentes na `v1`, apagando a separação visual e estrutural entre *frontstage*, *backstage*, processos de suporte e repasses (*hand-offs*).
3. **Introdução de erros graves de fonte e de citação normativa:** Destaca-se a citação de um suposto decreto federal de 2026 com numeração e datas inconsistentes ("Decreto nº 13.135/2026") e o retrocesso da fonte primária da Resolução CODEFAT nº 957/2022 para o texto não consolidado de 2022.

---

## Parte A — Verificação das 18 Falhas do `audit_v1` (F1.1 a F5.2)

A tabela abaixo confronta a classificação atribuída pelo autor na Seção 6 da `v2` com o conteúdo efetivamente entregue ao longo do relatório.

| Item | Status declarado na `v2` | Veredito da auditoria | Justificativa técnica e documental |
| :--- | :--- | :--- | :--- |
| **F1.1** — Origem do número de requerimento | (a) Corrigida | **Parcialmente endereçada (status inflado)** | A `v2` incluiu o *Empregador Web* e o requerimento digital (CTPS Digital/Portal), mas mantém na Seção 1 e na Etapa 0 a premissa de que o trabalhador *recebe do empregador o documento com seu identificador*, deixando "em aberto" a recuperação autônoma via eSocial/CTPS Digital. No fluxo digital vigente, os dados transmitidos pelo empregador alimentam automaticamente o requerimento eletrônico sem depender de formulário físico entregue ao trabalhador. |
| **F1.2** — Feriados e horários da central | (b) Defendida com evidência | **Defesa textual procedente, lacuna mantida** | Procede a demonstração de que a ressalva expressa de feriados na página `[S2]` pertence ao bloco da *Agência Digital*, e não ao `0800 726 0207`, além da inclusão do SAC (`0800 726 0101`). O funcionamento da fila de Seguro-Desemprego em feriados segue corretamente registrado em `L01`. |
| **F1.3** — Devolução e reemissão (art. 21) | (a) Corrigida | **Endereçada no plano normativo** | Incorporou corretamente os 67 dias contados da disponibilização para saque, a retenção excepcional justificada pelo MTE, as duas vias de reemissão (pedido do beneficiário ou decisão judicial) e o prazo de 2 anos contado da emissão de cada parcela. |
| **F1.4** — Arts. 66–67 e prestação de contas | (a) Corrigida | **Endereçada** | Incluiu a remuneração contratual por DSDs pagos no mês (art. 66), o Relatório Final de Execução em até 90 dias (art. 67) e vinculou a gratuidade ao trabalhador ao art. 20. |
| **F2.1** — Poupança Social Digital na contingência | (a) Corrigida | **Endereçada no plano das regras divulgadas** | Incorporou a Lei nº 14.075/2020, o art. 20, §§ 1º–5º da Resolução 957/2022 e os critérios publicados para abertura/uso automático da Poupança Social Digital (`CAIXA Tem`), mantendo como lacuna a frequência e a notificação interna. |
| **F2.2** — Liquidação interbancária e retorno | (a) Corrigida | **Endereçada** | Separou adequadamente a ordem de TED, a efetivação/rejeição pelo banco destinatário e o retorno institucional Caixa–MTE (art. 65), remetendo arquivos e SLAs de conciliação para `L05`. |
| **F2.3** — Protocolo, gravação e logs | (c) Pendente | **Adequadamente mantida como pendente** | Trouxe o parâmetro normativo de protocolo e guarda de 90 dias (com o problema de fonte apontado na Parte B) e isolou corretamente a ausência de comprovação operacional do `0207` em `L06`. |
| **F2.4** — ACD, cadastros e Senha Cidadão | (c) Pendente | **Adequadamente mantida como pendente** | Tratou o ACD como hipótese técnica (`L04`) e mapeou as interfaces cadastrais conhecidas da Caixa (`L02`) sem afirmar funcionamento não comprovado na URA. |
| **F3.1** — Marco de atendimento e SAC | (a) Corrigida | **Endereçada com erro grave de fonte** | Inseriu a Lei nº 13.460/2017 e o Decreto nº 9.094/2017, mas introduziu uma citação normativa altamente suspeita de fabricação/alucinação ("Decreto nº 13.135/2026") para tratar do SAC (ver Falha Nova 2 na Parte B). |
| **F3.2** — LGPD e sigilo bancário | (a) Corrigida | **Endereçada** | Incorporou a Lei nº 13.709/2018 (arts. 6º e 46) e a LC nº 105/2001 (art. 1º), vinculando-as aos requisitos de autenticação e proteção de dados na Etapa 2. |
| **F3.3** — Evidências percebidas pelo usuário | (a) Corrigida | **Endereçada (com prejuízo estrutural)** | Os artefatos físicos e digitais (requerimento, TRCT, teclado DTMF, Cartão do Cidadão, extrato, comprovante de saque, telas e protocolo) foram incorporados, embora diluídos em parágrafos mistos na Seção 3. |
| **F3.4** — Canais digitais da Caixa | (a) Corrigida | **Endereçada** | Identificou o Portal Cidadão e o aplicativo *Benefícios Sociais CAIXA* (ex-*CAIXA Trabalhador*), além do *CAIXA Tem*, delimitando seus escopos. |
| **F4.1** — Conta inelegível | (a) Corrigida | **Endereçada** | Explicitou na Etapa 3 as restrições divulgadas pelo MTE (conta-salário, conta conjunta e titularidade divergente), mantendo em aberto o momento exato da rejeição. |
| **F4.2** — Falta de cartão ou senha para saque | (a) Corrigida | **Endereçada** | Mapeou o bloqueio operacional no saque com Cartão do Cidadão sem senha e incluiu alternativas documentadas (agência com documento oficial, terminal com biometria e pré-cadastro via `111`). |
| **F4.3** — Confusão entre centrais | (a) Corrigida | **Endereçada** | Contrastou `0207`, `111`, SAC `0101` e `158`, registrando inclusive a divergência entre duas páginas da própria Caixa sobre a finalidade do `111`. |
| **F4.4** — Acessibilidade do atendimento | (a) Corrigida | **Endereçada** | Incorporou a barreira do menu exclusivamente sonoro, mapeou o `0800 726 2492` e o canal em Libras e abriu a lacuna específica `L08`. |
| **F5.1** — Achado histórico do TCU como falha atual | (a) Corrigida | **Endereçada** | Retirou o achado do TCU (2018–2022) da coluna de falhas correntes da jornada, contextualizou-o na Seção 5 e atualizou o monitoramento com o Acórdão nº 1.769/2026-Plenário. |
| **F5.2** — Fonte de requerimento na autenticação | (a) Corrigida | **Endereçada** | Substituiu a referência indevida à carta de serviço do MTE (`[S5]`) na Etapa 2 por fontes próprias da Caixa sobre acesso e credenciais (`[S9]`, `[S21]`, `[S22]`). |

---

## Parte B — Novas Falhas Introduzidas na `v2`

### 1. Colapso estrutural das camadas do *Service Blueprint* na Seção 3 (Regressão metodológica)
* **Trecho citado:** Seção 3, Etapas 0 a 5 — rubricas *"Ação e evidências percebidas"*, *"Frontstage, bastidores e suporte"* (Etapa 0), *"Bastidores, suporte e risco"* (Etapa 1), *"Ação, evidências e frontstage"* (Etapas 2, 3 e 4) e *"Bastidores e processos de suporte"* (Etapa 4).
* **Justificativa:** Na `v1`, cada etapa separava explicitamente as nove dimensões necessárias para desenhar as raias (*swimlanes*) do *Service Blueprint AS-IS* (Ações, Evidências Percebidas, Frontstage, Backstage, Processos de Suporte, Atores/Repasses, Pontos de Falha, Fontes e Lacunas). Na `v2`, o autor fundiu ações do usuário, evidências físicas e *frontstage* em blocos únicos e misturou *backstage* com processos de suporte, além de suprimir subitens explícitos de **Atores e repasses (hand-offs)** nas Etapas 1, 2, 3 e 4. Isso apaga a **Linha de Visibilidade** e a **Linha de Interação Interna**, exigindo retrabalho manual para converter o texto em diagrama.

### 2. Erro factual/normativo grave e contradição interna na citação do "Decreto nº 13.135/2026"
* **Trechos citados:**
  > Seção 2: *"Decreto nº 13.135/2026, arts. 1º, 3º–10 e 12–19, 24–25 | O texto foi publicado em 13/10/2026 e prevê vigência 20 dias depois, em 02/11/2026, com revogação do Decreto nº 11.034/2022."*
  >
  > Referências (`[s13]`): *"https://www2.camara.leg.br/legin/fed/decret/2026/decreto-13135-9-outubro-2026-800053-publicacaooriginal-181591-pe.html"*
* **Justificativa:** Primeiro, há contradição interna direta entre o texto (*"publicado em 13/10/2026"*) e a própria URL citada (*`9-outubro-2026`*). Segundo, a numeração sequencial dos decretos federais brasileiros em 2026 não atinge a casa de `13.135` (os decretos federais vigentes encontram-se na faixa `12.xxx`, e a norma federal vigente do SAC é o **Decreto nº 11.034/2022**). Ao tentar responder à falha `F3.1`, a `v2` introduziu um ato normativo com fortes indícios de fabricação/alucinação de número, data e URL, apoiando nele regras específicas de espera (20s/300s), horário de SAC (8h às 20h) e retenção de gravações (90 dias).

### 3. Regressão na fonte primária da Resolução CODEFAT nº 957/2022 (`[S3]`)
* **Trechos citados:**
  > Referências (`[s3]` na `v2`): *"https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf"*
  >
  > Seção 5: *"O Portal FAT indica alterações à Resolução nº 957/2022, incluindo a Resolução nº 1.027/2025 no contexto do seguro-defeso e a nº 1.043/2026 sobre trabalhador resgatado. Os dispositivos citados para a modalidade formal são cotejados com o texto da resolução e o índice temático oficial. [S3] · [S23]"*
* **Justificativa:** A `v1` utilizava o arquivo consolidado de setembro de 2026 (`.../uploads/2026/09/Resolucao-no-957-de-21-de-setembro-de-2022-Revisao-do-SD.pdf`). A `v2` substituiu o link pelo **PDF original de setembro de 2022** (`.../uploads/2022/09/...`), que não incorpora alterações posteriores, mas redigiu o texto como se estivesse cotejando a versão atualizada.

### 4. Regressão na matriz de atores da Seção 1 e desalinhamento não declarado com o Mapa de Atores (Parte C)
* **Trecho citado:** Seção 1, tabela de atores (`Ator | Papel | Entrada e repasse | Fonte e alcance`).
* **Justificativa:** O Mapa de Atores da Parte C (`C_mapa_atores.md`) e a `v1` estruturavam os atores por **Categoria funcional**, **Entrada na jornada** e **Saída da jornada**. A `v2` eliminou a coluna `Categoria` e fundiu `Entrada` e `Saída` em uma única coluna genérica (`Entrada e repasse`), omitindo o marco de saída de atores críticos como `Caixa, como operadora do 0800` e `Atendentes do CAIXA Cidadão`. Além disso, incluiu dois atores ausentes no mapa da Parte C (`Empregador` e `SAC e atendimento acessível da Caixa`) sem registrar formalmente na Seção 1 a justificativa de alteração do escopo de baseline.

### 5. Contradição interna sobre a capacidade de consulta no SAC e canais acessíveis
* **Trechos citados:**
  > Seção 1 (linha `SAC e atendimento acessível da Caixa`): *"Permanecem em aberto o aproveitamento da mesma demanda e a capacidade de consultar a parcela por essas rotas. [S2] · [S10]"*
  >
  > Seção 3 (quadro final): *"SAC Caixa 0800 726 0101... Tratar reclamações e consultar parcela são funções distintas."*
* **Justificativa:** A Seção 1 coloca como hipótese em aberto se o SAC (`0101`) permite consultar parcelas, enquanto a própria Seção 3 afirma, com base nas mesmas fontes (`[S2]` e `[S10]`), que o SAC destina-se a reclamações, cancelamentos e informações gerais, não à consulta operacional do benefício.

### 6. Confronto incompleto entre Senha Cidadão (`[S9]`) e unificação de credenciais Caixa (`[S22]`)
* **Trechos citados:**
  > Etapa 2: *"Documenta também a Senha Cidadão como credencial do Cartão do Cidadão para saque."* (`[S9]`)
  >
  > Referências (`[S22]`): *"Caixa, Acesso aos aplicativos Caixa | CPF, senha de acesso e distinção de credenciais entre aplicativos"*
* **Justificativa:** Embora cite `[S22]` na Etapa 2, o relatório não analisa a transição operacional promovida pela Caixa entre a *Senha Cidadão* (legada do Cartão do Cidadão/NIS) e a *Senha Caixa* (autenticação unificada por CPF nos aplicativos atuais), deixando mal caracterizado o conflito de credenciais que o trabalhador enfrenta entre o canal digital e o saque presencial.

### 7. Supressão da coluna `Impacto na modelagem` na Seção 4 e mistura de métricas em `L10`
* **Trecho citado:** Seção 4 (`ID | Etapa | Questão pendente | Evidência que permitiria resolver`) e item `L10` (*"Frequência de abandono, recontato, transferência repetida, bloqueio de credencial e informação incompleta"*).
* **Justificativa:** Ao remover a coluna `Impacto na modelagem` (presente na `v1`), a `v2` perdeu o critério de criticidade que distingue o que impede desenhar o fluxo *AS-IS* do que é apenas detalhe complementar. Ademais, `L10` mistura indicadores quantitativos de performance (taxas de abandono e recontato) com lacunas estruturais de processo.

### 8. Inflação artificial do fechamento na Seção 6
* **Trecho citado:** Seção 6, Fechamento: *"A revisão responde a 18 itens, com 15 correções incorporadas, uma defesa documental e dois itens cuja verificação operacional permanece pendente."*
* **Justificativa:** Dos 15 itens rotulados como `(a) Corrigida`, 12 terminam a própria célula declarando que o comportamento operacional do canal segue aberto (`F1.1`, `F2.1`, `F2.2`, `F3.1`, `F3.2`, `F3.4`, `F4.1`, `F4.2`, `F4.3`, `F4.4`, `F5.1`, `F5.2`). Rotular como "corrigida" a simples adição de contexto normativo quando o mecanismo da URA permanece desconhecido distorce o grau de maturidade do relatório.

---

## Parte C — Pontos que Permanecem em Aberto para o Service Blueprint AS-IS

Para que o relatório sustente um *Service Blueprint AS-IS* fiel à operação real — e não apenas um compêndio de regras normativas —, permanecem pendentes os seguintes pontos:

### 1. Frontstage e Interação na URA (`0800 726 0207`)
* **Árvore de navegação e comandos (`L01`):** Saudação inicial, sequência exata de opções/teclas DTMF (ou reconhecimento de voz) até o menu de Seguro-Desemprego, comportamento diante de erro de digitação/*timeout* e disponibilidade efetiva dessa opção em feriados e fora do horário comercial.
* **Fluxo de identificação e autenticação (`L02`):** Exigência efetiva de dados na chamada (CPF, NIS/PIS, data de nascimento ou senha), ordem de solicitação, número máximo de tentativas e rota de *fallback* em caso de falha cadastral.
* **Conteúdo vocalizado nas respostas (`L03`):** Frases exatas emitidas pela URA para cada status do benefício (em análise, emitida/agendada, creditada em conta, disponível para saque, crédito rejeitado, bloqueada/suspensa, devolvida ao FAT) e explicitação ou omissão de datas, valores e motivos de pendência.
* **Transbordo humano e geração de protocolo (`L04` e `L06`):** Existência real de transferência para atendente humano dentro da fila de Seguro-Desemprego do `0207`, horário específico dessa fila, emissão de protocolo e eventual encaminhamento verbal ativo para o `158` ou canais digitais.

### 2. Backstage e Arquitetura de Integração Técnica (`L05`)
* **Fonte de dados e latência da URA:** Identificação do sistema consultado pela URA (base local da Caixa alimentada pelos lotes semanais do MTE ou consulta em tempo real via API à Dataprev/MTE) e defasagem temporal entre eventos financeiros e a atualização da resposta telefônica.
* **Ciclo operacional da rejeição bancária (TED estornada):** SLA interno entre a rejeição da TED pelo banco destinatário, a tentativa de redirecionamento automático para conta Caixa/Poupança Social Digital (`CAIXA Tem`) e a disponibilização para saque presencial.
* **Marco inicial dos 67 dias em crédito frustrado:** Definição operacional de quando a Caixa inicia a contagem do prazo de devolução ao FAT (art. 21 da Resolução CODEFAT nº 957/2022) nos casos em que a parcela foi inicialmente enviada por crédito em conta e posteriormente estornada.
* **Escopo de tela do atendente humano (`L04`):** Quais informações o operador do CAIXA Cidadão visualiza (apenas dados financeiros do agente pagador ou também motivos de bloqueio/indeferimento originados no MTE) e se recebe contexto digitado na URA (*screen pop*).

### 3. Enquadramento Jurídico e Interfaces Pós-Chamada (`L07`, `L08`, `L09`)
* **Regime regulatório aplicável ao `0800 726 0207`:** Verificação correta (sem o erro do suposto "Decreto nº 13.135/2026") sobre a incidência do **Decreto nº 11.034/2022** (ou norma setorial específica) versus o regime administrativo da Lei nº 13.460/2017 sobre o canal de consulta de benefícios sociais.
* **Rota vigente de reemissão no MTE (`L07`):** Procedimento atual exigido do trabalhador formal para reemissão de parcela devolvida ao FAT após 67 dias (se ocorre de forma autônoma na Carteira de Trabalho Digital/Gov.br ou depende de solicitação formal/agendamento via `158`).
* **Equivalência funcional dos canais acessíveis (`L08`) e escopo do `111` (`L09`):** Comprovação de que o `0800 726 2492` e o atendimento em Libras permitem consultar a situação da parcela de Seguro-Desemprego com a mesma profundidade do `0207`, além da confirmação do papel atual do `111` no cadastro ou desbloqueio de credenciais de saque.