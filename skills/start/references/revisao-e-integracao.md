# Revisão e integração

Leia antes de entregar em qualquer trilho e ao retomar um PR. A pessoa escolhe o resultado. O responsável pela entrega aplica as regras e comunica a decisão técnica.

## 1. Revisão independente (GF-14)

1. Delimite uma entrega demonstrável. No LITE direto, solicite a revisão da mudança local antes do commit. No FULL, solicite a revisão do conjunto na unidade de fechamento, antes do envio. Inclua arquivos novos e compare com a base correta. Se não der para explicar uma única entrega, divida com o usuário.
2. O executor é a conversa que construiu a mudança. Escolha um agente em outra sessão limpa, de preferência de outro fabricante autorizado. Se só houver um modelo, outra sessão limpa dele vale. Declare no parecer e no resumo "revisão mais fraca, mesmo modelo". Não envie dados a um provedor sem permissão.
3. Use o [contrato de leitura](contrato-subagente.md). Forneça só mudança, critérios e provas, sem histórico nem justificativas. O revisor só lê e relata. Se precisar de outro chat, siga a seção 5. GP-03 limita apenas o resumo da revisão. Reúna todas as partes do parecer e peça as faltantes na mesma rodada. Registre no handoff a base, a versão, a independência, as limitações e o parecer. Sem sessão limpa ou sem conseguir completar a avaliação, marque `BLOCKED` e pare sem integrar.
4. Com `GP-12 = nao_desenvolvedor`, o responsável aplica os critérios ao parecer e às provas e diz se está pronto. Nunca exija leitura de código. Com `desenvolvedor`, ofereça também a diferença e os testes para revisão humana adicional. Respeite qualquer revisão combinada. Nenhum perfil dispensa GF-14.

## 2. Quando parar (GF-08 e GF-09)

Um objetivo por entrega, "atender aos critérios aprovados". A rodada 1 reúne a primeira versão, provas e parecer. Cada correção em conjunto com nova verificação consome a próxima rodada. Mostre `Rodada n/<GP-04>`. Não zere por achado, agente, chat, commit ou falha posterior dos testes automáticos. Respeite também o saldo de objetivos de teste já iniciados.

O revisor aponta onde olhar (tela e ação, exemplo de entrada ou arquivo e linha), o que a pessoa perceberia e o efeito. Classifique cada achado pela percepção e informe separadamente se impede a entrega.

- **Grave** — a pessoa percebe em um segundo de uso. Bloqueia.
- **Médio** — aparece ao prestar atenção. **Menor** — só se nota comparando lado a lado. Ambos seguem para pendências, exceto quando violam um critério de aceite ou outra condição obrigatória de GF-13. Exemplo: um arredondamento discreto que muda o total contratado bloqueia. Espaçamento sem efeito no aceite não bloqueia.
- Falhas internas sem sinal visual, como exposição de dados, podem ser graves pelo efeito no uso. Indique o cenário e a prova técnica. Nenhum risco obrigatório perde força por ser difícil de ver.

| Achado | Ação |
|---|---|
| Bloqueante | Grave, critério violado, regressão comprovada, risco concreto, alteração fora do escopo ou prova obrigatória ausente. Registre local, impacto e evidência. O executor corrige apenas o autorizado. |
| Não bloqueante | Sugestão útil ou defeito anterior sem efeito na entrega. Acrescente uma vez a `.memory/TASKS/PENDENCIAS_FUTURAS.md` no FULL ou mantenha no `.memory/00_INDEX.md` do LITE. Não abra Issues. |
| Refutado ou duplicado | Registre o motivo curto e descarte. Se houver dúvida material, obtenha prova antes de liberar. |

- Zero bloqueios e provas válidas encerram a revisão técnica nessa rodada. Não peça outra passada para eliminar sugestões.
- Se houver bloqueio e saldo, corrija e repita as provas. Outro agente em sessão limpa verifica a correção e possíveis regressões. Preserve os critérios originais. Uma versão nova precisa de parecer aplicável.
- Mesmo erro sem hipótese nova, risco grave, falta de permissão ou falha no teto de GP-04 → `BLOCKED`. [Registre](guardrails-e-decisoes.md) o saldo e as provas, preserve o trabalho e ofereça pausa ou redução de escopo. Sem quarta tentativa nem merge.
- Espera por resposta ou por testes remotos → `PAUSED`, mantendo versão, saldo e próximo passo. Não gaste rodadas apenas por esperar.

## 3. Envio e decisão (GF-07 e GF-13)

**Direta (sem PR).** Após revisão, faça o commit local (GF-11 e GP-05). Se foi na principal, confirme no Git e entregue o resumo com o resultado, sem perguntar se pode juntar. Se foi em branch separada, mantenha a versão revisada e siga os critérios abaixo para merge local. Nenhum desses passos autoriza envio.

**Por PR.** O responsável prepara a descrição com mudança, provas, riscos e como voltar atrás. Antes de enviar, verifique todo o conteúdo a publicar, inclusive histórico e memória. Mostre repositório, branch, destino, visibilidade e automações acionadas. Obtenha autorização explícita para enviar e abrir o PR. Pode haver um único sim para ambas as ações especificadas. Envie só o autorizado. Correções após envio seguem GF-11 e precisam de autorização de envio válida.

Antes de qualquer merge, confirme **todos** os critérios de GF-13:

1. Confira a base, a versão revisada, o destino e a ausência de conflitos. Inclua arquivos novos. Só os registros do próprio parecer e estado podem completar a memória sem nova rodada. Vincule a prova ao commit final. **Só no fluxo com PR**, exija também PR aberto, pronto e apontando para esse mesmo commit e destino.
2. Todo aceite tem prova real, a revisão independente está completa, não há bloqueios e o plano de recuperação é viável.
3. Passaram os testes locais e as verificações obrigatórias do repositório na versão atual. Satisfaça proteções, aprovações e exigências do perfil. O autor não aprova o próprio PR. Parecer local não conta como voto formal. Nunca contorne proteções.
4. Há permissão válida para o merge e para cada efeito externo, inclusive publicação automática se existir. Siga uma das opções abaixo. Na dúvida, aguarde.

**Merge local ou PR com GP-13 desligado.** Cumpridos os itens técnicos, mostre o [resumo de entrega](../templates/full/DELIVERY.md) e peça o sim explícito para a versão e o destino indicados. Identifique também o PR quando houver. Se não conseguir explicar em linguagem simples, divida a entrega antes de prosseguir. No fluxo local, só após o sim junte o commit revisado à principal local, sem abrir PR nem enviar nada.

**PR com GP-13 ligado.** Só com pedido expresso registrado nos [parâmetros](guardrails-e-decisoes.md) e dentro da autorização vigente. Prepare o mesmo resumo antes de juntar. Se não couber em linguagem simples, divida. Com todos os critérios satisfeitos, o responsável pode fazer o merge sem novo pedido e envia o resumo logo depois, com o resultado em vez da pergunta. Não habilite uma fila de merge automático na plataforma. A opção não autoriza envio, PR, deploy ou remoção de branch.

Reconfira base, versão e permissões imediatamente antes do merge. Se a versão ou a base mudar, invalide o aceite daquela versão, reavalie o impacto com o saldo existente e renove a autorização aplicável. Se faltar saldo, bloqueie. Confirme no Git que a mudança entrou no destino. No merge local, verifique se a principal contém o commit revisado (por exemplo, `git merge-base --is-ancestor <commit> <principal>` com saída de código 0). Só então informe integração concluída.

## 4. Retomada

`DONE` da tarefa indica conclusão local. Guarde a branch e o próximo passo no índice. Ao retomar, confirme versão, estado e saldo no Git e, se houver, no PR. PR fechado sem merge não libera a próxima entrega. Registre o commit de integração e o número do PR, quando aplicável, na próxima unidade normal. Não reescreva handoff fechado.

## 5. Revisão em outro chat

Se a ferramenta não abrir outra sessão ou `GP-02 = 0`, entregue à pessoa o bloco da seção 3 do contrato de revisão já preenchido para copiar. Inclua a mudança completa sem segredos, os critérios com a escala de gravidade e as provas. Identifique se é o mesmo modelo. Não inclua o histórico. Use só uma ferramenta autorizada.

Diga "Abra uma conversa nova sem histórico, cole o bloco abaixo e traga a resposta completa para cá, incluindo todas as partes." Enquanto aguarda, use `PAUSED` e preserve o saldo. Se não houver sessão independente possível, aplique `BLOCKED`.
