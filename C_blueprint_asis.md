# Parte C — Service Blueprint AS-IS do Seguro-Desemprego

**Recorte.** Trabalhador formal que já solicitou o Seguro-Desemprego e liga para consultar a situação de uma parcela na URA do CAIXA Cidadão (0800 726 0207). A unidade de análise é uma tentativa, da discagem ao desligamento. A dúvida pode permanecer em aberto ao fim da chamada.

**Base.** Os códigos S e L remetem, respectivamente, às fontes e às lacunas da Parte B. As decisões sobre o recorte, as camadas, os atores e o risco constam da entrevista. [Relatório da Parte B](B_relatorio_assistente_v3.md) · [Transcrição da entrevista](C_grill_transcript.md)

## Jornada da ligação

As colunas 3 e 5 representam caminhos condicionais com acesso pendente de confirmação.

| Camada ou linha | 1. Discar para o CAIXA Cidadão | 2. Procurar a consulta do Seguro-Desemprego | 3. Identificar-se, se solicitado **(condicional)** | 4. Consultar a parcela e interpretar a resposta | 5. Buscar atendimento humano, se houver acesso nessa função **(condicional)** | 6. Desligar |
|---|---|---|---|---|---|---|
| **Evidências percebidas** | Número 0800 726 0207 divulgado para acompanhamento de parcela (S1). Abertura da chamada a confirmar (L01). | Áudio de eventual opção ou aviso do menu. Conteúdo e forma de navegação a confirmar (L01). | Áudio de eventual pedido de identificação, confirmação ou erro (L02). | Áudio da resposta, se fornecida. Mensagens, dados e orientações por estado da parcela a confirmar (L03). | Eventual aviso de transferência ou voz do atendente (L04). | Fim da chamada. Mensagem final, orientação e protocolo ficam a confirmar (L06a). |
| **Ações do cidadão** | O trabalhador formal disca o 0800. | Procura a função de consulta de parcela. | Informa o dado, caso a URA o solicite. | Busca a situação da parcela e interpreta a informação que receber. | Se houver opção, seleciona atendimento humano e aguarda. Pode pedir esclarecimento se chegar ao atendente. | Encerra a tentativa com resposta, orientação parcial ou dúvida em aberto. |
| **Linha de interação** | — | — | — | — | — | — |
| **Frontstage** | A Caixa como operadora da central disponibiliza o canal. O atendimento eletrônico geral é divulgado (S1, S2). | A URA do CAIXA Cidadão apresenta eventuais opções e instruções. A rota para a consulta está em aberto (L01). | A URA solicita o dado e pode acusar confirmação ou erro, se essa etapa existir (L02). | A Caixa divulga o 0207 para acompanhamento de parcelas (S1). O que a URA efetivamente informa permanece em aberto (L03). | O atendimento humano geral está documentado (S2). Na função de consulta, a eventual opção, a transferência e a orientação do atendente do CAIXA Cidadão exigem confirmação (L04). | Eventual orientação ou protocolo de saída, pendentes de confirmação (L06a). |
| **Linha de visibilidade** | — | — | — | — | — | — |
| **Backstage** | A central da Caixa recebe a chamada. | Triagem e roteamento internos para a função, com regras a confirmar (L01). | Eventual validação interna. Dados, tentativas e forma de validação a confirmar (L02). | Obtenção da situação da parcela para responder à consulta. Sistema de origem, integração e tempo de atualização a confirmar (L05a). | Eventual encaminhamento interno a uma fila. Acesso à fila e repasse de dados e contexto ao atendente a confirmar (L04). | Registro da chamada e continuidade do contexto, se houver, a confirmar (L06a). |
| **Linha de interação interna** | — | — | — | — | — | — |
| **Processos de suporte** | Telefonia e atendimento eletrônico (S2). | Telefonia e atendimento eletrônico. Configuração da função em aberto (L01). | Eventual base cadastral e mecanismo de validação em aberto (L02). | O MTE envia lotes de Documentos de Seguro-Desemprego à Caixa como agente pagador. A Caixa informa ao sistema do programa quais documentos foram pagos ou ficaram sem pagamento (S3, arts. 64–65). Esses repasses ocorrem independentemente da chamada. | Oferta geral de atendimento humano pela central (S2). Configuração e operação da fila específica em aberto (L04). | Infraestrutura de registro e eventual continuidade entre canais em aberto (L06a). |

## Interfaces externas à ligação

| Momento | Interface | Atores e repasses | Base e lacunas |
|---|---|---|---|
| Antes da discagem | **Solicitar o benefício e identificar a necessidade de consulta** | O trabalhador formal solicita o benefício ao **MTE**. Uma dúvida sobre a situação de uma parcela do pedido já feito motiva a ligação. | O requerimento ao MTE está documentado (S5). A interface dá contexto à discagem. |
| Depois do desligamento | **Buscar outro canal, se necessário** | Por iniciativa própria, o trabalhador formal pode procurar a **Caixa** para nova consulta no **CAIXA Cidadão**, o **MTE** pelo **Alô Trabalho 158** para orientação sobre concessão ou reemissão, ou o **SAC Caixa** para reclamação. | Finalidades publicadas em S1, S2, S10 e S18. A forma de formalizar a reemissão permanece em aberto (L07). Eventual indicação ou transferência pela URA e continuidade do contexto exigem confirmação (L06a). |

## Ponto de falha potencial

| Etapa | Classificação | Base documental | Evidência necessária |
|---|---|---|---|
| **Consultar a parcela e interpretar a resposta** | **Risco plausível.** Uma resposta ambígua sobre a parcela pode deixar o trabalhador sem saber o que ocorreu e levar a novo contato. | Emissão, crédito efetivado e valor disponível para saque são eventos distintos no processo financeiro (S3, S5, S6). O conteúdo da resposta telefônica por estado segue em aberto (L03). | Para avaliar uma falha naquela chamada, documentar o estado da parcela no momento da ligação, a mensagem recebida e o desfecho para o trabalhador. A frequência de recontato segue em aberto (L10). |
