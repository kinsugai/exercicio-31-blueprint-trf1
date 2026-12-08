# Diagrama AS-IS — consulta pública do PJe de segundo grau do TRF1

**Autor: Kin Modesto Sugai.** Síntese elaborada com apoio do Codex/OpenAI em 07/12/2026, depois das seis decisões da entrevista e atualizada com as seis justificativas textuais adicionais do aluno. Derivado exclusivamente dos atores, etapas, camadas, exceções e pontos de atenção de [C_blueprint_asis.md](C_blueprint_asis.md).

O consumidor é o advogado, com número conhecido, usando o canal público. A jornada está formulada por suas ações; não inclui peticionamento, assinatura, acesso autenticado ou outros graus/sistemas.

```mermaid
flowchart TD
    subgraph Usuario["Ações do Cidadão/Usuário — advogado"]
        E1["E1 Reconhecer necessidade e conferir número"]
        E2["E2 Localizar o portal"]
        E3["E3 Escolher consulta pública de segundo grau"]
        E4["E4 Informar número e pesquisar"]
        E5["E5 Examinar resultado e andamento"]
        E6["E6 Verificar acesso ao documento relacionado"]
        DISP{"Documento disponível publicamente? — distinção analítica"}
        ACESSO["Acessar documento quando oferecido"]
        E7["E7 Encerrar ou buscar orientação"]
        BUSCA["Procurar canais pelo portal — percurso voluntário H"]
        DOC["Orientação documental: destinatário e rota final ND"]
        FIM["Encerrar consulta ou registrar objetivo parcialmente atendido"]
    end

    subgraph Frente["Frontstage — acima da Linha de Visibilidade"]
        PORTAL["Portal institucional do TRF1"]
        PJE["Consulta pública do PJe de segundo grau"]
        SUP["Canal de suporte ao PJe — assistente virtual e equipe agrupados"]
    end

    subgraph Fundo["Backstage — abaixo da Linha de Visibilidade"]
        PROC["H: processar requisição e preparar informação disponibilizável"]
        TRI["H: triagem interna do atendimento"]
    end

    subgraph Suporte["Processos de Suporte — abaixo da Linha de Interação Interna"]
        TI["Gestão e operação de TI do TRF1"]
        UNI["Unidade judiciária responsável pelo processo"]
        JUD["Autoridade judicial competente"]
        CNJ["CNJ — contexto de padronização numérica"]
    end

    E1 -->|"necessidade definida; número já conhecido"| E2
    E2 -->|"localiza acesso ao serviço"| E3
    E3 -->|"seleciona modalidade e grau"| E4
    E4 -->|"solicita e passa a examinar a resposta disponível"| E5
    E5 -->|"procura o documento relacionado"| E6
    E6 -->|"verifica disponibilidade; mensagem efetiva ND"| DISP
    DISP -->|"sim"| ACESSO
    ACESSO -->|"objetivo atendido"| E7
    DISP -->|"não: limite documental não é defeito por si"| E7
    E7 -->|"se satisfeito, encerra"| FIM
    E7 -.->|"H: se precisar de orientação, inicia busca"| BUSCA
    BUSCA -->|"advogado consulta entradas institucionais"| PORTAL
    BUSCA -.->|"H: dúvida documental; destino não comprovado"| DOC
    DOC -->|"limite do mapeamento; sem resposta garantida"| FIM
    BUSCA -.->|"dificuldade técnica: entrada documentada em F3/F5"| SUP

    E2 -->|"acessa página"| PORTAL
    E3 -->|"usa opções e link do portal"| PORTAL
    E4 -->|"informa critério e solicita pesquisa"| PJE
    PJE -->|"informação apresentada; retorno concreto ND"| E5
    E6 -->|"verifica o que o canal expõe"| PJE
    PJE -.->|"H: processamento invisível"| PROC
    PROC -.->|"H: prepara resposta; implementação ND"| PJE
    SUP -.->|"D2: triagem interna hipotética"| TRI
    TRI -.->|"H: sustenta eventual resposta percebida; sem SLA"| SUP

    TI -.->|"H: sustentação continuada do canal"| PROC
    TI -.->|"H: sustentação técnica do atendimento"| TRI
    JUD -.->|"H: decisões anteriores ao ato de consulta"| UNI
    UNI -.->|"H: registros previamente produzidos; sem atualização instantânea"| PROC
    CNJ -.->|"contexto normativo prévio; sem ação por busca"| PROC

    FP3["FP3 prioritário — H: ausência de resultado interpretada como inexistência"]
    FP4["FP4 prioritário — H: limite documental confundido com defeito"]
    FP2["FP2 — D: divergência documental 19/20 dígitos; impacto H"]
    FP1["FP1 — H: canal ou grau inadequado"]
    FP5["FP5 — H: dificuldade técnica; não incidente comprovado"]
    FP6["FP6 — H: não identificar o canal adequado"]
    E3 -.->|"ponto de atenção"| FP1
    E4 -.->|"ponto de atenção"| FP2
    E5 -.->|"D6: risco de interpretação"| FP3
    E6 -.->|"D6: risco de interpretação"| FP4
    PJE -.->|"H: pode interromper o percurso"| FP5
    FP5 -.->|"H: pode motivar contato voluntário"| E7
    BUSCA -.->|"ponto de atenção"| FP6
    E5 -.->|"H: se não localizar, reconfere grau e número"| E3

    classDef prioritario fill:#fff1d6,stroke:#8a5500,stroke-width:2px,color:#222;
    class FP3,FP4 prioritario;
```

## Como ler as relações e as três linhas

- **Linha de Interação:** separa as ações do advogado das interfaces de frontstage. As setas rotuladas mostram quem acessa o portal, solicita pesquisa, percebe resposta ou inicia contato.
- **Linha de Visibilidade:** separa frontstage e backstage nos agrupamentos. O advogado percebe interface e eventual resposta; processamento e triagem são H, sem observação interna (**D2**).
- **Linha de Interação Interna:** separa backstage e dependências de suporte. TI, unidade judiciária, autoridade judicial e CNJ não executam ação nova a cada busca (**D3**).

As setas contínuas expressam a sequência analítica e os pontos de contato descritos no blueprint; não comprovam teste ponta a ponta. As pontilhadas identificam hipóteses, dependências ou pontos de atenção conforme o rótulo. **D** significa descrição documental, **H** hipótese/risco e **ND** não determinado. E1 não aciona frontstage ou backstage. Os agrupamentos são camadas, não atores adicionais.

O losango de disponibilidade é uma distinção do modelo, **não uma tela ou mensagem observada**. O ramo de documento não disponível mantém a busca de orientação de D4/D5, com destinatário ND. A seta para o portal representa ação voluntária do advogado; não há transferência automática de dados nem promessa de atendimento pela secretaria ou Ouvidoria. A entrada técnica F3/F5 é distinguida da dúvida documental. Resultado e documento não disponível são os riscos interpretativos priorizados em **D6**, sem ocorrência ou frequência medidas.

Os sete códigos E1–E7 correspondem às colunas do blueprint (**D1**). Os passos auxiliares de abrir documento, procurar canais e encerrar detalham E6/E7 e não acrescentam novas etapas principais nem serviços. Os seis pontos de atenção têm os mesmos identificadores e estatutos do blueprint. Fontes e pendências são as da pesquisa v3 e da matriz; não há novo diagnóstico jurídico, arquitetura interna presumida ou proposta To-Be neste diagrama.

Nas justificativas adicionais, o aluno associou FP3/FP4 ao risco de não obter acesso legítimo e aos aspectos de confidencialidade, integridade e disponibilidade. Essa motivação está registrada no blueprint e no transcript; não representa constatação de incidente de segurança. O ramo de orientação é opcional, pois o advogado pode não ter a dúvida presumida pelo modelo.
