# Modos de Entrada (`NOVO`, `ADOTAR`, `CONTINUAR`, `MIGRAR`)

> Ler quando: após detectar o modo no Passo 0 do `SKILL.md`.

---

## 1. `MODO NOVO` — Projeto Começando do Zero

### Fluxo no Trilho `LITE` (Rápido / Ponytail)
1. **Conversa inicial (Passo 2 do `SKILL.md`).** Pergunte só o que falta sobre resultado, restrições, rodadas, ajudantes e revisão (GP-12). Proponha o ambiente se necessário. Combine critérios, provas e prioridades, se houver conflito. Aguarde o sim.
2. **Preparação após o sim:**
   - Se não houver Git: inicialize `git init` e crie a branch da entrega como no [ciclo](revisao-e-integracao.md). Criar repositório no GitHub só se a pessoa pedir.
   - Na branch, garanta `.gitignore` protegendo `.env*`, `_backup_original/`, `.memory/_rascunho/` e dependências pesadas e crie apenas os **3 arquivos enxutos**:
     - `.memory/00_INDEX.md` (a partir de `templates/lite/00_INDEX_LITE.md`, já preenchido com `status: APPROVED`, objetivo, escopo, fora de escopo e critérios de aceite);
     - `.memory/DECISIONS.md` (`templates/core/DECISIONS.md`, registrando `DEC-001` de escopo/stack + guardrails);
     - `.memory/HANDOFF.md` (`templates/lite/HANDOFF_LITE.md`).
   - Configure a ponte agnóstica na raiz (`AGENTS.md` com bloco de `templates/core/AGENTS_BLOCK.md` + `CLAUDE.md` contendo `@AGENTS.md`, respeitando `GF-12`).
3. **Execução no mesmo chat:**
   - Escolha [TDD ou prova direta](guardrails-e-decisoes.md) e siga o [ciclo de entrega](revisao-e-integracao.md). Em texto de baixo risco, confira o conteúdo e rode a checagem simples aplicável.
   - Mantenha pendências abertas no índice e provas, branch e PR no handoff. Siga GP-05.

### FULL com especificação
1. **Unidade `ONBOARDING` (1 Bloco de Guardrails + Fase 01):**
   - Na conversa inicial, junte `GP-01..GP-12`, o contexto da Fase 01 e, quando já der, o resultado esperado e o plano em linguagem comum. Apresente o perfil do usuário em linguagem comum.
   - **Proibido escrever código do produto durante o `ONBOARDING`.**
2. **Criação Estruturada após o sim:**
   - Garanta Git e crie a branch da primeira entrega antes do primeiro arquivo, inclusive de planejamento, como no [ciclo](revisao-e-integracao.md). Na branch, garanta `.gitignore` seguro.
   - Crie `.memory/00_INDEX.md` (`templates/core/00_INDEX.md`), `.memory/PROJECT_GUARDRAILS.md` (`status: APPROVED`), `.memory/PROJECT_CONTEXT.md`, `.memory/DECISIONS.md`, `.memory/CHANGELOG.md`, `.memory/TASKS/INDEX.md` e `.memory/TASKS/PENDENCIAS_FUTURAS.md`.
   - Configure `AGENTS.md` + `CLAUDE.md` (`@AGENTS.md`) sem sobrescrever regras existentes sem permissão.
3. **Fechamento do `ONBOARDING`:**
   - Crie `.memory/TASKS/HANDOFF_ONBOARDING.md`, faça 1 commit limpo na branch (`chore(memory): conclui onboarding [ONBOARDING]`), avise e siga para `PRD-001` na mesma conversa.

---

## 2. `MODO ADOTAR` — Repositório de Código Já Existente (Sem `.memory/`)

1. **Parte 0 — Diagnóstico 100% Somente-Leitura (Obrigatório Antes de Tocar em Nada):**
   Inspecione com caminhos exatos:
   - Estrutura de pastas (1º e 2º nível) e manifestos de stack;
   - Scripts reais de setup, lint, typecheck, teste e build;
   - CI/CD existente (`.github/workflows/`, etc.);
   - Estado do Git (branch, `HEAD`, arquivos sujos não commitados, últimos 5 commits, tags);
   - Documentação existente (`README.md`, `docs/`, ADRs) — **nunca mova nem copie docs existentes para `.memory/`**, apenas aponte o caminho;
   - Instruções existentes de agentes (`AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `GEMINI.md`) e eventuais conflitos;
   - Segredos aparentes pelo nome (`.env*`, `*.pem`, `*.key`, `credentials*` — **sem ler conteúdo**), verificando via `git ls-files` se algum vazou no índice do Git;
   - Decisões técnicas já visíveis no código (linguagem, framework, banco, arquitetura);
   - **Sinergia opcional com outras skills:** se existir `graphify-out/GRAPH_REPORT.md` no projeto (ou se o repositório for médio/grande e a skill `graphify` estiver disponível), consulte o grafo arquitetural (`--no-viz`) para poupar leitura bruta; durante a implementação de código, se a skill `ponytail` estiver instalada, mantenha a disciplina de menor mudança completa ativa.
2. **Conversa inicial:** use o bloco do Passo 2 do `SKILL.md`. Em ENCONTREI, traga stack, comandos, Git, documentos e alertas. Inclua só as dúvidas reais de escopo (D-12). **Aguarde o sim antes de criar `.memory/` ou tocar em `AGENTS.md`/`CLAUDE.md`.**
3. **Preparação segura após o sim:** crie a branch da entrega (GP-07) e registre nela o bloco de parâmetros do trilho escolhido.
   - **Se houver arquivos sujos do usuário no Git:** nunca misture com o commit de adoção nem rode `git reset`. Pergunte na conversa inicial se o usuário prefere commitar antes ou se devemos commitar exclusivamente os arquivos novos de `.memory/` (`git add .memory ...`).
   - **Se `AGENTS.md` ou `CLAUDE.md` já existirem:** mostre na conversa inicial exatamente o bloco `<!-- start:inicio -->` que será inserido no topo de `AGENTS.md` e garanta que nenhum conteúdo prévio seja perdido (se `CLAUDE.md` tiver regras próprias, proponha fundi-las no `AGENTS.md` deixando `CLAUDE.md` apenas com `@AGENTS.md`, salvando cópia original em `_backup_original/` se substituir).
   - **Se houver segredo rastreado no Git:** ofereça `git rm --cached <arquivo>` + inclusão no `.gitignore` + recomendação de rotacionar chave (`DEC-xxx`).
   - Em `ADOTAR + LITE`, siga o fluxo LITE de NOVO com os comandos reais existentes.
   - Em `ADOTAR + FULL`, crie a memória do FULL, salve `.memory/DIAGNOSTICO.md` e registre as decisões confirmadas. Feche `ONBOARDING` com handoff e commit só do processo, avise e siga para `PRD-001`.

---

## 3. `MODO CONTINUAR` — Retomada Determinística do Projeto

1. **Leitura Enxuta na Ordem Exata:**
   - **Trilho `LITE`:** leia `.memory/00_INDEX.md`, `.memory/DECISIONS.md` (ativas) e `.memory/HANDOFF.md`.
   - **Trilho `FULL`:** leia `.memory/00_INDEX.md`, `.memory/PROJECT_GUARDRAILS.md`, `.memory/PROJECT_CONTEXT.md`, `.memory/DECISIONS.md` (`ACTIVE`), o último `HANDOFF` citado, o arquivo da próxima unidade (`PRD` / `SDD` / `Task` / `Sprint`) e a fase correspondente em `references/fases-full.md`.
2. **Conferência da Realidade no Git (`GF-01` — Sem Alterar Nada):**
   - Confira `git status --porcelain` e `git log -n 3 --oneline`.
   - Há commits novos feitos por fora do último handoff ou mudanças não commitadas no workspace? Commits de quem corrigiu no ciclo, anotados no handoff, não contam. Se houver, relate em 2 linhas e pergunte como tratar antes de editar.
   - Recupere o passo e o saldo de rodadas. Em `BLOCKED`, resolva primeiro a causa com o usuário. Se houver entrega aberta, [confira branch, versão, PR e último parecer](revisao-e-integracao.md) antes de avançar. Não repita envio ou merge.
3. **Aviso ou conversa inicial:**
   - Unidade já combinada: avise em até 5 linhas (unidade, escopo, fora de escopo, verificação) e siga.
   - Pedido novo: faça a conversa inicial curta do Passo 2 (resultado, como vai testar, envio, rodadas e ajudantes gravados) e aguarde o sim. Se o pedido diferir da unidade prevista, pergunte na mesma mensagem se ele vira a unidade de agora ou entra como pendência.
   - Pedido "revise/teste o PR N" ou "a branch X": faça o papel de quem testa ([contrato de teste](contrato-subagente.md)), com a memória da branch. "Corrija o PR N" ou "a branch X": faça o papel de quem corrige, a partir do último parecer ou, se a construção parou antes do teste, do que o handoff registra como tentado. O sim da conversa inicial já cobre esses papéis; não pergunte de novo. Siga o [ciclo](revisao-e-integracao.md).
4. **Execução + Fechamento Limpo (`GF-11`):**
   - Execute o escopo combinado com prova proporcional (GF-04). Para LITE, siga o fechamento LITE acima. Para FULL, siga a [fase da unidade](fases-full.md). Entregue pelo [ciclo de entrega](revisao-e-integracao.md).
   - Atualize decisões, índice e handoff. No FULL atualize também o índice de tarefas e, para mudança visível, o histórico de alterações. Preserve os contadores e as pendências. Não apague rascunhos sem autorização.
   - Faça um único commit local por unidade conforme GF-11 e GP-05. Não repita o fechamento descrito no trilho.
   - No trilho `FULL`, avise e siga para a próxima unidade na mesma conversa. Ao pausar ou terminar, entregue resumo curto + hash do `HEAD` + bloco de continuidade.
   - **Se o contexto compactar ou bater o limite `GP-10` no meio da tarefa:** avise o usuário, salve handoff com status `PAUSED` anotando o passo exato e as rodadas usadas, faça commit `wip(<escopo>): pausa segura [UNIDADE]` (se autorizado/seguro) e **PARE**.

---

## 4. MODO MIGRAR — v2, v3, v4 ou memória incompleta

**Atualização curta 5.0 → 5.1:** na conversa inicial do próximo pedido, mostre em até 5 linhas o que muda: toda entrega vai por branch e PR, também no LITE; quem testa escreve o parecer no PR; a pessoa escolhe as rodadas (inteiro a partir de 1) e se usa ajudantes; o normal é um sim no início e outro no merge. Com o sim, na branch da entrega: GP-01 vira tamanho do PR (`Sprint` se GP-07 era `branch_por_sprint`, senão `Task`); GP-02 vira `sim` (número > 0) ou `nao` (0); GP-06 vira `combinado_no_inicio`; GP-07 vira `worktree_por_entrega` se usava worktree, senão `branch_por_entrega`; GP-11 vira `pr` com GitHub ou `local` sem ele. GP-13 sai de uso: se estava ligado, avise que a autorização de merge sem perguntar deixa de valer e que o merge passa a sempre pedir o sim. Atualize o bloco do `AGENTS.md` e `versao_start: 5.1.0`. Mantenha GP-04, decisões, handoffs e contadores e registre uma `DEC-xxx`.

1. **Auditoria Somente-Leitura:**
   - Confira versão, regras aprovadas, bloco de `AGENTS.md`, memória, branch, autorizações e trabalho em andamento. Em v2/v3, identifique também `docs/` ou `.start/`.
   - **v4 → v5:** mostre lado a lado regras atuais e propostas. Inclua GF-04 (TDD por comportamento), GF-06 (autonomia técnica), GP-04 (inteiro a partir de 1), GF-13/14 (merge e teste independente no PR), GP-02/11/12 (ajudantes, PR ou local, perfil), GP-13 aposentado (o merge sempre pergunta) e mudanças em GP-03 (teto de 500), GP-06, GP-07 (branch por entrega), modelos e bloco de instruções. Aponte qualquer incompatibilidade local.
   - Liste arquivos e alterações exatas. Proponha manter o trilho. Peça aprovação explícita da migração e das diferenças. Sem o sim, não grave nada.
2. **Execução Pós-"Aprovo" (`GF-02` — Zero Perda de Dados):**
   - Após aprovação, preserve cópia íntegra antes de substituir conteúdo (GF-02). Em v4 ou memória incompleta, complete só o que falta e atualize parâmetros aprovados no índice LITE ou em `PROJECT_GUARDRAILS.md` no FULL. Preserve IDs, pastas, decisões, históricos, alterações locais, contadores e handoffs. Registre a migração em `DECISIONS.md`. Não herde autorização automática de merge nem zere tentativas esgotadas.
   - **v2 (`docs/`):** após aprovação específica, mova com `git mv` só os artefatos do processo para `.memory/`. Preserve documentação própria e cópia original. Atualize referências e converta decisões para blocos `DEC-xxx`.
   - **Vindo da v3 (pasta `.start/` no projeto):** como o motor agora roda via Skill (`start`), proponha aposentar a cópia física `.start/` movendo-a intacta para `_backup_original/dot-start-v3/` (garantindo `_backup_original/` no `.gitignore` e removendo `.start/` do índice Git via `git rm --cached -r .start` somente após autorização explícita do usuário — zero arquivo apagado do disco!).
   - Aplique o bloco aprovado `<!-- start:inicio v5.1.0 ... -->` preservando as instruções próprias. Valide `CLAUDE.md`, registre `versao_start: 5.1.0` em `.memory/00_INDEX.md` e confirme o estado aprovado das regras. Confira os caminhos, feche com um commit de migração na branch, entregue pelo [ciclo](revisao-e-integracao.md) e retome por `CONTINUAR`.
