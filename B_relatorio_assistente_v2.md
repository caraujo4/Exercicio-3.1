# Investigação operacional AS-IS — Seguro-Desemprego na URA do CAIXA Cidadão

**Exercício 3.1 · Relatório do assistente · Versão 2**  
**Recorte:** trabalhador formal, em consulta de parcela pelo 0800 726 0207.  
**Referência documental:** 2 de dezembro de 2026, horário de Brasília.

## Seção 1 — Síntese executiva e validação do mapa de atores

O trabalhador já apresentou o requerimento e liga para saber se, quando e por qual meio poderá receber uma parcela. O recorte começa na discagem e termina no desligamento, inclusive quando a dúvida permanece. Requerimento, concessão, emissão de parcela, crédito, saque e eventual reemissão entram como interfaces antes, durante ou depois da consulta, conforme o caso. A Caixa divulga o 0800 como meio de acompanhamento de parcelas. A informação oficial é mais detalhada sobre o pagamento do que sobre a operação interna da chamada. [S1][s1] · [S2][s2] · [S3][s3] · [S5][s5]

O diagnóstico central é que **uma parcela emitida, um crédito efetivado e um valor disponível para saque representam eventos distintos**. O MTE processa e emite os documentos em lotes. A Caixa, como agente pagador, operacionaliza o pagamento por uma das modalidades previstas e informa os resultados ao sistema do Ministério. Quando o depósito na conta indicada é inviável, há caminhos alternativos documentados. Continua em aberto quais desses eventos a URA consegue consultar, em que prazo e com que orientação para o trabalhador. [S1][s1] · [S3][s3] · [S6][s6]

A v2 foi cotejada com a v1, a auditoria e o mapa de atores da Parte C. Usa fontes públicas para descrever **regras**, **canais divulgados** e **controles institucionais**. A existência de obrigação normativa ou de recurso em outro canal é evidência para aquele escopo. As características de uma fila, a frequência de falhas e as etapas específicas da URA exigem observação ou documentação operacional. A pesquisa desta versão é documental. Os identificadores F1.1 a F5.2 correspondem aos 18 itens da auditoria e são retomados individualmente na seção 6.

| Ator | Papel | Entrada e repasse | Fonte e alcance |
|---|---|---|---|
| Trabalhador formal | Usuário do serviço e beneficiário quando habilitado | Obtém do empregador o documento do requerimento, apresenta o pedido e, posteriormente, consulta a parcela. Informa, se for o caso, dados bancários de conta própria | [S5][s5] e [S19][s19], requerimento e acompanhamento |
| Empregador | Origem dos dados da dispensa e do requerimento disponibilizado ao trabalhador | Pode transmitir dados pelo Empregador Web. O documento e seu identificador permitem ao trabalhador instruir o pedido | [S5][s5] e [S7][s7], atribuição e transmissão eletrônica |
| MTE | Gestor do programa, responsável pela análise e referência para questões de concessão | Recebe o requerimento, emite lotes de documentos, os entrega ao agente pagador e acompanha a execução | [S3][s3], arts. 12 e 64–67. [S5][s5] e [S18][s18], interfaces de atendimento |
| CODEFAT | Conselho gestor do FAT, com competência normativa no programa | Delibera e regulamenta condições operacionais e financeiras | [S4][s4], arts. 18–19. [S3][s3] |
| FAT | Fundo que custeia o benefício | Suprimento financeiro ao agente pagador e recepção de recursos devolvidos nos termos da norma | [S3][s3], arts. 21, 64–65. [S4][s4], arts. 10 e 21 |
| Caixa, como agente pagador | Executa pagamentos, mantém seus registros e informa os resultados | Recebe lotes, disponibiliza modalidades de recebimento e presta informações ao MTE, inclusive por relatório consolidado anual | [S3][s3], arts. 20–21 e 64–67. [S6][s6] |
| Caixa, como operadora do 0800 | Divulga e mantém o canal de consulta | Recebe a ligação. A distribuição da função entre menu, mensagem automática e atendimento humano específico é objeto de validação | [S1][s1] e [S2][s2] |
| Atendentes do CAIXA Cidadão | Atendimento humano geral da central | A existência da modalidade humana é pública. A fila da consulta de parcelas, as permissões da tela e os repasses de contexto estão em aberto | [S2][s2] |
| Dataprev | Prestadora de tecnologia no programa, examinada pelo TCU em controles e cruzamentos de elegibilidade | Evidência de atuação no programa e na relação contratual discutida pelo controle externo. O acesso da URA a sistemas da Dataprev permanece em aberto | [S15][s15] e [S16][s16] |
| Instituição financeira destinatária | Recebe a transferência quando o trabalhador indica conta elegível em outro banco | Se efetivado, o crédito aparece na conta indicada. A Caixa divulga TED para essa modalidade. Layout de retorno e tratamento de rejeições precisam de confirmação operacional | [S3][s3], art. 20. [S5][s5] e [S6][s6] |
| Rede de pagamento da Caixa | Agências, terminais, lotéricas e correspondentes CAIXA Aqui | Viabiliza o saque conforme a modalidade e a credencial aplicável. No CAIXA Tem, a interface principal é a conta digital | [S1][s1], [S6][s6], [S8][s8] e [S9][s9] |
| SAC e atendimento acessível da Caixa | Interfaces complementares para reclamações e acessibilidade, conforme finalidade publicada | O usuário pode iniciar novo contato. Permanecem em aberto o aproveitamento da mesma demanda e a capacidade de consultar a parcela por essas rotas | [S2][s2] e [S10][s10] |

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
| Lei nº 14.075/2020 | Disciplina a Poupança Social Digital e permite o uso para pagamento de benefícios nas condições legais | Fundamenta a modalidade de conta digital divulgada pela Caixa. [S17][s17] · [S8][s8] |
| Lei nº 13.460/2017, arts. 1º, 5º–7º | Direitos do usuário de serviço público, incluindo acessibilidade, informação, linguagem compreensível e Carta de Serviços | Base para avaliar divulgação de horários, clareza de instruções e acesso efetivo. A própria lei reconhece a incidência do CDC quando caracterizada relação de consumo. [S11][s11] |
| Decreto nº 9.094/2017, arts. 1º–2º e 11 | Orienta simplificação, aproveitamento de informações disponíveis nas bases oficiais e publicidade da Carta de Serviços no Executivo federal | Referência para avaliar exigências repetidas e a clareza do encaminhamento entre canais, dentro do âmbito do decreto. [S12][s12] |
| Decreto nº 13.135/2026, arts. 1º, 3º–10 e 12–19, 24–25 | O texto foi publicado em 13/10/2026 e prevê vigência 20 dias depois, em 02/11/2026, com revogação do Decreto nº 11.034/2022. Estabelece regras de SAC nas relações de consumo abrangidas | Referência para o serviço de SAC. A incidência de cada obrigação sobre a consulta do benefício pelo 0207 exige demonstrar o enquadramento da interação e examinar eventual regra setorial. O horário publicado de uma central, sozinho, é insuficiente para concluir conformidade ou infração. [S13][s13] |
| LGPD, Lei nº 13.709/2018, arts. 6º e 46, e LC nº 105/2001, art. 1º | Finalidade, necessidade, segurança e prevenção no tratamento de dados. Dever de sigilo das instituições financeiras sobre operações e serviços nos limites legais | Explicam a necessidade de controles proporcionais para proteger dados pessoais ou bancários. Campo solicitado, fator de autenticação, base jurídica específica e arquitetura da central precisam de evidência própria. [S14][s14] · [S20][s20] |

Para o SAC abrangido, o Decreto nº 13.135/2026 prevê acessibilidade e disciplina publicidade, continuidade, atendimento humano, registro e gravações. Um canal eletrônico de comunicação deve funcionar continuamente, nos termos do art. 12. A faixa ordinária de atendimento telefônico humano é das 8h às 20h, sete dias por semana, com as hipóteses e ressalvas do art. 14. A devolução da chamada em até 300 segundos trata de interrupção acidental de atendimento humano ainda inconcluso. Pelo art. 15, quando se escolhe falar com atendente, a regra geral de espera é de até 20 segundos para pelo menos 80% das demandas atendidas e até 300 segundos para as demais, ressalvada norma setorial específica. O texto prevê transferência ao setor competente quando o primeiro atendente não resolve a demanda. Limite de níveis e encaminhamento a outro canal obedecem ao art. 16. Esses critérios são parâmetros normativos, com escopo diferente dos horários, tempos e repasses efetivamente observados na consulta de parcelas. [S13][s13]

## Seção 3 — Jornada e bastidores para o Service Blueprint AS-IS

### Etapa 0 — Contexto pré-chamada: requerimento, decisão e lote

- **Ação e evidências percebidas.** O trabalhador recebe do empregador o documento do requerimento com seu identificador. O Empregador Web viabiliza transmissão eletrônica pelo empregador e a Carteira de Trabalho Digital e o portal permitem requerer e acompanhar o benefício. O documento pode ser tratado como evidência da origem do número sem supor um fluxo integralmente em papel. O Termo de Rescisão do Contrato de Trabalho (TRCT) é evidência contextual da dispensa, quando existente no caso. Acesso a telas, comprovantes e número do requerimento varia conforme a etapa. A recuperação autônoma do identificador antes do pedido, pela integração com eSocial ou por outra via digital, permanece em aberto. [S5][s5] · [S7][s7] · [S19][s19]
- **Frontstage, bastidores e suporte.** O MTE recebe e processa a solicitação pelos canais próprios. Em caso de concessão e na etapa de emissão, envia lotes semanais de DSDs à Caixa. O FAT supre os recursos. A Caixa informa os pagamentos e não pagamentos no sistema para acompanhamento e ateste e encaminha relatório de execução ao MTE. Essa cadeia explica como uma parcela chega ao agente pagador e fornece a referência para investigar qual informação o usuário recebe na ligação. [S3][s3] · [S4][s4]
- **Ponto de falha e limite.** Uma pendência de concessão pode levar o trabalhador a procurar o canal pagador e abrir novo contato com o MTE. Esse é um risco de encaminhamento. Os achados do TCU dizem respeito aos controles do programa e ficam na seção 5 como contexto acompanhado pelo controle externo. [S1][s1] · [S15][s15] · [S16][s16]

### Etapa 1 — Acesso à central e triagem

- **Ação e evidências percebidas.** O trabalhador usa telefone fixo ou móvel, disca 0800 726 0207 e procura a orientação pertinente. O número publicado e o aparelho são os primeiros artefatos. O teclado pode emitir sinais DTMF, isto é, os tons gerados pelas teclas. A exigência desse recurso, eventual reconhecimento de voz, opções e saudações específicas da consulta aguardam validação. [S1][s1] · [S2][s2]
- **Frontstage.** A Caixa anuncia atendimento eletrônico 24 horas por dia, sete dias por semana, e atendimento humano geral de segunda a sexta, das 8h às 21h, e sábado, das 10h às 16h. Na página consultada, a ressalva expressa sobre feriados aparece na seção da Agência Digital. O horário em feriados no 0207, assim como o da função específica de consulta de parcela, fica em aberto. O SAC tem número e escopo próprios. [S2][s2] · [S10][s10]
- **Bastidores, suporte e risco.** A função de triagem depende da telefonia e das escolhas do menu. Uma árvore difícil de localizar ou um menu predominantemente sonoro podem criar barreiras, inclusive para quem não acessa os avisos por áudio. A Caixa divulga o 0800 726 2492 para pessoas com deficiência auditiva e de fala e uma rota de atendimento com Libras ligada ao SAC e à rede indicada pela instituição. A capacidade dessas rotas de informar a situação da parcela e sua sinalização dentro do 0207 continuam em aberto. [S2][s2] · [S10][s10] · [S11][s11]

### Etapa 2 — Identificação ou autenticação, quando exigida

- **Ação, evidências e frontstage.** Quando o canal solicita um dado, o trabalhador precisa distinguir instrução genérica de confirmação de identidade para consultar informação individual. A documentação oficial localizada comprova o propósito geral do 0207, mas deixa em aberto se o módulo de Seguro-Desemprego exige CPF, NIS/PIS, data de nascimento, senha ou outra entrada. Teclas, número de tentativas, mensagens de erro e recuperação de acesso precisam ser observados ou documentados. [S1][s1] · [S2][s2]
- **Bastidores e interfaces comprovadas.** A Caixa documenta CPF e senha de acesso em seus aplicativos compatíveis e a emissão de comprovante NIS no aplicativo de benefícios. Documenta também a Senha Cidadão como credencial do Cartão do Cidadão para saque. São pistas de onde existem cadastros, identificadores e controles na jornada. Permanece em aberto se a URA usa base NIS/PIS, cadastro de beneficiários da Caixa ou outra base, se compartilha identificadores com o Portal Cidadão e se valida a Senha Cidadão. [S9][s9] · [S21][s21] · [S22][s22]
- **Proteção de dados e ponto de falha.** Se houver identificação individual, o desenho deve explicitar qual dado é necessário, com qual finalidade, em que etapa é coletado, quem pode acessá-lo e qual é a regra de registro e retenção. Uma divergência cadastral pode bloquear a consulta se houver validação obrigatória. Incidência, motivos e tratamento são questões de campo. A evidência de teste deve ser anonimizada e excluir credenciais. [S14][s14] · [S20][s20]

### Etapa 3 — Consulta da parcela e operação financeira associada

- **Ação, evidências e frontstage.** O trabalhador procura saber se houve liberação, qual é a forma de recebimento ou o que explicar quando o valor esperado não aparece. A Caixa publica o 0207 como opção de acompanhamento. Mensagens automatizadas, códigos, data de atualização, visibilidade do motivo de falha, indicação da conta e eventual instrução de saque ainda requerem confirmação. A evidência de crédito é o registro disponível na conta. Um comprovante de saque é evidência de recebimento por retirada. A tela do MTE é evidência do que aquele canal informa sobre a parcela. [S1][s1] · [S5][s5] · [S6][s6]

| Evento do bastidor | O que a documentação permite modelar | O que falta demonstrar na URA |
|---|---|---|
| Emissão e repasse pelo MTE | DSD processado e enviado em lote semanal ao agente pagador. Emissão antecede a conclusão do pagamento | Se o canal vê o evento de emissão, com que rótulo e quando |
| Crédito em conta indicada da Caixa ou em outro banco | Para outro banco, a Caixa divulga TED. A ordem de transferência e a efetivação do crédito são etapas distintas. O registro do pagamento compõe a trilha financeira | Se e quando o canal distingue ordem, crédito confirmado, rejeição ou tratamento em curso |
| Conta indicada ausente, errada ou inviável | A norma prevê conta digital ou outra conta própria localizada. A Caixa detalha conta Caixa selecionada, Poupança Social Digital já localizada ou aberta automaticamente se cabível e demais meios quando o crédito não é possível | Ordem interna em todos os cenários de rejeição, evento de abertura ou vínculo, notificação e mensagem ao trabalhador |
| Saque e eventual devolução | Se disponibilizado para saque, há meios de retirada, registro do pagamento ou devolução conforme art. 21. O retorno institucional dos DSDs ao MTE tem previsão no art. 65 | Como a central conhece a disponibilidade, o saque consumado ou a devolução ao FAT |

Fontes do quadro de bastidores. [S3][s3] · [S5][s5] · [S6][s6] · [S8][s8]

- **Crédito interbancário.** O repasse tem a Caixa como agente pagador e o banco destinatário como parte da operação de crédito em conta indicada, com TED divulgada para essa modalidade. É tecnicamente pertinente investigar a confirmação ou rejeição do crédito antes da baixa final. O retorno da instituição destinatária e o retorno regulamentado da Caixa ao MTE tratam de interfaces distintas. Forma de liquidação bancária interna, arquivo de retorno, códigos de estorno e prazos de conciliação permanecem em aberto. PIX citado nas orientações do CAIXA Tem é uma funcionalidade de movimentação da conta. DOC, STR e PIX como trilhos específicos desse pagamento carecem de evidência no recorte. [S3][s3] · [S6][s6] · [S8][s8]
- **Contingência em conta digital.** A Poupança Social Digital é movimentada principalmente pelo CAIXA Tem. Segundo a Caixa, a abertura automática depende de requisitos como CPF regular, dados cadastrais mínimos, idade superior a 18 anos na redação da FAQ, e ausência de conta Caixa nos critérios ali descritos. Havendo conta Caixa elegível, ela também pode ser usada conforme o percurso divulgado. Se o crédito em conta for inviável, a rede de saque oferece as alternativas previstas. Frequência de abertura automática após rejeição e comunicação do novo destino do valor dependem de dados da operação. [S3][s3] · [S6][s6] · [S8][s8] · [S17][s17]
- **Ponto de falha — conta inelegível.** O MTE exclui conta-salário e conta conjunta e exige titularidade do trabalhador. Dados de agência ou conta incorretos também podem inviabilizar o crédito na conta indicada. Um valor esperado que não aparece nessa conta, mesmo com parcela emitida, é um cenário compatível com o desenho e requer apurar o destino do pagamento. O ponto efetivo da validação, quem gera o retorno, a eventual ausência de notificação e o volume de recontatos seguem em aberto. Uma rejeição de crédito tem significado diferente de uma devolução ao FAT depois da janela de saque. [S3][s3] · [S5][s5] · [S6][s6]

### Etapa 4 — Possível encaminhamento para atendimento humano

- **Ação, evidências e frontstage.** Se a informação do menu for insuficiente, o trabalhador pode buscar atendimento humano. A Caixa divulga horários gerais para essa modalidade. Disponibilidade da fila para Seguro-Desemprego, anúncio de transferência, tempo de espera, campos da tela do atendente e grau de resolução na mesma ligação são perguntas de campo. [S2][s2]
- **Bastidores e processos de suporte.** A distribuição automática de chamadas (ACD) é uma hipótese técnica para encaminhamento a filas. A confirmar estão o uso de ACD nesta central, as regras de prioridade, os dados repassados ao atendente e a integração entre telefonia, consulta e histórico. Se a transferência ocorrer sem contexto, o usuário pode repetir informações ou reiniciar o atendimento. Esses desfechos exigem observação para qualificar sua ocorrência. [S2][s2] · [S13][s13]
- **Registros e auditoria.** O art. 18 do Decreto nº 13.135/2026 prevê acompanhamento da demanda do SAC por protocolo e acesso ao histórico nas condições do dispositivo. O art. 19 prevê guarda mínima de 90 dias das gravações e das mensagens de voz ou texto trocadas pelos canais do SAC. Protocolo de demanda, identificador técnico da chamada e log DTMF são registros diferentes. Para a consulta automatizada no 0207, estão pendentes a geração e exibição de protocolo, a extensão da gravação, a retenção efetiva, a existência de logs DTMF e a correlação com uma demanda em outro canal. O decreto fornece parâmetros para o SAC e o estudo precisa de evidência operacional para descrever os registros dessa URA. [S13][s13] · [S14][s14]

### Etapa 5 — Encerramento, recebimento e contatos posteriores

- **Ação e evidências percebidas.** A ligação termina com ou sem orientação suficiente. Na jornada completa, podem aparecer tela de consulta, extrato da conta, comprovante de saque, código gerado no CAIXA Tem para a modalidade aplicável ou protocolo compartilhado pelo canal que registrou a demanda. Ainda é necessário verificar se o 0207 comunica, nesta consulta, um número de protocolo ou o próximo passo. [S1][s1] · [S6][s6] · [S8][s8] · [S13][s13]
- **Ponto de falha — acesso ao saque.** No fluxo por Cartão do Cidadão, a falta do cartão ou uma Senha Cidadão indisponível para uso impede o saque que depende dessa combinação. A Caixa documenta alternativas, como agência com documento oficial e terminal com biometria cadastrada, quando aplicáveis. A página do Cartão do Cidadão indica o 111 como etapa anterior ao cadastramento da senha em lotérica e descreve a possibilidade de fazê-lo em agência com documento. A rota efetiva para senha bloqueada e as opções que a URA anuncia em cada cenário devem ser conferidas. [S6][s6] · [S9][s9]
- **Bastidores após encerramento.** Na rota de saque, o prazo de disponibilidade segue o art. 21. Após devolução ao FAT, a reemissão pode decorrer de solicitação do beneficiário ou de decisão judicial, até dois anos da emissão da respectiva parcela. Permanecem em aberto o canal que efetivamente formaliza a solicitação para o trabalhador formal e quais documentos são exigidos para o caso concreto. Cadastro de recurso sobre concessão ou indicação de contato pelo 158 são etapas com escopos próprios. [S3][s3] · [S5][s5] · [S18][s18]

| Necessidade após a chamada | Canal ou evidência publicamente documentada | Limite identificado |
|---|---|---|
| Consultar situação da parcela | 0800 726 0207, Portal Cidadão e app Benefícios Sociais CAIXA, referenciado em material da instituição como CAIXA Trabalhador. O FAQ também lista Carteira de Trabalho Digital e Portal Emprega Brasil | O encaminhamento a um canal específico pelo áudio ainda não foi confirmado |
| Identificar crédito digital e movimentar recursos | CAIXA Tem, se houver crédito na conta digital gerida pelo aplicativo | Sua pertinência depende da modalidade de pagamento |
| Esclarecer concessão, valor, recurso ou requerimento | Canais do MTE, Gov.br, Carteira de Trabalho Digital e 158 para orientação conforme escopo divulgado | Fila que recebe reemissão e eventual transferência direta do 0207 para o MTE seguem em aberto |
| Tratar cadastro de Senha Cidadão em lotérica | 111, conforme instrução específica da página do Cartão do Cidadão. A lista geral de telefones apresenta o 111 como atendimento Bolsa Família | A diferença entre as duas páginas pode desorientar. O escopo efetivo do menu e a rota para senha bloqueada requerem teste |
| Registrar reclamação sobre o atendimento ou serviço da Caixa | SAC Caixa 0800 726 0101, com funcionamento contínuo divulgado na página de atendimento, nos serviços indicados | Tratar reclamações e consultar parcela são funções distintas. A integração entre filas e protocolos permanece em aberto |
| Buscar atendimento acessível | 0800 726 2492 e rota Libras divulgada pela Caixa, conforme o canal e a necessidade | Falta verificar equivalência funcional para o Seguro-Desemprego e orientação dentro da própria URA |

Fontes do quadro de encaminhamentos. [S1][s1] · [S2][s2] · [S5][s5] · [S8][s8] · [S9][s9] · [S10][s10] · [S18][s18] · [S21][s21] · [S22][s22]

A divisão de atribuições só é útil ao trabalhador quando a resposta identifica a próxima ação. Se a parcela está emitida e o dinheiro não chegou à conta indicada, a informação decisiva é o estado ou a modalidade do pagamento. Se a questão é concessão, a interface de referência é o MTE. Se o problema é usar uma credencial para sacar, a condição de acesso naquele ponto da rede é a questão operacional. A diferença de escopos está documentada. O recontato decorrente de uma orientação incompleta é um risco cuja incidência continua por medir. [S1][s1] · [S3][s3] · [S5][s5] · [S6][s6] · [S9][s9]

## Seção 4 — Registro consolidado de lacunas operacionais

| ID | Etapa | Questão pendente | Evidência que permitiria resolver |
|---|---|---|---|
| L01 | 1 | Árvore, teclas ou voz, erros de navegação, caminho e disponibilidade da função em feriados | Árvore versionada da URA e testes em janela ordinária e feriado |
| L02 | 2 | Exigência e método de autenticação, CPF/NIS/PIS, credencial, base cadastral, tentativas e recuperação | Procedimento da Caixa, tela ou roteiro de teste anonimizado e matriz de campos por canal |
| L03 | 3 | Mensagens e relação com emissão, crédito, rejeição, saque e devolução | Dicionário de status, scripts vigentes e casos rastreados nos canais |
| L04 | 4 | Uso de ACD, filas, horários por função, espera, acesso do operador e contexto da transferência | Regras de roteamento, instruções de fila e registros agregados de encaminhamento |
| L05 | 0 e 3 | Interface do programa e atualização da URA. Retorno interbancário, códigos, horários, conciliação e comunicação da contingência | Documentação de interfaces e exemplos anonimizados de emissão, TED efetivada, rejeição e rota alternativa |
| L06 | 4–5 | Protocolo, gravação, retenção, logs DTMF, quedas, continuidade e encaminhamento | Política e evidência operacional por canal e modalidade de atendimento. Avaliação do enquadramento do 0207 |
| L07 | 5 | Canal e requisitos atuais para solicitar reemissão da parcela devolvida no caso do trabalhador formal | Carta de serviço, orientação formal ou procedimento vigente do MTE |
| L08 | 1 e 5 | Equivalência dos canais acessíveis e orientação a quem não acompanha a URA por áudio | Teste com usuários com perfis distintos e validação funcional com a Caixa |
| L09 | 0 e 5 | Recuperação digital autônoma do número antes do pedido. Atribuições efetivas do 111 no cadastro ou recuperação de senha | Demonstração do fluxo digital do MTE e teste comparado das rotas 111 e 0207 |
| L10 | 1–5 | Frequência de abandono, recontato, transferência repetida, bloqueio de credencial e informação incompleta | Amostra temporal de atendimentos, indicadores de fila e desfecho e testes controlados que respeitem a LGPD |

Para validar o blueprint em campo, a unidade de observação deve ser **uma tentativa de consulta**, com registro do canal, faixa horária, etapa alcançada e resultado. A amostra de casos pode cobrir parcela ainda sem emissão identificada, TED efetivada, conta inelegível com rota alternativa, saque por Cartão do Cidadão e parcela devolvida. A comparação entre 0207 e canais digitais deve preservar horário de observação e modalidade de pagamento, pois a mesma expressão pode ter alcance distinto em cada interface. Sem observação, a validade da matriz está restrita ao desenho documental.

## Seção 5 — Fontes, divergências e atualidade da evidência

- **Calendário.** O FAQ da Caixa usa a requisição ou o saque da parcela anterior ao explicar o intervalo. O art. 12, parágrafo único, usa a emissão anterior para a sequência. A v2 toma o dispositivo como referência normativa e registra a divergência editorial como uma possível fonte de confusão sobre a data de pagamento. [S1][s1] · [S3][s3]
- **Prazo de saque e reemissão.** Os 67 dias têm como marco a disponibilização para saque. Os dois anos para reemissão contam da emissão de cada parcela. A expressão adicional da auditoria para crédito frustrado não consta no caput consultado. Um eventual marco operacional para essa transição requer confirmação própria. [S3][s3]
- **Alterações normativas.** O Portal FAT indica alterações à Resolução nº 957/2022, incluindo a Resolução nº 1.027/2025 no contexto do seguro-defeso e a nº 1.043/2026 sobre trabalhador resgatado. Os dispositivos citados para a modalidade formal são cotejados com o texto da resolução e o índice temático oficial. [S3][s3] · [S23][s23]
- **Horários, nomenclaturas e canais.** A ressalva de feriados da Agência Digital tem escopo próprio. O 111 aparece como Bolsa Família na lista geral e como rota de instruções sobre Senha Cidadão na página do cartão. O aplicativo de consulta é divulgado como Benefícios Sociais CAIXA na página atual do produto, enquanto o endereço e outros materiais da Caixa trazem o nome CAIXA Trabalhador. A página atual do MTE para o 158 é a referência de consulta para disponibilidade desse canal. [S1][s1] · [S2][s2] · [S9][s9] · [S18][s18] · [S21][s21] · [S22][s22]
- **Controles do programa no TCU.** O Acórdão 135/2024-Plenário examinou janeiro de 2018 a junho de 2022. O Acórdão 1.769/2026-Plenário, no monitoramento, registrou cumprimento integral de parte das determinações e recomendações, cumprimento parcial de outros itens e continuidade do acompanhamento. No item 9.1.1, identificou como não cumprida a determinação do subitem 9.1.2 do acórdão original. Esses elementos permitem atualizar o contexto de governança do programa. Um nexo com dificuldade de consulta, atraso ou falha de autenticação no 0207 depende de evidência que relacione o achado à chamada e ao caso analisado. [S15][s15] · [S16][s16]

## Seção 6 — Resposta individual às 18 falhas da auditoria

O quadro registra uma decisão principal por item, com a localização da alteração e a evidência que a sustenta. Quando a correção de um item confirma apenas parte do mecanismo sugerido, a parte restante aparece na coluna de resposta ou na seção 4.

| Falha | Decisão | Resposta na v2, evidência e ponto em aberto |
|---|---|---|
| F1.1 — Origem do número de requerimento | **(a) Corrigida** | Seções 1 e 3, etapa 0. O texto inclui transmissão eletrônica pelo Empregador Web, requerimento e acompanhamento digitais. Mantém a atribuição documentada do empregador de fornecer o documento. Recuperação autônoma do número antes de requerer pelo eSocial, Gov.br ou CTPS Digital permanece em aberto. [S5][s5] · [S7][s7] · [S19][s19] |
| F1.2 — Feriados e horários da central | **(b) Defendida com evidência** | Seções 3, etapa 1, e 5. Os horários gerais do 0207 coincidem com os publicados. A exclusão expressa de feriados se refere à Agência Digital, em outro bloco da página. O horário do 0207 em feriados está marcado como pendente e o SAC foi explicitamente identificado. [S2][s2] · [S10][s10] |
| F1.3 — Devolução e reemissão | **(a) Corrigida** | Seções 2, 3, etapa 5, e 5. A v2 explicita 67 dias da disponibilização para saque, retenção excepcional justificada, as duas vias de reemissão e dois anos da emissão de cada parcela. O segundo marco sugerido para contar os 67 dias em crédito frustrado carece de amparo no caput consultado. [S3][s3], art. 21 |
| F1.4 — Arts. 66 e 67 e prestação de contas | **(a) Corrigida** | Seções 1–3. Incluídos a remuneração contratual e o critério de apuração mensal da tarifa do art. 66, além do relatório final do art. 67, com prazo de até 90 dias. A gratuidade para o trabalhador é atribuída ao art. 20. [S3][s3] |
| F2.1 — Poupança Social Digital na contingência | **(a) Corrigida** | Seções 2 e 3, etapa 3. Incluídos conta Caixa localizada, uso ou abertura automática de Poupança Social Digital quando cabível, critérios publicados e outras formas de recebimento. Notificação e regras internas do redirecionamento seguem em aberto. [S3][s3] · [S6][s6] · [S8][s8] |
| F2.2 — Liquidação interbancária e retorno | **(a) Corrigida** | Etapa 3. Identificados a TED divulgada, a instituição destinatária, confirmação ou rejeição a investigar e a diferença para o retorno institucional Caixa–MTE. Infraestrutura interna de liquidação, arquivos, códigos, conciliação e prazo de atualização da URA ficam em L05. [S3][s3] · [S6][s6] |
| F2.3 — Protocolo, gravação e logs | **(c) Pendente** | Etapas 4–5 e L06 explicitam os controles, o regime de protocolo e guarda de gravações do SAC e sua relevância para investigação. A hipótese de protocolo em toda chamada, gravação integral da URA e logs DTMF carece de confirmação para o 0207. [S13][s13] · [S14][s14] |
| F2.4 — ACD, cadastros e Senha Cidadão | **(c) Pendente** | Etapas 2 e 4, L02 e L04. Foram incluídos o cadastro e as credenciais nos contextos efetivamente demonstrados e a hipótese técnica de distribuição automática. Falta demonstrar bases consultadas, parâmetros e Senha Cidadão na URA, bem como fila, transferência e uso do ACD. [S2][s2] · [S9][s9] · [S21][s21] · [S22][s22] |
| F3.1 — Marco de atendimento ao usuário e SAC | **(a) Corrigida** | Seção 2. Incluídos Lei nº 13.460/2017, Decreto nº 9.094/2017, Decreto nº 13.135/2026 e revogação do Decreto nº 11.034/2022. A incidência das obrigações de SAC sobre a consulta do benefício no 0207 permanece questão de enquadramento. [S11][s11] · [S12][s12] · [S13][s13] |
| F3.2 — LGPD e sigilo bancário | **(a) Corrigida** | Seção 2 e etapa 2. Incluídos necessidade, segurança, prevenção e sigilo, vinculados à proteção de dados individualizados. Campos exatos, credenciais e arquitetura precisam de evidência operacional. [S14][s14] · [S20][s20] |
| F3.3 — Evidências percebidas pelo usuário | **(a) Corrigida** | Etapas 0–5. Incluídos documento e número do requerimento, TRCT contextual, aparelho e teclado quando aplicável, cartão, senha como credencial, extrato, comprovante de saque e telas digitais. Protocolo é evidência quando gerado e fornecido. [S5][s5] · [S6][s6] · [S8][s8] · [S9][s9] · [S13][s13] |
| F3.4 — Canais digitais da Caixa | **(a) Corrigida** | Etapas 3 e 5. Identificados app Benefícios Sociais CAIXA/CAIXA Trabalhador, Portal Cidadão e CAIXA Tem, com seus escopos. A frequência com que a URA recomenda cada canal permanece em aberto. [S1][s1] · [S8][s8] · [S21][s21] · [S22][s22] |
| F4.1 — Conta inelegível | **(a) Corrigida** | Etapa 3. Conta-salário, conjunta e de titularidade divergente entram como impedimentos da conta indicada. A etapa que rejeita, o momento da contingência e a eventual ausência de notificação aguardam validação. [S3][s3] · [S5][s5] · [S6][s6] |
| F4.2 — Falta de cartão ou senha para saque | **(a) Corrigida** | Etapa 5. Explicitada a barreira quando aquela retirada depende do cartão e da senha e incluídas alternativas documentadas conforme o caso. Fluxo exato de recuperação de senha bloqueada segue aberto. [S6][s6] · [S9][s9] |
| F4.3 — Confusão entre centrais | **(a) Corrigida** | Etapas 1 e 5. Mapeados 0207, 111, SAC 0101 e 158. Divergência entre as duas páginas Caixa sobre o 111 foi registrada juntamente com a necessidade de medir encaminhamento errado e recontato. [S1][s1] · [S2][s2] · [S9][s9] · [S10][s10] · [S18][s18] |
| F4.4 — Acessibilidade do atendimento | **(a) Corrigida** | Etapas 1 e 5. A barreira de navegação sonora foi incluída, com 2492 e Libras como rotas publicadas. A equivalência para consulta do benefício, o direcionamento pelo 0207 e o resultado para diferentes perfis seguem em L08. [S10][s10] · [S11][s11] · [S13][s13] |
| F5.1 — Achado histórico do TCU como falha atual | **(a) Corrigida** | Retirado da coluna de falhas atuais da jornada e contextualizado na seção 5, com o Acórdão de monitoramento nº 1.769/2026. O elo causal com a operação da URA permanece em aberto. [S15][s15] · [S16][s16] |
| F5.2 — Fonte de requerimento na autenticação | **(a) Corrigida** | A etapa 2 usa fontes específicas da Caixa para descrever os contextos em que CPF, NIS e credenciais aparecem. A carta do MTE fundamenta requerimento, acompanhamento e condições bancárias nas etapas correspondentes. O mecanismo do 0207 segue em L02. [S1][s1] · [S2][s2] · [S5][s5] · [S9][s9] · [S21][s21] · [S22][s22] |

**Fechamento.** A revisão responde a 18 itens, com 15 correções incorporadas, uma defesa documental e dois itens cuja verificação operacional permanece pendente. As questões decisivas para completar o blueprint são observar a identificação na URA, testar a consulta de parcelas em situações financeiras distintas e confirmar se o atendimento fornece um próximo passo executável, inclusive pelas rotas acessíveis.

## Referências documentais

| ID | Referência | Evidência usada |
|---|---|---|
| S1 | Caixa, [FAQ do Seguro-Desemprego][s1] | Consulta, 0207, canais digitais, atribuições do MTE, pagamento e calendário divulgado |
| S2 | Caixa, [Telefones da Caixa][s2] | Escopos, números, horários gerais e apresentação do 111 |
| S3 | Portal FAT/MTE, [Resolução CODEFAT nº 957/2022][s3] | Concessão, calendário, pagamento, devolução, reemissão, financiamento, lotes e prestação de contas |
| S4 | Presidência da República, [Lei nº 7.998/1990][s4] | Base do Seguro-Desemprego, FAT e CODEFAT |
| S5 | MTE, [Solicitar o Seguro-Desemprego][s5] | Documento do empregador, jornada digital, condições da conta e modalidades de recebimento |
| S6 | Caixa, [Seguro-Desemprego][s6] | Modalidades de crédito, TED, biometria, agência e rede de saque |
| S7 | MTE, [Empregador Web][s7] | Transmissão eletrônica do requerimento pelo empregador |
| S8 | Caixa, [FAQ da Poupança Social Digital no Seguro-Desemprego][s8] | Conta digital, condições para abertura e movimentação |
| S9 | Caixa, [Cartão do Cidadão e Senha Cidadão][s9] | Cartão e senha no saque, orientação de cadastramento e referência ao 111 |
| S10 | Caixa, [Atendimento e acessibilidade][s10] | SAC, canais de acessibilidade e serviço em Libras |
| S11 | Câmara dos Deputados, [Lei nº 13.460/2017][s11] | Direitos dos usuários dos serviços públicos e Carta de Serviços |
| S12 | Presidência da República, [Decreto nº 9.094/2017][s12] | Simplificação do atendimento, obtenção de informações e Carta |
| S13 | Câmara dos Deputados, [Decreto nº 13.135/2026][s13] | Incidência, vigência, revogação, atendimento, acessibilidade, protocolo e guarda no SAC |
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

[s1]: https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/Paginas/default.aspx
[s2]: https://www.caixa.gov.br/atendimento/telefones-app/Paginas/default.aspx
[s3]: https://portalfat.mte.gov.br/wp-content/uploads/2022/09/Resolucao-no-957-de-21-de-setembro-de-2022.pdf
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
[s16]: https://pesquisa.apps.tcu.gov.br/doc/acordao-completo/1769/2026/Plen%C3%A1rio
[s17]: https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2020/lei/l14075.htm
[s18]: https://www.gov.br/trabalho-e-emprego/pt-br/assuntos/inspecao-do-trabalho/acesso-a-informacao/central-alo-trabalho-158
[s19]: https://portalfat.trabalho.gov.br/programas-e-acoes-2/seguro-desemprego-2/modalidades/seguro-desemprego-formal/
[s20]: https://www.planalto.gov.br/ccivil_03/leis/lcp/lcp105.htm
[s21]: https://www.caixa.gov.br/appcaixatrabalhador
[s22]: https://www.caixa.gov.br/atendimento/canais-digitais/acesso-aplicativos/Paginas/default.aspx
[s23]: https://portalfat.trabalho.gov.br/resolucoes-2/resolucoes-por-assunto/seguro-desemprego/
