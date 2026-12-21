<!-- start:inicio v5.0.0 — bloco gerenciado pela skill start. Não edite os marcadores. -->
## Ciclo de Engenharia (`.Start` · `.memory/`)

Este repositório opera com memória determinística em `.memory/` (skill `start`). Regras válidas para qualquer agente de IA (**Claude Code, Codex, Cursor, Antigravity, OpenCode**):

1. **Ao abrir qualquer chat (antes de editar código):** leia `.memory/00_INDEX.md`, confira o estado real do Git (`git status --porcelain` e `git log -n 3 --oneline`) e siga a skill `start` (modo `CONTINUAR`). O estado real do repositório vence qualquer handoff antigo.
2. **Decisões (GF-06):** o usuário define escopo. O agente escolhe a solução técnica dentro dele. Respeite decisões explícitas. Consulte o usuário nos casos previstos pela skill e registre as decisões em `.memory/DECISIONS.md`.
3. **Prova e limite:** escolha TDD ou prova direta conforme GF-04. Conte tentativa e verificação em conjunto, somando chats e agentes. Pare em GP-04 (máximo três) sem sucesso, erro repetido sem hipótese nova ou risco grave. Registre bloqueio.
4. **Delegação:** profundidade 1, sem subdelegação, decisões de escopo ou arquitetura, conversa com usuário ou commit. GP-03 limita o relatório de execução e o resumo da revisão (máximo 500 caracteres). O parecer completo pode vir em partes na mesma rodada.
5. **Revisão (GF-14):** quem executa não revisa. Outro agente em sessão limpa recebe só mudança, critérios e provas. Só lê e relata. Prefira outro fabricante. Com o mesmo modelo, declare a revisão mais fraca.
6. **Segurança:** nunca abra ou grave segredos. Não apague, mova ou sobrescreva originais sem autorização. Atualize índice e handoff e faça um commit local por unidade conforme GP-05.
7. **Integração:** siga GF-07 e GF-13. Envio, PR, merge e deploy exigem autorização explícita. GP-13 vem desligado e só pode antecipar o merge delimitado de PR. Merge local exige sim específico. Explique o resultado conforme GP-12.
<!-- start:fim -->
