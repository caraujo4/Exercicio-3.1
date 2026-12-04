# Investigação operacional AS-IS — Seguro-Desemprego na URA do CAIXA Cidadão

**Exercício 3.1 · Etapa B5 · Relatório final do assistente · Versão 3**  
**Recorte:** trabalhador formal que já solicitou o benefício e liga para o 0800 726 0207 para consultar uma parcela.  
**Referência documental:** 4 de dezembro de 2026.

## Seção 1 — Síntese executiva e matriz de atores

A chamada começa na discagem e termina no desligamento, mesmo quando a dúvida persiste. Requerimento, concessão, lote, pagamento, saque, reemissão e novos contatos são interfaces da jornada. A Caixa divulga o 0800 726 0207 como canal de acompanhamento de parcelas e informa os horários gerais de atendimento eletrônico e humano. A pesquisa documental permite descrever a finalidade do canal e o fluxo institucional do benefício. A sequência exata da URA, a autenticação, as mensagens e a participação de atendentes nessa consulta ainda exigem verificação operacional. [S1][s1] · [S2][s2] · [S3][s3] **(Auditoria v2, B1 e C1.)**

A distinção que orienta o diagnóstico é entre **parcela emitida**, **crédito efetivado** e **valor disponível para saque**. Uma parcela emitida pelo MTE entra no fluxo de pagamento. A Caixa pode efetivar o crédito ou seguir uma rota alternativa quando o crédito na conta indicada não é viável. O trabalhador procura saber qual desses eventos ocorreu e qual é a próxima ação. As fontes confirmam esses eventos no processo financeiro, com alcance ainda desconhecido na resposta telefônica. [S1][s1] · [S3][s3] · [S5][s5] · [S6][s6] **(F2.1, F2.2 e C2.)**

A matriz reintroduz a categoria funcional, a entrada e a saída. Em relação ao mapa de atores de referência descrito na auditoria, há dois acréscimos explicitados. O **empregador** é uma interface anterior à ligação, pois gera e fornece o identificador do requerimento. O **SAC e os canais acessíveis** são interfaces de atendimento distintas que o trabalhador pode buscar por iniciativa própria. A inclusão explica dependências e alternativas de atendimento. Uma transferência ativa a partir da URA continua sem confirmação. [S2][s2] · [S5][s5] · [S7][s7] · [S24][s24] · [S25][s25] **(B4 e B5.)**

| Ator ou interface | Categoria funcional | Entrada na jornada | Saída e repasse | Base e limite |
|---|---|---|---|---|
| Trabalhador formal | Usuário direto | Já solicitou o benefício e disca para consultar uma parcela | Desliga com resposta, com orientação parcial ou sem resolução. Pode iniciar contato posterior | [S1][s1] · [S5][s5] |
| Empregador | Origem do requerimento, antes da chamada | Dispensa e transmissão eletrônica pelo Empregador Web | Fornece ao trabalhador o identificador do requerimento. A documentação consultada admite o fluxo digital e não exige inferir entrega em papel | [S5][s5] · [S7][s7] · [S24][s24] |
| MTE | Gestor do programa | Recebe requerimento e, na execução, informações do agente pagador | Processa a concessão, emite lotes para a Caixa, acompanha a execução e oferece canais próprios ao trabalhador | [S3][s3], arts. 64–67 · [S5][s5] · [S18][s18] |
| CODEFAT | Governança e regulamentação | Estabelece regras aplicáveis ao programa | Deliberações orientam MTE, agente pagador e gestão do FAT, sem ingresso na chamada como atendente | [S4][s4], arts. 18–19 · [S3][s3] |
| FAT | Suporte financeiro | Suprimento para execução do benefício | Repassa recursos ao agente pagador e recebe os valores que devam ser devolvidos | [S3][s3], arts. 21, 64–65 |
| Caixa — agente pagador | Execução e controle financeiro | Recebe lotes e recursos | Disponibiliza o pagamento, registra o resultado e informa ao sistema do MTE os documentos pagos e não pagos | [S3][s3], arts. 20–21 e 64–67 · [S6][s6] |
| Caixa — operadora da central | Atendimento telefônico | Recebe a ligação no 0207 | A interação termina no desligamento. Permanecem em aberto a informação entregue em cada estado e a rota de saída | [S1][s1] · [S2][s2] |
| Atendentes do CAIXA Cidadão | Atendimento humano geral da central | Participação no caso estudado depende de acesso à fila de consulta | Eventual orientação precede o desligamento ou outro encaminhamento. Fila, atribuições e saída efetiva dependem de confirmação | [S2][s2] · L04 |
| Dataprev | Suporte tecnológico do programa | Atua no contexto de contratação e cruzamentos examinados pelo TCU | Participa dos controles do programa no âmbito documentado. Vínculo técnico com a consulta telefônica permanece em aberto | [S15][s15] · [S16][s16] |
| Banco destinatário | Execução do crédito em outra instituição | Recebe ordem para conta indicada pelo beneficiário | Crédito, se efetivado. Códigos, prazos e tratamento técnico de rejeição permanecem em aberto | [S3][s3], art. 20 · [S5][s5] · [S6][s6] |
| Rede de pagamento e CAIXA Tem | Recebimento fora da chamada | Parcela e modalidade disponíveis | Crédito movimentado ou saque em agência, terminal, lotérica ou correspondente conforme os requisitos do meio utilizado | [S5][s5] · [S6][s6] · [S8][s8] · [S9][s9] |
| SAC Caixa | Outra interface de atendimento | Trabalhador inicia contato no 0800 726 0101, por exemplo para reclamar | Tratamento conforme a finalidade divulgada do SAC. Reaproveitamento de protocolo do 0207 segue em aberto | [S2][s2] · [S10][s10] |
| Atendimento acessível Caixa | Outra interface de atendimento | Trabalhador aciona o 0800 726 2492 ou a rota em Libras, conforme a necessidade | A instituição divulga os recursos de acessibilidade. Equivalência funcional para consulta de parcela permanece em aberto | [S10][s10] · [S25][s25] · L08 |

## Seção 2 — Quadro de normativos aplicáveis

| Norma e dispositivo | Regra ou critério | Alcance no blueprint |
|---|---|---|
| Lei nº 7.998/1990, arts. 2º–4º, 10 e 18–21 | Finalidade do programa, concessão, duração, fundo, conselho e custeio | Base institucional que antecede a ligação e sustenta a divisão de atribuições. [S4][s4] |
| Resolução CODEFAT nº 957/2022, art. 12, I e parágrafo único | No caso do trabalhador formal, a primeira parcela tem como referência 30 dias a partir do requerimento. A emissão anterior é a referência normativa das parcelas seguintes, conforme o dispositivo | Calendário normativo. O FAQ da Caixa emprega formulação diferente, registrada na seção 5. [S3][s3] · [S1][s1] |
| Resolução CODEFAT nº 957/2022, art. 20, §§ 1º–5º | Crédito em conta de titularidade do beneficiário, sem ônus para o trabalhador. Se os dados faltarem, estiverem errados ou o depósito for inviável, a norma prevê conta digital ou outra conta própria localizada e, na impossibilidade, outros meios. A comprovação do pagamento é arquivada pelo agente pagador por cinco anos. O § 5º prevê contestação administrativa do recebimento | Pagamento, contingência e controle. A guarda do registro financeiro tem objeto diferente da guarda de gravação telefônica. [S3][s3] |
| Resolução CODEFAT nº 957/2022, art. 21, caput e §§ 1º–2º | A parcela fica disponível por 67 dias contados da disponibilização para saque e, vencido o prazo, é devolvida ao FAT. Em processamento excepcional, pode haver retenção justificada pelo Ministério. A parcela devolvida pode ser reemitida por solicitação do beneficiário ou decisão judicial, no prazo de até dois anos da emissão de cada parcela | Dois marcos distintos, um para disponibilidade e outro para reemissão. O texto consultado usa disponibilização para saque como marco dos 67 dias. [S3][s3] |
| Resolução CODEFAT nº 957/2022, arts. 22–23 e 27–31 | Suspensão, cancelamento e recurso têm hipóteses próprias | Orienta o encaminhamento de questões de elegibilidade ao MTE. Recurso relativo à concessão, contestação de recebimento e reemissão são providências distintas. [S3][s3] · [S5][s5] |
| Resolução CODEFAT nº 957/2022, arts. 64–65 | Suprimento financeiro, extratos mensais e fluxo dos Documentos de Seguro-Desemprego (DSDs). O MTE produz lotes semanais. Os DSDs pagos e não pagos são informados pelo agente pagador ao sistema informatizado, com apuração e restituição do saldo nos termos do art. 65 | Define o retorno institucional Caixa–MTE, com finalidade de gestão e ateste. A interface do sistema com o atendimento telefônico continua em aberto. [S3][s3] |
| Resolução CODEFAT nº 957/2022, arts. 66–67 | O art. 66 prevê remuneração contratual dos serviços bancários e apuração tarifária por quantidade de DSDs pagos no mês. O art. 67 prevê Relatório Final de Execução em até 90 dias após o encerramento do exercício | Controles do agente pagador no suporte e na prestação de contas. A ausência de ônus para o trabalhador decorre do art. 20. [S3][s3] |
| Lei nº 14.075/2020, arts. 1º–2º | Disciplina a Poupança Social Digital e permite o uso para pagamento de benefícios nas condições legais | Fundamenta a modalidade de conta digital divulgada pela Caixa. [S17][s17] · [S8][s8] |
| Lei nº 13.460/2017, arts. 1º, 5º–7º | Direitos do usuário de serviço público, incluindo acessibilidade, informação, linguagem compreensível e Carta de Serviços | Base para avaliar divulgação de horários, clareza de instruções e acesso efetivo. A própria lei reconhece a incidência do CDC quando caracterizada relação de consumo. [S11][s11] |
| Decreto nº 9.094/2017, arts. 1º–2º e 11 | Orienta simplificação, aproveitamento de informações disponíveis nas bases oficiais e publicidade da Carta de Serviços no Executivo federal | Referência para avaliar exigências repetidas e a clareza do encaminhamento entre canais, dentro do âmbito do decreto. [S12][s12] |
| Decreto nº 13.135/2026, arts. 1º, 3º, 14–19 e 24–25 | Marco do SAC nas relações de consumo abrangidas, com regras sobre atendimento, protocolo e registro | Distingue-se a existência do decreto do enquadramento da consulta ao benefício pelo 0207. [S13][s13] |
| LGPD, Lei nº 13.709/2018, arts. 6º e 46, e LC nº 105/2001, art. 1º | Finalidade, necessidade, segurança e prevenção no tratamento de dados. Dever de sigilo das instituições financeiras sobre operações e serviços nos limites legais | Explicam a necessidade de controles proporcionais para proteger dados pessoais ou bancários. Campo solicitado, fator de autenticação, base jurídica específica e arquitetura da central precisam de evidência própria. [S14][s14] · [S20][s20] |

**Aplicação ao canal estudado (F2.3, F3.1, B2 e C3).** O Decreto nº 13.135 é datado de **9 de outubro de 2026**, foi publicado no DOU de **13 de outubro de 2026** e passou a vigorar em **2 de novembro de 2026**. A URL da Câmara registra a data do ato. O DOU registra a publicação. Os arts. 24 e 25 revogam o Decreto nº 11.034/2022 e fixam o intervalo para entrada em vigor. Para os SACs abrangidos, os arts. 14–16 tratam da janela ordinária de atendimento humano, retorno em caso de interrupção nas condições previstas, espera e transferência. O art. 15 estabelece 20 segundos para pelo menos 80% das demandas atendidas e 300 segundos para as demais quando se seleciona falar com atendente, ressalvada regra setorial específica. O art. 18 trata de protocolo e histórico e o art. 19 estabelece guarda mínima de 90 dias das gravações e mensagens abrangidas. A consulta do benefício pelo 0207 tem finalidade própria divulgada e a Lei nº 13.460/2017 oferece a referência de direitos do usuário. A incidência de cada obrigação consumerista sobre essa consulta exige confirmação do enquadramento e da regulamentação aplicável. Sem isso, a matriz não usa esses parâmetros como horários, métricas ou práticas comprovadas do 0207. [S11][s11] · [S13][s13] · [S26][s26] · [S27][s27]

## Seção 3 — Jornada e bastidores para o Service Blueprint AS-IS

A **linha de interação** fica entre a ação do trabalhador e a resposta do canal. A **linha de visibilidade** fica entre a resposta perceptível (frontstage) e o trabalho invisível (backstage). A **linha de interação interna** separa esse trabalho dos processos de suporte. As etapas de identificação e atendimento humano são condicionais. A tabela de lacunas identifica o que ainda impede ligar essas etapas como trajetos confirmados. **(B1 e F3.3.)**

### Etapa 0 — Interface anterior: requerer, aguardar e identificar a necessidade de consulta

| Dimensão | Descrição |
|---|---|
| Ação do trabalhador | Apresenta o pedido, acompanha a liberação pelos canais do MTE quando os utiliza e identifica a dúvida que motiva a ligação |
| Evidências percebidas | Documento ou identificador do requerimento, TRCT quando pertinente ao caso e tela do portal ou da Carteira de Trabalho Digital com as informações que aquele canal oferece |
| Frontstage | Portal e Carteira de Trabalho Digital para solicitar e acompanhar o benefício. Esta interação ocorre fora do 0207 |
| Backstage | Empregador gera o requerimento no Empregador Web. MTE processa elegibilidade e encaminha os Documentos de Seguro-Desemprego (DSDs) em lotes ao agente pagador |
| Processos de suporte | Sistemas do programa, verificações cadastrais e suprimento do FAT. A auditoria do TCU sobre o serviço digital tratou a integração com o eSocial como objeto de determinação |
| Atores e repasses | Empregador fornece o identificador ao trabalhador. Trabalhador solicita ao MTE. MTE repassa lotes à Caixa. FAT supre o pagamento |
| Pontos de falha | **Risco plausível:** uma pendência de concessão leva o trabalhador ao canal pagador e pode exigir novo contato. O achado do TCU sobre a dependência do número é do serviço digital, anterior à consulta telefônica |
| Fontes e alcance | [S3][s3], arts. 64–65, lotes e repasses. [S5][s5] e [S7][s7], requerimento. [S24][s24], geração e uso do número no serviço digital examinado |
| Lacunas | L09a — implementação posterior de recuperação autônoma ou integração que dispense a obtenção do número junto ao empregador. A Carta de Serviços ainda lista o documento fornecido pelo empregador |

### Etapa 1 — Discar e localizar a consulta

| Dimensão | Descrição |
|---|---|
| Ação do trabalhador | Disca 0800 726 0207 e procura o caminho para a consulta do Seguro-Desemprego |
| Evidências percebidas | Aparelho e número divulgado. Mensagem de abertura, teclas ou voz e avisos de erro precisam ser observados |
| Frontstage | Atendimento eletrônico geral anunciado 24h por dia, sete dias por semana. Atendimento humano geral anunciado de segunda a sexta, das 8h às 21h, e sábado, das 10h às 16h. A ressalva expressa sobre feriados está na seção da Agência Digital |
| Backstage | A central recebe a chamada. Critérios de triagem, roteamento e reação a erro ou tempo esgotado permanecem em aberto |
| Processos de suporte | Telefonia e atendimento eletrônico em nível funcional. Escala da fila e configuração técnica são desconhecidas |
| Atores e repasses | Trabalhador inicia contato com a central da Caixa. O caminho interno até a função de consulta está em L01 |
| Pontos de falha | **Risco plausível:** menu difícil de localizar ou dependente de áudio pode criar barreiras ou levar a desistência. A frequência e a existência de sinalização de alternativa dentro do 0207 são desconhecidas |
| Fontes e alcance | [S1][s1] comprova a divulgação da consulta por telefone. [S2][s2] informa os horários gerais. [S25][s25] descreve o escopo publicado de Libras |
| Lacunas | L01 — árvores, teclas, voz, erros e disponibilidade da opção em feriados ou fora do horário comercial. L08 — acesso equivalente. L10 — incidência e desfechos |

### Etapa 2 — Identificar-se, se solicitado

| Dimensão | Descrição |
|---|---|
| Ação do trabalhador | Se a central solicitar identificação, responde à instrução. A necessidade de digitar ou falar um dado ainda precisa ser confirmada |
| Evidências percebidas | Solicitação, confirmação ou erro são evidências a observar. O comprovante de NIS emitido no aplicativo de benefícios e o Cartão do Cidadão pertencem a outros contextos |
| Frontstage | Permanecem em aberto o pedido de CPF, NIS/PIS, data de nascimento, senha, ordem dos campos, tentativas e rota em caso de falha |
| Backstage | Validação e fontes cadastrais permanecem em aberto. Os princípios de necessidade e segurança da LGPD ajudam a avaliar eventual coleta |
| Processos de suporte | Em vários aplicativos, a Caixa oferece acesso por CPF e senha de acesso compartilhada entre aplicativos compatíveis. A Senha Cidadão permanece documentada como credencial vinculada ao Cartão do Cidadão para saque |
| Atores e repasses | Se exigido, o trabalhador fornece dados à Caixa. Destino, acesso pelo operador e compartilhamento dos dados dentro da central estão em aberto |
| Pontos de falha | **Risco plausível:** confundir credenciais do aplicativo e do saque pode bloquear o acesso no canal cuja credencial foi usada incorretamente. Isso não demonstra migração de senhas, intercâmbio entre credenciais nem exigência de qualquer senha na URA |
| Fontes e alcance | [S9][s9] sustenta cartão e senha de saque. [S21][s21] e [S22][s22] sustentam aplicativo, NIS e login nos contextos indicados. [S14][s14], arts. 6º e 46, e [S20][s20], art. 1º, fundamentam controles de proteção e sigilo |
| Lacunas | L02 — campos, credencial, tentativas, recuperação e base cadastral do 0207 |

### Etapa 3 — Consultar a parcela e interpretar a resposta

| Dimensão | Descrição |
|---|---|
| Ação do trabalhador | Busca situação, data ou forma de recebimento e procura entender por que o valor esperado ainda não aparece |
| Evidências percebidas | Mensagem da chamada, quando houver, e registros externos de comparação, como tela do MTE, extrato de crédito ou comprovante de saque. Cada registro comprova o evento que mostra |
| Frontstage | O 0207 é divulgado para acompanhamento. Frases, rótulos, datas, valores, causas e instruções que a consulta realmente fornece seguem em aberto |
| Backstage | MTE emite e remete DSDs. Caixa executa o pagamento em conta própria do beneficiário e informa os resultados no sistema do programa. Impossibilidade de depósito pode levar a conta Caixa localizada, Poupança Social Digital ou outros meios, conforme as condições aplicáveis |
| Processos de suporte | Lotes, registros do agente pagador, rede de recebimento e contingências em conta. TED é a modalidade divulgada pela Caixa para o crédito em outro banco. A infraestrutura de conciliação, a fonte consultada pela URA e sua latência carecem de comprovação |
| Atores e repasses | MTE → Caixa, por lote. Caixa → banco destinatário, quando aplicável. Caixa → sistema informatizado do programa, com resultado dos DSDs. A ligação técnica entre esses eventos e a resposta da URA permanece em aberto |
| Pontos de falha | **Restrição documentada:** conta-salário, conjunta ou de titularidade divergente não atende às condições da conta indicada. **Risco plausível:** resposta que não distingue emissão, efetivação ou rota alternativa pode levar a recontato ou deslocamento |
| Fontes e alcance | [S3][s3], arts. 20–21 e 64–65, regras e repasses. [S5][s5], modalidades e restrições. [S6][s6] e [S8][s8], TED e critérios divulgados para a conta digital |
| Lacunas | L03 — equivalência entre estados internos e mensagens. L05a — fonte e latência. L05b — conciliação e contingência. L05c — evento de disponibilização para saque após crédito frustrado |

A ordem de TED e o crédito efetivo são eventos distintos. O retorno interbancário também tem finalidade diferente do retorno institucional dos DSDs ao MTE. Se o depósito informado for inviável, o art. 20, §§ 2º–3º, prevê outras formas de disponibilização. A Caixa descreve condições de abertura da Poupança Social Digital, incluindo situação regular do CPF e critérios publicados de cadastro, idade e ausência de conta Caixa elegível. Ainda é preciso comprovar o tratamento e o prazo de uma rejeição real, a ordem efetivamente seguida no caso, a notificação e o momento em que o saque se torna possível. **(F2.1, F2.2, F4.1 e C2.)** [S3][s3] · [S5][s5] · [S6][s6] · [S8][s8]

### Etapa 4 — Buscar atendimento humano, se houver acesso nessa função

| Dimensão | Descrição |
|---|---|
| Ação do trabalhador | Se houver alternativa na consulta, decide aguardar ou tentar esclarecer o caso com uma pessoa |
| Evidências percebidas | Horários gerais publicados. Aviso de fila, estimativa de espera, anúncio de transferência e protocolo só entram como evidências do caso se observados |
| Frontstage | Atendimento humano geral confirmado na central. Oferta na função de Seguro-Desemprego, horários específicos e informação prestada permanecem em aberto |
| Backstage | Eventual fila, dados que o atendente visualiza, acesso a impedimentos originados no MTE e repasse dos dados já digitados permanecem em aberto |
| Processos de suporte | Um distribuidor automático de chamadas (ACD) é uma hipótese técnica a verificar. Permissões, gravações, identificador de chamada e logs de teclas também exigem evidência própria |
| Atores e repasses | Eventual passagem da URA para atendente da Caixa. Contexto da consulta, protocolo e outras transferências ainda não foram comprovados |
| Pontos de falha | **Risco plausível:** repetição da demanda, perda de contexto ou abandono durante a espera. Faltam dados de ocorrência para o serviço estudado |
| Fontes e alcance | [S2][s2] comprova a oferta humana geral. [S13][s13], arts. 14–19, fornece parâmetros para SAC abrangido, com enquadramento do 0207 em aberto |
| Lacunas | L04 — fila, tela, permissões e repasse de contexto. L06a — protocolo, gravação, logs e encaminhamento. L06b — regime aplicável. L10 — métricas |

### Etapa 5 — Encerrar e, se necessário, iniciar novo contato

| Dimensão | Descrição |
|---|---|
| Ação do trabalhador | Desliga com ou sem solução. Depois pode consultar outro canal, verificar crédito, sacar, reclamar ou procurar orientação sobre reemissão |
| Evidências percebidas | Resposta final, orientação e eventual protocolo da chamada, se fornecidos. Fora da ligação, podem aparecer tela de consulta, extrato, código de saque quando aplicável e comprovante de retirada |
| Frontstage | O atendimento termina no desligamento. Temas de concessão e requerimento têm canais do MTE. Pagamento e meios de recebimento têm referências próprias na Caixa |
| Backstage | Se disponibilizada para saque e não recebida, a parcela pode ser devolvida ao FAT conforme o art. 21. A reemissão segue a hipótese normativa própria |
| Processos de suporte | Rede pagadora, registros financeiros, canais de orientação da Caixa e MTE, canais acessíveis e mecanismos de agendamento |
| Atores e repasses | Trabalhador inicia novo contato, quando necessário. Transferência direta do 0207 ao 158, aproveitamento de protocolo e orientação ativa pela URA seguem por demonstrar |
| Pontos de falha | **Restrição documentada fora da ligação:** saque com Cartão do Cidadão depende da credencial exigida naquele meio. **Riscos plausíveis:** nova chamada ou deslocamento por orientação incompleta e dificuldade de localizar a rota de reemissão |
| Fontes e alcance | [S1][s1] e [S2][s2], canais Caixa. [S3][s3], art. 21, devolução e reemissão. [S5][s5] e [S18][s18], canais MTE. [S6][s6], [S9][s9] e [S25][s25], rede e acesso |
| Lacunas | L06a — informação final e orientação ativa. L07 — formalização da reemissão. L08 — equivalência acessível. L09b — papel do 111 no cadastro e na recuperação de senha |

| Necessidade após o desligamento | Canal ou alternativa publicada | Limite para a matriz |
|---|---|---|
| Acompanhar parcela | 0207, Portal Cidadão e app Benefícios Sociais CAIXA, que também aparece associado ao endereço do antigo CAIXA Trabalhador. Carteira de Trabalho Digital e Portal Emprega Brasil também são citados pela Caixa | A orientação para cada alternativa dentro da ligação precisa de confirmação. [S1][s1] · [S21][s21] |
| Acessar crédito ou saque | CAIXA Tem para crédito em conta digital gerida no aplicativo. Conforme a modalidade, agência com documento oficial, terminal com biometria cadastrada ou rede que aceite Cartão do Cidadão e a senha exigida | O meio disponível depende do caso. Verificar a rota de recuperação para senha bloqueada. [S5][s5] · [S6][s6] · [S8][s8] · [S9][s9] |
| Esclarecer concessão ou solicitar orientação sobre reemissão | MTE, incluindo Carteira de Trabalho Digital, Gov.br e 158 conforme o assunto. O agendamento presencial também é divulgado | O art. 21 comprova a possibilidade de reemissão. A rota que formaliza o pedido para o trabalhador formal, seus requisitos e seu retorno ainda precisam de confirmação. [S3][s3] · [S5][s5] · [S18][s18] · [S28][s28] |
| Cadastrar Senha Cidadão em lotérica | A página do cartão orienta ligar para o 111 antes de comparecer. A lista geral da Caixa apresenta o 111 como atendimento Bolsa Família | Trata-se de uma instrução publicada para cadastro. O menu efetivo e a recuperação ou desbloqueio seguem em L09b. [S2][s2] · [S9][s9] |
| Registrar reclamação | SAC Caixa, 0800 726 0101. As fontes divulgam a função de SAC e atribuem a consulta de parcela ao 0207 e aos canais listados para o benefício | Consulta operacional de parcela via SAC não está documentada como funcionalidade pública. Continuidade do caso entre os canais segue em aberto. [S1][s1] · [S2][s2] · [S10][s10] |
| Buscar atendimento acessível | 0800 726 2492 e Libras por videochamada para interpretação do SAC e da rede presencial indicada | A Caixa publica os recursos. Equivalência para consultar parcelas e sinalização no 0207 não confirmadas. [S10][s10] · [S25][s25] |

**Marco de devolução (F1.3 e C2).** O art. 21 conta os 67 dias da disponibilização para saque. Há possibilidade de retenção excepcional justificada pelo Ministério. O § 2º admite reemissão por solicitação do beneficiário ou decisão judicial, até dois anos da emissão de cada parcela. Se um crédito inicial falhar, a informação operacional necessária é a data em que aquela parcela de fato ficou disponível para saque. A data da TED, de sua rejeição ou de sua emissão não pode ser usada automaticamente como esse marco. [S3][s3], art. 21.

## Seção 4 — Lacunas e impacto na modelagem

| ID | Etapa | Questão em aberto | Impacto na modelagem | Evidência que permitiria resolver |
|---|---|---|---|---|
| L01 | 1 | Saudação, menu, teclas ou voz, erro, tempo esgotado e disponibilidade da função inclusive em feriados ou fora do horário comercial | Impede desenhar a rota de entrada e os ramos de erro | Árvore versionada e observações em horários distintos |
| L02 | 2 | Exigência de identificação, campos, base, ordem, tentativas e recuperação em falha | Impede confirmar a etapa e suas bifurcações | Roteiro e observação autorizada com credenciais omitidas |
| L03 | 3 | Conteúdo vocalizado para análise, emissão, crédito, saque, rejeição, bloqueio e devolução, incluindo datas, valores e motivos | Impede associar estados a respostas observáveis | Scripts e casos anonimizados por estado da parcela |
| L04 | 4 | Existência e horário da fila de consulta, tecnologia de roteamento, acesso a informações do MTE e repasse de contexto da URA | Impede confirmar o caminho humano ou ligar seus atores | Regra de fila, manual de atendimento e tela anonimizada, com demonstração do repasse |
| L05a | 3 | Sistema de origem, integração e tempo entre o evento financeiro e a resposta telefônica | Impede atribuir diferenças de resposta a uma base ou defasagem | Interface documentada e registros de atualização comparáveis |
| L05b | 3 | Retorno da TED, códigos, conciliação, prazo entre rejeição, eventual crédito alternativo ou saque, e notificação | Impede confirmar a sequência e o prazo da contingência | Procedimento do agente pagador e trilha financeira anonimizada |
| L05c | 3 e 5 | Evento operacional que atesta a disponibilização para saque após crédito frustrado | Impede posicionar a contagem dos 67 dias nesse ramo | Norma interna ou caso auditável com datas de rejeição e disponibilização |
| L06a | 4–5 | Protocolo, gravação, retenção, logs DTMF, orientação ativa e encaminhamento para 158 ou canais digitais | Impede mapear continuidade, evidências de saída e integração entre atendimentos | Roteiros e política de registros por modalidade, com observação autorizada |
| L06b | 4–5 | Enquadramento regulatório da função específica do 0207 e eventual norma setorial | Impede usar métricas e deveres do SAC como parâmetros obrigatórios dessa fila | Ato setorial, manifestação do órgão competente ou documentação formal do serviço |
| L07 | Após 5 | Canal, documentos e procedimento de reemissão do trabalhador formal | Impede fechar o percurso pós-atendimento de parcela devolvida | Carta de serviço específica, fluxo digital demonstrável ou orientação formal do MTE |
| L08 | 1 e após 5 | Orientação de acessibilidade na URA e equivalência do 2492 e de Libras para consulta | Impede afirmar que há rota equivalente para quem não usa o áudio | Teste funcional por rota e validação pela Caixa |
| L09a | 0 | Recuperação autônoma do número e implantação da integração com eSocial | Afeta a interface anterior, sem alterar o início do recorte na discagem | Tela, manual atualizado ou registro de implantação pelo MTE |
| L09b | Após 5 | Função efetiva do 111 para cadastro, e eventual recuperação ou desbloqueio | Impede representar o destino de senha bloqueada | Fluxo atualizado da Caixa e teste de navegação |
| L10 | 1–5 | Taxas de abandono, recontato, transferência repetida, bloqueio e informação incompleta | Quantifica magnitude e recorrência. A existência e a sequência dos caminhos dependem das lacunas estruturais acima | Indicadores agregados com janela, denominador e definição de cada ocorrência |

A unidade para eventual verificação de campo é uma tentativa de consulta. O registro pode confrontar a opção alcançada, a resposta recebida e o estado conhecido da parcela, mantendo data e faixa horária comparáveis. Sem essa observação, o relatório sustenta um blueprint documental. Os caminhos condicionais devem aparecer com sua incerteza explícita. **(B7 e C1–C3.)**

## Seção 5 — Força das fontes e divergências relevantes

- **Norma do programa.** As citações aos arts. 12, 20–23, 27–31 e 64–67 usam o texto atualizado disponibilizado no Portal FAT em setembro de 2026. O índice do Portal FAT identifica alterações como a Resolução nº 1.027/2025 no seguro-defeso e a nº 1.043/2026 sobre trabalhador resgatado. O recorte permanece no trabalhador formal. O FAQ da Caixa usa o saque anterior em sua descrição do intervalo. O art. 12, parágrafo único, usa a emissão da parcela anterior para a contagem normativa das subsequentes. [S1][s1] · [S3][s3] · [S23][s23] **(B3.)**
- **Requerimento digital.** O Acórdão 1.621/2026 descreve a exigência do número gerado pelo empregador na tela inicial do serviço digital examinado e trata da integração ao eSocial como providência determinada. A Carta de Serviços consultada mantém o documento do empregador na lista de requisitos. As evidências sustentam transmissão eletrônica e requerimento digital, com recuperação autônoma ainda em L09a. [S5][s5] · [S7][s7] · [S24][s24] **(F1.1.)**
- **Governança e falhas documentadas.** O Acórdão 135/2024 examina controles do programa no período de janeiro de 2018 a junho de 2022. O Acórdão 1.769/2026 registra monitoramento e aponta que a determinação do subitem 9.1.2 do acórdão original, relativa à contratação e mitigação de riscos envolvendo a Dataprev, ainda não havia sido cumprida na avaliação do TCU. O Acórdão 1.621/2026 descreve dificuldades do serviço digital do MTE. São evidências de controle em seus respectivos objetos. A pesquisa não confirmou falhas correntes da fila específica do 0207 com base nesses acórdãos. [S15][s15] · [S16][s16] · [S24][s24] **(F5.1.)**
- **Funcionamento do 0207.** As páginas da Caixa sustentam a divulgação do canal, seus horários gerais e as alternativas publicadas. Convém interpretar indisponibilidade, abandono e recontato como hipóteses operacionais enquanto não houver registro da fila específica. [S1][s1] · [S2][s2] **(F1.2, B7 e C1.)**

## Referências documentais


| ID | Referência | Evidência usada |
|---|---|---|
| S1 | Caixa, [FAQ do Seguro-Desemprego][s1] | Consulta, 0207, canais digitais, atribuições do MTE, pagamento e calendário divulgado |
| S2 | Caixa, [Telefones da Caixa][s2] | Escopos, números, horários gerais e apresentação do 111 |
| S3 | Portal FAT/MTE, [Resolução CODEFAT nº 957/2022, texto atualizado][s3] | Concessão, calendário, pagamento, devolução, reemissão, financiamento, lotes e prestação de contas |
| S4 | Presidência da República, [Lei nº 7.998/1990][s4] | Base do Seguro-Desemprego, FAT e CODEFAT |
| S5 | MTE, [Solicitar o Seguro-Desemprego][s5] | Documento do empregador, jornada digital, condições da conta e modalidades de recebimento |
| S6 | Caixa, [Seguro-Desemprego][s6] | Modalidades de crédito, TED, biometria, agência e rede de saque |
| S7 | MTE, [Empregador Web][s7] | Transmissão eletrônica do requerimento pelo empregador |
| S8 | Caixa, [FAQ da Poupança Social Digital no Seguro-Desemprego][s8] | Conta digital, condições para abertura e movimentação |
| S9 | Caixa, [Cartão do Cidadão e Senha Cidadão][s9] | Cartão e senha no saque, orientação de cadastramento e referência ao 111 |
| S10 | Caixa, [Atendimento e acessibilidade][s10] | SAC, canais de acessibilidade e serviço em Libras |
| S11 | Câmara dos Deputados, [Lei nº 13.460/2017][s11] | Direitos dos usuários dos serviços públicos e Carta de Serviços |
| S12 | Presidência da República, [Decreto nº 9.094/2017][s12] | Simplificação do atendimento, obtenção de informações e Carta |
| S13 | Câmara dos Deputados, [Decreto nº 13.135/2026][s13] | Arts. 1º e 3º, âmbito. Arts. 14–19, condições e registros. Arts. 24–25, revogação e vigência |
| S14 | Presidência da República, [Lei nº 13.709/2018][s14] | Princípios de tratamento e segurança dos dados |
| S15 | TCU, [Acórdão 135/2024-Plenário][s15] | Controles internos do programa no período auditado |
| S16 | TCU, [Acórdão 1.769/2026-Plenário][s16] | Monitoramento posterior, processo 018.781/2024-1 |
| S17 | Presidência da República, [Lei nº 14.075/2020][s17] | Poupança Social Digital |
| S18 | MTE, [Central Alô Trabalho 158][s18] | Orientação por canal do MTE |
| S19 | Portal FAT, [Seguro-Desemprego Formal][s19] | Papel do empregador e orientações de requerimento para a modalidade |
| S20 | Presidência da República, [Lei Complementar nº 105/2001][s20] | Sigilo das operações e serviços de instituições financeiras |
| S21 | Caixa, [Aplicativo Benefícios Sociais CAIXA][s21] | Denominação do aplicativo, consulta de parcelas e comprovante NIS |
| S22 | Caixa, [Acesso aos aplicativos Caixa][s22] | CPF, senha de acesso e distinção de credenciais entre aplicativos |
| S23 | Portal FAT/MTE, [Resoluções por assunto — Seguro-Desemprego][s23] | Alterações posteriores à Resolução nº 957/2022 e seus recortes |
| S24 | TCU, [Acórdão 1.621/2026-Plenário][s24] | Relatório e voto sobre exigência do número e integração com o eSocial no serviço digital do trabalhador formal |
| S25 | Caixa, [Atendimento em Libras][s25] | Interpretação no SAC e na rede presencial indicada pela Caixa |
| S26 | Câmara dos Deputados, [dados do Decreto nº 13.135/2026][s26] | Data do ato e publicação no DOU |
| S27 | Senado Federal, [ficha do Decreto nº 13.135/2026][s27] | Revogação integral do Decreto nº 11.034/2022 e relação entre a publicação e a vigência |
| S28 | Gov.br, [Agendar atendimento presencial no MTE][s28] | Agendamento via canais divulgados, inclusive 158 |

## Seção 6 — Rastreabilidade das decisões da segunda auditoria

Os identificadores F são os da Parte A da segunda auditoria. B1–B8 e C1–C3 remetem às respectivas partes e numerações da mesma auditoria. Quando um apontamento reúne questões independentes, elas aparecem em sublinhas. Uma decisão de manutenção se limita à afirmação sustentada pela fonte, e as lacunas operacionais associadas permanecem visíveis no corpo do relatório. O quadro registra decisões por apontamento, sem usar o placar de fechamento da v2. **(B8.)**

| Item ou trecho da auditoria v2 | Decisão e justificativa | Mudança efetiva na v3 ou motivo para manter o texto | Seção da v3 | Fonte ou evidência pendente |
|---|---|---|---|---|
| F1.1 — Origem do número de requerimento | **Mantido com justificativa.** Carta do MTE e controle externo sustentam a origem no empregador | Diferenciada a geração eletrônica do identificador de sua disponibilização ao trabalhador. A descrição deixa de pressupor papel | §1, etapa 0 e §5 | [S5][s5] · [S7][s7] · [S24][s24] |
| F1.1 — Recuperação digital autônoma | **Pendente.** A documentação localizada não comprova implantação de rota que dispense obter o número com o empregador | Integração com eSocial tratada como providência determinada pelo TCU no serviço digital. O estágio de implantação fica em L09a | Etapa 0, §4 e §5 | [S24][s24]. Tela ou ato de implantação do MTE |
| F1.2 — Horários e feriados | **Mantido com justificativa.** Os horários correspondem à divulgação geral da central | Mantida a atribuição da ressalva à Agência Digital. Horário da opção em feriados e fora da janela geral fica em L01 | Etapa 1 e §4 | [S2][s2]. Roteiro e observação do 0207 |
| F1.3 — Devolução e reemissão | **Mantido com justificativa.** O art. 21 sustenta os marcos e as hipóteses | Preservadas a contagem de 67 dias da disponibilização para saque, a retenção excepcional e as duas vias de reemissão em até dois anos da emissão | §2 e etapa 5 | [S3][s3], art. 21 |
| F1.4 — Arts. 66–67 e prestação de contas | **Mantido com justificativa.** A norma disciplina remuneração e relatório | Mantidos o critério mensal ligado aos DSDs pagos, o relatório em até 90 dias após o exercício e a gratuidade fundada no art. 20 | §1 e §2 | [S3][s3], arts. 20 e 66–67 |
| F2.1 — Poupança Social Digital | **Mantido com justificativa.** A norma e a Caixa descrevem a contingência e seus critérios | Preservadas as rotas alternativas. A automação efetiva, a ordem no caso concreto e a notificação continuam em L05b | §2, etapa 3 e §4 | [S3][s3], art. 20 · [S6][s6] · [S8][s8] · [S17][s17] |
| F2.2 — Liquidação interbancária e retorno | **Mantido com justificativa.** Os dois repasses têm funções documentais próprias | Conservadas as distinções entre ordem, confirmação e retorno Caixa–MTE. A conciliação e o tratamento técnico da rejeição seguem em L05b | Etapa 3 e §4 | [S3][s3], arts. 20 e 65 · [S6][s6] |
| F2.3 — Protocolo, gravação e logs | **Pendente.** A obrigação do SAC abrangido não comprova prática do 0207 | Separados os parâmetros normativos, os registros do atendimento e o enquadramento jurídico da função | §2, etapas 4–5 e §4 | [S13][s13], arts. 18–19. Procedimentos de registro e enquadramento, L06a/L06b |
| F2.4 — ACD, cadastros e senha | **Pendente.** Fontes da central e de outros canais não demonstram o mecanismo da URA | Credencial e cadastro ficaram nos canais em que foram documentados. ACD, bases, fila e transbordo permanecem condicionais | Etapas 2 e 4 e §4 | [S2][s2] · [S9][s9] · [S21][s21] · [S22][s22]. Fluxos internos, L02/L04 |
| F3.1 — Marco de atendimento e SAC | **Mantido com justificativa.** As fontes oficiais confirmam o Decreto nº 13.135/2026 | Esclarecidas a data do ato, a publicação e a vigência. O alcance desse regime para o benefício é analisado separadamente | §2 e §4 | [S11][s11] · [S12][s12] · [S13][s13] · [S26][s26] · [S27][s27] |
| F3.2 — LGPD e sigilo bancário | **Mantido com justificativa.** Os dispositivos sustentam proteção de dados e sigilo nos limites legais | Vinculados à eventual coleta e consulta de informação individual. O relatório não deduz um fator de autenticação desses dispositivos | §2 e etapa 2 | [S14][s14], arts. 6º e 46 · [S20][s20], art. 1º |
| F3.3 — Evidências percebidas | **Corrigido.** Os artefatos foram diluídos em rubricas combinadas | Restaurada linha própria de evidências para cada etapa. TRCT e extrato aparecem fora da interação telefônica. Protocolo aparece condicionado à observação | §3 | [S5][s5] · [S6][s6] · [S8][s8] · [S9][s9]. Scripts e amostra operacional |
| F3.4 — Canais digitais | **Mantido com justificativa.** Caixa identifica os canais e suas funções | Preservados Portal Cidadão, app Benefícios Sociais CAIXA e CAIXA Tem, com escopos próprios. Orientação ativa pela URA permanece aberta | Etapas 3 e 5 | [S1][s1] · [S8][s8] · [S21][s21] |
| F4.1 — Conta inelegível | **Mantido com justificativa.** A carta de serviço explicita as restrições da conta indicada | Tratadas como restrições documentadas de pagamento. O momento efetivo de rejeição e a sequência da contingência estão em L05b | Etapa 3 e §4 | [S5][s5] · [S3][s3], art. 20 |
| F4.2 — Falta de cartão ou senha para saque | **Mantido com justificativa.** O cartão e a senha são requisitos da rota pertinente | Mantidas alternativas divulgadas de agência e biometria quando aplicáveis, e indicação de cadastro em lotérica, com desbloqueio em aberto | Etapa 5 e §4 | [S6][s6] · [S9][s9]. Evidência de recuperação, L09b |
| F4.3 — Confusão entre centrais | **Mantido com justificativa.** Páginas distintas divulgam funções diferentes | Quadro pós-chamada identifica 0207, 111, SAC 0101 e 158. A incidência de encaminhamento incorreto fica em L10 | Etapas 1 e 5 e §4 | [S1][s1] · [S2][s2] · [S9][s9] · [S10][s10] · [S18][s18] |
| F4.4 — Acessibilidade | **Mantido com justificativa.** Recursos publicados sustentam as rotas e um possível risco de dependência de áudio no fluxo | 2492 e Libras aparecem como interfaces publicadas. Equivalência e sinalização seguem em L08 | Etapas 1 e 5 e §4 | [S10][s10] · [S11][s11] · [S25][s25]. Teste por rota |
| F5.1 — Achado histórico do TCU | **Mantido com justificativa.** Os documentos de controle têm objeto e período delimitados | O monitoramento aparece como contexto de governança. Os achados ficam fora da lista de falhas observadas na fila 0207 | §5 | [S15][s15] · [S16][s16] |
| F5.2 — Fonte de autenticação | **Mantido com justificativa.** Cada fonte comprova seu próprio canal | A Carta de Serviços sustenta o pedido digital e o acompanhamento. As fontes Caixa sustentam as credenciais dos respectivos meios. Autenticação telefônica segue em L02 | Etapas 0 e 2 e §4 | [S5][s5] · [S9][s9] · [S21][s21] · [S22][s22] |
| B1 — Camadas do blueprint | **Corrigido.** A fusão ocultava linhas e repasses | Restauradas as nove dimensões em todas as etapas, com linhas de interação, visibilidade e interação interna explicitadas | §3 | Comparação entre v2 e auditoria v2, Parte B, item 1 |
| B2 — Suposta inexistência do Decreto nº 13.135/2026 e datas | **Mantido com justificativa.** Câmara, Planalto, Senado e DOU convergem | Foi explicitada a diferença entre 9/10, 13/10 e 2/11. Permanecem os parâmetros dos arts. 14–19 no escopo normativo correto | §2 | [S13][s13] · [S26][s26] · [S27][s27] |
| B3 — Fonte primária do CODEFAT | **Corrigido.** O PDF original não contém as alterações posteriores | A referência S3 volta ao texto atualizado do Portal FAT. O índice oficial sustenta o controle das alterações | §2, §5 e referências | [S3][s3] · [S23][s23] |
| B4 — Matriz de atores e linha de base | **Corrigido.** A v2 omitia categoria, saídas e justificativas das inclusões | Restauradas as colunas. A matriz explicita o empregador pré-chamada e o SAC e os canais acessíveis como interfaces. Inclui marcos de saída da central e do atendimento humano condicional | §1 | [S2][s2] · [S5][s5] · [S24][s24] · [S25][s25] |
| B5 — Capacidade de consulta do SAC e dos canais acessíveis | **Corrigido.** A v2 tratava interfaces distintas em conjunto | SAC identificado por sua finalidade publicada, com consulta operacional não documentada. A equivalência de atendimento acessível e a continuidade entre canais seguem em aberto | §1, etapa 5 e §4 | [S1][s1] · [S2][s2] · [S10][s10] · [S25][s25]. L06a/L08 |
| B6 — Senha Cidadão e credenciais de aplicativos | **Corrigido.** As fontes documentam credenciais e contextos próprios, sem comprovar substituição no saque | Efeito da possível confusão explicitado. A senha de acesso por CPF aparece nos aplicativos compatíveis e a Senha Cidadão permanece associada ao cartão e saque | Etapa 2 | [S9][s9] · [S21][s21] · [S22][s22] |
| B7 — Impacto e métricas em L10 | **Corrigido.** Uma dúvida sobre a existência de etapa difere da medição de sua frequência | Restaurada a coluna de impacto. L10 registra métricas e as lacunas estruturais permanecem nos itens correspondentes | §4 | Comparação entre v2 e auditoria v2, Parte B, item 7 |
| B8 — Inflação do fechamento | **Corrigido.** Contexto documental não resolve automaticamente a prática do canal | Removido o placar. Decisões justificadas para cada apontamento, com limites operacionais expressos | §4 e §6 | Comparação entre v2 e auditoria v2, Parte B, item 8 |
| C1a — Árvore e disponibilidade | **Pendente.** Horário geral não especifica a função de Seguro-Desemprego | Menu, teclas, reconhecimento de voz, erros e funcionamento por janela permanecem sem confirmação | Etapa 1 e §4 | [S2][s2]. Árvore e observação, L01 |
| C1b — Identificação | **Pendente.** Fontes não demonstram os campos do 0207 | Mantidos como questões de campo exigência, sequência, número de tentativas e rota alternativa | Etapa 2 e §4 | Roteiro e teste, L02 |
| C1c — Respostas vocalizadas | **Pendente.** Os estados financeiros podem existir sem mensagem telefônica correspondente | Mensagens e dados de cada estado ficam como itens a verificar | Etapa 3 e §4 | Dicionário, scripts e casos, L03 |
| C1d — Transbordo, protocolo e encaminhamento | **Pendente.** Oferta humana geral não comprova a fila específica nem sua continuidade | Fila permanece condicional. Protocolo, encaminhamento ao 158 ou a canais digitais e sua forma seguem em aberto | Etapas 4–5 e §4 | [S2][s2]. Roteiro, registros e fila, L04/L06a |
| C2a — Sistema de origem e latência | **Pendente.** Lotes e retorno institucional não identificam a arquitetura da URA | Base, interface e intervalo entre evento financeiro e resposta telefônica foram explicitados em L05a | Etapa 3 e §4 | [S3][s3], art. 65. Integração e registros de atualização |
| C2b — Tratamento da TED rejeitada | **Pendente.** A norma confirma opções, sem identificar prazos internos de rejeição e contingência | Descrito o fluxo documentado. Prazo, conciliação, redirecionamento e notificação ficaram em L05b | Etapa 3 e §4 | [S3][s3], art. 20 · [S6][s6] · [S8][s8]. Trilha financeira |
| C2c — 67 dias após crédito frustrado | **Pendente.** O marco jurídico é conhecido, mas o evento operacional do caso depende de evidência | Distingue-se a rejeição do crédito da efetiva disponibilização para saque e explicita-se L05c | Etapas 3 e 5 e §4 | [S3][s3], art. 21. Registros do caso ou norma interna |
| C2d — Tela do atendente e repasse da URA | **Pendente.** Não há documentação da tela da fila específica | Registrados escopo da tela, possíveis informações do MTE, permissões e contexto já digitado em L04 | Etapa 4 e §4 | Manual, telas anonimizadas e teste de transferência |
| C3a — Enquadramento jurídico do 0207 | **Pendente.** Decreto vigente confirmado, com incidência no serviço específico sem demonstração | Lei nº 13.460/2017 e regime consumerista tratados conforme seus âmbitos. Permanecem condicionados os deveres de SAC aplicados ao 0207 | §2 e §4 | [S11][s11] · [S13][s13]. Ato setorial ou manifestação competente, L06b |
| C3b — Rota de reemissão | **Pendente.** Art. 21 comprova a reemissão, mas as páginas consultadas não definem o rito atual do trabalhador formal | 158 e agendamento aparecem como orientação. A formalização em CTPS Digital, Gov.br ou atendimento fica em L07 | Etapa 5 e §4 | [S3][s3], art. 21 · [S5][s5] · [S18][s18] · [S28][s28]. Procedimento MTE |
| C3c — Equivalência acessível | **Pendente.** Divulgação de 2492 e Libras não demonstra consulta equivalente | Registradas as rotas publicadas, com teste funcional em L08 | Etapas 1 e 5 e §4 | [S10][s10] · [S25][s25]. Teste por canal |
| C3d — Escopo efetivo do 111 | **Pendente.** Existe instrução pública prévia ao cadastro em lotérica, sem confirmar todas as funções do menu | Cadastro divulgado e recuperação ou desbloqueio diferenciados em L09b | Etapa 5 e §4 | [S2][s2] · [S9][s9]. Menu vigente ou confirmação Caixa |

[s1]: https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/Paginas/default.aspx
[s2]: https://www.caixa.gov.br/atendimento/telefones-app/Paginas/default.aspx
[s3]: https://portalfat.trabalho.gov.br/wp-content/uploads/2026/09/Resolucao-no-957-de-21-de-setembro-de-2022-Revisao-do-SD.pdf
[s4]: https://www.planalto.gov.br/ccivil_03/leis/l7998.htm
[s5]: https://www.gov.br/pt-br/servicos/solicitar-o-seguro-desemprego
[s6]: https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/Paginas/default.aspx
[s7]: https://sd.maisemprego.trabalho.gov.br/sdweb/empregadorweb/index.jsf
[s8]: https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes-poupanca-social-digital/Paginas/default.aspx
[s9]: https://www.caixa.gov.br/servicos/cartao-cidadao/Paginas/default.aspx
[s10]: https://www.caixa.gov.br/atendimento/Paginas/default.aspx
[s11]: https://www2.camara.leg.br/legin/fed/lei/2017/lei-13460-26-junho-2017-785098-normaatualizada-pl.pdf
[s12]: https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2017/decreto/d9094.htm
[s13]: https://www2.camara.leg.br/legin/fed/decret/2026/decreto-13135-9-outubro-2026-800053-publicacaooriginal-181591-pe.html
[s14]: https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm
[s15]: https://pesquisa.apps.tcu.gov.br/doc/acordao-completo/135/2024/Plen%C3%A1rio
[s16]: https://pesquisa.apps.tcu.gov.br/documento/acordao-completo/abono%2520salarial/%2520/DTRELEVANCIA%2520desc%252C%2520NUMACORDAOINT%2520desc/12
[s17]: https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2020/lei/l14075.htm
[s18]: https://www.gov.br/trabalho-e-emprego/pt-br/noticias-e-conteudo/2023/marco/central-alo-trabalho-158
[s19]: https://portalfat.trabalho.gov.br/programas-e-acoes-2/seguro-desemprego-2/modalidades/seguro-desemprego-formal/
[s20]: https://www.planalto.gov.br/ccivil_03/leis/lcp/lcp105.htm
[s21]: https://www.caixa.gov.br/appcaixatrabalhador
[s22]: https://www.caixa.gov.br/atendimento/canais-digitais/acesso-aplicativos/Paginas/default.aspx
[s23]: https://portalfat.trabalho.gov.br/resolucoes-2/resolucoes-por-assunto/seguro-desemprego/
[s24]: https://pesquisa.apps.tcu.gov.br/documento/acordao-completo/%2A/NUMACORDAO%253A1621%2520ANOACORDAO%253A2026/DTRELEVANCIA%2520desc%252C%2520NUMACORDAOINT%2520desc%252C%2520COPIACOLEGIADO%2520desc/0
[s25]: https://www.caixa.gov.br/atendimento/libras/Paginas/default.aspx
[s26]: https://www2.camara.leg.br/legin/fed/decret/2026/decreto-13135-9-outubro-2026-800053-norma-pe.html
[s27]: https://legis.senado.leg.br/norma/44154496
[s28]: https://www.gov.br/pt-br/servicos/agendar-atendimento-presencial-no-ministerio-do-trabalho-e-emprego
