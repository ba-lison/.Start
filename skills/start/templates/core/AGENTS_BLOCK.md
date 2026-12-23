<!-- start:inicio v5.1.0 — bloco gerenciado pela skill start. Não edite os marcadores. -->
## Ciclo de Engenharia (`.Start` · `.memory/`)

Este repositório opera com memória determinística em `.memory/` (skill `start`). Regras válidas para qualquer agente de IA (**Claude Code, Codex, Cursor, Antigravity, OpenCode**):

1. **Ao abrir qualquer chat (antes de editar código):** leia `.memory/00_INDEX.md`, confira o estado real do Git (`git status --porcelain` e `git log -n 3 --oneline`) e siga a skill `start` (modo `CONTINUAR`). O estado real do repositório vence qualquer handoff antigo.
2. **Decisões (GF-06):** o usuário define escopo. O agente escolhe a solução técnica dentro dele. Respeite decisões explícitas. Consulte o usuário nos casos previstos pela skill e registre as decisões em `.memory/DECISIONS.md`.
3. **Entrega:** todo trabalho vai em branch separada com PR (sem GitHub, branch local). Nada entra direto na principal, nem `.memory/`. O sim da conversa inicial autoriza branch, commits, envio dessa branch, PR, comentários e correções nele. O merge sempre pede outro sim, só junta a versão aprovada sobre a principal testada e só com volta viável. Um commit pode entrar na principal no intervalo curto antes do merge: a conferência depois detecta e pede teste da principal.
4. **Teste (GF-14):** quem constrói não confere. Outro agente, em sessão limpa, testa de verdade sem mudar o código, e cada teste gera um parecer próprio no PR (sem como comentar, no handoff), publicado uma vez: versão, passos, esperado, observado e `APROVADO`, `REPROVADO` ou `INCOMPLETO`. Reprovado: um agente novo corrige no mesmo PR e outro novo testa.
5. **Pedido curto:** "revise" ou "teste o PR N" pede o papel de quem testa, e "corrija o PR N", o de quem corrige, a partir do parecer vigente. Sem PR aberto, o pedido cita a branch. Siga a skill `start` (revisão e integração).
6. **Rodadas:** o limite é GP-04, combinado no início. Só vira commit o que passou na prova de quem fez. A falha não gasta rodada e fica sem commit na pasta, com o tentado no handoff, para um agente novo continuar. Se ele também falhar, pare sem apagar. Risco grave, segurança ou falta de permissão param na hora. Acabou o limite: pare e explique o que falhou, o que foi tentado e o que está preservado.
7. **Delegação:** profundidade 1, sem subdelegação, decisões de escopo ou arquitetura, conversa com usuário ou commit. GP-03 limita o relatório de execução e o resumo do parecer (máximo 500 caracteres).
8. **Segurança:** nunca abra ou grave segredos. Não apague, mova ou substitua por inteiro algo que já era da pessoa sem pedido próprio. Atualize índice e handoff e faça um commit por unidade conforme GP-05. Explique o resultado conforme GP-12.
<!-- start:fim -->
