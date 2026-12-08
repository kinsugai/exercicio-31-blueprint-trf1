# Pesquisa inicial v1 — operação AS-IS da consulta pública do PJe/TRF1

**Autor:** Codex, assistente 1. **Estado:** pesquisa documental inicial, anterior à auditoria e à entrevista. **Data:** 31/10/2026.

## 1. Recorte e limites da observação

A proposta é analisar a consulta pública de processo eletrônico de segundo grau no PJe, iniciada no portal do TRF1 por uma pessoa que já possui o número do processo. O portal publica entradas distintas para consulta pública e acesso com certificação digital [S1]. Essa separação impede assumir que a jornada pública exige os mesmos componentes usados na assinatura de documentos. O estudo não inclui peticionamento nem consulta autenticada à íntegra dos autos.

O fluxo abaixo é uma reconstrução documental preliminar. Não houve observação de um usuário operando o sistema, execução de pesquisa em autos reais ou acesso à arquitetura interna. As etapas são hipóteses de organização da jornada, que precisam ser confrontadas com a pesquisa auditada e com as decisões do aluno antes de compor o blueprint final.

## 2. Etapas candidatas pela ótica do cidadão

1. Reconhecer a necessidade de acompanhar o processo e obter seu número. A evidência percebida pode ser uma comunicação já recebida, mas o estudo não pressupõe o conteúdo de documentos pessoais.
2. Localizar o portal oficial e identificar o serviço de consulta. A evidência é a página institucional; a ação visível do serviço é oferecer entradas de navegação.
3. Escolher o segundo grau e a modalidade de consulta pública. O usuário precisa distinguir instância e modalidade de acesso; essa escolha é descrita nas orientações do tribunal [S2, S3].
4. Informar o número no formulário e solicitar a pesquisa. A apresentação e eventual validação dos campos são parte visível; a forma exata da validação não foi testada.
5. Receber e examinar a resposta disponível. Encontrar um processo não equivale automaticamente a compreender seu andamento ou obter acesso a todo documento. A fronteira documental ainda precisa ser confirmada.
6. Encerrar a consulta ou buscar orientação quando a resposta não permitir cumprir o objetivo. S6 indica um canal de atendimento ao usuário do PJe; não foi verificado se a consulta transfere automaticamente dados para esse canal.

## 3. Camadas e linhas a validar

As evidências percebidas são páginas, campos, links, mensagens e informações exibidas, incluindo artefatos digitais no sentido do service blueprint. As ações do cidadão são localizar, selecionar, preencher, consultar e interpretar. O frontstage compreende a interface pública e, somente quando acionado, o contato com atendimento.

O backstage é desconhecido em detalhe. Como hipótese funcional, a requisição é processada por componentes que consultam dados disponíveis e aplicam regras de exposição. Isso não comprova um tipo de banco, mecanismo de indexação, replicação, fornecedor ou rotina de aprovação humana. A unidade judiciária que origina atos e a operação de TI são candidatos a processos de suporte; suas responsabilidades precisam de evidência adicional. A linha de visibilidade deve separar o que o cidadão percebe dessas operações supostas. A linha de interação separa a ação do usuário da resposta do serviço; a linha interna distingue operação do canal e sustentação técnica.

## 4. Fail points como hipóteses, não estatísticas

Os riscos candidatos são escolher instância ou modalidade incorreta, informar um identificador inadequado, confundir ausência de resultado com inexistência do processo, encontrar indisponibilidade técnica e interpretar de forma equivocada uma movimentação. Não se atribuem frequências, tempos ou causas comprovadas a esses riscos. S7 documenta um serviço de relatório de indisponibilidade, mas isso não demonstra que o canal estava indisponível durante esta pesquisa, nem permite transportar conclusões sobre prazo processual para o tempo da consulta.

## 5. Pendências concretas

A notícia S2 contém orientação numérica que contrasta com a descrição de vinte dígitos do CNJ [S4]. A auditoria deverá resolver essa divergência pela fonte adequada e conferir a atualidade das instruções. Também deverá distinguir informação pública, dados básicos e acesso à íntegra, sem converter referências normativas ainda não conferidas em certeza jurídica. Faltam a auditoria por modelo diferente e a entrevista que definirá recorte, etapas, atores, fronteiras e fail points. Não há transcrição, blueprint final nem diagrama final produzidos como se essas etapas tivessem ocorrido.

## Fontes oficiais consultadas em 31/10/2026

- [S1 — Portal TRF1: opções de consulta e acesso PJe](https://www.trf1.jus.br/trf1/home/).
- [S2 — TRF1: orientação sobre consulta de processos](https://www.trf1.jus.br/trf1/noticias/justica-a-um-clique-saiba-como-consultar-seus-processos-no-trf1-de-forma-on-line-).
- [S3 — TRF1: perguntas frequentes da Ouvidoria](https://www.trf1.jus.br/trf1/perguntas-para-a-ouvidoria/perguntas-frequentes).
- [S4 — CNJ: numeração única de processos](https://www.cnj.jus.br/numeracao-unica/).
- [S5 — CNJ: Resolução 121/2010, documento oficial](https://atos.cnj.jus.br/files/resolucao_121_05102010_01042019173153.pdf). O portal de atos retornou HTTP 403 nesta consulta; a pesquisa textual localizou o documento oficial, mas a vigência consolidada e eventuais alterações exigem conferência na auditoria.
- [S6 — TRF1: orientações de atendimento PJe](https://trf1.jus.br/trf1/noticias/confira-dicas-para-utilizar-melhor-a-nova-versao-do-pje-e-evitar-problemas-de-rotina-).
- [S7 — TRF1: serviço de relatório de indisponibilidade](https://www.trf1.jus.br/trf1/carta-servicos/indisponibilidade-de-sistemas-informatizados).

Não houve acesso a autos reais, dados privados ou ambiente autenticado. Os papéis de bastidor abaixo são hipóteses funcionais, salvo indicação explícita de fonte.

