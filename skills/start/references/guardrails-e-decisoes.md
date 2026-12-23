# Guardrails, Decisões (`D-01`..`D-12`) e Formato `.memory/`

> Ler quando: onboarding/aprovação de guardrails, dúvida se algo exige decisão do usuário, estouro de rodadas ou criação/edição de arquivos em `.memory/`.

---

## 1. Decisões de Escopo e Implementação (`GF-06`)

O usuário define o escopo. O agente escolhe a implementação e respeita as decisões registradas. Os IDs históricos D-02, D-03, D-04 e D-08 permanecem nos registros antigos. Escolhas técnicas comuns seguem GF-06. Peça decisão humana nestes casos:
- **`D-01`** Mudança de escopo, requisitos ou prioridades que não possa ser inferida do pedido;
- **`D-05`** Segurança, autenticação, permissões, privacidade ou tratamento de dados sensíveis;
- **`D-06`** Custo financeiro, chamada externa paga ou ação irreversível;
- **`D-07`** Apagar, mover, renomear ou sobrescrever arquivo/conteúdo que já existia, fora do escopo combinado;
- **`D-09`** Desvio do escopo aprovado (`00_INDEX.md`, `PRD`, `SDD`, `Task` ou `DEC` ativa);
- **`D-10`** Aceitar risco conhecido, reduzir/pular verificação ou marcar etapa como `N/A`;
- **`D-11`** Mudar trilho (`LITE` ↔ `FULL`), modo ou parâmetro de guardrail;
- **`D-12`** Escopo deduzido de código legado que o pedido não esclarece.

### Quando NÃO Perguntar
Decida e execute as escolhas técnicas necessárias dentro do escopo autorizado, sem pedir aprovação para cada alternativa. Avise em uma linha o que fez. Respeite os limites de segurança, ações externas, custos e preservação.

### Formato Padrão de Pergunta e Registro Imediato (`DEC-xxx`)
```text
PERGUNTA — [tema curto]
Contexto: [1–2 linhas diretas do que está em jogo]
A) [opção recomendada] — [consequência prática]
B) [alternativa] — [consequência prática]
Recomendo: A, porque [motivo em 1 linha].
```
- Durante o diagnóstico somente-leitura, guarde as respostas na conversa e inclua-as na conversa inicial. Depois do sim do Passo 2 (ou da autorização da migração), na branch da entrega, a cada resposta ou instrução direta que configure `D-01`..`D-12`, **anexe** em `.memory/DECISIONS.md` (`DEC-001`, `DEC-002`...) usando `templates/core/DECISIONS.md` e confirme em 1 linha (`Registrado como DEC-xxx.`).
- Decisão que substitui outra cria nova entrada `DEC-yyy` (`substitui: DEC-xxx`). Não edite nem apague a antiga: a entrada citada em `substitui:` passa a valer como substituída.
- No trilho `FULL`, decisões arquiteturais duradouras também ganham ADR curto em `.memory/adrs/ADR-NNNN.md` (`templates/full/ADR.md`).

---

## 2. Parâmetros GP-01 a GP-13

Em `NOVO`, `ADOTAR` ou `MIGRAR`, apresente os valores na conversa inicial (Passo 2). Pergunte em linguagem simples só GP-02, GP-04 e GP-12. Os demais seguem o padrão, com a consequência em uma linha. Um sim aceita o bloco. GP-13 fica desligado e não é oferecido.

| ID | Parâmetro | Padrão Recomendado | Opções Válidas |
| :--- | :--- | :--- | :--- |
| `GP-01` | Tamanho de cada PR *(só `FULL`)* | `Sprint` | `Sprint` \| `Task` |
| `GP-02` | Agentes auxiliares | escolha da pessoa | `sim` \| `nao`. Sem teto numérico: a quantidade acompanha as rodadas combinadas |
| `GP-03` | Máximo de caracteres do relatório de execução ou do resumo do parecer. Parecer completo sem esse teto | `500` | Inteiro `200..500` |
| `GP-04` | Rodadas por entrega (versão + teste) | `3` | Inteiro `≥ 1` |
| `GP-05` | Commit local ao fechar unidade | `automatico_ao_concluir` | `automatico_ao_concluir` \| `pedir_antes` |
| `GP-06` | Ações remotas | `combinado_no_inicio` (envio da branch, PR, comentários e correções da entrega) | `combinado_no_inicio` \| `pedir_sempre` |
| `GP-07` | Branch de trabalho | `branch_por_entrega` | `branch_por_entrega` \| `worktree_por_entrega` |
| `GP-08` | Áreas protegidas extras | `nenhuma além de segredos` | Lista de pastas/arquivos intocáveis sem permissão |
| `GP-09` | Idioma dos registros | `pt-BR` | `pt-BR` \| `en` \| outro |
| `GP-10` | Gatilho de pausa de chat (`PAUSED`) | `compactacao_ou_40_msgs` | Compactação de contexto ou limite de msgs |
| `GP-11` | Integração | `pr` com GitHub, `local` sem GitHub | `pr` \| `local` (branch e merge no computador) |
| `GP-12` | Perfil do usuário | `nao_desenvolvedor` | `nao_desenvolvedor` \| `desenvolvedor` |
| `GP-13` | Merge sem perguntar | `desligado` | `desligado` \| `ligado` só a pedido da pessoa, com escopo |

- Toda entrega usa branch separada, no LITE e no FULL, inclusive para `.memory/`. No FULL com `GP-01 = Sprint`, as tarefas ficam na branch da Sprint até o teste do conjunto. Com `Task`, cada tarefa abre seu PR. Se faltar acesso para enviar ou abrir o PR, pare e explique, sem cair em commit na principal.
- `GP-06` nunca cobre merge, envio para a principal, push forçado, deploy, tag ou release. Para `GP-13`, registre em `DECISIONS.md` o pedido, repositório, destino, entregas cobertas e validade. Sem escopo claro, se revogado, vencido ou proibido localmente, mantenha desligado. [Limites e confirmação](revisao-e-integracao.md).
- `GP-12` controla a participação da pessoa. O perfil operacional controla o risco. Nenhum dispensa o teste independente. Com `GP-02 = nao`, siga [sem auxiliares](revisao-e-integracao.md).

- No LITE, resuma os parâmetros aprovados em `.memory/00_INDEX.md`. Preserve os três arquivos habituais.
- **No trilho `FULL`:** grave em `.memory/PROJECT_GUARDRAILS.md` (`templates/core/PROJECT_GUARDRAILS.md`) com `status: APPROVED` e consolide a aprovação numa entrada `DEC-xxx`.

---

## 3. Verificação Proporcional ao Risco (`GF-04`) e Circuit Breaker (`GF-09`)

- **Risco Baixo** (docs, copy, config simples, UI isolada): inspeção de diff + lint/typecheck ou teste rápido do módulo.
- **Risco Médio** (regra de negócio, endpoint, CLI, refatoração): testes direcionados + build/typecheck limpo + checagem de chamadores (`grep` em quem consome a função alterada).
- **Risco Alto** (autenticação, cobrança/dinheiro, migração de banco, segurança, release): suíte ampla + casos negativos/borda + build de artefato real + plano claro de rollback.

### TDD e prova direta (GF-04)

Escolha por comportamento antes de implementar. Registre o critério, a prova e o resultado no handoff. Aplique também as verificações de risco acima.

- Regra de negócio, cálculo, API ou erro reproduzível com execução confiável → **TDD**. Escreva um teste pequeno, rode e observe a falha pelo motivo esperado. Implemente o mínimo, rode até passar e reorganize o código mantendo o teste verde. Inclua caso de borda e proteja o que já funcionava.
- Teste que já passa ou ambiente quebrado não prova a falha. Investigue antes de avançar. A falha esperada faz parte da construção e não gasta rodada. Identifique teste posterior como tal.
- Texto, documentação ou visual → confira a mudança contra o aceite, execute exemplos ou mostre a tela. Integração CAD → registre aplicativo, versão, desenho de referência, ação e resultado real. Teste a lógica isolável separadamente.
- Sem execução confiável, combine uma prova alternativa real. Uma prova obrigatória ausente bloqueia. Reduzir o combinado exige D-10. Instalar infraestrutura requer GF-07.

### Limite de rodadas (GF-09)

Siga o [limite de rodadas](revisao-e-integracao.md). GP-04 que não seja inteiro a partir de 1 pede ajuste na conversa inicial (D-11). O bloqueio vai em `.memory/BLOQUEIO_<UNIDADE>.md` (no `FULL`: `.memory/TASKS/BLOQUEIO_<UNIDADE>.md`), com `templates/core/BLOQUEIO.md` e sem `git reset` destrutivo.

---

## 4. Regras de Escrita LLM-First para `.memory/`

1. **Cabeçalho obrigatório em todo arquivo de `.memory/`:**
   ```markdown
   # TÍTULO CLARO DO ARQUIVO
   > propósito: [o que guarda]
   > ler quando: [gatilho de leitura]
   > atualizar quando: [gatilho de escrita]
   ```
2. **Zero gordura:** frases imperativas curtas, caminhos exatos entre crases relativos à raiz do projeto (ex: `.memory/DECISIONS.md`), datas `YYYY-MM-DD`, estados em inglês maiúsculo (`APPROVED`, `READY`, `RUNNING`, `PAUSED`, `BLOCKED`, `DONE`).
3. **Fato vs. Hipótese:** nunca misture dedução com fato confirmado. Deduções não confirmadas levam prefixo explícito `hipótese:`.
4. **Política de mutação de cada arquivo:**
   - **Fotografia (sobrescrever mantendo enxuto; o Git guarda o histórico):** `00_INDEX.md`, `PROJECT_CONTEXT.md`, `DELIVERY.md`, `TASKS/INDEX.md`, e no `LITE` o `HANDOFF.md`.
   - **Histórico (somente anexar no fim; nunca apagar linhas):** `DECISIONS.md`, `CHANGELOG.md`, `PENDENCIAS_FUTURAS.md`.
   - **Imutável após fechado (no `FULL`):** `TASKS/HANDOFF_<UNIDADE>.md` (fecha no merge da entrega), `BLOQUEIO_*.md`, `DIAGNOSTICO*.md`, `ADR-*.md` aceitos e `RELEASE_*.md` (correção posterior entra apenas como seção anexada `## Correção YYYY-MM-DD`).
5. **O que NUNCA entra em `.memory/`:** segredos/tokens (`GF-03`), dumps gigantes de logs brutos (registre apenas comando + resultado resumido), nem cópias inteiras de código-fonte (aponte o caminho do arquivo).
