# ÍNDICE E ESCOPO DO PROJETO — [NOME DO PROJETO]

> propósito: ponto único de entrada do trilho LITE (estado, escopo ativo, guardrails e próximo passo)
> ler quando: início de todo chat neste projeto
> atualizar quando: início e fechamento de cada entrega (`DONE`, `PAUSED` ou `BLOCKED`)
> versao_start: 5.0.0
> trilho: LITE
> status: APPROVED

## 1. Objetivo e Stack
- **O que é:** [1–2 linhas diretas]
- **Stack & Comandos Reais:**
  - dev/run: `[comando]`
  - test/check: `[comando]`
  - build: `[comando | N/A]`

## 2. Escopo Ativo
- **Dentro do escopo:**
  - [ ] [entrega / critério verificável 1]
  - [ ] [entrega / critério verificável 2]
- **Fora de escopo (não fazer agora):**
- [item explícito fora de escopo]
- **Prioridades se houver conflito:** [1 ... / 2 ...]

## 3. Guardrails Ativos
- `GP-01` só FULL. `GP-02` até 10 subagentes em profundidade 1. `GP-03` 500 caracteres para relatório de execução ou resumo da revisão. `GP-04` [limite aprovado de rodadas por objetivo, máximo 3].
- `GP-05` commit local ao concluir. `GP-06` pedir sempre. `GP-07` principal.
- `GP-08` áreas protegidas [segredos e extras]. `GP-09` pt-BR. `GP-10` compactação ou 40 mensagens.
- `GP-11` direta. `GP-12` perfil do usuário `nao_desenvolvedor`. `GP-13` merge automático `desligado`.
- **Revisão:** outro agente em sessão limpa antes de entregar (GF-14).

## 4. Estado Atual e Ponteiros
- **Estado:** `[READY | RUNNING | PAUSED | BLOCKED | DONE]`
- **Último handoff:** `.memory/HANDOFF.md`
- **Decisões ativas:** `.memory/DECISIONS.md`
- **Próximo passo:** [descrição curta da próxima ação]
- **Pendências abertas:** [ID, origem e descrição. Preserve as anteriores ao atualizar.]
