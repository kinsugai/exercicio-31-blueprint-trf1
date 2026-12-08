# Entrevista decisória — tarefa 3.1, Service Blueprint AS-IS

Aluno: Kin Modesto Sugai. Entrevistador: Codex/OpenAI. Início: 07/12/2026. Contexto: `B_relatorio_assistente_v3.md`, posterior a duas auditorias reais do Gemini.

Estado: seis rodadas concluídas em 07/12/2026. Nenhuma resposta da tarefa 2.1 é apresentada como rodada desta entrevista. As perguntas estão normalizadas a partir das apresentações no chat, com preservação do sentido e das opções; as seis respostas do aluno estão transcritas literalmente. D1–D6 fundamentam o blueprint e o diagrama finais.

**Atualização após a prévia:** o avaliador não pontuou a entrevista por respostas somente numéricas. Iniciada complementação com justificativas em texto do próprio aluno, uma pergunta por vez. As escolhas e respostas originais abaixo são preservadas; nenhuma justificativa será atribuída ao aluno sem que ele a forneça.

Método: adaptação da entrevista adversarial descrita como `/grill-me` no enunciado, conduzida neste chat, uma pergunta por vez. Não se declara execução de skill instalada nem sessão do Claude Code. A entrevista decide a modelagem acadêmica; não comprova operação interna, vigência normativa ou mensagens efetivas da interface.

## Contexto herdado e proposta apresentada para decisão

O serviço já escolhido na 2.1 é consulta pública do PJe de segundo grau do TRF1, a partir do portal institucional, com número conhecido e advogado como usuário principal. O objetivo inclui andamento e documento relacionado disponível publicamente, com busca de orientação quando necessário. Mantêm-se as fronteiras de canal público, sem peticionamento ou autenticação.

A pesquisa v3 propôs sete etapas: E1 Reconhecer a necessidade e conferir o número; E2 Localizar o portal; E3 Escolher consulta pública de segundo grau; E4 Informar número e pesquisar; E5 Examinar resultado e andamento; E6 Verificar acesso ao documento relacionado; E7 Encerrar ou buscar orientação. A decomposição foi aceita na rodada 1 e detalhada nas decisões posteriores.

Os atores/componentes de contexto são: advogado; portal institucional do TRF1; consulta pública do PJe de segundo grau; canal de suporte ao PJe (assistente virtual institucional do TRF1 e equipe de suporte agrupados na representação); unidade judiciária responsável pelo processo; autoridade judicial competente; gestão e operação de TI do TRF1; CNJ. Camadas e fronteiras serão decididas nesta entrevista. A ausência de destinatário confirmado para dúvida sobre documento será preservada como pendência, sem atribuir competência por suposição.

## Rodada 1 — decomposição das etapas (concluída)

**Codex:** No blueprint, você prefere manter “localizar o portal” e “escolher a consulta pública de segundo grau” como duas etapas separadas, permitindo destacar a escolha do canal, ou reuni-las em uma única etapa de acesso?

Opções apresentadas:

1. Manter separadas: sete etapas no total.
2. Reunir em “acessar o canal correto”: seis etapas no total.

**Aluno:** 1

**Decisão D1:** manter E2 Localizar o portal e E3 Escolher consulta pública de segundo grau separadas, resultando nas sete etapas candidatas E1–E7 descritas no contexto. A separação permite localizar o risco de escolher canal/grau inadequado em E3. A decisão é de modelagem e não certifica o comportamento atual da interface.

## Rodada 2 — linha de visibilidade no atendimento (concluída)

**Codex:** No atendimento, a interface e a resposta percebida pelo advogado ficam no frontstage. Como representar a triagem interna, que não foi observada na pesquisa?

Opções apresentadas:

1. Incluí-la no backstage como hipótese funcional, claramente identificada.
2. Marcar o backstage do atendimento como não determinado, sem descrever a triagem.

**Aluno:** 1

**Decisão D2:** interface e resposta percebidas pelo advogado ficam no frontstage. A triagem interna do atendimento entra no backstage como hipótese funcional identificada, sem afirmar equipe específica, abertura de chamado, prazo ou transferência automática. A Linha de Visibilidade separa a experiência percebida dessa operação interna hipotética.

## Rodada 3 — processos de suporte e contexto (concluída)

**Codex:** Como distribuir as dependências que sustentam a consulta na camada Processos de Suporte?

Opções apresentadas:

1. Incluir TI, produção anterior de registros pela unidade judiciária e autoridade judicial, e padronização numérica pelo CNJ, como dependências de contexto; sem ação nova a cada busca e com hipóteses identificadas.
2. Incluir apenas a sustentação técnica de TI nessa camada e explicar as dependências judiciais e normativas em notas externas à matriz.

**Aluno:** 1

**Decisão D3:** incluir na camada Processos de Suporte a sustentação de TI, a produção anterior de registros pela unidade judiciária e autoridade judicial e o contexto de padronização numérica pelo CNJ. As células indicarão dependências anteriores ou continuadas, com hipóteses funcionais e competências não verificadas explicitadas. Não haverá aprovação judicial, atualização instantânea ou atuação do CNJ presumida a cada consulta. A Linha de Interação Interna separará essas dependências do processamento de bastidor.

## Rodada 4 — bifurcação no acesso ao documento (concluída)

**Codex:** Na etapa de verificar o documento relacionado, como representar a possibilidade de ele não estar disponível publicamente?

Opções apresentadas:

1. Mostrar uma bifurcação no diagrama: acessar quando disponível ou buscar orientação quando não disponível, sem tratar a restrição como defeito e sem inventar mensagem da tela.
2. Registrar os dois resultados apenas na tabela do blueprint, mantendo o diagrama principal linear.

**Aluno:** 1

**Decisão D4:** representar no diagrama uma bifurcação em E6 Verificar acesso ao documento relacionado: acessar o documento quando disponível publicamente ou buscar orientação quando não disponível. Limitação legítima de publicidade não será rotulada como defeito; a mensagem ou o ícone efetivo do PJe continuam não determinados. A ausência de exposição pública, sozinha, não permite diagnosticar sigilo, erro técnico ou direito de acesso.

## Rodada 5 — relação com os canais de orientação (concluída)

**Codex:** Como ligar a busca de orientação aos canais do tribunal, já que o destinatário de dúvidas sobre documentos não foi confirmado?

Opções apresentadas:

1. Mostrar o advogado procurando os canais pelo portal institucional, como percurso analítico voluntário; distinguir a entrada documentada de suporte técnico e manter pendente o destinatário da dúvida documental, sem transferência automática.
2. Encerrar esse ramo em “buscar orientação — canal específico não determinado”, sem representar retorno ao portal.

**Aluno:** 1

**Decisão D5:** representar em E7 o advogado procurando voluntariamente os canais pelo portal institucional. Esse retorno é um percurso analítico de busca, não handoff automático observado nem um recurso novo proposto. A entrada de suporte técnico documentada nas fontes fica distinguida da orientação sobre acesso a documento; o destinatário e a rota final dessa dúvida permanecem não determinados. Não se presume que os dados da pesquisa sejam transmitidos ao atendimento.

## Rodada 6 — prioridade dos pontos de atenção (concluída)

**Codex — contexto apresentado:** os pontos de atenção previstos são escolha do canal, numeração, interpretação do resultado, limite documental, dificuldade técnica e busca de atendimento. Na pesquisa, correspondem a FP1 Escolha de grau/modalidade inadequados (hipótese), FP2 Divergência documental sobre a quantidade de dígitos (documentada, com impacto operacional não testado), FP3 Interpretar ausência de resultado como inexistência (risco interpretativo), FP4 Confundir documento não disponível com defeito (risco interpretativo), FP5 Dificuldade técnica interromper a consulta (risco não observado) e FP6 Não identificar o canal adequado de orientação (risco analítico). Restrição legítima não é falha por si, e não existem frequência ou duração medidas.

**Codex:** Qual ponto merece o destaque principal no diagnóstico, mantendo os demais identificados?

Opções apresentadas:

1. A divergência documentada entre dezenove e vinte dígitos na orientação de consulta.
2. A dificuldade de interpretar resultado ou documento não disponível, marcada como risco ainda não observado.

**Aluno:** 2

**Decisão D6:** destacar principalmente a dificuldade de interpretar resultado ou documento não disponível, correspondente a FP3 e FP4. O destaque é prioridade analítica escolhida pelo aluno, sem alegação de frequência, severidade medida ou ocorrência observada. FP2 permanece como divergência documental identificada; os demais riscos continuam registrados. Restrição legítima de publicidade, por si, não é falha.

## Encerramento

As seis respostas foram recebidas individualmente neste chat. O blueprint e o diagrama foram elaborados depois da resposta da rodada 6. D1 fixa as sete etapas; D2 decide a hipótese de triagem abaixo da Linha de Visibilidade; D3 distribui dependências de suporte; D4 exige bifurcação documental; D5 explicita a busca voluntária de canais, com destino documental não determinado; D6 prioriza os riscos de interpretação. A distinção entre evidência documental, hipótese, não determinado e não aplicável foi mantida. As decisões não transformam uma reconstrução documental em observação empírica do tribunal.

## Complementação da rodada 1 — justificativa (aguardando resposta)

**Codex:** Por que você prefere separar “localizar o portal” de “escolher a consulta pública de segundo grau”? Explique, em uma ou duas frases, que dificuldade ou diferença essa separação ajuda a mostrar.

**Aluno:** aguardando resposta.
