# Investigação operacional AS-IS — Seguro-Desemprego na URA do CAIXA Cidadão

**Exercício 3.1 · Relatório do assistente · Versão 1**  
**Canal:** 0800 726 0207. **Modalidade:** trabalhador formal. **Referência documental:** dezembro de 2026.

## Seção 1 — Síntese executiva e validação do mapa de atores (AS-IS)

O recorte começa quando um trabalhador formal, com requerimento já apresentado, liga para consultar a situação de uma parcela. Termina com o desligamento, com ou sem resolução. A concessão, o processamento dos pagamentos e os contatos posteriores aparecem como interfaces da jornada. A Caixa divulga o telefone como canal de consulta da situação da parcela e informa horários gerais para atendimento eletrônico e humano. A documentação pública é mais detalhada sobre concessão e pagamento do que sobre os passos dentro da ligação. Por isso, o relatório usa pesquisa documental e indica onde seria necessária observação da chamada ou confirmação pela equipe responsável. [S1][s1] · [S2][s2] · [S3][s3] · [S4][s4]

| Ator | Categoria e papel confirmado ou atualizado | Entrada | Saída e repasse | Fonte e escopo |
|---|---|---|---|---|
| Trabalhador formal | Usuário que apresenta o requerimento e acompanha a parcela | Número de requerimento fornecido pelo empregador e necessidade de conhecer a situação do pagamento | Solicitação ao MTE. Depois pode ligar para a Caixa ou consultar outro canal oficial | [S1][s1] e [S5][s5] documentam opções de consulta e requerimento |
| Caixa Econômica Federal | Operadora do CAIXA Cidadão e agente pagador | Ligação do trabalhador e lotes do órgão gestor. Recebe recursos do FAT para pagamento | Disponibiliza o canal, operacionaliza pagamento e informa documentos pagos e não pagos ao sistema usado pelo Ministério | [S1][s1] e [S2][s2] comprovam oferta do canal. [S3][s3], arts. 64–65, estabelece os repasses |
| Atendentes do CAIXA Cidadão | Atendimento humano geral da central. Participação em fila específica da consulta permanece em aberto | Chamada encaminhada a atendimento humano, quando disponível | Orientação ao trabalhador em atendimento geral. Escopo de consulta da parcela depende de confirmação | [S2][s2] informa horários da central. O documento tem escopo geral |
| MTE | Gestor do programa e referência para concessão e informações sobre o requerimento | Requerimento e informações de execução dos pagamentos | Processamento e envio dos lotes à Caixa. Orientação pelo 158 e pelos canais digitais | [S3][s3], art. 65, fundamenta lotes. [S5][s5] e [S6][s6] fundamentam canais |
| CODEFAT | Governança e regulamentação no âmbito de sua competência | Informações sobre gestão do FAT e execução do programa | Deliberações e normas que orientam o programa | [S4][s4], arts. 18–19, estabelece o conselho e suas competências |
| FAT | Fundo que financia o benefício | Entre seus ingressos neste fluxo estão restituições de valores não sacados | Suprimento financeiro para o agente pagador | [S3][s3], arts. 21, 64 e 65. [S4][s4], arts. 10 e 21 |
| Dataprev | Fornecedora de tecnologia na operacionalização de cruzamentos de elegibilidade examinados pelo TCU | Dados necessários às verificações do programa, no âmbito da contratação examinada | Cruzamentos utilizados no processo de elegibilidade. Integração direta com a URA permanece em aberto | [S7][s7], item 9.1.2, fundamenta o papel no contexto auditado |
| Instituições financeiras destinatárias | Infraestrutura externa para crédito em conta de titularidade do beneficiário | Ordem de crédito, quando a conta indicada for elegível à operação | Crédito ao beneficiário quando realizado. Tratamento técnico da rejeição permanece em aberto | [S3][s3], art. 20, e [S8][s8] documentam modalidades de pagamento |
| Agências, lotéricas, correspondentes Caixa Aqui, terminais e CAIXA Tem | Canais de recebimento, a depender da modalidade e do instrumento de acesso | Parcela disponível e meio de acesso aplicável ao canal | Crédito acessado na conta ou saque conforme as regras do canal | [S1][s1], [S8][s8] e [S9][s9] descrevem formas de recebimento. A vinculação de cada instrumento a cada ponto da rede deve ser confirmada para um caso concreto |

## Seção 2 — Quadro de normativos aplicáveis

| Normativo e dispositivo | Etapa ou processo | Ator responsável | Regra aplicável | Fonte e escopo |
|---|---|---|---|---|
| Lei nº 7.998/1990, arts. 2º, I, 3º e 4º | Concessão, antes da chamada | MTE na gestão do benefício | Define finalidade, condições de acesso e regras gerais de duração | [S4][s4], base legal do benefício |
| Lei nº 7.998/1990, arts. 10, 18–21 | Governança e financiamento | FAT, CODEFAT e Ministério | Institui o fundo, estabelece sua governança e disciplina o custeio | [S4][s4], atribuições institucionais |
| Resolução CODEFAT nº 957/2022, art. 12, I e parágrafo único | Calendário do trabalhador formal | MTE e Caixa no fluxo de disponibilização | Primeira parcela em 30 dias contados do requerimento. Intervalos subsequentes têm a emissão anterior como referência normativa | [S3][s3], calendário, com divergência editorial descrita na seção 5 |
| Resolução CODEFAT nº 957/2022, arts. 20–21 | Crédito em conta, alternativas de recebimento e reemissão | Trabalhador, Caixa e órgão gestor | Crédito em conta própria, com alternativas quando inviável. Após 67 dias da disponibilização para saque, cabe devolução ao FAT, ressalvada a hipótese excepcional. O prazo de reemissão é contado da emissão de cada parcela | [S3][s3], regras de pagamento e reemissão |
| Resolução CODEFAT nº 957/2022, arts. 22–23 e 27–31 | Suspensão, cancelamento e recurso | Órgão gestor e beneficiário | Estabelece hipóteses de suspensão e cancelamento e disciplina o recurso nos casos previstos | [S3][s3], base para distinguir queda de elegibilidade de dificuldade de recebimento |
| Resolução CODEFAT nº 957/2022, arts. 64–65 | Suprimento, lotes e retorno | FAT, MTE e Caixa | Define agente pagador, envio de lotes pelo Ministério e retorno dos resultados ao sistema informatizado | [S3][s3], fluxo institucional. Os dispositivos têm escopo distinto da arquitetura da URA |

O texto consolidado consultado identifica mudanças na regulamentação do pescador artesanal pela Resolução nº 1.027/2025 e na do trabalhador resgatado pela Resolução nº 1.043/2026. A análise permanece na modalidade trabalhador formal e nos dispositivos relacionados ao recorte. [S3][s3]

## Seção 3 — Reconstrução da jornada por etapas (matriz para Service Blueprint AS-IS)

As etapas 0 e pós-desligamento são interfaces. As etapas de autenticação e de atendimento humano são pontos de investigação, com as condições de ocorrência ainda em aberto. Uma lacuna documental não equivale a ausência da etapa no serviço.

### Etapa 0 — Contexto pré-chamada: requerimento, decisão e lote

1. **Ações do trabalhador:** já apresentou o requerimento e procura saber se a parcela foi liberada, creditada ou disponibilizada para saque. O recorte admite consultas quando a parcela ainda não tem emissão identificada.
2. **Evidências percebidas:** número do requerimento e informações de acompanhamento nos canais do MTE, quando consultados.
3. **Frontstage:** portal e Carteira de Trabalho Digital como interfaces anteriores ou paralelas à chamada.
4. **Backstage:** processamento da elegibilidade e emissão de documentos para pagamento em lotes.
5. **Processos de suporte:** cruzamentos cadastrais do programa, sistema informatizado, suprimento do FAT e rotinas do agente pagador.
6. **Atores e repasses:** empregador fornece o número do requerimento ao trabalhador. O trabalhador requer ao MTE. O MTE entrega lotes ao agente pagador, e o FAT supre recursos.
7. **Pontos de falha:** **falha documentada no programa, a montante da URA:** o TCU apontou fragilidades nos controles de elegibilidade e na governança da contratação com a Dataprev. **Risco plausível para a chamada:** diante de uma pendência de concessão, o trabalhador procura esclarecimento no canal de pagamento e precisa abrir outro contato. O achado histórico não comprova esse efeito para uma chamada específica.
8. **Fontes e escopo:** [S3][s3], arts. 64–65, para os lotes. [S5][s5], para requerimento e acompanhamento. [S7][s7] e [S10][s10], para o achado de controle.
9. **Lacunas:** L05, vínculo entre eventos do sistema do programa e informação apresentada na URA.

### Etapa 1 — Acesso e triagem no 0800

1. **Ações do trabalhador:** disca 0800 726 0207 e procura a opção pertinente durante a interação.
2. **Evidências percebidas:** número publicado. Saudação, ordem das opções, tempos de espera e gravações específicas seguem sem confirmação documental.
3. **Frontstage:** atendimento eletrônico anunciado pela Caixa 24 horas por dia. Para atendimento humano geral, a Caixa divulga segunda a sexta, das 8h às 21h, e sábado, das 10h às 16h.
4. **Backstage:** árvore, regras de roteamento e comportamento diante de entrada inválida permanecem em aberto.
5. **Processos de suporte:** infraestrutura telefônica e sistema de atendimento eletrônico, descritos apenas no nível funcional.
6. **Atores e repasses:** trabalhador inicia a ligação à central Caixa. O caminho entre a entrada da central e a função Seguro-Desemprego precisa de confirmação.
7. **Pontos de falha:** **risco plausível:** dificuldade de localizar a opção ou repetir passos de menu pode gerar desistência. Não foi localizada evidência de incidência no recorte.
8. **Fontes e escopo:** [S1][s1] associa o 0800 à consulta. [S2][s2] informa os horários gerais da central.
9. **Lacunas:** L01, árvore e restrições de acesso. L03, disponibilidade da função específica.

### Etapa 2 — Identificação ou autenticação, se exigida

1. **Ações do trabalhador:** eventual fornecimento dos dados solicitados pelo canal. A ação concreta, a ordem e os campos exigidos seguem em aberto.
2. **Evidências percebidas:** instruções de voz e mensagens de erro que seriam observáveis em campo. O texto dessas mensagens não foi recuperado.
3. **Frontstage:** possível solicitação de entrada durante a ligação. O mecanismo de entrada e a exigência de autenticação no recorte não foram confirmados.
4. **Backstage:** possíveis validações cadastrais devem ser mapeadas apenas após identificação do fluxo real.
5. **Processos de suporte:** sistema de identidade ou cadastro permanece por determinar.
6. **Atores e repasses:** eventual envio de dados pelo trabalhador à central Caixa. Destino técnico e persistência desconhecidos.
7. **Pontos de falha:** **risco plausível:** se houver validação obrigatória e ela falhar, a consulta pode ficar indisponível. Não há evidência pública de campos, número de tentativas ou rota alternativa.
8. **Fontes e escopo:** [S1][s1] e [S2][s2] atestam a oferta do canal. [S5][s5] descreve o requerimento no MTE, com escopo distinto de uma autenticação por telefone da Caixa.
9. **Lacunas:** L02, mecanismo, dados, validações e recuperação após erro.

### Etapa 3 — Consulta da parcela e obtenção de resposta

1. **Ações do trabalhador:** busca saber a situação da parcela e, se obtiver uma informação, avalia se ela resolve a dúvida sobre liberação, crédito ou saque.
2. **Evidências percebidas:** a consulta é divulgada. Conteúdo das mensagens, campos retornados e indicação de data ou motivo seguem sem comprovação.
3. **Frontstage:** o 0800 é divulgado como meio de acompanhamento. A distribuição dessa função entre URA e atendimento humano e as respostas automatizadas permanecem em aberto.
4. **Backstage:** o fluxo institucional distingue emissão, registro de pagamento e devolução. A forma como o canal lê e traduz esses eventos permanece em aberto.
5. **Processos de suporte:** lotes, registros do agente pagador e sistema informatizado de retorno. A base específica da consulta e a frequência de atualização são desconhecidas.
6. **Atores e repasses:** MTE envia lotes à Caixa. A Caixa retorna a situação dos documentos para acompanhamento do Ministério. O percurso do dado entre esses sistemas e o atendimento telefônico não está confirmado.
7. **Pontos de falha:** **risco plausível:** uma resposta sem distinção entre emissão, pagamento e disponibilidade para saque pode levar a deslocamento desnecessário. Um crédito rejeitado é uma hipótese de processamento e não comprova devolução ao FAT nem uma mensagem de URA com esse nome.
8. **Fontes e escopo:** [S1][s1], consulta por telefone. [S3][s3], arts. 20–21 e 65, regras de pagamento, devolução e lote. [S8][s8], alternativas de recebimento.
9. **Lacunas:** L03, mensagens de resposta e erro. L05, base, interface, atualização e correspondência entre estados internos e mensagens.

### Etapa 4 — Possível transbordo para atendimento humano

1. **Ações do trabalhador:** se a resolução automatizada for insuficiente, pode procurar atendimento humano. O percurso específico dessa fila permanece em aberto.
2. **Evidências percebidas:** horário geral divulgado. Espera, anúncio de transferência e eventual protocolo da fila de Seguro-Desemprego carecem de confirmação.
3. **Frontstage:** canal geral com atendimento humano. A participação do atendente nesta consulta é condicional.
4. **Backstage:** regras de fila, dados visíveis ao atendente e atribuições de encaminhamento permanecem em aberto.
5. **Processos de suporte:** tecnologia de distribuição de chamadas e ferramentas do operador ainda por identificar.
6. **Atores e repasses:** possível passagem da URA a um atendente Caixa. Não foi localizada evidência do repasse de dados de autenticação ou de consulta junto à chamada.
7. **Pontos de falha:** **risco plausível:** retorno ao início da ligação ou repetição de dados se houver transbordo sem repasse de contexto. A pesquisa não identificou registro de incidência nesse serviço.
8. **Fontes e escopo:** [S2][s2], disponibilidade do atendimento humano em nível de central.
9. **Lacunas:** L04, acesso à fila, horários específicos, repasse de dados e atribuições do atendente.

### Etapa 5 — Encerramento e possíveis contatos pós-chamada

1. **Ações do trabalhador:** encerra a ligação. Conforme o resultado, pode consultar os canais do MTE sobre requerimento ou concessão, consultar os canais Caixa sobre pagamento ou usar os meios de recebimento. Se a dúvida persistir, pode repetir a consulta em outro canal.
2. **Evidências percebidas:** divulgação pública dos canais e das regras de pagamento. O anúncio de encerramento e a emissão de protocolo permanecem sem confirmação.
3. **Frontstage:** término da interação telefônica. Em novo contato, aparecem 158, Carteira de Trabalho Digital, Gov.br, agendamento presencial e canais Caixa, conforme o assunto.
4. **Backstage:** fora da chamada, o pagamento ou a devolução segue o fluxo institucional. Para parcela devolvida, a reemissão depende da hipótese prevista no art. 21, § 2º.
5. **Processos de suporte:** rede pagadora, registros financeiros, atendimento do MTE e mecanismos de reemissão.
6. **Atores e repasses:** o trabalhador inicia novo contato com Caixa ou MTE. Uma transferência telefônica direta para o 158 não está comprovada. O 158 é canal de orientação e agendamento, com escopo de execução da reemissão ainda por confirmar.
7. **Pontos de falha:** **risco plausível:** sair sem identificação do responsável pela próxima ação pode causar recontatos. Em parcela disponível para saque, uma orientação insuficiente pode contribuir para perda da janela inicial de recebimento e necessidade de pedir reemissão.
8. **Fontes e escopo:** [S1][s1] indica canais do MTE para concessão e valor. [S3][s3], art. 21, fundamenta devolução e reemissão. [S6][s6] e [S11][s11] documentam contato e agendamento. [S8][s8] e [S9][s9] documentam meios de recebimento.
9. **Lacunas:** L06, script, protocolo, orientação ou transferência efetiva. L07, canal e procedimento vigentes para formalizar a reemissão no caso concreto.

## Seção 4 — Registro consolidado de lacunas da operação interna

| ID | Etapa | O que não está documentado nas fontes consultadas | Impacto na modelagem | Evidência necessária |
|---|---|---|---|---|
| L01 | 1 | Árvore de teclas, saudações, restrições por origem da chamada e recuperação após navegação incorreta | Impede mapear bifurcações e acesso efetivo | Árvore vigente de URA e observação controlada da central Caixa |
| L02 | 2 | Ocorrência e método da autenticação, dados pedidos e respostas em caso de falha | Impede especificar ações do usuário e validações internas | Fluxo da URA ou validação com operação e equipe de identidade Caixa |
| L03 | 1 e 3 | Disponibilidade específica da consulta, respostas e correspondência com os estados da parcela | Impede modelar desfechos automatizados como fluxos confirmados | Scripts versionados e matriz de mensagens da função |
| L04 | 4 | Acesso ao atendimento humano, regra de fila, tela do operador e contexto repassado | Impede tratar o atendimento por pessoa como caminho certo | Procedimento operacional e regras de roteamento da central |
| L05 | 0 e 3 | Base consultada, interface técnica, frequência de atualização e tratamento de divergências | Impede atribuir atraso ou inconsistência a um sistema específico | Documentação de interfaces e dicionário de dados da Caixa e do MTE, com participação da Dataprev se aplicável |
| L06 | 5 | Mensagens finais, protocolo, motivo do desligamento e transferência ativa para outros canais | Impede afirmar como a dúvida é encerrada ou encaminhada | Scripts, regras de encerramento e amostras anonimizadas de atendimento |
| L07 | 5 | Procedimento vigente de reemissão e disponibilidade por canal para o trabalhador formal | Impede afirmar onde e como formalizar o pedido | Carta de serviço específica ou procedimento vigente confirmado pelo MTE |

## Seção 5 — Inventário de fontes, atualidade e divergências

| ID | Tipo e fonte | O que sustenta e limite de verificação |
|---|---|---|
| S1 | Oficial primária · Caixa, [FAQ do Seguro-Desemprego][s1] | Número para consulta, meios de acompanhamento, devolução e divisão de dúvidas entre os órgãos. A redação sobre periodicidade requer confronto com a norma |
| S2 | Oficial primária · Caixa, [Telefones da Caixa][s2] | Horários e escopo geral do CAIXA Cidadão. Disponibilidade específica por opção permanece em aberto |
| S3 | Oficial primária · Portal FAT, [Resolução CODEFAT nº 957/2022, texto consolidado][s3] | Normas de calendário, pagamento, reemissão e lotes. Identifica modificações posteriores no próprio texto |
| S4 | Oficial primária · Planalto, [Lei nº 7.998/1990][s4] | Base legal, finalidade, elegibilidade, FAT e CODEFAT |
| S5 | Oficial primária · MTE, [Seguro-Desemprego Formal][s5] | Público, requerimento e canais do órgão gestor |
| S6 | Oficial primária · MTE, [Central Alô Trabalho 158, página atualizada em outubro de 2026][s6] | Orientação e horário da central do MTE, distinto do CAIXA Cidadão |
| S7 | Oficial de controle · TCU, [Acórdão nº 135/2024–Plenário][s7] | Achados e determinações sobre o programa no contexto auditado, sem observação específica da ligação |
| S8 | Oficial primária · Caixa, [Página do benefício][s8] | Orientações de pagamento e acompanhamento da parcela |
| S9 | Oficial primária · Gov.br, [FAQ do Seguro-Desemprego][s9] | Perguntas sobre requerimento, recebimento e revisão pelo cidadão |
| S10 | Oficial de controle · TCU, [Relatório da auditoria, TC 006.464/2022-0][s10] | Evidência histórica sobre elegibilidade e governança contratual |
| S11 | Oficial primária · Gov.br, [Agendamento de atendimento presencial no MTE][s11] | Agendamento, inclusive via 158. A disponibilidade por unidade pode variar |
| S12 | Oficial primária · MTE, [Página anterior da Central Alô Trabalho 158][s12] | Horário divulgado em 2020, divergente da página mais recente |

**Calendário das parcelas.** O FAQ da Caixa toma o saque anterior como uma das referências na descrição do intervalo. Para parcelas posteriores, o art. 12, parágrafo único, da resolução consolidada toma a emissão anterior como referência. A matriz usa o dispositivo normativo e registra a divergência, que pode afetar a interpretação do trabalhador sobre a data esperada. [S1][s1] · [S3][s3]

**Horário divulgado para o 158.** A página publicada em 2020 indica 7h às 19h. A página atualizada em outubro de 2026 indica atendimento de segunda a sábado, das 7h às 22h. São duas publicações do MTE sobre o mesmo canal. A página mais recente é a referência documental para o 158, cuja operação é independente do horário do CAIXA Cidadão. [S6][s6] · [S12][s12]

**Alcance da evidência de controle.** O acórdão e o relatório do TCU sustentam falhas históricas no programa, no recorte auditado de janeiro de 2018 a junho de 2022. A persistência das falhas após as determinações não foi verificada nesta versão. Tampouco foi encontrada documentação pública suficiente para afirmar a frequência de quedas, loops de menu ou falhas de autenticação na URA. [S7][s7] · [S10][s10]

[s1]: https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/Paginas/default.aspx
[s2]: https://www.caixa.gov.br/atendimento/telefones-app/Paginas/default.aspx
[s3]: https://portalfat.trabalho.gov.br/wp-content/uploads/2026/09/Resolucao-no-957-de-21-de-setembro-de-2022-Revisao-do-SD.pdf
[s4]: https://www.planalto.gov.br/ccivil_03/leis/l7998.htm
[s5]: https://www.gov.br/trabalho-e-emprego/pt-br/servicos/trabalhador/seguro-desemprego/seguro-desemprego-formal
[s6]: https://www.gov.br/trabalho-e-emprego/pt-br/noticias-e-conteudo/2023/marco/central-alo-trabalho-158
[s7]: https://pesquisa.apps.tcu.gov.br/doc/acordao-completo/135/2024/Plen%C3%A1rio
[s8]: https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/Paginas/default.aspx
[s9]: https://www.gov.br/pt-br/temas/perguntas-frequentes-seguro-desemprego
[s10]: https://portal.tcu.gov.br/data/files/57/D4/72/8E/1E56D810943E72C8E18818A8/006.464-2022-0-MBC%20-%20auditoria_seguro-desemprego.pdf
[s11]: https://www.gov.br/pt-br/servicos/agendar-atendimento-presencial-no-ministerio-do-trabalho-e-emprego
[s12]: https://www.gov.br/trabalho-e-emprego/pt-br/assuntos/inspecao-do-trabalho/acesso-a-informacao/central-alo-trabalho-158
