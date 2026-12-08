# Pesquisa final v3 — operação AS-IS da consulta pública do PJe/TRF1

Assistente 1: Codex/OpenAI. Data: 07/12/2026. Cadeia real: pesquisa v1 histórica → auditoria v1 pelo Gemini → pesquisa v2 → auditoria v2 pelo Gemini → esta v3. A v3 prepara a entrevista específica da tarefa 3.1; o blueprint e o diagrama finais serão produzidos depois das decisões do aluno.

## 1. Recorte e estatuto da pesquisa

Mantém-se o serviço da tarefa 2.1: consulta pública do PJe de segundo grau do TRF1, pelo portal institucional, com número conhecido e advogado como consumidor principal. O objetivo inclui andamento e documento relacionado publicamente disponível. Canal público não exige que se modele autenticação profissional, assinatura ou peticionamento; esses permanecem fora. O recorte vem de decisões reais de 04/12/2026, não de observação da operação.

Legenda de evidência: **D**, descrição documental; **H**, hipótese funcional ou risco; **ND**, não determinado; **NA**, não aplicável na etapa. A ausência de observação não autoriza preencher células com arquitetura presumida. As fontes web foram consultadas textualmente em 07/12/2026. F1 separa canal/grau; F2 é orientação histórica de 02/12/2024, cuja descrição não prova a interface atual.

Após a auditoria v2, tentamos também abrir o destino público do PJe no navegador [F8]. Houve redirecionamento para a raiz da consulta e título do serviço, mas a captura mostrou página sem conteúdo útil e a árvore acessível não expôs campos. Não inserimos número, dados pessoais ou consulta real. Essa observação limitada do ambiente não prova indisponibilidade geral. Máscara, mensagens de resultado, ícones de restrição e funcionamento do handoff continuam ND.

## 2. Preparação de matriz com correspondência completa

A sequência abaixo é **candidata**, a decidir em entrevista. Cada linha distribui explicitamente as cinco camadas por etapa. “Cidadão/Usuário” é a camada metodológica; nesta persona, as ações são do advogado. Não se presume que todos os usuários percorram a exceção de atendimento.

| Etapa candidata | Evidências Físicas/digitais | Ações do Cidadão/Usuário | Frontstage | Backstage | Processos de Suporte |
|---|---|---|---|---|---|
| E1 Reconhecer a necessidade e conferir o número | Referência previamente disponível, formato ND | Advogado define o que precisa acompanhar e confere o número conhecido | NA: serviço ainda não acionado | NA: nenhuma requisição ao serviço | NA para ação nova; origem anterior da referência ND |
| E2 Localizar o portal | D: página institucional e caminho de consulta em F1/F2 | Advogado localiza o portal institucional do TRF1 | D: portal apresenta navegação e links | H: entrega da página; implementação ND | H: sustentação do portal por TI; tarefas e equipe específica ND |
| E3 Escolher consulta pública de segundo grau | D: opções separadas em F1 | Advogado seleciona grau e modalidade pública | D: opções de consulta e acesso profissional distintas | ND: mecanismo técnico de encaminhamento não inspecionado | H: manutenção dos links/canais; divisão de responsabilidade ND |
| E4 Informar número e pesquisar | D histórica: formulário e comando de pesquisa em F2; tela atual ND | Advogado confere, informa número e solicita pesquisa | D histórica: entrada e solicitação; validação exibida atual ND | H: processar requisição e selecionar registros disponíveis; arquitetura ND | H: sustentação do PJe por TI; contexto de padrão numérico CNJ, sem ação nova do CNJ |
| E5 Examinar resultado e andamento | D histórica: resultado e detalhes em F2; retorno concreto ND | Advogado examina a informação apresentada | D histórica: apresentação de resultado/detalhes; mensagens atuais ND | H: preparar resposta a partir de registros disponibilizáveis | H: unidade judiciária e autoridade judicial como produção/registro anteriores; TI sustenta, sem atualização instantânea presumida |
| E6 Verificar acesso ao documento relacionado | D: F2 informa limitações de documentos; ícone ou mensagem atual ND | Advogado verifica se o documento desejado está disponível e tenta acessá-lo quando oferecido | Descrição histórica de documentos; comportamento específico de acesso/restrição ND | H: disponibilização conforme configuração de exposição; regras efetivas ND | H: registros/documentos previamente produzidos; configuração e suporte técnico não verificados |
| E7 Encerrar ou buscar orientação | D: páginas de entrada F3/F5; resposta efetiva ND | Advogado encerra quando satisfeito ou inicia busca de orientação conforme a dificuldade | Contato percebido, se acionado; canal de suporte ao PJe agrupa interface e equipe na representação | H: triagem interna, sem inventar protocolo ou transferência de dados | H: sustentação do canal; responsáveis internos e rota de dúvida documental ND |

**Linha de Interação:** entre ações do usuário e frontstage. **Linha de Visibilidade:** entre frontstage e backstage. **Linha de Interação Interna:** entre backstage e processos de suporte. Na etapa E1, as linhas são referências da matriz; não se inventa serviço já ativo. Em E4, uma mensagem exibida pode ser frontstage, mas o processamento que a produz é backstage; não se presume onde a validação é implementada.

## 3. Resultados, falhas e limites da experiência

O caminho principal envolve localizar canal, pesquisar, examinar andamento e verificar documento. E6 passou a “verificar acesso”, para não pressupor sucesso. Documento disponível pode ser acessado; ausência ou restrição pode limitar o objetivo sem representar defeito. Se houver dúvida, a necessidade de orientação aparece em E7; seu destinatário processual é ND. Se houver dificuldade técnica, F3/F5 documentam entrada de atendimento PJe; isso não comprova resolução nem handoff automático. Essas relações são propostas analíticas a confirmar na entrevista, sem prometer um fluxo interno.

| Fail point candidato | Etapa e tipo | Impacto/limite de interpretação |
|---|---|---|
| FP1: escolha de grau/modalidade divergente do objetivo | E3, H | Risco de consultar o canal inadequado; não falha observada |
| FP2: orientação numérica divergente | E4, D documental; impacto operacional H | F2 informa dezenove, F4 vinte; inconsistência documental comprovada, sem provar erro da interface nem sua causa |
| FP3: interpretar busca sem resultado como inexistência | E5, H | Risco de conclusão inadequada; mensagem e caso real não observados |
| FP4: confundir limite de exposição documental com defeito | E6, H interpretativa | A restrição em si não é falha; o ponto de atrito é compreender seu efeito sobre o objetivo |
| FP5: dificuldade técnica interromper a consulta | E2–E7, H | Sem medição, frequência, incidente ou causa comprovados |
| FP6: não identificar o canal de orientação adequado | E7, H | Risco analítico, relacionado à rota documental ainda ND; não comprova ausência de atendimento institucional |

Não se descreve autenticação como etapa obrigatória, não se transforma emissão de relatório de indisponibilidade em etapa do serviço e não se inventa fila ou prazo. A carta F6 trata de outro serviço, útil como contexto de investigação. Não se infere da página em branco observada que exista um incidente de produção.

## 4. Deltas motivados pela segunda auditoria

- **V2-1 — corrigido:** E1 agora tem frontstage NA e ausência de requisição explicitados. O serviço começa a ser acionado depois da necessidade do usuário.
- **V2-2 — corrigido:** matriz distribui ações, evidências, frontstage, backstage e suporte entre E1–E7. Produção de registros, decisão judicial e padronização são dependências anteriores, não operações novas em cada coluna. TI não recebe tarefas administrativas inventadas.
- **V2-3 — corrigido e parcialmente aberto:** E6 foi reformulada para verificar acesso ao documento; resultado disponível e limite documental são diferentes. Não inventamos mensagem ou ícone. A entrevista decide como representar essa bifurcação; a interface efetiva segue ND.
- **V2-4 — tratado, com defesa metodológica e pendências localizadas:** houve tentativa direta de observação F8, sem campos úteis; F4/F7 tiveram abertura direta frustrada e permanecem evidência indireta de conteúdo indexado. A origem dos dezenove dígitos, o texto normativo consolidado e o handoff real continuam ND. A recomendação de confirmá-los apenas pela entrevista não é aceita como verificação factual: o aluno pode decidir a modelagem e relatar experiência atribuída, mas sua escolha não prova vigência normativa nem funcionamento técnico. Não há necessidade de fingir fechamento dessas lacunas para produzir um diagnóstico documental limitado.

Mantêm-se os tratamentos A1–A4 da primeira rodada: camadas explicitadas; evidências digitais válidas sem intimação física presumida; nomes das linhas conforme o enunciado; norma e handoff com verificações específicas pendentes. O plano de verificação futura de A4 permanece: observar origem/destino do link, campos visíveis, necessidade de reinformar contexto e eventual comprovante, sem presumir passagem de parâmetros.

## 5. Fontes, proveniência e próximos passos

- [F1 — TRF1, Consulta Processual](https://www.trf1.jus.br/trf1/processual/consulta-processual): acesso textual direto, separação de canais e graus.
- [F2 — TRF1, orientação de 02/12/2024](https://www.trf1.jus.br/trf1/noticias/justica-a-um-clique-saiba-como-consultar-seus-processos-no-trf1-de-forma-on-line-): acesso textual direto; orientação histórica e limites de documentos, sem validar interface atual.
- [F3 — TRF1, Assistente Virtual](https://www.trf1.jus.br/trf1/servicos/assistente-virtual): temas de atendimento documentados; sem teste de triagem.
- [F4 — CNJ, Numeração Única](https://www.cnj.jus.br/programas-e-acoes/numeracao-unica/): evidência indireta de conteúdo indexado em domínio oficial; abertura direta falhou em 07/12/2026.
- [F5 — TRF1, orientação técnica PJe](https://www.trf1.jus.br/trf1/noticias/confira-dicas-para-utilizar-melhor-a-nova-versao-do-pje-e-evitar-problemas-de-rotina-): acesso textual direto, Secin e caminho de atendimento em contexto também autenticado.
- [F6 — TRF1, relatório de indisponibilidade](https://www.trf1.jus.br/trf1/carta-servicos/indisponibilidade-de-sistemas-informatizados): acesso textual direto; serviço distinto, sem evidência de incidente atual.
- [F7 — CNJ, Resolução 121/2010](https://atos.cnj.jus.br/atos/detalhar/atos-normativos?documento=92): cadastro e fragmentos históricos indexados, evidência indireta; abertura direta falhou. O cadastro indica alterações. Não se declara conferência do texto consolidado vigente.
- [F8 — Destino público de segundo grau extraído de F1](https://pje2g-consultapublica.trf1.jus.br/consultapublica/ConsultaPublica/listView.seam): tentativa textual falhou; navegador redirecionou para `/consultapublica/ConsultaPublica/`, com título do serviço e conteúdo útil não exibido no ambiente. Nenhuma pesquisa foi submetida.

Contexto anterior: [mapa de atores da tarefa 2.1](https://github.com/kinsugai/exercicio-21-mapa-trf1), com decisões reais do aluno. Método e requisitos: tutorial 3.1 local, especialmente entregáveis, entrevista e formato da matriz. A futura entrevista terá pelo menos seis rodadas reais e decidirá etapas, linhas, suporte, bifurcações e fail points. Seu transcript deverá ser cruzado com todos os atores e etapas finais. O resultado será um AS-IS documental com limites explícitos, sem redesenho To-Be.

## 6. Complementação após a primeira prévia, em 07/12/2026

O meta-prompt foi esclarecido para pedir explicitamente normativos aplicáveis e evidências físicas/digitais por etapa. Sua aplicação nesta pesquisa é limitada pela evidência disponível: o padrão de numeração descrito pelo CNJ em F4 relaciona-se a E4, à entrada do critério e ao contexto de suporte normativo, sem provar a máscara local. A Resolução CNJ 121/2010, identificada em F7, é referência para a investigação de publicidade e acesso em E5/E6; como o texto consolidado e a configuração local não foram conferidos integralmente, não se declara regra vigente específica nem direito concreto de acesso. Isso mantém o tratamento pendente de A3/V2-4, em vez de transformar a exigência da rubrica em conclusão jurídica sem fonte suficiente.

Quanto às evidências, páginas e opções de E2/E3 estão descritas na página institucional F1; formulário, resultado e documentos de E4–E6 são descrições históricas de F2. Campos, mensagens de erro, ícones de restrição e documentos concretamente retornados permanecem ND. E7 tem entradas de atendimento documentadas em F3/F5, mas nenhum recibo, protocolo ou resposta efetiva observado. Em E1, a referência já conhecida é artefato de formato ND, sem intimação impressa presumida. A matriz explicita essa distribuição. Não foram acrescentados testes, normas consolidadas ou evidências de execução fictícias após a avaliação.
