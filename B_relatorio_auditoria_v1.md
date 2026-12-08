### Auditoria v1 — Pesquisa inicial PJe/TRF1 (Tarefa 3.1 AS-IS)

A v1 organiza bem o recorte documental, evita falsas certezas sobre o bastidor e rotula hipóteses e fail points com transparência. Contudo, apresenta falhas reais de estruturação para o Service Blueprint AS-IS:

**A1 — Mapeamento incompleto das cinco camadas e evidências físicas/digitais**

- Trecho literal: "As evidências percebidas são páginas, campos, links, mensagens e informações exibidas, incluindo artefatos digitais no sentido do service blueprint."
- Problema: O texto mistura evidências digitais da interface com a noção geral de artefato sem separar evidências físicas (como intimação impressa ou documento pessoal) de evidências digitais (telas, formulários, comprovantes ou mensagens de erro), nem consolida explicitamente as cinco camadas (evidências físicas/digitais, ações do usuário, frontstage, backstage e processos de suporte).
- Correção ou evidência necessária: Estruturar as cinco camadas de forma explícita e registrar capturas ou descrições reais das telas, campos, mensagens e documentos físicos/digitais observados no fluxo.

**A2 — Definição ambígua das linhas do Service Blueprint**

- Trecho literal: "A linha de visibilidade deve separar o que o cidadão percebe dessas operações supostas. A linha de interação separa a ação do usuário da resposta do serviço; a linha interna distingue operação do canal e sustentação técnica."
- Problema: A v1 introduz uma "linha interna" não padronizada no Service Blueprint clássico e não define a linha que separa bastidor e processos de suporte, deixando fronteiras operacionais imprecisas entre interface pública, processamento do PJe, unidade judiciária e TI.
- Correção ou evidência necessária: Adotar nomenclatura precisa para linha de interação, linha de visibilidade e linha de suporte (entre bastidor e processos de suporte), validando cada fronteira com evidência documental ou registro da operação real.

**A3 — Subutilização do referencial normativo já listado na base**

- Trecho literal: "Também deverá distinguir informação pública, dados básicos e acesso à íntegra, sem converter referências normativas ainda não conferidas em certeza jurídica."
- Problema: A seção de fontes já cita a Resolução CNJ 121/2010 (`S5`), mas a seção 5 trata a distinção entre informação pública, dados básicos e acesso à íntegra como pendência genérica sem apontar qual critério normativo deve ser conferido nem registrar o que a fonte consultada efetivamente contém além do HTTP 403.
- Correção ou evidência necessária: Extrair do texto integral da Resolução CNJ 121/2010 e de normativos correlatos vigentes do CNJ/TRF1 os critérios de publicidade e restrição de dados processuais para confrontá-los com o comportamento observado na consulta.

**A4 — Lacuna de verificação operacional na transição para o atendimento**

- Trecho literal: "S6 indica um canal de atendimento ao usuário do PJe; não foi verificado se a consulta transfere automaticamente dados para esse canal."
- Problema: A v1 aponta a dúvida sobre transferência automática de dados ao canal de atendimento, mas não especifica o que observar na operação do portal e do formulário para confirmar se há passagem de parâmetros, abertura de chamado ou apenas redirecionamento estático.
- Correção ou evidência necessária: Inspecionar links, parâmetros e telas do canal de atendimento indicado em `S6` e `S3` durante o teste do fluxo AS-IS para comprovar o mecanismo real de acionamento.

---

Proveniência registrada pelo Codex: resposta integral real do Gemini em 07/12/2026, modo Auto, sem identificação exata da versão do modelo na interface. Conversa: https://gemini.google.com/app/f54312c73e785314 . A v1 foi enviada integralmente. A normalização acima é apenas de Markdown. O auditor não declarou acesso direto às fontes. Suas recomendações são analisadas criticamente na v2; não substituem o enunciado da disciplina.
