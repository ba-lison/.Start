# FULL com especificação — fases 01 a 05

> Ler quando: projeto operando no trilho **`FULL`** (`PRD`, `SDD`, `DELIVERY`, `Build`, `Sprints`, `Tasks` e `Release`). Não carregar no trilho `LITE`.

Hierarquia obrigatória no `FULL`: **`Projeto → Build → Sprint → Task → Handoff`**.
Fluxo de unidades, na mesma conversa enquanto couber (troca de chat só em `GP-10`):
```text
ONBOARDING → PRD-001 → PLANO-BUILD001 → BUILD001_S01_T01 … → BUILD001_S01_CLOSE (+ BUILD001_CLOSE na última Sprint)
```
Ao fechar cada unidade, avise e siga. Os pedidos de sim são os do [ciclo de entrega](revisao-e-integracao.md).

---

## Fase 01 — Contexto Inicial e Perfil (`ONBOARDING`)

> Pré-condição: aprovação do bloco único de Guardrails (`PROJECT_GUARDRAILS.md` com `status: APPROVED`). Proibido codar o produto aqui.

1. Na conversa inicial, levante apenas o que ainda não estiver claro:
   - Qual problema real o produto resolve e para quem?
   - Qual resultado mensurável/observável comprova sucesso?
   - Restrições duras (prazo, SO/plataforma, custo, stack obrigatória/proibida, dados sensíveis/integrações)?
   - Qual o **Perfil Operacional** do projeto (recomende sempre `SIMPLE` salvo risco real compartilhado/produção crítica):
     - **`SIMPLE`**: projeto pessoal, interno leve ou local (testes proporcionais + pacote/hash na entrega);
     - **`STANDARD`**: produto compartilhado/publicado (CI, code review, homologação e checagem de segurança);
     - **`CRITICAL`**: produção sensível, financeiro ou alto impacto (aprovações segregadas, migração reversível, smoke test e rollback ensaiado).
2. Registre perfil operacional em `.memory/PROJECT_CONTEXT.md` e decisões em `.memory/DECISIONS.md`. GP-12 trata da participação do usuário e independe desse perfil.
3. Confira base, regras da principal, verificações automáticas e efeitos de publicar ou integrar. O planejamento entra na branch da primeira entrega.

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
2. O PRD registra o resultado e os critérios combinados na conversa inicial. Se já houver documento validado, aponte o caminho e copie só os critérios. Requisito novo ou ambiguidade de escopo pedem pergunta (D-01) e `DEC-xxx`.
3. Avise o que foi registrado, atualize índices/handoff (`HANDOFF_PRD-xxx.md`), faça o commit da unidade e siga para `PLANO-BUILDxxx`.

---

## Fase 03 — Arquitetura, `DELIVERY` e Decomposição (`PLANO-BUILDxxx`)

> Pré-condição: `PRD-xxx` registrado, em todos os modos.

1. **SDD (`.memory/sdd/SDD-xxx.md` via `templates/full/SDD.md`):**
   - Mapeie quais `RF`/`RNF` são cobertos;
   - Defina componentes, fronteiras, contratos/APIs, modelo de dados/migrations e estratégia de testes;
   - O agente decide a solução técnica dentro do escopo (GF-06). Registre decisões duradouras em ADR. Só consulte o usuário nos [casos de decisão humana](guardrails-e-decisoes.md).
2. **DELIVERY (`.memory/DELIVERY.md` via `templates/full/DELIVERY.md`):**
   - Registre comandos reais de setup, lint, typecheck, teste, build e empacotamento (marque com `hipótese:` o que ainda não pôde ser executado);
   - Defina base, branch, políticas de PR, verificações, pacote e recuperação conforme o perfil. Planeje um PR por entrega curta e demonstrável (GP-01). Separe decisões independentes antes de codar.
3. **Decomposição Executável (`Build → Sprints → Tasks`):**
   - Crie `.memory/BUILDS/BUILDxxx.md` (`templates/full/BUILD.md`).
   - Crie ao menos 1 Sprint verificável em `.memory/SPRINTS/BUILDxxx_Syy.md` (`templates/full/SPRINT.md`), encerrada por `BUILDxxx_Syy_CLOSE`.
   - Quebre a Sprint em `.memory/TASKS/BUILDxxx_Syy_Tzz.md` com objetivos verificáveis, arquivos, requisito, critério, trecho do SDD e prova prevista (TDD ou direta). Confirme que cada critério tem tarefa e prova, e que cada tarefa atende a um requisito ou decisão.
   - Liste todas as unidades em `.memory/TASKS/INDEX.md` (`templates/full/TASK_INDEX.md`).
4. Avise o plano em linguagem comum (resultado, limites e riscos). Peça o sim só se o plano mudar o combinado, gastar dinheiro ou instalar dependência não combinada. Feche a unidade com handoff + commit e siga para `BUILDxxx_S01_T01`.

---

## Fase 04 — Execução de `Tasks` e Fechamento de `Sprint`

### A. Tarefas (`BUILDxxx_Syy_Tzz`)
1. Confira o Git e avise escopo e verificação da tarefa.
2. Com `GP-01 = Sprint`, use a branch da Sprint em todas as tarefas dela. Com `Task`, cada tarefa tem branch e PR próprios. Comece da principal com as entregas anteriores já confirmadas no Git.
3. Implemente só a tarefa e execute a [prova prevista](guardrails-e-decisoes.md). Com `GP-02 = sim`, pode passar tarefas a auxiliares pelo [contrato](contrato-subagente.md), em paralelo só com arquivos 100% disjuntos, e confira a evidência deles (GF-10). Delegar é opcional.
4. Registre resultados reais, limitações e alterações visíveis. Atualize handoff, `TASKS/INDEX.md` e `00_INDEX.md` e faça um commit (GP-05 e GF-11). `DONE` da tarefa indica conclusão local.
5. Com `GP-01 = Task`, a tarefa é a entrega: siga o [ciclo de entrega](revisao-e-integracao.md). Na última tarefa da Sprint, faça antes o fechamento da Sprint (B), na mesma branch. Com `Sprint`, siga para a próxima tarefa.

### B. Fechamento da Sprint (`BUILDxxx_Syy_CLOSE`)
1. Rode build limpa e testes integrados. Confira os critérios e provas da Sprint. Consolide pendências sem duplicar IDs.
2. Na branch da Sprint (com `Task`, na branch da última tarefa, ainda sem PR), marque a Sprint `DONE` no arquivo e no índice, registre o handoff e faça o commit de fechamento.
3. Ordem única nessa branch: commit da última tarefa, fechamento da Sprint e, na última Sprint da Build, a Fase 05. Só então siga o [ciclo de entrega](revisao-e-integracao.md): PR, teste do conjunto, correções e merge. Com uma única tarefa, tudo isso vai num PR só. Nunca reabra uma branch já integrada. O merge confirmado no Git encerra a Sprint e libera a próxima.

---

## Fase 05 — Fechamento da Build, Release e Operação (`BUILDxxx_CLOSE`)

> Pré-condição: Sprints anteriores com merge confirmado no Git. Feita na branch da última entrega da Build, depois do fechamento da Sprint e antes do PR (Fase 04-B).

1. Confira cobertura de todos os `RF`/`RNF` prometidos no `PRD` da Build.
2. Rode a suíte ampla de testes + build limpa de produção + checagens de segurança/migração aplicáveis ao perfil.
3. Atualize versão do produto (`VERSION` / manifesto), consolide `.memory/CHANGELOG.md`, gere o pacote/artefato real quando aplicável, valide o artefato construído e calcule hash `SHA-256` (quando binário/pacote).
4. Antes do commit de fechamento, registre em `.memory/RELEASES/RELEASE_BUILDxxx.md` apenas o estado comprovado:
   - **`RELEASED`**: somente após validação real do pacote entregue ou smoke-test pós-deploy autorizado (`GF-07`);
   - **`READY_FOR_DEPLOY`**: artefato construído e verificado localmente, aguardando autorização ou credencial de deploy.
5. Atualize `00_INDEX.md` e handoff e faça o commit de fechamento. Esse PR leva a Build ao teste e ao merge. Tag e publicação exigem GF-07. Registre comprovação posterior por adendo, sem reescrever o histórico. Depois do merge, conte o resultado e pergunte o próximo passo.
