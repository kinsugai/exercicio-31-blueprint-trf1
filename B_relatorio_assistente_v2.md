# Pesquisa v2 — operação AS-IS da consulta pública do PJe/TRF1

Assistente 1: Codex/OpenAI. Revisão de 07/12/2026 após auditoria real do Gemini. A v1 histórica de 31/10/2026 é preservada. Esta pesquisa usa também as decisões reais da tarefa 2.1, concluída em 04/12/2026, como contexto; elas não equivalem a observação do serviço nem à entrevista específica da tarefa 3.1.

## 1. Serviço, persona e qualidade da evidência

Serviço: consulta pública do PJe de segundo grau do TRF1, por número conhecido, iniciando no portal institucional. Persona herdada da 2.1: advogado que acompanha processos profissionalmente, usando o canal público. O objetivo inclui andamento e documento relacionado disponível publicamente. Não inclui autenticação, peticionamento, outros sistemas ou primeiro grau. A escolha de advogado não converte a jornada em acesso autenticado.

Classificamos afirmações como **D**, descrição documental; **H**, hipótese funcional ou risco; **ND**, não determinado. A página específica de consulta separa graus e modalidades [F1, D]. A notícia de 02/12/2024 descreve pesquisa, resultado e detalhes, além de limitações de documentos [F2, D histórica]. Não se declara que telas, mensagens ou campos atuais foram observados: o destino do PJe não pôde ser recuperado pela ferramenta de pesquisa. Não houve consulta a autos reais, captura de execução, observação de usuário ou bastidor.

## 2. Sequência candidata e cinco camadas

Proposta de sete etapas pela ótica do consumidor para discussão posterior: **E1 Reconhecer a necessidade e conferir o número; E2 Localizar o portal; E3 Escolher consulta pública de segundo grau; E4 Informar número e pesquisar; E5 Examinar resultado e andamento; E6 Acessar documento público relacionado; E7 Encerrar ou buscar orientação**. E1 pressupõe número já disponível, sem inventar sua obtenção. E7 é condicional; não ocorre em toda busca. A divisão final depende da entrevista 3.1.

| Camada | Operação/evidência candidata e distribuição pelas etapas |
|---|---|
| Evidências Físicas, incluindo digitais | E1: referência previamente disponível, formato ND; E2–E3: páginas e links descritos em F1; E4–E6: formulário, resultado, detalhes e documento conforme descrição histórica F2, sem captura atual; E7: página de atendimento F3 e eventual resposta ND. Nenhuma intimação impressa é presumida |
| Ações do Cidadão/Usuário | Advogado confere referência, localiza, seleciona, preenche, pesquisa, examina andamento, tenta documento e decide encerrar ou procurar orientação |
| Frontstage | Portal institucional e interface pública do PJe; quando acionado, canal de suporte ao PJe, agregando assistente virtual e equipe conforme decisão da 2.1. Informação apresentada é visível, operação interna não |
| Backstage | H: serviço processa requisição, seleciona registros disponibilizáveis e prepara resposta em E4–E6; H: triagem interna do atendimento em E7. Não se presume tecnologia, base, protocolo de chamado ou aprovação humana por busca. E1 não exige operação nova do serviço |
| Processos de Suporte | H: produção/registro processual pela unidade judiciária e autoridade judicial; sustentação de TI do TRF1. CNJ como contexto de padronização numérica. Relações estruturais, anteriores à busca; não ações síncronas em todas as colunas |

**Linha de Interação:** entre ações do usuário e frontstage. **Linha de Visibilidade:** entre frontstage e backstage; o advogado vê formulário, resposta e atendimento percebido, não seleção interna de dados. **Linha de Interação Interna:** entre backstage e processos de suporte. Essas são as três denominações expressamente exigidas no tutorial 3.1, não uma alegação de arquitetura técnica observada.

## 3. Falhas, limitações e encaminhamento

FP1, H, E3: escolher grau/modalidade diferentes do objetivo. FP2, D documental, E4: orientação numérica divergente — F2 registra dezenove dígitos, enquanto o conteúdo do CNJ retornado por busca descreve vinte [F4]. Isso prova inconsistência entre documentos, não erro da máscara do PJe. FP3, H, E5: interpretar ausência de resultado como inexistência. FP4, H, E6: confundir documento não exposto publicamente com defeito; restrição legítima de publicidade não é falha por si. FP5, H, E4–E7: dificuldade técnica impede continuar. Não há frequência, tempo de fila ou incidente observado.

A notícia F5 indica contato via assistente virtual, e F3 lista temas PJe e unidades processantes. Isso documenta pontos de entrada, não transferência automática de processo, abertura de chamado ou resolução garantida. Em falha técnica, a proposta é contato iniciado pelo advogado com o canal de suporte. Para dúvida sobre documento não disponível, o destinatário específico segue ND; não atribuímos competência a secretaria ou Ouvidoria. A carta de indisponibilidade F6 descreve um serviço distinto de emissão de relatório; sua existência não demonstra falha da consulta nem cria etapa obrigatória.

## 4. Tratamento individual da auditoria v1

- **A1, corrigida e parcialmente defendida:** consolidamos as cinco camadas e seu vínculo com etapas. Evidências digitais são válidas no serviço web; exigir documento físico não observado seria inventar contexto. Sem capturas atuais, distinguimos descrição documental e evidência de execução, mantendo esta última ND.
- **A2, corrigida na precisão e defendida na nomenclatura:** adotamos exatamente Linha de Interação, Linha de Visibilidade e Linha de Interação Interna, conforme tutorial local, seção de formato do blueprint. O pedido do auditor de renomear para “linha de suporte” não prevalece sobre o enunciado. A fronteira suporte/bastidor está definida, sem certificar sua implementação.
- **A3, parcialmente corrigida e aberta:** F2 sustenta documentalmente que consulta pública não equivale à íntegra. O cadastro indexado da Resolução 121/2010 [F7] indica alterações; trechos do texto histórico apontam dados básicos e acesso documental como critérios a conferir. A norma consolidada e a configuração efetiva continuam ND; não afirmamos direito concreto de acesso nem disponibilidade de toda decisão/documento. O próximo passo verificável seria conferir texto consolidado e configuração pública sem dados privados.
- **A4, corrigida no plano de verificação, operação aberta:** em uma observação futura, registrar tela de origem, destino do link e campos visíveis solicitados; verificar se o usuário precisa informar novamente o contexto, se há recibo/protocolo e se aparecem orientações de encaminhamento. Não inspecionamos tráfego oculto nem enviamos dados ou chamados. Até haver evidência, não desenhar passagem automática de parâmetros ou handoff garantido.

## 5. Fontes e limitações de acesso em 07/12/2026

- [F1 — TRF1, Consulta Processual](https://www.trf1.jus.br/trf1/processual/consulta-processual): acesso textual documental, canais e graus.
- [F2 — TRF1, orientação de 02/12/2024](https://www.trf1.jus.br/trf1/noticias/justica-a-um-clique-saiba-como-consultar-seus-processos-no-trf1-de-forma-on-line-): acesso textual; descrição histórica de fluxo e limites, não teste atual.
- [F3 — TRF1, Assistente Virtual](https://www.trf1.jus.br/trf1/servicos/assistente-virtual): acesso textual, temas de atendimento; sem teste de menu ou handoff.
- [F4 — CNJ, Numeração Única](https://www.cnj.jus.br/programas-e-acoes/numeracao-unica/): conteúdo indexado de domínio oficial retornado por mecanismo de busca; evidência indireta nesta pesquisa.
- [F5 — TRF1, orientação técnica PJe](https://www.trf1.jus.br/trf1/noticias/confira-dicas-para-utilizar-melhor-a-nova-versao-do-pje-e-evitar-problemas-de-rotina-): caminho de atendimento, contexto também autenticado; sem extrapolar certificado/assinatura à consulta pública.
- [F6 — TRF1, relatório de indisponibilidade](https://www.trf1.jus.br/trf1/carta-servicos/indisponibilidade-de-sistemas-informatizados): acesso textual; serviço distinto para consultar relatório, não diagnóstico do incidente atual.
- [F7 — CNJ, Resolução 121/2010](https://atos.cnj.jus.br/atos/detalhar/atos-normativos?documento=92): cadastro indexado com alterações, evidência indireta; não conferência integral do texto vigente.

O blueprint final e o diagrama ainda não foram produzidos: dependem de seis rodadas reais de entrevista específicas da 3.1. Pendências e hipóteses devem permanecer localizadas nas células, sem virar propostas To-Be nem certezas operacionais.
