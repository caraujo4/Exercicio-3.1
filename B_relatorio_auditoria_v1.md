# Relatório de Auditoria Técnica e Operacional (v1)

**Objeto Auditado:** `B_relatorio_assistente_v1.md` (*Investigação operacional AS-IS — Seguro-Desemprego na URA do CAIXA Cidadão*)  
**Linha de Base de Referência:** `C_mapa_atores.md` (*Parte C — Mapa de atores do atendimento ao Seguro-Desemprego*) e diretrizes do prompt de *Deep Research*.  
**Escopo da Auditoria:** Verificação de precisão factual, completude das camadas de bastidor (*backstage* e suporte), cobertura normativa, identificação de pontos de falha (*fail points*), qualidade das evidências e consistência das inferências.

---

## Sumário Executivo da Auditoria

O relatório produzido pelo assistente apresenta boa disciplina metodológica ao evitar invenções sobre o script interno da URA e ao separar lacunas operacionais de fatos confirmados. Contudo, sob critérios rigorosos de engenharia de serviços públicos e auditoria operacional, o documento apresenta **18 falhas substanciais** distribuídas entre cinco eixos críticos:

1. **Erros factuais e imprecisões conceituais (4 falhas):** confusão sobre quem fornece o número do requerimento ao trabalhador na era digital (empregador vs. sistema MTE/Empregador Web), generalização incorreta de horário da central sem ressalva de feriados, omissão de mecanismos legais de reemissão automática prevista no próprio artigo citado, e supressão do art. 67 da Resolução CODEFAT nº 957/2022 que constava na linha de base.
2. **Etapas de bastidor (*backstage* e suporte) omitidas (4 falhas):** ausência do fluxo operacional de abertura automática de Poupança Social Digital (CAIXA Tem) quando o crédito em conta indicada falha ou não é informado; omissão do processamento e compensação interbancária (TED/DOC/PIX/STR) para instituições financeiras destinatárias; omissão da rotina de registro de protocolo, gravação de chamadas e logs de URA; e omissão da camada de triagem/roteamento por ACD (*Automatic Call Distribution*) e consulta de senha/cadastro NIS/CPF.
3. **Evidências físicas e normativos relevantes omitidos (4 falhas):** ausência completa do marco regulatório federal de atendimento ao usuário e SAC (**Lei nº 13.460/2017**, **Decreto nº 9.094/2017**, **Decreto nº 11.034/2022** e o recém-vigente **Decreto nº 13.135/2026**, aplicável em dezembro de 2026), além da **Lei Geral de Proteção de Dados — LGPD (Lei nº 13.709/2018)** para validação de identidade na URA; omissão do **Cartão Social / Cartão Cidadão**, **Senha Cidadão**, **comprovante de protocolo** e **formulário de Requerimento do Seguro-Desemprego** como evidências físicas tangíveis; e omissão de canais digitais oficiais da própria Caixa (**App Caixa Trabalhador** e **Portal Cidadão Caixa**) como evidências/interfaces de contorno.
4. **Pontos de falha (*fail points*) não identificados (4 falhas):** falha na compensação bancária por divergência de titularidade ou tipo de conta não elegível (conta-salário/conta conjunta) gerando redirecionamento silencioso para saque ou Poupança Social Digital; bloqueio ou ausência de **Senha Cidadão** impedindo o trabalhador de concluir o saque mesmo quando a URA confirma parcela liberada; conflito de canais entre **0800 726 0207 (CAIXA Cidadão)**, **111 (Atendimento Caixa ao Cidadão / Cartão Social)** e **0800 726 0101 (SAC Caixa)**; e barreiras de acessibilidade na URA para pessoas com deficiência auditiva ou de fala.
5. **Inferências mal-suportadas e fontes fracas/deslocadas (2 falhas):** uso de auditoria histórica do TCU (2018–2022) sobre elegibilidade e contratação da Dataprev para sustentar falha na etapa pré-chamada sem demonstrar nexo causal com a operação atual de dezembro de 2026; e atribuição de fontes genéricas de requerimento (`[S5]`) para tentar cobrir a etapa de autenticação telefônica da Caixa (`Etapa 2`), mascarando a ausência de busca específica sobre autenticação no CAIXA Cidadão (como uso de CPF/NIS e Senha Cidadão).

---

## Detalhamento das Falhas Identificadas

### Categoria 1 — Erros Factuais e Imprecisões Normativas/Operacionais

#### F1.1 — Generalização incorreta sobre o fornecimento do número do requerimento pelo empregador
* **Trecho citado (Seção 1, Tabela de Atores, linha "Trabalhador formal", e Seção 3, Etapa 0, item 6):**
  > *"Entrada: Número de requerimento fornecido pelo empregador e necessidade de conhecer a situação do pagamento"*  
  > *"Atores e repasses: empregador fornece o número do requerimento ao trabalhador. O trabalhador requer ao MTE."*
* **Justificativa:** A redação trata a entrega física do formulário pelo empregador como única entrada, ignorando que, desde a implantação do **Empregador Web** e da integração com o eSocial/Carteira de Trabalho Digital, o empregador transmite a comunicação de dispensa eletronicamente ao MTE, e o trabalhador pode recuperar o requerimento diretamente no **Portal Gov.br / Carteira de Trabalho Digital** sem depender de formulário físico entregue pela empresa. Para um relatório datado de dezembro de 2026, descrever o fluxo exclusivamente como entrega física pelo empregador retrata um modelo legado incompleto.

#### F1.2 — Omissão da ressalva de feriados e da natureza diferenciada dos serviços no horário do CAIXA Cidadão
* **Trecho citado (Seção 3, Etapa 1, item 3):**
  > *"Frontstage: atendimento eletrônico anunciado pela Caixa 24 horas por dia. Para atendimento humano geral, a Caixa divulga segunda a sexta, das 8h às 21h, e sábado, das 10h às 16h."*
* **Justificativa:** Na página institucional oficial de Telefones da Caixa (`[S2]`), o horário humano do CAIXA Cidadão (0800 726 0207) possui a ressalva expressa **"exceto feriados"** (ou funcionamento restrito em feriados nacionais), dado operacional essencial para um *Service Blueprint AS-IS*, pois determina indisponibilidade do transbordo humano em dias úteis que coincidam com feriados. Além disso, o relatório não diferencia o atendimento do **0800 726 0207** do **SAC Caixa (0800 726 0101)**, que opera 24 horas por dia com atendentes humanos para reclamações e cancelamentos.

#### F1.3 — Omissão da hipótese de reemissão por decisão judicial e imprecisão sobre a contagem de devolução no art. 21 da Resolução CODEFAT nº 957/2022
* **Trecho citado (Seção 2, Tabela de Normativos, linha "Resolução CODEFAT nº 957/2022, arts. 20–21", e Seção 3, Etapa 5, item 4):**
  > *"Após 67 dias da disponibilização para saque, cabe devolução ao FAT, ressalvada a hipótese excepcional. O prazo de reemissão é contado da emissão de cada parcela"*  
  > *"Para parcela devolvida, a reemissão depende da hipótese prevista no art. 21, § 2º."*
* **Justificativa:** O texto não explicita o conteúdo normativo real do art. 21 e de seus parágrafos: (a) a devolução ao FAT ocorre após 67 dias contados da disponibilização para saque (ou da data prevista para o pagamento quando não efetivado o crédito em conta); (b) o **§ 2º** do art. 21 estabelece expressamente **duas vias** de reemissão no prazo decadencial de **até 2 anos** contados da data de emissão de cada parcela: **solicitação administrativa do beneficiário** ou **decisão proferida pelo Poder Judiciário**. Ao resumir como "depende da hipótese prevista no art. 21, § 2º" sem informar o prazo de 2 anos nem as condições, o relatório omite a regra operacional que define se o trabalhador ainda tem direito à reemissão após o desligamento.

#### F1.4 — Supressão injustificada do art. 67 da Resolução CODEFAT nº 957/2022 presente na linha de base
* **Trecho citado (Seção 1, Tabela de Atores, linha "Caixa Econômica Federal", e Seção 2, Tabela de Normativos):**
  > *"[S3], arts. 64–65, estabelece os repasses"*  
  > *"Resolução CODEFAT nº 957/2022, arts. 64–65 | Suprimento, lotes e retorno"*
* **Justificativa:** O mapa de atores anexo (`C_mapa_atores.md`, linha "Caixa Econômica Federal") citava explicitamente os **"arts. 20, 21 e 64–67"** da Resolução CODEFAT nº 957/2022. O relatório auditado suprimiu os **arts. 66 e 67** sem justificar a exclusão. O art. 66 trata da gratuidade/remuneração dos serviços bancários prestados pelo agente pagador, e o art. 67 disciplina obrigações formais de prestação de contas e encaminhamento de informações pelo agente pagador ao MTE — dispositivos diretamente ligados à camada de processos de suporte entre Caixa e MTE.

---

### Categoria 2 — Etapas de Bastidor (*Backstage* e Processos de Suporte) Omitidas

#### F2.1 — Omissão do fluxo de contingência financeira: abertura automática de Poupança Social Digital (CAIXA Tem)
* **Trecho citado (Seção 1, linha "Instituições financeiras destinatárias", e Seção 3, Etapa 0 e Etapa 3):**
  > *"Ordem de crédito, quando a conta indicada for elegível à operação | Crédito ao beneficiário quando realizado. Tratamento técnico da rejeição permanece em aberto"*
* **Justificativa:** Conforme documentado nas próprias páginas oficiais da Caixa (`[S1]` e `[S8]`) e no mapa de atores (`C_mapa_atores.md`), quando o trabalhador não informa conta bancária no requerimento ou quando o crédito na conta indicada é rejeitado/inviável, a operacionalização da Caixa prevê o direcionamento para **Poupança Social Digital (movimentada via CAIXA Tem)**, quando elegível/aberta automaticamente em nome do CPF do beneficiário, ou a disponibilização para saque presencial com Cartão Social. O relatório trata o crédito em conta apenas como "outras instituições financeiras" ou "saque", omitindo o processo de bastidor da Caixa de abertura/vinculação da Poupança Social Digital como canal padrão de liquidação.

#### F2.2 — Omissão da etapa de compensação interbancária e retorno de rejeição (TED/DOC/STR/PIX)
* **Trecho citado (Seção 3, Etapa 3, itens 4 e 5):**
  > *"Backstage: o fluxo institucional distingue emissão, registro de pagamento e devolução. A forma como o canal lê e traduz esses eventos permanece em aberto."*  
  > *"Processos de suporte: lotes, registros do agente pagador e sistema informatizado de retorno."*
* **Justificativa:** Entre o recebimento do lote autorizado pelo MTE e a efetivação do pagamento, existe uma etapa crítica de bastidor da Caixa como agente pagador: a **liquidação interbancária** junto às instituições financeiras destinatárias e o **processamento de arquivos de retorno bancário** (crédito efetivado vs. crédito estornado/rejeitado por divergência de CPF, agência/conta encerrada ou conta-salário). Essa etapa explica o intervalo temporal (*lag*) entre o status "Emitida" nos sistemas do MTE e a disponibilidade real do recurso, sendo indispensável no *backstage* de um *Service Blueprint AS-IS*.

#### F2.3 — Omissão da rotina de registro de protocolo, gravação de chamadas e trilhas de auditoria da central
* **Trecho citado (Seção 3, Etapa 4, item 5, e Etapa 5, item 4):**
  > *"Processos de suporte: tecnologia de distribuição de chamadas e ferramentas do operador ainda por identificar."*  
  > *"Backstage: fora da chamada, o pagamento ou a devolução segue o fluxo institucional."*
* **Justificativa:** Todo atendimento telefônico em centrais bancárias e de serviços públicos federais possui processos obrigatórios de bastidor e suporte: geração de **identificador único da chamada/protocolo**, **gravação integral da voz** (com guarda mínima obrigatória) e **registro de logs de navegação DTMF** na URA. O relatório menciona a falta de confirmação de protocolo no *frontstage* (Etapa 5), mas omite completamente a existência desses processos no *backstage* e nos processos de suporte.

#### F2.4 — Omissão da camada de autenticação/consulta cadastral da Caixa (Base NIS/PIS, Cadastro Cidadão e Senha Cidadão)
* **Trecho citado (Seção 3, Etapa 2, itens 4 e 5):**
  > *"Backstage: possíveis validações cadastrais devem ser mapeadas apenas após identificação do fluxo real."*  
  > *"Processos de suporte: sistema de identidade ou cadastro permanece por determinar."*
* **Justificativa:** Ainda que os parâmetros exatos da árvore de URA dependam de confirmação, é fato público e documentado pela própria Caixa que a base cadastral utilizada para pagamento e consulta de benefícios trabalhistas é o **Cadastro NIS/PIS** vinculado ao **CPF** e à **Senha Cidadão** (usada tanto no Portal Cidadão quanto no atendimento telefônico 0800 726 0207 / 111). Omitir o Cadastro NIS/PIS e a base de Senha Cidadão nos processos de suporte da Etapa 2 deixa o *backstage* artificialmente vazio.

---

### Categoria 3 — Evidências Físicas e Normativos Relevantes Omitidos

#### F3.1 — Omissão integral da legislação federal de atendimento ao cidadão e SAC (Lei nº 13.460/2017, Decreto nº 9.094/2017 e Decreto nº 13.135/2026)
* **Trecho citado (Seção 2, Quadro de Normativos Aplicáveis — integralidade da tabela):**
  > *A tabela lista apenas a Lei nº 7.998/1990 e a Resolução CODEFAT nº 957/2022.*
* **Justificativa:** O relatório analisa uma central telefônica de atendimento ao cidadão operada por empresa pública federal (Caixa), mas omite completamente os normativos que regem a operação de canais de atendimento e telefonia:
  * **Lei nº 13.460/2017** (Código de Defesa do Usuário de Serviços Públicos — arts. 5º, 6º e 7º: direito à informação precisa, linguagem simples, integração entre órgãos para evitar peregrinação do usuário e obrigatoriedade da Carta de Serviços);
  * **Decreto nº 9.094/2017** (simplificação do atendimento ao público e dispensa de exigências redundantes);
  * **Decreto nº 11.034/2022** e o **Decreto nº 13.135/2026** (vigente desde 2 de novembro de 2026 — anterior à data de referência do relatório, dezembro de 2026 — que estabelece regras sobre disponibilidade de URA 24x7, horário mínimo de atendimento humano, tempos máximos de espera, vedação de publicidade na espera, transferência única e obrigatoriedade de retorno em caso de queda de ligação).

#### F3.2 — Omissão da Lei Geral de Proteção de Dados — LGPD (Lei nº 13.709/2018) na Etapa de Autenticação
* **Trecho citado (Seção 2 e Seção 3, Etapa 2):**
  > *Nenhuma menção à LGPD ou normas de sigilo bancário/cadastral.*
* **Justificativa:** A Etapa 2 trata da solicitação de dados pessoais (CPF, NIS, data de nascimento, senha) para liberar informações financeiras e trabalhistas por telefone. A **Lei nº 13.709/2018 (LGPD)** — especialmente os arts. 6º (princípios da necessidade e segurança) e 46 (medidas de segurança técnicas e administrativas) — e a **Lei Complementar nº 105/2001** (sigilo bancário) são os normativos que obrigam a Caixa a autenticar o cidadão antes de informar dados de parcelas e contas, explicando o porquê da existência da Etapa 2 no *Service Blueprint*.

#### F3.3 — Omissão de evidências físicas e tangíveis fundamentais da jornada
* **Trecho citado (Seção 3, Etapas 0 a 5, item 2 "Evidências percebidas"):**
  > *Cita apenas "número do requerimento", "número publicado" e "divulgação pública dos canais".*
* **Justificativa:** Em um *Service Blueprint*, "evidências físicas/tangíveis" (*physical evidence*) incluem todos os artefatos com os quais o usuário interage para acionar ou concluir o serviço. O relatório omitiu:
  * **Cartão Social / Cartão Cidadão** e **Senha Cidadão** (instrumentos físicos indispensáveis para saque em lotéricas, correspondentes Caixa Aqui e terminais de autoatendimento);
  * **Comprovante de Requerimento do Seguro-Desemprego / Termo de Rescisão do Contrato de Trabalho (TRCT)**;
  * **Aparelho telefônico (fixo ou móvel) e teclado DTMF**;
  * **Comprovante de saque / extrato bancário / tela dos aplicativos complementares** (**App Caixa Trabalhador**, **App CAIXA Tem**, **Portal Cidadão Caixa** e **Carteira de Trabalho Digital**).

#### F3.4 — Omissão dos canais digitais oficiais da própria Caixa como interfaces de contorno/evidência
* **Trecho citado (Seção 3, Etapa 0, item 3, e Etapa 5, item 3):**
  > *"Frontstage: portal e Carteira de Trabalho Digital como interfaces anteriores ou paralelas à chamada."*  
  > *"Em novo contato, aparecem 158, Carteira de Trabalho Digital, Gov.br, agendamento presencial e canais Caixa, conforme o assunto."*
* **Justificativa:** O relatório cita genericamente "canais Caixa", mas omite explicitamente os dois aplicativos oficiais da Caixa dedicados à consulta de parcelas do Seguro-Desemprego: o **App Caixa Trabalhador** e o **Portal Cidadão (`cidadao.caixa.gov.br`)**, além do **App CAIXA Tem**. Na operação atual da Caixa, a própria URA frequentemente orienta o usuário a consultar esses aplicativos específicos, sendo eles peças-chave na arquitetura multicanal AS-IS.

---

### Categoria 4 — Pontos de Falha (*Fail Points*) Não Identificados

#### F4.1 — Falha de liquidação bancária por conta inelegível (conta-salário, conta conjunta ou titularidade divergente)
* **Trecho citado (Seção 3, Etapa 3, item 7):**
  > *"Um crédito rejeitado é uma hipótese de processamento e não comprova devolução ao FAT nem uma mensagem de URA com esse nome."*
* **Justificativa:** Embora mencione a hipótese de "crédito rejeitado", o relatório não identifica o **fail point operacional clássico e documentado** nas orientações do MTE/Gov.br (`[S5]`/`[S9]`): quando o trabalhador informa no requerimento uma **conta-salário**, **conta conjunta** ou conta com **divergência de CPF/titularidade**, o banco destinatário recusa o crédito. Na prática, o trabalhador vê a parcela como "emitida" no sistema do MTE, mas o dinheiro não cai na conta informada e é redirecionado para saque presencial ou Poupança Social Digital sem notificação ativa clara, gerando chamadas frustradas ao 0800 726 0207.

#### F4.2 — Bloqueio de acesso ao benefício por ausência, esquecimento ou bloqueio da Senha Cidadão / Cartão Social
* **Trecho citado (Seção 3, Etapa 5, item 7):**
  > *"Em parcela disponível para saque, uma orientação insuficiente pode contribuir para perda da janela inicial de recebimento e necessidade de pedir reemissão."*
* **Justificativa:** O relatório deixa de apontar um *fail point* crítico pós-consulta: mesmo quando a URA confirma que a parcela está liberada para saque, o trabalhador sem conta bancária elegível **não consegue sacar em lotéricas ou correspondentes Caixa Aqui** se não possuir **Cartão Social** ou se sua **Senha Cidadão** estiver bloqueada/não cadastrada (exigindo deslocamento presencial a uma agência Caixa com documento com foto).

#### F4.3 — Fragmentação e conflito entre centrais telefônicas da própria Caixa (0800 726 0207 vs. 111 vs. 0800 726 0101)
* **Trecho citado (Seção 3, Etapa 4 e Etapa 5):**
  > *Trata exclusivamente do 0800 726 0207 e do 158 (MTE).*
* **Justificativa:** Na operação telefônica da Caixa, há sobreposição funcional entre o **CAIXA Cidadão (0800 726 0207)**, o **Atendimento CAIXA ao Cidadão (111)** (historicamente usado para serviços de Cartão Social, senha e benefícios sociais) e o **SAC Caixa (0800 726 0101)** (único canal telefônico 24x7 para reclamações formais sobre falhas de pagamento). A ausência de direcionamento claro entre esses três números internos da Caixa constitui um *fail point* real de navegação e retenção de demanda.

#### F4.4 — Barreiras de acessibilidade na URA para pessoas com deficiência auditiva ou de fala
* **Trecho citado (Seção 3, Etapa 1, item 7):**
  > *"Pontos de falha: risco plausível: dificuldade de localizar a opção ou repetir passos de menu pode gerar desistência."*
* **Justificativa:** O relatório ignora o *fail point* de acessibilidade em interfaces exclusivamente audíveis (URA DTMF/voz): trabalhadores com deficiência auditiva ou de fala não conseguem utilizar o 0800 726 0207 sem conhecer ou ser direcionados ao canal específico da Caixa para Deficientes Auditivos e de Fala (**0800 726 2492**), exigência legal prevista tanto na Lei nº 13.460/2017 quanto nos decretos do SAC.

---

### Categoria 5 — Inferências Mal-Suportadas e Fontes Fracas / Deslocadas

#### F5.1 — Uso de auditoria histórica do TCU (2018–2022) para sustentar falha operacional atual na Etapa 0 sem nexo causal direto
* **Trecho citado (Seção 3, Etapa 0, item 7, e Seção 5, último parágrafo):**
  > *"Pontos de falha: falha documentada no programa, a montante da URA: o TCU apontou fragilidades nos controles de elegibilidade e na governança da contratação com a Dataprev."*  
  > *"O acórdão e o relatório do TCU sustentam falhas históricas no programa, no recorte auditado de janeiro de 2018 a junho de 2022. A persistência das falhas após as determinações não foi verificada nesta versão."*
* **Justificativa:** O próprio autor reconhece na Seção 5 que os dados do Acórdão TCU nº 135/2024 referem-se ao período de **2018 a junho de 2022** e que sua persistência não foi verificada. Ainda assim, na Etapa 0, classifica esse achado como **"falha documentada no programa"** para um relatório AS-IS datado de **dezembro de 2026** (mais de quatro anos após o período auditado), sem verificar acórdãos de monitoramento posteriores. Além disso, fragilidades na governança contratual da Dataprev ou concessão indevida de benefício não explicam diretamente falhas de consulta de parcelas na URA da Caixa.

#### F5.2 — Uso de fonte de escopo incorreto (`[S5]`) na Etapa 2 para encobrir falha de busca sobre mecanismos de autenticação da Caixa
* **Trecho citado (Seção 3, Etapa 2, item 8):**
  > *"Fontes e escopo: [S1] e [S2] atestam a oferta do canal. [S5] descreve o requerimento no MTE, com escopo distinto de uma autenticação por telefone da Caixa."*
* **Justificativa:** Citar a página de requerimento do MTE (`[S5]`) como fonte da Etapa 2 (*Identificação ou autenticação na URA da Caixa*) é metodologicamente impróprio, pois o próprio texto admite que a fonte tem escopo distinto. O assistente deixou de consultar fontes públicas primárias da própria Caixa sobre **autenticação no CAIXA Cidadão / Portal Cidadão / Cartão Social** (como manuais de atendimento, relatórios de gestão/ouvidoria da Caixa ou páginas de cadastro de Senha Cidadão), que documentam o uso de **CPF, NIS/PIS e Senha Cidadão** como chaves de identificação nos canais de benefícios sociais da instituição.