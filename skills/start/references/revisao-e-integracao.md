# Revisão e integração

Leia antes de entregar em qualquer trilho e ao retomar um PR. Este arquivo é a única fonte do ciclo de entrega.

## 1. Papéis

- **Coordenador:** a conversa com a pessoa. Faz a conversa inicial, mantém `.memory/`, explica o resultado e faz o merge. Com auxiliares, faz também os commits, envios e publicações deles.
- **A, quem constrói:** o coordenador ou um auxiliar.
- **B, quem testa:** outro agente, escolhido por GF-14, que não construiu nada nessa entrega.
- **C, quem corrige, e D, quem testa de novo:** agentes que ainda não participaram do PR.

`<principal>` é a referência de comparação da principal: `origin/<nome>` depois de `git fetch`, ou a branch local sem remoto. `<destino>` é a branch local `<nome>`, onde acontece o merge sem GitHub; sem remoto, as duas são a mesma. Sem GitHub, a branch local faz o papel do PR, e o handoff, o dos comentários.

## 2. Regras gerais

1. **Quem muda a branch deixa a entrega pronta para o próximo.** Só vai para o GitHub versão que passou na prova de quem a fez: com GitHub, depois de cada commit dela (construção, correção, principal trazida ou registro), envie a branch sem forçar. A versão que falhou na própria prova fica em commit local na branch, com o tentado no handoff, e o próximo agente segue na mesma pasta do projeto. O PR, se houver, fica no último commit enviado. Antes de cada envio, confira todo o conteúdo publicado, inclusive memória e o histórico local que vai junto (GF-03), e que ele só tem os efeitos ditos na conversa inicial. Quando a versão passa na prova de quem a fez, garanta que o PR exista e abra-o se faltar. Só peça teste quando o topo do PR (`gh pr view <n> --json headRefOid`; sem GitHub, da branch) for o commit a testar e `git merge-base --is-ancestor <principal> <commit>` sair com 0.
2. **O repasse cita o PR se ele existe, e a branch se ainda não existe,** com ou sem GitHub: "/start teste o PR 12" ou "/start corrija a branch `corrige-detalhes`" (no Codex, `$start`). Se há commits locais à frente do PR, o repasse diz isso.
3. **Todo teste gera um parecer próprio, e vale o mais recente da versão atual.** O parecer leva `Rodada n/<GP-04> · teste k`, em que k conta os testes daquela rodada (1, 2...). Antes de publicar, procure esse número no PR (`gh pr view <n> --comments`) ou no handoff: se o parecer já está lá, não publique de novo; se outro ocupa o número, use o seguinte. Nunca descarte um resultado novo. A seção 5 diz o que muda a versão.
4. **O merge só junta o que foi testado, e isso se confere antes e depois.** Um commit pode entrar na principal no intervalo curto entre a última conferência e o merge, com ou sem GitHub, e nenhum comando daqui o impede: a conferência depois do merge detecta e manda testar a principal.
5. **Sem volta viável, não há merge.** O modo de voltar atrás descrito no PR e no resumo de entrega precisa estar disponível agora. Se não estiver, pare e explique.

## 3. Ciclo da entrega

1. **Branch.** Antes de editar qualquer arquivo, inclusive `.memory/`, crie a branch da entrega a partir da principal atualizada (GP-07). Nada vai direto para a principal. Em repositório sem nenhum commit, crie antes a principal com um commit vazio.
2. **A constrói.** Faz a mudança com a prova de GF-04, faz os commits (GF-11) e segue a regra 1. A descrição do PR diz, em linguagem simples, o que muda, como testar, os riscos e como voltar atrás. O handoff registra branch, base e número do PR.
3. **B testa de verdade.** Se a branch não contém a principal, traga-a com `git merge <principal>` e siga a regra 1. Um conflito aí é resolvido por quem constrói ou corrige, como parte da versão. B recebe só o PR ou a branch, os critérios combinados e as provas de A e segue o [contrato de teste](contrato-subagente.md), que confere o resultado pedido, e não só que a ação disparou.
4. **APROVADO.** Siga a seção 5.
5. **REPROVADO.** C corrige no mesmo PR, com commits novos na mesma branch. D testa a versão nova. Repita com um par novo até aprovar ou acabar o limite (seção 6).
6. **INCOMPLETO.** Faltou ambiente, acesso ou material, ou o topo não era o pedido (regra 1). Resolva o que faltou e peça novo teste. Se depender da pessoa (senha, acesso, custo), pare e explique.

Com auxiliares (`GP-02 = sim`), o coordenador abre cada papel pelo [contrato](contrato-subagente.md). Sem auxiliares, siga a seção 7.

## 4. Parecer

Formato no [contrato de teste](contrato-subagente.md), com o commit testado e o topo da principal testada. Com uma conta só, o GitHub não deixa aprovar o próprio PR, então o resultado fica num comentário, e isso basta.

Cada parecer tem um só publicador (regra 3). Com auxiliares, o coordenador publica no PR o texto sem mudança. Sem auxiliares, publica a própria conversa de teste. Sem GitHub, ou se não der para comentar, quem testa grava o parecer completo em `.memory/_rascunho/PARECER_<branch>_r<n>_t<k>.md` (`/` da branch vira `-`) na pasta do projeto, fora da cópia de teste e sem commit. Se o arquivo existe, use o próximo `k` livre, também no parecer, sem sobrescrever. O coordenador o registra sem mudança no handoff da branch, num commit só com o parecer e o estado.

Gravidade pela percepção da pessoa:
- **Grave:** percebe em um segundo de uso. Reprova.
- **Médio** (aparece prestando atenção) e **menor** (só comparando lado a lado): viram pendência, a não ser que violem um critério combinado ou causem regressão, risco concreto, mudança fora do escopo ou falta de prova obrigatória. Nesses casos, reprovam. Exemplo: um arredondamento discreto que muda o total contratado reprova; espaçamento sem efeito no combinado não reprova.
- Falha sem sinal visual, como exposição de dados, pode ser grave pelo efeito. Indique o cenário e a prova técnica.

Pendência anota-se uma vez em `.memory/TASKS/PENDENCIAS_FUTURAS.md` (FULL) ou em `.memory/00_INDEX.md` (LITE). Achado refutado ou duplicado leva motivo curto e sai. Zero bloqueios aprova; não peça outra passada só por sugestões. Issue só para bug ou tarefa fora do escopo do PR (GF-08). Problema do PR fica no PR.

## 5. Merge (GF-13)

1. Com o APROVADO vigente (regra 3), mostre o [resumo de entrega](../templates/full/DELIVERY.md) com o número do PR e pergunte "Posso fazer o merge?". Se o merge dispara sozinho um efeito externo, como publicar para clientes por uma automação de deploy, a pergunta diz isso com clareza, e o mesmo sim cobre os dois. Se não couber em linguagem simples, divida a entrega.
2. Com o sim, confira logo antes do merge:
   - **Branch:** `git diff --stat <aprovado> <atual>` só mostra arquivos de handoff, índice (`00_INDEX.md`, `TASKS/INDEX.md`) e pendências (`PENDENCIAS_FUTURAS.md`), e o `git diff` deles só traz o parecer, o estado da entrega e as pendências desse parecer. Essa é a lista inteira. Qualquer outra mudança, como critério ou decisão em `DECISIONS.md` ou arquivo do produto, é versão nova.
   - **Principal:** atualize a referência e confira que `git rev-parse <principal>` é a principal testada do parecer.
   - **Volta:** regra 5.
   - O destino é o combinado, não há conflito, as verificações obrigatórias passaram e os efeitos do merge são os da pergunta. Respeite as proteções existentes e nunca as contorne.
3. Se algo mudou, não junte. Versão nova vai ao teste na rodada seguinte. Se só a principal avançou, traga-a com `git merge <principal>` e peça novo teste (regra 1). Sem conflito, ele é o próximo teste da mesma rodada. Com conflito, resolvê-lo é correção e conta como rodada. Com o novo APROVADO, pergunte de novo.
4. Repita a comparação da principal imediatamente antes do comando, porque `--match-head-commit` só protege a branch do PR. Com GitHub, `gh pr merge <n> --match-head-commit <atual>`, com o método que o repositório aceita (`--merge`, `--squash` ou `--rebase`). Se o PR mudou, o comando falha: volte ao item 2. Sem GitHub, `git switch <destino>` e confira que `git rev-parse <destino>` é a principal testada (só atrás dela, avance com `git merge --ff-only <principal>`; outro caso, pare). Depois, `git merge --no-ff <atual>`.
5. Confirme depois: com GitHub, `gh pr view <n> --json state` mostra `MERGED`; sem GitHub, `git merge-base --is-ancestor <atual> <destino>` sai com 0. Atualize a referência e rode `git log --first-parent --oneline <principal testada>..<principal>` (sem GitHub, `..<destino>`). Deve aparecer só o commit do merge (no `--rebase`, só os commits do PR). Outra linha é um commit que entrou perto do merge, antes ou depois dele (regra 4): conte à pessoa o que mudou e peça um teste independente da principal como ficou. Se reprovar, a correção é uma entrega nova. Com remoto sem GitHub, enviar `<destino>` é envio externo: só com o sim da pessoa, que pode vir na pergunta do merge, e sem forçar. Recusado, pare e explique.

O número do PR e o commit aprovado ficam no handoff, dentro da branch, antes do merge. Não escreva na principal depois dele. Não ligue fila de merge automático na plataforma. Se a principal já exige fila (`gh api graphql -f query='{repository(owner:"<dono>",name:"<repo>"){pullRequest(number:<n>){isMergeQueueEnabled}}}'` traz `true`), não junte, nem com `--auto` ou `--admin`: pare e explique que a fila pode juntar uma combinação que ninguém testou.

## 6. Limite de rodadas (GF-09)

Uma rodada é uma versão construída ou corrigida mais o teste independente dela. A rodada 1 é A e B. Não zere a contagem por achado, agente, chat ou commit. Não gastam rodada: esperar resposta ou teste remoto (`PAUSED`), teste INCOMPLETO e novo teste só por avanço da principal sem conflito.

- Erro repetido não encerra o ciclo antes do limite, porque o agente novo é a hipótese nova.
- Se quem constrói ou corrige não faz a própria prova passar, não houve teste: isso não vira REPROVADO nem gasta rodada. Registre o tentado sem enviar (regra 1), e um agente novo assume a construção (regra 2). Se o segundo também não conseguir, marque `BLOCKED`, explique, inclusive que esses commits estão só no computador, e dê opções, como no limite.
- Acabou o limite sem aprovação: marque `BLOCKED`, [registre o bloqueio](../templates/core/BLOQUEIO.md) e explique em português simples o que falhou, o que foi tentado e o que está preservado (branch, PR aberto, nada revertido). Ofereça opções, como mais rodadas, reduzir o pedido ou pausar. Nunca peça rodadas extras antes disso. Sem merge.

## 7. Sem auxiliares

Com `GP-02 = nao`, ou se a ferramenta não abrir outra sessão, cada papel roda numa conversa nova, sem histórico, aberta pela pessoa na pasta do projeto com a frase da regra 2. O `/start` aciona a skill mesmo antes de a principal ter `.memory/`. A conversa nova faz o papel inteiro e acha o resto no PR e na branch local, que pode estar à frente do PR. Quem corrige parte do parecer vigente ou, se a construção parou antes do teste, do que o handoff registra como tentado, anota no handoff a rodada e o commit novo e segue a regra 1. Enquanto isso, use `PAUSED`. Quando a pessoa voltar, leia o PR, o handoff ou os arquivos de parecer, registre os pareceres locais (seção 4) e siga o ciclo. Sem nenhuma sessão independente possível, `BLOCKED`.

## 8. Retomada e proteção da principal

Ao retomar, confira no Git e no PR a branch, a versão, o parecer vigente, o saldo de rodadas e, com GitHub, os commits ainda não enviados (`git log origin/<branch>..<branch>` após `git fetch`; branch nunca enviada: todos). PR fechado sem merge não libera a próxima entrega. Não repita envio nem merge.

Não exija token manual, segunda conta nem configuração. Em repositório público, ofereça uma vez, na conversa inicial, a regra que obriga PR na principal com 0 aprovações. Lá ela é gratuita e só entra com o sim da pessoa. Não ofereça onde o plano não inclui o recurso e nunca sugira tornar um projeto público para ganhá-lo.
