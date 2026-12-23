# Revisão e integração

Leia antes de entregar em qualquer trilho e ao retomar um PR. Este arquivo é a única fonte do ciclo de entrega. Os outros arquivos apontam para cá.

## 1. Papéis

- **Coordenador:** a conversa com a pessoa. Faz a conversa inicial, mantém `.memory/`, publica pelos auxiliares, explica o resultado e faz o merge.
- **A, quem constrói:** o coordenador ou um auxiliar.
- **B, quem testa:** outro agente, em sessão limpa, que não construiu nada nessa entrega.
- **C, quem corrige, e D, quem testa de novo:** agentes que ainda não participaram do PR. Cada rodada nova usa um par novo.

Para testar, prefira outro fabricante autorizado. Se só houver um modelo, outra sessão limpa dele vale, e o parecer declara "teste mais fraco, mesmo modelo". Não envie dados a um provedor sem permissão. Quem constrói pode rodar os próprios testes, mas isso não substitui o teste de B (GF-14).

`<principal>` é a referência atualizada da principal: `origin/<nome>` depois de `git fetch`, ou a branch local sem remoto.

## 2. Ciclo da entrega

1. **Branch.** Antes de editar qualquer arquivo, inclusive `.memory/`, crie a branch da entrega a partir da principal atualizada (GP-07). Nada vai direto para a principal. Em repositório sem nenhum commit, crie antes a principal com um commit vazio.
2. **A constrói e abre o PR.** Faz a mudança com a prova de GF-04, faz os commits (GF-11), envia só essa branch, abre o PR para a principal e registra no handoff a branch, a base e o número do PR. A descrição diz, em linguagem simples, o que muda, como testar, os riscos e como voltar atrás. Antes de enviar, confira todo o conteúdo publicado, inclusive memória e histórico (GF-03), e que o envio só tem os efeitos ditos na conversa inicial. Sem GitHub, a branch local faz o papel do PR, e o handoff, o dos comentários.
3. **B testa de verdade.** Antes de chamar o teste, o coordenador confere que a branch contém o topo da principal: `git merge-base --is-ancestor <principal> <versão>` sai com 0. Se não contém, traz a principal com `git merge <principal>` na branch, sem push forçado. Um conflito aí é resolvido por quem constrói ou corrige, como parte da versão. B recebe só o PR ou a branch, os critérios combinados e as provas de A. Não muda o código: testa numa cópia descartável (outra worktree ou clone temporário), roda o que for preciso e confere o resultado que a pessoa pediu. Exemplo: clicar em Detalhes e ver a página do item certo, e não só confirmar que o clique disparou. Escreve o parecer (seção 3).
4. **APROVADO.** Siga a seção 4.
5. **REPROVADO.** O parecer diz o que falhou e como reproduzir. C corrige no mesmo PR, com commits novos na mesma branch, sem push forçado. D testa a versão nova e escreve outro parecer. Repita com um par novo até aprovar ou acabar o limite (seção 5).
6. **INCOMPLETO.** Faltou ambiente, acesso ou material, ou a branch estava atrás da principal. Não gasta rodada. Resolva o que faltou e peça novo teste. Se depender da pessoa (senha, acesso, custo), pare e explique.

Com auxiliares (`GP-02 = sim`), o coordenador abre cada papel pelo [contrato](contrato-subagente.md) e faz os commits e envios do auxiliar. Sem auxiliares, siga a seção 6.

## 3. Parecer

Use o formato do [contrato de teste](contrato-subagente.md). Ele registra o commit testado e o topo da principal testada. Com uma conta só, o GitHub não deixa aprovar o próprio PR, então o resultado fica escrito num comentário, e isso basta para este fluxo.

Cada parecer é publicado uma vez, por um só. Com auxiliares, quem testa entrega o texto e o coordenador o publica no PR sem mudança. Sem auxiliares, a própria conversa de teste publica no PR. Antes de publicar, confira se aquele parecer (mesma rodada e versão) já está lá: `gh pr view <n> --comments`. Sem GitHub, ou se não der para comentar, quem testa grava o parecer completo em `.memory/_rascunho/PARECER_r<n>.md` na pasta do projeto, fora da cópia de teste e sem commit. O coordenador o registra sem mudança no handoff da branch, num commit só com o parecer e o estado.

Gravidade pela percepção da pessoa:
- **Grave:** percebe em um segundo de uso. Reprova.
- **Médio** (aparece prestando atenção) e **menor** (só comparando lado a lado): viram pendência, a não ser que violem um critério combinado ou causem regressão, risco concreto, mudança fora do escopo ou falta de prova obrigatória. Nesses casos, reprovam. Exemplo: um arredondamento discreto que muda o total contratado reprova; espaçamento sem efeito no combinado não reprova.
- Falha sem sinal visual, como exposição de dados, pode ser grave pelo efeito. Indique o cenário e a prova técnica.

Pendência anota-se uma vez em `.memory/TASKS/PENDENCIAS_FUTURAS.md` (FULL) ou em `.memory/00_INDEX.md` (LITE). Achado refutado ou duplicado leva motivo curto e sai. Zero bloqueios aprova; não peça outra passada só por sugestões. Issue só para bug ou tarefa fora do escopo do PR, e só se a pessoa quiser. Problema do PR fica no PR.

## 4. Merge (GF-13)

1. Com o parecer APROVADO, mostre o [resumo de entrega](../templates/full/DELIVERY.md) com o número do PR e pergunte "Posso fazer o merge?". O merge sempre pergunta. Antes, confira se ele dispara sozinho um efeito externo, como publicar para clientes por uma automação de deploy. Se dispara, a pergunta diz isso com clareza, e o mesmo sim cobre os dois. Se não couber em linguagem simples, divida a entrega.
2. Com o sim, confira logo antes do merge:
   - **Branch:** `git diff --stat <aprovado> <atual>` só mostra arquivos de handoff, índice (`00_INDEX.md`, `TASKS/INDEX.md`) e pendências (`PENDENCIAS_FUTURAS.md`), e o `git diff` deles só traz o parecer, o estado da entrega e as pendências vindas desse parecer. Essa é a lista inteira. Qualquer outra mudança, como critério ou decisão em `DECISIONS.md` ou arquivo do produto, é versão nova.
   - **Principal:** atualize a referência (`git fetch`, quando há remoto) e compare `git rev-parse <principal>` com a principal testada do parecer. Precisa ser igual.
   - O destino é o combinado, não há conflito, as verificações obrigatórias passaram e os efeitos do merge são os citados na pergunta. Respeite as proteções existentes e nunca as contorne.
3. Se algo mudou, não junte. Versão nova vai ao teste na rodada seguinte. Se só a principal avançou, traga-a para a branch com `git merge <principal>`, sem push forçado, e peça novo teste da branch atualizada. Sem conflito, esse teste não gasta rodada, porque a entrega não mudou. Com conflito, resolvê-lo é correção e conta como rodada. Com o novo APROVADO, pergunte de novo.
4. `--match-head-commit` só protege a branch do PR. Por isso, imediatamente antes do comando, repita a comparação da principal. Junte só o commit conferido: `gh pr merge <n> --match-head-commit <sha>`, com o método que o repositório aceita (`--merge`, `--squash` ou `--rebase`). Se o PR mudou depois da conferência, o comando falha: volte ao item 2. Sem GitHub, `git switch <principal>` e `git merge --no-ff <sha>`.
5. Confirme: com GitHub, `gh pr view <n> --json state` mostra `MERGED`, em qualquer método. Sem GitHub, `git merge-base --is-ancestor <sha> <principal>` sai com 0. Nos dois casos, atualize a referência e rode `git log --first-parent --oneline <principal testada>..<principal>`. Deve aparecer só o commit do merge (no `--rebase`, só os commits do PR). Outra linha é um commit que entrou entre a conferência e o merge, intervalo que o GitHub gratuito não trava e que só se descobre depois: avise a pessoa e peça um teste independente da principal como ficou. Se reprovar, a correção é uma entrega nova. Conte à pessoa o que mudou.

O número do PR e o commit aprovado ficam no handoff, dentro da branch, antes do merge. O merge fica registrado no Git e no PR. Não escreva na principal depois dele.

`GP-13` (merge sem perguntar) foi aposentado na 5.1. O ID fica reservado como histórico, e uma autorização antiga não vale. Não ligue fila de merge automático na plataforma.

## 5. Limite de rodadas (GF-09)

Uma rodada é uma versão construída ou corrigida mais o teste independente dela. A rodada 1 é A e B. Mostre `Rodada n/<GP-04>`. Não zere a contagem por achado, agente, chat ou commit. Esperar resposta ou teste remoto (`PAUSED`) não gasta rodada, nem o novo teste só por avanço da principal (seção 4).

- Erro repetido não encerra o ciclo antes do limite, porque o agente novo é a hipótese nova.
- Se quem constrói ou corrige não faz a própria prova passar, não houve teste independente: isso não vira REPROVADO nem gasta rodada. O que ele tentou vai para o handoff, num commit na branch, e o coordenador passa a construção a um agente novo, na mesma branch, com ou sem PR aberto. Se o segundo agente também não conseguir, marque `BLOCKED`, explique e dê opções, como no limite.
- Risco grave, segurança ou falta de permissão param na hora, sem esperar o limite.
- Acabou o limite sem aprovação: marque `BLOCKED`, [registre o bloqueio](../templates/core/BLOQUEIO.md) e explique em português simples o que falhou, o que foi tentado e o que está preservado (branch, PR aberto, nada revertido). Ofereça opções, como mais rodadas, reduzir o pedido ou pausar. Nunca peça rodadas extras antes disso. Sem merge.

## 6. Sem auxiliares

Com `GP-02 = nao`, ou se a ferramenta não abrir outra sessão, cada papel roda numa conversa nova, sem histórico, aberta pela pessoa na pasta do projeto. Dê uma frase curta para colar: "/start teste o PR 12" ou "/start corrija o PR 12" (no Codex, `$start`). Sem GitHub, cite a branch: "/start teste a branch `corrige-detalhes`" ou "/start corrija a branch `corrige-detalhes`". O `/start` aciona a skill mesmo antes de a principal ter `.memory/`. A conversa nova faz o papel inteiro e acha o resto no PR e na branch. Quem testa publica o parecer como na seção 3. Quem corrige parte do último parecer ou, se a construção parou antes do teste, do que o handoff registra como tentado. Faz os commits na branch da entrega, envia a branch quando há GitHub e anota no handoff a rodada e o commit novo. Enquanto isso, use `PAUSED`. Quando a pessoa voltar, leia o PR, o handoff ou o arquivo do parecer, registre o parecer local como na seção 3 e siga o ciclo. Sem nenhuma sessão independente possível, `BLOCKED`.

## 7. Retomada e proteção da principal

Ao retomar, confira no Git e no PR a branch, a versão, o último parecer e o saldo de rodadas. PR fechado sem merge não libera a próxima entrega. Não repita envio nem merge.

Não exija token manual, segunda conta nem configuração. Em repositório público, ofereça uma vez, na conversa inicial, a regra que obriga PR na principal com 0 aprovações. Lá ela é gratuita e só entra com o sim da pessoa. Não ofereça onde o plano não inclui o recurso e nunca sugira tornar um projeto público para ganhá-lo.
