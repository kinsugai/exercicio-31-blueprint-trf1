# Service Blueprint AS-IS — consulta pública do PJe de segundo grau do TRF1

**Autor: Kin Modesto Sugai.** Elaborado com apoio do Codex/OpenAI em 07/12/2026, a partir da pesquisa v3 e de duas auditorias reais pelo Gemini. A entrevista teve seis rodadas de escolha e seis complementações com justificativas em texto do aluno. O diagrama derivado está em [D_diagrama_asis.md](D_diagrama_asis.md).

## Serviço, consumidor e limites

Serviço: consulta pública de processo eletrônico de segundo grau do Tribunal Regional Federal da 1ª Região, iniciada no portal institucional por número conhecido. O consumidor principal é o **advogado**, conforme a tarefa 2.1. A camada metodológica “Ações do Cidadão/Usuário” corresponde aqui às ações desse advogado. O objetivo é acompanhar o andamento e acessar o documento relacionado quando publicamente disponível; autenticação profissional, peticionamento, assinatura, outros sistemas e primeiro grau ficam fora.

Este AS-IS é uma **reconstrução documental com hipóteses localizadas**, não uma observação integral da execução. Os links e as orientações institucionais são documentados; a interface atual de pesquisa e seus resultados não foram operados. A tentativa de abertura do PJe no navegador mostrou título e página sem conteúdo útil no ambiente; isso não comprova indisponibilidade geral. Não houve acesso a autos reais, dados privados, servidores ou atendimento.

**Legenda:** **D** = descrição documental, com fonte; **H** = hipótese funcional, percurso analítico ou risco; **ND** = não determinado; **NA** = não aplicável à etapa. A orientação F2 é histórica, de 02/12/2024. A escolha do aluno decide a representação, sem comprovar funcionamento interno. As sete etapas foram mantidas separadas por **D1, rodada 1**.

## Matriz de cinco camadas, sete etapas e três linhas divisórias

| Camada / Etapa | E1 Reconhecer a necessidade e conferir o número | E2 Localizar o portal | E3 Escolher consulta pública de segundo grau | E4 Informar número e pesquisar | E5 Examinar resultado e andamento | E6 Verificar acesso ao documento relacionado | E7 Encerrar ou buscar orientação |
|---|---|---|---|---|---|---|---|
| **Evidências Físicas (inclui digitais)** | Referência já disponível, formato ND; não se presume intimação impressa | D: página do portal e acesso à consulta [F1/F2] | D: opções separadas por grau e modalidade [F1] | D histórica: campo e comando de pesquisa [F2]; máscara atual ND | D histórica: resultado e detalhes [F2]; conteúdo/mensagem concreta ND | D: limites documentais descritos em F2; link, ícone e mensagem atuais ND | D: páginas de entrada de atendimento [F3/F5]; resposta ou protocolo efetivo ND |
| **Ações do Cidadão/Usuário — advogado** | Define a necessidade de acompanhamento e confere o número conhecido | Localiza o portal institucional do TRF1 | Seleciona o canal público de segundo grau | Informa o número e solicita a pesquisa | Examina a informação disponível, sem equiparar ausência de resultado a inexistência | Verifica disponibilidade e tenta acessar o documento quando oferecido; distingue limitação de defeito | Encerra quando atendido ou procura voluntariamente canais pelo portal; busca suporte técnico ou orientação documental conforme a dificuldade |
| **— Linha de Interação —** | Serviço ainda não acionado | Ação de acesso ↔ navegação apresentada | Escolha ↔ opções de canal/grau | Solicitação ↔ interface de consulta | Leitura ↔ informação apresentada | Tentativa ↔ disponibilidade apresentada | Contato iniciado pelo advogado ↔ atendimento percebido, se houver |
| **Frontstage — visível** | NA: nenhuma interface do serviço acionada | D: portal apresenta navegação [F1/F2] | D: opções e link para consulta pública [F1] | D histórica: formulário e solicitação [F2]; validação/mensagem atual ND | D histórica: exibição de resultado/detalhes [F2]; retorno concreto ND | Disponibilização documental descrita historicamente [F2]; comportamento específico de acesso ou limitação ND | Portal e entradas institucionais; canal de suporte ao PJe agrega interface do assistente virtual e equipe na representação; resposta percebida somente se acionado [F3/F5, D2/D5] |
| **— Linha de Visibilidade —** | Não cria interação onde não há serviço acionado | Separa a página visível da sua entrega técnica | Separa opções visíveis do mecanismo de encaminhamento | Separa entrada/resposta visíveis do processamento interno | Separa informação apresentada da seleção/preparação da resposta | Separa disponibilidade percebida de regras internas não verificadas | Separa interface e resposta percebidas da hipótese de triagem interna [D2] |
| **Backstage — invisível** | NA: nenhuma requisição nova ao serviço | H: entrega da página; implementação ND | ND: encaminhamento técnico não inspecionado | H: processar requisição e selecionar registros disponibilizáveis; sem arquitetura presumida | H: preparar resposta a partir de registros existentes; sem atualização instantânea presumida | H: disponibilização conforme configuração de exposição; regras efetivas ND | H: triagem interna do atendimento [D2]; não se presume chamado, protocolo ou transferência automática de dados |
| **— Linha de Interação Interna —** | Sem acionamento novo de suporte | Operação da página ↔ sustentação estrutural | Encaminhamento ↔ manutenção dos canais | Processamento ↔ sustentação técnica e padrão prévio | Preparação da resposta ↔ registros previamente produzidos | Exposição ↔ documentos e configurações anteriores | Triagem hipotética ↔ sustentação do canal; equipes/responsáveis internos ND |
| **Processos de Suporte** | NA para ação nova; origem da referência ND | H: gestão e operação de TI do TRF1 sustenta o portal; atribuições específicas ND | H: manutenção de links e canais; divisão de tarefas ND | H: TI sustenta o PJe; CNJ como contexto prévio de padronização numérica [F4]; sem atuação do CNJ por busca | H: unidade judiciária responsável pelo processo e autoridade judicial competente produzem/registram informação anteriormente; TI sustenta [D3] | H: produção anterior de documentos e sustentação técnica; responsabilidades/configurações concretas ND [D3] | H: sustentação do canal de suporte ao PJe; destinatário e competência da dúvida documental ND; sem atribuição presumida à unidade de bastidor |
| **⚠ Fail points e pontos de atenção** | Nenhuma falha empiricamente observada | FP5: dificuldade técnica, H | FP1: canal/grau inadequados, H | FP2: divergência documental 19/20 dígitos, D; impacto na consulta H. FP5, H | **FP3: interpretar ausência de resultado como inexistência, H — destaque D6** | **FP4: confundir documento não disponível com defeito, H — destaque D6. Restrição legítima não é falha** | FP6: não identificar o canal adequado, H; FP5, H. Sem prazo, fila ou resolução garantidos |

A camada de suporte representa **dependências anteriores ou continuadas**, não ações disparadas a cada busca (**D3, rodada 3**). Unidade judiciária e autoridade judicial são papéis distintos; não se presume aprovação judicial da consulta. CNJ não recebe pesquisas individuais. O canal de suporte agrupa interface e equipe apenas para representação, preservando papéis distintos; não se afirma que formem uma única unidade administrativa nem que o assistente virtual utilize IA.

## Bifurcações e relação entre etapas e atores

O advogado percorre E1–E5 com portal e consulta pública do PJe. Em E6, o documento disponível pode ser acessado e a consulta encerrada. Se o documento desejado não estiver disponível publicamente, o objetivo pode permanecer parcialmente atendido e o advogado busca orientação em E7 (**D4, rodada 4**). A mensagem ou o motivo concreto da indisponibilidade documental são ND; não se infere sigilo, defeito ou direito de acesso apenas desse resultado.

Em E7, a busca de canais pelo portal é **voluntária e analítica**, sem transferência automática (**D5, rodada 5**). Para dificuldade técnica, existe entrada documentada de atendimento PJe via assistente virtual [F3/F5]; cobertura específica e resolução são ND. Para dúvida documental, o advogado procura canal de orientação; **o destinatário específico permanece ND**. Essa busca e seu limite aparecem com relações explícitas no diagrama, sem fingir um handoff comprovado a secretaria ou Ouvidoria.

Um resultado não localizado pode motivar reconferência de número, grau e canal (retorno analítico a E3/E4). Uma dificuldade técnica pode interromper o caminho e motivar E7. Esses ramos são H, sem incidente observado. Não são propostas de novo recurso, novas integrações ou redesenho To-Be.

## Registro de fail points e prioridade do diagnóstico

| ID | Ponto de atenção | Evidência e efeito possível |
|---|---|---|
| FP1 | Escolher grau/modalidade inadequados | H em E3; pode levar a canal diferente do objetivo, sem ocorrência medida |
| FP2 | Divergência sobre a quantidade de dígitos | D entre F2, que menciona dezenove, e F4, que descreve vinte. Causa e impacto operacional H/ND; não se corta um dígito nem se atribui a divergência a zeros iniciais sem prova |
| **FP3 — prioritário** | Interpretar ausência de resultado como inexistência do processo | H em E5; pode encerrar prematuramente a busca. Não há usuário observado nem frequência estimada |
| **FP4 — prioritário** | Confundir documento não disponível publicamente com defeito | H interpretativa em E6; limitação legítima não é falha do serviço por si. Mensagens e motivos concretos ND |
| FP5 | Dificuldade técnica interromper a consulta | H; página sem conteúdo útil no ambiente de pesquisa não demonstra incidente de produção |
| FP6 | Não identificar o canal adequado de orientação | H em E7; destinatário documental ND não equivale à prova de inexistência de atendimento |

**Prioridade escolhida pelo aluno em D6, rodada 6:** interpretação do resultado e do documento não disponível. Essa prioridade é analítica; não indica que FP3/FP4 tenham maior frequência ou gravidade medidas que FP2 ou FP5. Todos os demais pontos permanecem identificados.

**Justificativa fornecida pelo aluno no complemento 6/6:** o usuário pode ficar sem acesso a documentos aos quais deveria ter acesso, preocupação que ele relaciona a confidencialidade, integridade e disponibilidade. Essa razão reforça a atenção ao acesso legítimo e à continuidade da busca, preservando o sigilo. Não se constatou direito de acesso em caso concreto nem incidente de segurança; a ausência de documento público, isoladamente, não comprova comprometimento dos três aspectos.

## Rastreabilidade das seis decisões

| Decisão | Aplicação concreta |
|---|---|
| D1 | Sete etapas, com localizar portal e escolher canal em colunas distintas. Justificativa do aluno: são ações distintas; reuni-las pode confundir mais do que otimizar a experiência. Avaliação de modelagem, sem teste de usabilidade |
| D2 | Interface/resposta em frontstage; triagem interna como H no backstage de E7. Justificativa do aluno: frontstage é a interface com que o usuário interage, distinguida da triagem interna. O funcionamento concreto da triagem não foi observado |
| D3 | Dependências técnicas, judiciais e normativas distribuídas na camada de suporte, sem ação nova por busca. Justificativa do aluno: o usuário não deve precisar conhecer a divisão interna de repartições para procurar atendimento. Isso não equipara as competências dessas unidades |
| D4 | Bifurcação de E6 entre documento disponível e necessidade de orientação, sem rotular restrição como defeito. Justificativa do aluno: o documento pode ser sigiloso, em vez de estar indisponível por falha técnica. Possibilidade explicativa, sem diagnóstico de caso concreto |
| D5 | Busca voluntária de canais pelo portal; distinção entre suporte técnico e orientação documental ND. Justificativa do aluno: o advogado pode não ter a dúvida presumida; a necessidade de buscar atendimento não deve ser imposta pelo modelo |
| D6 | Destaque de FP3/FP4 como riscos interpretativos não observados. Justificativa do aluno: possível falta de acesso legítimo a documentos, relacionada por ele a confidencialidade, integridade e disponibilidade. Sem incidente ou direito concreto comprovados |

Perguntas, escolhas e justificativas textuais: [C_grill_transcript.md](C_grill_transcript.md), em ordem cronológica, com respostas originais e sínteses do assistente identificadas separadamente. Evidências, tratamentos de auditoria e limitações: [B_relatorio_assistente_v3.md](B_relatorio_assistente_v3.md). As pesquisas históricas foram preservadas; esta matriz incorpora a entrevista e sua complementação.

## Fontes e pendências

- [F1 — TRF1, Consulta Processual](https://www.trf1.jus.br/trf1/processual/consulta-processual): canais e graus, acesso textual em 07/12/2026.
- [F2 — TRF1, orientação de consulta de 02/12/2024](https://www.trf1.jus.br/trf1/noticias/justica-a-um-clique-saiba-como-consultar-seus-processos-no-trf1-de-forma-on-line-): fluxo histórico, limites documentais e orientação numérica divergente; não teste atual.
- [F3 — TRF1, Assistente Virtual](https://www.trf1.jus.br/trf1/servicos/assistente-virtual) e [F5 — orientação técnica PJe](https://www.trf1.jus.br/trf1/noticias/confira-dicas-para-utilizar-melhor-a-nova-versao-do-pje-e-evitar-problemas-de-rotina-): entradas de atendimento documentadas, sem teste de encaminhamento.
- [F4 — CNJ, Numeração Única](https://www.cnj.jus.br/programas-e-acoes/numeracao-unica/): evidência indireta de conteúdo indexado oficial retornado por busca em 07/12/2026; abertura direta falhou.

Permanecem ND: máscara e mensagens atuais do PJe; causa da divergência numérica; destinatário da dúvida documental; operação do handoff; divisão interna de competências e configuração efetiva de exposição. A norma consolidada não foi conferida integralmente; não se oferece conclusão jurídica de acesso. A carta de relatório de indisponibilidade é um serviço distinto, não uma etapa obrigatória desta jornada. Essas pendências limitam o diagnóstico e não foram preenchidas com entrevistas ou observações fictícias.
