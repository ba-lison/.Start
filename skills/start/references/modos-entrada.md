# Modos de Entrada (`NOVO`, `ADOTAR`, `CONTINUAR`, `MIGRAR`)

> Ler quando: após detectar o modo no Passo 0 do `SKILL.md`.

---

## 1. `MODO NOVO` — Projeto Começando do Zero

### Fluxo no Trilho `LITE` (Rápido / Ponytail)
1. **Escopo e regras em uma mensagem.** Pergunte só o que falta sobre resultado, restrições e preferência de revisão (GP-12). Proponha o ambiente se necessário. Combine critérios, provas, parâmetros e prioridades, se houver conflito. Aguarde um "Aprovo".
2. **Preparação Pós-"Aprovo":**
   - Se não houver Git: inicialize `git init` e garanta `.gitignore` protegendo `.env*`, `_backup_original/` e dependências pesadas.
   - Crie apenas os **3 arquivos enxutos**:
     - `.memory/00_INDEX.md` (a partir de `templates/lite/00_INDEX_LITE.md`, já preenchido com `status: APPROVED`, objetivo, escopo, fora de escopo e critérios de aceite);
     - `.memory/DECISIONS.md` (`templates/core/DECISIONS.md`, registrando `DEC-001` de escopo/stack + guardrails);
     - `.memory/HANDOFF.md` (`templates/lite/HANDOFF_LITE.md`).
   - Configure a ponte agnóstica na raiz (`AGENTS.md` com bloco de `templates/core/AGENTS_BLOCK.md` + `CLAUDE.md` contendo `@AGENTS.md`, respeitando `GF-12`).
3. **Execução Imediata Permitida:**
   - Execute no mesmo chat após aprovação. Escolha [TDD ou prova direta](guardrails-e-decisoes.md) e siga a [revisão independente](revisao-e-integracao.md). Em texto de baixo risco, confira o conteúdo e rode a checagem simples aplicável.
   - Mantenha pendências abertas no índice e provas no handoff. Siga GP-05. Se GP-07 indicar branch separada, prepare-a antes de editar. Em `direta`, use commit na principal ou merge local conforme GP-07. Para qualquer merge siga GF-13. Nunca envie por mera aprovação do plano.

### FULL com especificação
1. **Unidade `ONBOARDING` (1 Bloco de Guardrails + Fase 01):**
   - Proponha `GP-01..GP-13` com o contexto da Fase 01. Combine a política de entrega antes de escolher a branch. Apresente o perfil do usuário em linguagem comum.
   - **Proibido escrever código do produto durante o `ONBOARDING`.**
2. **Criação Estruturada Pós-Aprovação:**
   - Garanta Git e `.gitignore` seguro. Para PR, confira a base e prepare a branch da primeira entrega antes do primeiro commit, inclusive de planejamento. Sem base, combine a criação inicial e peça autorização separada para publicá-la.
   - Crie `.memory/00_INDEX.md` (`templates/core/00_INDEX.md`), `.memory/PROJECT_GUARDRAILS.md` (`status: APPROVED`), `.memory/PROJECT_CONTEXT.md`, `.memory/DECISIONS.md`, `.memory/CHANGELOG.md`, `.memory/TASKS/INDEX.md` e `.memory/TASKS/PENDENCIAS_FUTURAS.md`.
   - Configure `AGENTS.md` + `CLAUDE.md` (`@AGENTS.md`) sem sobrescrever regras existentes sem permissão.
3. **Fechamento do `ONBOARDING`:**
   - Defina próxima unidade = `PRD-001` (ou `PLANO-BUILD001` se o requisito já veio 100% fechado em documento validado), crie `.memory/TASKS/HANDOFF_ONBOARDING.md`, faça 1 commit local limpo (`chore(memory): conclui onboarding [ONBOARDING]`), entregue o prompt do próximo chat e **PARE**.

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
2. **Apresentação do Diagnóstico + Proposta:**
   Mostre ao usuário:
   ```text
   DIAGNÓSTICO — [nome do projeto]
   O QUE ENCONTREI: [stack, comandos, Git, documentos e alertas]
   ESCOPO A CONFIRMAR: [somente dúvidas reais, D-12]
   TRILHO RECOMENDADO: [LITE | FULL] — [motivo]
   REGRAS PROPOSTAS: [parâmetros, preferência de revisão e efeitos]
   PRIORIDADE: [primeira entrega]
   ```
   **Pare e aguarde confirmação antes de criar `.memory/` ou tocar em `AGENTS.md`/`CLAUDE.md`.**
3. **Preparação segura após aprovação:** registre o bloco de parâmetros do trilho escolhido. Antes de editar, aplique GP-07 e GP-11 como em NOVO.
   - **Se houver arquivos sujos do usuário no Git:** nunca misture com o commit de adoção nem rode `git reset`. Pergunte se o usuário prefere commitar antes ou se devemos commitar exclusivamente os arquivos novos de `.memory/` (`git add .memory ...`).
   - **Se `AGENTS.md` ou `CLAUDE.md` já existirem:** mostre exatamente o bloco `<!-- start:inicio -->` que será inserido no topo de `AGENTS.md` e garanta que nenhum conteúdo prévio seja perdido (se `CLAUDE.md` tiver regras próprias, proponha fundi-las no `AGENTS.md` deixando `CLAUDE.md` apenas com `@AGENTS.md`, salvando cópia original em `_backup_original/` se substituir).
   - **Se houver segredo rastreado no Git:** ofereça `git rm --cached <arquivo>` + inclusão no `.gitignore` + recomendação de rotacionar chave (`DEC-xxx`).
   - Em `ADOTAR + LITE`, siga o fluxo LITE de NOVO com os comandos reais existentes.
   - Em `ADOTAR + FULL`, crie a memória do FULL, salve `.memory/DIAGNOSTICO.md` e registre as decisões confirmadas. Feche `ONBOARDING` com handoff e commit local só do processo. **PARE.**

---

## 3. `MODO CONTINUAR` — Retomada Determinística do Projeto

1. **Leitura Enxuta na Ordem Exata:**
   - **Trilho `LITE`:** leia `.memory/00_INDEX.md`, `.memory/DECISIONS.md` (ativas) e `.memory/HANDOFF.md`.
   - **Trilho `FULL`:** leia `.memory/00_INDEX.md`, `.memory/PROJECT_GUARDRAILS.md`, `.memory/PROJECT_CONTEXT.md`, `.memory/DECISIONS.md` (`ACTIVE`), o último `HANDOFF` citado, o arquivo da próxima unidade (`PRD` / `SDD` / `Task` / `Sprint`) e a fase correspondente em `references/fases-full.md`.
2. **Conferência da Realidade no Git (`GF-01` — Sem Alterar Nada):**
   - Confira `git status --porcelain` e `git log -n 3 --oneline`.
   - Há commits novos feitos por fora do último handoff ou mudanças não commitadas no workspace? Se sim, relate em 2 linhas e pergunte como tratar antes de editar.
   - Recupere o passo e saldo por objetivo. Em `BLOCKED`, resolva primeiro a causa com o usuário. Se houver integração pendente, [confira branch, versão e PR](revisao-e-integracao.md) antes de avançar. Não repita envio ou merge.
3. **Anúncio de 5 Linhas e Confirmação:**
   ```text
   UNIDADE ATUAL: [ID / Objetivo]
   ESCOPO: [o que entra] · FORA DE ESCOPO: [o que não entra]
   VERIFICAÇÃO PREVISTA: [comando/teste real]
   DECISÕES OU AUTORIZAÇÕES PENDENTES: [nenhuma | lista]
   Posso executar?
   ```
   *(Se o usuário já mandou na mensagem inicial um pedido diferente da unidade prevista, pergunte se A) o pedido dele vira a unidade de agora ou B) entra como pendência).*
4. **Execução + Fechamento Limpo (`GF-11`):**
   - Execute o escopo aprovado com `Rodada n/<GP-04>` e prova proporcional (GF-04). Para LITE, siga o fechamento LITE acima. Para FULL, siga a [fase da unidade](fases-full.md). Na entrega aplique GF-14 antes da integração.
   - Atualize decisões, índice e handoff. No FULL atualize também o índice de tarefas e, para mudança visível, o histórico de alterações. Preserve os contadores e as pendências. Não apague rascunhos sem autorização.
   - Faça um único commit local por unidade conforme GF-11 e GP-05. Não repita o fechamento descrito no trilho.
   - Entregue resumo curto + hash do `HEAD` final + bloco de continuidade para o próximo chat. No trilho `FULL`, **PARE** após concluir a unidade do chat (`GP-01`).
   - **Se o contexto compactar ou bater o limite `GP-10` no meio da tarefa:** avise o usuário, salve handoff com status `PAUSED` anotando o passo exato e as rodadas usadas, faça commit `wip(<escopo>): pausa segura [UNIDADE]` (se autorizado/seguro) e **PARE**.

---

## 4. MODO MIGRAR — v2, v3, v4 ou memória incompleta

1. **Auditoria Somente-Leitura:**
   - Confira versão, regras aprovadas, bloco de `AGENTS.md`, memória, branch, autorizações e trabalho em andamento. Em v2/v3, identifique também `docs/` ou `.start/`.
   - **v4 → v5:** mostre lado a lado regras atuais e propostas. Inclua GF-04 (TDD por comportamento), GF-06 (autonomia técnica), GP-04 (1 a 3), GF-13/14 (integração e revisor independente), GP-11/12/13 (fluxo, perfil e automático desligado) e mudanças em GP-03 (teto de 500), GP-07, modelos e bloco de instruções. Aponte qualquer incompatibilidade local.
   - Liste arquivos e alterações exatas. Proponha manter o trilho e a política de branch compatível. Peça aprovação explícita da migração e das diferenças. Sem o sim, não grave nada.
2. **Execução Pós-"Aprovo" (`GF-02` — Zero Perda de Dados):**
   - Após aprovação, preserve cópia íntegra antes de substituir conteúdo (GF-02). Em v4 ou memória incompleta, complete só o que falta e atualize parâmetros aprovados no índice LITE ou em `PROJECT_GUARDRAILS.md` no FULL. Preserve IDs, pastas, decisões, históricos, alterações locais, contadores e handoffs. Registre a migração em `DECISIONS.md`. Não herde autorização automática de merge nem zere tentativas esgotadas.
   - **v2 (`docs/`):** após aprovação específica, mova com `git mv` só os artefatos do processo para `.memory/`. Preserve documentação própria e cópia original. Atualize referências e converta decisões para blocos `DEC-xxx`.
   - **Vindo da v3 (pasta `.start/` no projeto):** como o motor agora roda via Skill (`start`), proponha aposentar a cópia física `.start/` movendo-a intacta para `_backup_original/dot-start-v3/` (garantindo `_backup_original/` no `.gitignore` e removendo `.start/` do índice Git via `git rm --cached -r .start` somente após autorização explícita do usuário — zero arquivo apagado do disco!).
   - Aplique o bloco aprovado `<!-- start:inicio v5.0.0 ... -->` preservando as instruções próprias. Valide `CLAUDE.md`, registre `versao_start: 5.0.0` em `.memory/00_INDEX.md` e confirme o estado aprovado das regras. Confira os caminhos, feche com um commit de migração e retome por `CONTINUAR`.
