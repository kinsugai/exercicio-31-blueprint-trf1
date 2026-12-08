### Segunda Auditoria — Pesquisa v2 (Tarefa 3.1 AS-IS)

A v2 corrigiu adequadamente os pontos estruturais da primeira rodada: consolidou as cinco camadas por etapa (`A1`), justificou com precisão a nomenclatura exigida pelo enunciado (`A2`), explicitou o plano de verificação do canal de suporte (`A4`) e manteve rigor metodológico ao separar descrição documental (`D`), hipótese (`H`) e não determinado (`ND`). Permanecem, contudo, dois pontos abertos herdados e quatro problemas substantivos novos que devem orientar a entrevista e o fechamento do blueprint:

**V2-1 — Frontstage indefinido na etapa inicial (E1)**

- Trecho literal: "Frontstage | Portal institucional e interface pública do PJe; quando acionado, canal de suporte ao PJe..."
- Problema: Enquanto a linha Evidências Físicas e o Backstage explicam o comportamento em `E1` ("Reconhecer a necessidade e conferir o número"), o Frontstage omite o que ocorre em `E1`, deixando a coluna sem correspondência explícita antes do acesso ao portal.
- Correção ou evidência necessária: Explicitar que em `E1` o frontstage do serviço ainda não foi acionado (célula vazia/não aplicável), mantendo simetria matricial entre todas as camadas e etapas.

**V2-2 — Falta de correspondência etapa a etapa em Processos de Suporte e Ações do Usuário**

- Trecho literal: "Ações do Cidadão/Usuário | Advogado confere referência, localiza, seleciona, preenche, pesquisa, examina andamento, tenta documento e decide encerrar ou procurar orientação" e "Processos de Suporte | H: produção/registro processual pela unidade judiciária e autoridade judicial; sustentação de TI do TRF1. CNJ como contexto de padronização numérica."
- Problema: Diferentemente de Evidências Físicas e Backstage, essas duas camadas estão redigidas em bloco contínuo, sem vincular explicitamente cada ação ou processo de suporte às etapas `E1–E7` (por exemplo, em qual etapa atua a sustentação de TI ou a produção do registro processual).
- Correção ou evidência necessária: Distribuir explicitamente `E1` a `E7` nas linhas de Ações do Usuário e Processos de Suporte para permitir alinhamento vertical no diagrama final.

**V2-3 — Risco de sobreposição entre E6 e FP4 no desenho AS-IS**

- Trecho literal: "E6 Acessar documento público relacionado" e "FP4, H, E6: confundir documento não exposto publicamente com defeito; restrição legítima de publicidade não é falha por si."
- Problema: Se `E6` está definido como acessar documento público relacionado, a recusa de documento restrito não é uma falha de `E6`, mas uma limitação de escopo da consulta pública. Incluir ambos sem distinguir o comportamento esperado do sistema na tela (`E6`) pode gerar ambiguidade na modelagem AS-IS.
- Correção ou evidência necessária: Validar na entrevista se `E6` representa a tentativa geral de abrir documentos exibidos na consulta pública e qual mensagem/ícone o frontstage exibe quando o documento possui acesso restrito.

**V2-4 — Pontos abertos herdados de A3 e A4 ainda dependentes de validação empírica**

- Trecho literal: "A norma consolidada e a configuração efetiva continuam ND" (`A3`) e "em uma observação futura, registrar tela de origem, destino do link e campos visíveis solicitados" (`A4`).
- Problema: A vigência consolidada da Resolução CNJ 121/2010 (`F7`), a divergência entre 19 e 20 dígitos (`FP2`) e o comportamento real do handoff para o assistente virtual (`F3`/`F5`) permanecem em aberto sem confirmação direta na interface do PJe.
- Correção ou evidência necessária: Confirmar esses três pontos na entrevista 3.1 ou por inspeção direta da interface pública do PJe/TRF1 e do texto consolidado da Resolução CNJ 121/2010 antes de congelar o diagrama AS-IS.

---

Proveniência registrada pelo Codex: segunda resposta integral real do Gemini em 07/12/2026, modo Auto, versão exata não exposta pela interface. Mesma conversa da primeira auditoria: https://gemini.google.com/app/f54312c73e785314 . A v2 foi enviada integralmente, com normalização de Markdown. O auditor não declarou acesso independente às fontes. A recomendação de confirmar fatos técnicos e normativos pela entrevista é avaliada criticamente na v3: a escolha do aluno não comprova operação do tribunal nem vigência normativa.
