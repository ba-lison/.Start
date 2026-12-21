# FULL com especificação — fases 01 a 05

> Ler quando: projeto operando no trilho **`FULL`** (`PRD`, `SDD`, `DELIVERY`, `Build`, `Sprints`, `Tasks` e `Release`). Não carregar no trilho `LITE`.

Hierarquia obrigatória no `FULL`: **`Projeto → Build → Sprint → Task → Handoff`**.
Fluxo de unidades (1 unidade por chat por padrão em `GP-01 = Task`):
```text
ONBOARDING → PRD-001 → PLANO-BUILD001 → BUILD001_S01_T01 … → BUILD001_S01_CLOSE → BUILD001_CLOSE
```

---

## Fase 01 — Contexto Inicial e Perfil (`ONBOARDING`)

> Pré-condição: aprovação do bloco único de Guardrails (`PROJECT_GUARDRAILS.md` com `status: APPROVED`). Proibido codar o produto aqui.

1. Levante apenas o que ainda não estiver claro (em 1 mensagem objetiva):
   - Qual problema real o produto resolve e para quem?
   - Qual resultado mensurável/observável comprova sucesso?
   - Restrições duras (prazo, SO/plataforma, custo, stack obrigatória/proibida, dados sensíveis/integrações)?
   - Qual o **Perfil Operacional** do projeto (recomende sempre `SIMPLE` salvo risco real compartilhado/produção crítica):
     - **`SIMPLE`**: projeto pessoal, interno leve ou local (testes proporcionais + pacote/hash na entrega);
     - **`STANDARD`**: produto compartilhado/publicado (CI, code review, homologação e checagem de segurança);
     - **`CRITICAL`**: produção sensível, financeiro ou alto impacto (aprovações segregadas, migração reversível, smoke test e rollback ensaiado).
2. Registre perfil operacional em `.memory/PROJECT_CONTEXT.md` e decisões em `.memory/DECISIONS.md`. GP-12 trata da participação do usuário e independe desse perfil.
3. Confira base, regras da principal, verificações automáticas e efeitos de publicar ou integrar. Com PR, prepare uma branch por entrega antes de qualquer commit dela. Inclua o planejamento na primeira. Na falta de base, combine a inicialização conforme [modos de entrada](modos-entrada.md).

---

## Fase 02 — Especificação de Produto (`PRD-xxx`)

> Pré-condição: `ONBOARDING` concluído. Define **o quê, para quem e como aceitar**, sem travar detalhes prematuros de código.

1. Crie `.memory/prd/PRD-xxx.md` (`templates/full/PRD.md`) com:
   - Problema, público-alvo e métricas de sucesso;
   - Requisitos funcionais numerados (`RF-001`, `RF-002`...) e não funcionais proporcionais (`RNF-001`...);
   - Critérios numerados por requisito, com cenário normal, bordas e comportamento a preservar;
   - Prioridades em ordem. Em conflito, siga a primeira aplicável sem dispensar critérios obrigatórios. Se forem incompatíveis, peça decisão de escopo (D-01);
   - **Fora de escopo explícito** (o que NÃO entra nesta Build);
   - Riscos, dados sensíveis e dependências externas.
2. Resolva ambiguidades perguntando ao usuário (`GF-06`) e registrando `DEC-xxx`.
3. Peça aprovação explícita do `PRD-xxx`, registre a decisão, atualize índices/handoff (`HANDOFF_PRD-xxx.md`), faça o commit da unidade e defina próxima unidade = `PLANO-BUILDxxx`. **PARE.**

---

## Fase 03 — Arquitetura, `DELIVERY` e Decomposição (`PLANO-BUILDxxx`)

> Pré-condição: `PRD-xxx` aprovado (ou escopo equivalente aprovado via `DEC-xxx` no modo `ADOTAR`).

1. **SDD (`.memory/sdd/SDD-xxx.md` via `templates/full/SDD.md`):**
   - Mapeie quais `RF`/`RNF` são cobertos;
   - Defina componentes, fronteiras, contratos/APIs, modelo de dados/migrations e estratégia de testes;
   - O agente decide a solução técnica dentro do escopo (GF-06). Registre decisões duradouras em ADR. Só consulte o usuário nos [casos de decisão humana](guardrails-e-decisoes.md).
2. **DELIVERY (`.memory/DELIVERY.md` via `templates/full/DELIVERY.md`):**
   - Registre comandos reais de setup, lint, typecheck, teste, build e empacotamento (marque com `hipótese:` o que ainda não pôde ser executado);
   - Defina base, branch, políticas de PR, verificações, pacote e recuperação conforme o perfil. Com `GP-11 = pr`, planeje um PR por entrega curta e demonstrável (recomendado por Sprint). Separe decisões independentes antes de codar.
3. **Decomposição Executável (`Build → Sprints → Tasks`):**
   - Crie `.memory/BUILDS/BUILDxxx.md` (`templates/full/BUILD.md`).
   - Crie ao menos 1 Sprint verificável em `.memory/SPRINTS/BUILDxxx_Syy.md` (`templates/full/SPRINT.md`), encerrada por `BUILDxxx_Syy_CLOSE`.
   - Quebre a Sprint em `.memory/TASKS/BUILDxxx_Syy_Tzz.md` com objetivos sujeitos a GP-04, arquivos, requisito, critério, trecho do SDD e prova prevista (TDD ou direta). Confirme que cada critério tem tarefa e prova, e que cada tarefa atende a um requisito ou decisão.
   - Liste todas as unidades em `.memory/TASKS/INDEX.md` (`templates/full/TASK_INDEX.md`).
4. Apresente `SDD + DELIVERY + Tasks` em linguagem comum. Peça aprovação do resultado, limites e riscos do plano, registre `DEC-xxx`, feche a unidade com handoff + commit local e defina a 1ª Task (`BUILDxxx_S01_T01`, ou `BUILDxxx_S01` se `GP-01 = Sprint`) como próxima. **PARE.**

---

## Fase 04 — Execução de `Tasks` e Fechamento de `Sprint`

### A. Modo Padrão (`GP-01 = Task` → `BUILDxxx_Syy_Tzz`)
1. Siga o `MODO CONTINUAR` (`references/modos-entrada.md` §3): confira Git, anuncie escopo/verificação e aguarde confirmação.
2. Confirme a branch de GP-07. Em `branch_por_sprint`, mantenha a mesma branch nas tarefas da Sprint. Use a base integrada ao iniciar a próxima.
3. Implemente só a tarefa e execute a [prova prevista](guardrails-e-decisoes.md) com o contador GF-09. Confira a evidência de subagentes (GF-10).
4. Registre resultados reais, limitações e alterações visíveis. Atualize handoff, `TASKS/INDEX.md` e `00_INDEX.md`. `DONE` da tarefa indica conclusão local.
5. Se a entrega for por tarefa, obtenha a revisão independente antes do commit. Faça um commit local (GP-05 e GF-11) e, se for entrega por tarefa, siga a [integração](revisao-e-integracao.md). **PARE** no modo Task.

### B. Modo Sprint por Chat (`GP-01 = Sprint` → `BUILDxxx_Syy`)
1. O chat atual atua como **Orquestrador da Sprint**. Cada Task (`T01`, `T02`...) é delegada em sequência (ou paralelo só se arquivos permitidos forem 100% disjuntos!) a subagentes com `references/contrato-subagente.md`.
2. O orquestrador confirma as provas e registra um commit por tarefa como em A, na branch da Sprint (nunca na principal antes da revisão do conjunto). Reserve um revisor que não participou da execução. Não inicie trabalho dependente de integração pendente.
3. Ao final das Tasks, executa o **Fechamento da Sprint** no mesmo chat.

### C. Fechamento da Sprint (`BUILDxxx_Syy_CLOSE`)
1. Rode build limpa e testes integrados. Confira os critérios e provas da Sprint. Consolide pendências sem duplicar IDs.
2. Para entrega por Sprint, siga [revisão e integração](revisao-e-integracao.md) no conjunto. Se a entrega for por tarefa, confirme a integração de todas e submeta qualquer mudança de fechamento à revisão. Com zero bloqueios, registre parecer, branch, estado da integração e próximo passo. Faça o commit de fechamento com os ajustes verificados e o handoff.
3. Aplique GF-07 e GF-13. Com branch separada e `direta`, peça o sim e confirme o merge local no Git. Com `pr`, confirme a integração pelo PR. Só libere outra Sprint ou `BUILDxxx_CLOSE` após verificação integrada e entrada confirmada na principal. Na próxima unidade, atualize a integração e marque a Sprint `DONE` no arquivo da Sprint e no índice.

---

## Fase 05 — Fechamento da Build, Release e Operação (`BUILDxxx_CLOSE`)

> Pré-condição: Sprints `DONE` e integração confirmada. Alterações de versão e arquivos de release seguem GP-07 e GP-11 em entrega própria.

1. Confira cobertura de todos os `RF`/`RNF` prometidos no `PRD` da Build.
2. Rode a suíte ampla de testes + build limpa de produção + checagens de segurança/migração aplicáveis ao perfil.
3. Atualize versão do produto (`VERSION` / manifesto), consolide `.memory/CHANGELOG.md`, gere o pacote/artefato real quando aplicável, valide o artefato construído e calcule hash `SHA-256` (quando binário/pacote).
4. Submeta a entrega à [revisão independente e integração](revisao-e-integracao.md). Antes do commit de fechamento, registre em `.memory/RELEASES/RELEASE_BUILDxxx.md` apenas o estado comprovado:
   - **`RELEASED`**: somente após validação real do pacote entregue ou smoke-test pós-deploy autorizado (`GF-07`);
   - **`READY_FOR_DEPLOY`**: artefato construído e verificado localmente, aguardando autorização ou credencial de deploy.
5. Atualize `00_INDEX.md` e handoff, faça o único commit de fechamento, conclua a integração e confirme a versão integrada. Só crie tag local se prevista em `DELIVERY.md`. Publicação exige GF-07. Registre comprovação posterior por adendo, sem reescrever o histórico. Pergunte o próximo passo e **PARE**.
