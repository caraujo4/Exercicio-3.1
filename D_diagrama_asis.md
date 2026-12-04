# Parte D — Diagrama AS-IS do Seguro-Desemprego

O trabalhador formal já solicitou o benefício e liga para consultar a situação de uma parcela. A tentativa vai da discagem ao desligamento, mesmo com a dúvida em aberto.

```mermaid
flowchart TD
    anterior["Solicitar o benefício e identificar<br/>a necessidade de consulta<br/>Trabalhador formal solicita ao MTE"]

    subgraph chamada["Ligação · Trabalhador formal"]
        discar["Discar para o CAIXA Cidadão"]
        procurar["Procurar a consulta do Seguro-Desemprego"]
        pede_id{"A URA solicita identificação?<br/>L02"}
        identificar["Identificar-se, se solicitado<br/>(condicional)"]
        consultar["Consultar a parcela e interpretar a resposta"]
        oferece_humano{"Há acesso a atendimento humano<br/>nessa função? (L04)"}
        buscar_humano["Buscar atendimento humano,<br/>se houver acesso nessa função<br/>(condicional)"]
        atendente["Atendente do CAIXA Cidadão"]
        desligar["Desligar"]
    end

    central["Caixa como operadora da central<br/>URA do CAIXA Cidadão · 0800 726 0207"]
    risco["Risco plausível · Resposta ambígua sobre a parcela<br/>Emissão, crédito efetivado ou valor disponível para saque"]

    subgraph suporte["Processos de suporte · Fora da sequência da chamada"]
        mte["MTE"]
        pagador["Caixa como agente pagador"]
        sistema["Sistema do programa"]
        origem["Fonte e atualização dos dados da URA<br/>A confirmar (L05a)"]
    end

    subgraph posterior["Interface após o desligamento"]
        recontato["Buscar outro canal, se necessário"]
        nova_consulta["Caixa · CAIXA Cidadão<br/>Nova consulta de parcela"]
        orientacao["MTE · Alô Trabalho 158<br/>Orientação sobre concessão ou reemissão"]
        reclamacao["SAC Caixa<br/>Reclamação"]
    end

    anterior -->|Pedido já feito| discar
    discar --> procurar
    discar -->|Liga para o 0800| central
    central -. menu a confirmar L01 .-> procurar
    procurar -. se localizar a consulta .-> pede_id
    pede_id -. se pedir .-> identificar
    pede_id -. sem pedido .-> consultar
    identificar -. informa dado e prossegue .-> consultar
    central -. resposta a confirmar L03 .-> consultar
    consultar -. possível ambiguidade .-> risco
    consultar -. verifica se há opção .-> oferece_humano
    oferece_humano -. sem acesso .-> desligar
    oferece_humano -. se houver opção .-> buscar_humano
    buscar_humano -. eventual transferência .-> atendente
    buscar_humano -. se encerrar a espera .-> desligar
    atendente -. após orientação .-> desligar

    mte -->|Envia lotes| pagador
    pagador -->|Informa pagos e não pagos| sistema
    consultar -. origem a confirmar .-> origem

    desligar -. por iniciativa própria .-> recontato
    recontato -. consultar parcela .-> nova_consulta
    recontato -. pedir orientação .-> orientacao
    recontato -. reclamar .-> reclamacao

    classDef condicional fill:#eef3fb,stroke:#42638a,stroke-dasharray:5 3,color:#162b45
    classDef alerta fill:#fff3d6,stroke:#9a6410,color:#513505
    class pede_id,identificar,oferece_humano,buscar_humano,atendente,origem condicional
    class risco alerta
```

**Legenda.** Setas contínuas indicam a sequência de referência da chamada ou repasses documentados. Setas tracejadas indicam caminhos condicionais, lacunas operacionais, iniciativas opcionais do trabalhador ou o risco plausível destacado. A fonte dos dados da URA permanece em aberto (L05a). Um novo contato depende da iniciativa do trabalhador.

[Service Blueprint AS-IS da Parte C](C_blueprint_asis.md)
