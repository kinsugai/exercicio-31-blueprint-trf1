## Problema e recorte

Elabore um prompt para um assistente de pesquisa aprofundada estudar um único serviço público: a consulta pública de processo eletrônico de segundo grau no PJe do Tribunal Regional Federal da 1ª Região, acessada a partir do portal institucional do TRF1. O usuário de referência é uma pessoa que dispõe do número do processo e deseja compreender as informações públicas disponíveis. Esse recorte é uma proposta operacional baseada no serviço escolhido pelo aluno; não inclua consulta de outros tribunais, peticionamento, acesso profissional autenticado, consulta a processo sigiloso nem busca de jurisprudência como se fossem o mesmo serviço.

## Instruções para a pesquisa

O prompt resultante deve pedir investigação da jornada desde a necessidade de informação até o resultado da consulta ou o encaminhamento para suporte. Diferencie fatos documentados, inferências de modelagem e lacunas que exigem validação. Não invente nomes de unidades internas, fornecedores, integrações, tempos de resposta, taxas de falha ou entrevistas. Explique o papel de cada sistema e de cada ator humano sem presumir que todos participam de cada consulta. Não confunda o tempo da pesquisa no portal com o tempo do julgamento do processo.

## Critérios de evidência

Priorize páginas oficiais do TRF1 e do CNJ, indicando o endereço e a data de consulta. Compare fontes quando houver contradição. Por exemplo, confirme o padrão de numeração no CNJ antes de repetir instruções encontradas em notícias. Normas devem ter identificação e versão verificadas; se o documento não puder ser acessado, registre a limitação. Não solicite dados pessoais nem utilize autos reais como demonstração.

## Formato e revisão

Peça um relatório com escopo, evidências, análise, pontos abertos e referências. O material será submetido à crítica de um segundo modelo; cada apontamento deverá ser respondido em uma versão revisada, com correção fundamentada, defesa com evidência ou pendência explícita. A síntese final dependerá de uma entrevista real com o aluno. Não gere respostas fictícias para essa entrevista.

## Produto específico: operação atual e blueprint AS-IS

O prompt elaborado deve pedir pelo menos cinco etapas formuladas pela ótica do cidadão. Para cada etapa, identifique evidências percebidas, ações do cidadão, atendimento visível, operações invisíveis e processos de suporte. Explicite as linhas de interação, de visibilidade e de interação interna. Localize possíveis fail points e indique quais têm evidência empírica e quais são apenas riscos plausíveis. Diferencie claramente a operação atual de propostas futuras de melhoria. A pesquisa deve sustentar um blueprint e um diagrama com relações explícitas após as decisões da entrevista.

## Complemento de contexto para a continuação em 07/12/2026

Considere o mapa de atores concluído na tarefa 2.1, disponível em https://github.com/kinsugai/exercicio-21-mapa-trf1 . O aluno escolheu o advogado como consumidor principal do canal público, com número previamente conhecido, e o objetivo de consultar andamento e documento relacionado disponível publicamente. O canal de suporte agrupa interface de assistente virtual e equipe humana na representação, preservando papéis distintos. Unidade judiciária e autoridade judicial permanecem separadas; TI e CNJ são contexto, sem ação nova a cada busca.

Peça que a pesquisa da operação atual parta dessas decisões, sem apresentá-las como observação do tribunal. As seis rodadas da entrevista da tarefa 3.1 deverão decidir aspectos próprios do blueprint: decomposição das etapas, fronteira da visibilidade, distribuição entre bastidor e suporte, tratamento de documento restrito, encaminhamento e destaque dos fail points. Os rótulos documentado, hipótese e não determinado devem acompanhar cada operação. Não transforme uma restrição legítima em defeito, uma página de relatório de indisponibilidade em prova de incidente atual, nem uma solicitação de orientação em handoff automático comprovado.

## Precisão adicional após a primeira prévia, em 07/12/2026

Ao elaborar o prompt de pesquisa aprofundada, peça explicitamente a identificação dos **normativos aplicáveis ao serviço** e sua relação com cada etapa e camada do blueprint AS-IS: numeração processual na entrada do critério, publicidade dos dados no resultado e limites de acesso aos documentos. Para cada norma, peça identificação, órgão emissor, versão, alterações e situação de verificação, distinguindo texto vigente conferido, texto histórico e conteúdo indexado não conferido integralmente. Não use a mera identificação de uma norma para afirmar que sua configuração foi observada no PJe.

Peça também **evidências físicas, incluindo artefatos digitais, por etapa**: telas, campos, links, mensagens de resultado/erro, documentos públicos apresentados e eventual resposta de atendimento. Indique quais foram observados diretamente, quais são apenas descritos em orientação institucional histórica e quais continuam não determinados. Não presuma documentos impressos, comprovantes ou protocolos ausentes da pesquisa. Relacione essas evidências às ações do advogado, ao frontstage, ao backstage e aos processos de suporte, sem confundir o artefato percebido com a operação que o produz.

Este esclarecimento é posterior à primeira prévia e orienta a complementação atual da pesquisa; não é apresentado como texto utilizado na pesquisa histórica de outubro.

