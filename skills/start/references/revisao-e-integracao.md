# Revisão e integração

Leia antes de entregar em qualquer trilho e ao retomar um PR. Este arquivo é a única fonte do ciclo de entrega.

## 1. Papéis

- **Coordenador:** a conversa com a pessoa. Faz a conversa inicial, mantém `.memory/`, explica o resultado e faz o merge. Com auxiliares, faz também os commits, envios e publicações deles.
- **A, quem constrói:** o coordenador ou um auxiliar.
- **B, quem testa:** outro agente, escolhido por GF-14, que não construiu nada nessa entrega.
- **C, quem corrige, e D, quem testa de novo:** agentes que ainda não participaram do PR.

`<principal>` é a referência de comparação da principal: `origin/<nome>` depois de `git fetch`, ou a branch local sem remoto. `<destino>` é a branch local `<nome>`, onde acontece o merge sem GitHub; sem remoto, as duas são a mesma. Sem GitHub, a branch local faz o papel do PR, e o handoff, o dos comentários.

## 2. Regras gerais

1. **Código só vira commit depois de passar na prova de quem o fez.** Vale também para principal trazida e pausa. O que falhou e o tentado, anotado no handoff, ficam na pasta da entrega sem commit (seção 6). Com GitHub, depois de cada commit, envie a branch sem forçar. Abra o PR quando a entrega estiver pronta para o teste independente. No FULL, siga a ordem da [fase 04](fases-full.md). Antes de cada envio, confira cada commit que vai, inclusive memória (GF-03), e que ele só tem os efeitos ditos na conversa inicial. Só peça teste quando o topo do PR (`gh pr view <n> --json headRefOid`; sem GitHub, da branch) for o commit a testar e `git merge-base --is-ancestor <principal> <commit>` sair com 0.
2. **O repasse cita o PR se ele existe, e a branch se ainda não existe,** com ou sem GitHub: "/start teste o PR 12" ou "/start corrija a branch `corrige-detalhes`" (no Codex, `$start`).
3. **Todo teste gera um parecer próprio, e vale o mais recente da versão atual.** O parecer leva `Rodada n/<GP-04> · teste k`, em que k conta os testes daquela rodada (1, 2...). Antes de publicar, procure esse número no PR (`gh pr view <n> --comments`) ou no handoff: se o parecer já está lá, não publique de novo; se outro ocupa o número, use o seguinte. Nunca descarte um resultado novo. A seção 5 diz o que muda a versão.
4. **O merge só junta o que foi testado, e isso se confere antes e depois.** Nenhum comando daqui impede que um commit entre na principal entre a última conferência e o merge: a conferência depois detecta e manda testar a principal.
5. **Sem volta viável, não há merge.** O modo de voltar atrás descrito no PR e no resumo de entrega precisa estar disponível agora. Se não estiver, pare e explique.
6. **Arquivo da pessoa fora do Git não é substituído.** Antes de `git merge`, `git switch` ou outro comando que troque arquivos da pasta, compare na raiz duas listas, sendo `<outro>` o commit que chega. A primeira, o que muda, é `git -c core.quotepath=true diff --name-only --no-renames HEAD <x>`: `<x>` é `<outro>` em `git switch` e `--ff-only` e, nos demais merges, a árvore, primeira linha de `git merge-tree --write-tree HEAD <outro>`, que a dá até com conflito (saída 1). A segunda, o que está fora do Git, é `git -c core.quotepath=true ls-files --others --directory --no-empty-directory -x .memory/_rascunho/` e `git submodule status`. Pare se um caminho da primeira for igual a um da segunda, ficar dentro dele ou contê-lo, sem diferenciar maiúsculas nem acentos (códigos com `\`), se ficar em `.memory/_rascunho/`, se um comando falhar ou não der a árvore (Git antes da 2.38) ou na dúvida. Diga à pessoa qual arquivo é, sem abrir, e pergunte (GF-02).

## 3. Ciclo da entrega

1. **Branch.** Antes de editar qualquer arquivo, inclusive `.memory/`, crie a branch da entrega a partir da principal atualizada (GP-07 e regra 6). Nada vai direto para a principal. Em repositório sem nenhum commit, crie antes a principal com um commit vazio; se ela falta no remoto, peça o sim para enviá-la.
2. **A constrói.** Faz a mudança com a prova de GF-04, faz os commits (GF-11) e segue a regra 1. A descrição do PR diz, em linguagem simples, o que muda, como testar, os riscos e como voltar atrás. O handoff registra branch, base e número do PR.
3. **B testa de verdade.** Antes de chamar B, quem constrói, corrige ou coordena atualiza a branch: se ela não contém a principal, traga-a com `git merge --no-ff --no-commit <principal>` (regra 6), rode a prova e siga a regra 1. Se já há um merge pendente da tentativa anterior (`git rev-parse -q --verify MERGE_HEAD` responde), continue nele em vez de repetir o comando. Um conflito aí é resolvido por quem constrói ou corrige, como parte da versão. B nunca faz merge nem commit. Recebe só o PR ou a branch, os critérios combinados e as provas de A e segue o [contrato de teste](contrato-subagente.md).
4. **APROVADO.** Siga a seção 5.
5. **REPROVADO.** C corrige no mesmo PR, com commits novos na mesma branch. D testa a versão nova. Repita com um par novo até aprovar ou acabar o limite (seção 6).
6. **INCOMPLETO.** Faltou ambiente, acesso ou material, ou o topo não era o pedido (regra 1). Resolva o que faltou e peça novo teste. Se depender da pessoa (senha, acesso, custo), pare e explique.

Com auxiliares (`GP-02 = sim`), o coordenador abre cada papel pelo [contrato](contrato-subagente.md). Sem auxiliares, siga a seção 7.

## 4. Parecer

Formato no [contrato de teste](contrato-subagente.md). Com uma conta só, o GitHub não deixa aprovar o próprio PR, então o resultado fica num comentário, e isso basta.

Cada parecer tem um só publicador (regra 3). Com auxiliares, o coordenador publica no PR o texto sem mudança. Sem auxiliares, publica a própria conversa de teste. Sem GitHub, ou se não der para comentar, quem testa grava o parecer completo, sem commit e sem sobrescrever, no arquivo `.memory/_rascunho/PARECER_...` do [contrato de teste](contrato-subagente.md). O coordenador o registra sem mudança no handoff da branch, num commit só com o parecer e o estado.

Todo achado diz se acontece no uso normal, qual é a gravidade e se reprova.

**Uso normal ou raro.** Uso normal é o caminho até o resultado combinado, com os deslizes de qualquer pessoa: clicar duas vezes, deixar um campo vazio, fechar no meio, ficar sem internet. Caso escrito nos critérios combinados também conta como uso normal. Quem testa escreve no achado os passos de uma pessoa comum até o problema. Se não conseguir, o caso é raro.

**Gravidade pela percepção da pessoa:**
- **Grave:** percebe em um segundo de uso.
- **Médio:** aparece prestando atenção.
- **Menor:** só comparando lado a lado.
- Falha sem sinal visual, como exposição de dados, pode ser grave pelo efeito. Indique o cenário e a prova técnica.

**O que reprova:**

| Achado | Resultado |
| --- | --- |
| Mudança fora do escopo ou falta de prova obrigatória | Reprova |
| Uso normal, grave | Reprova |
| Uso normal, médio ou menor | Reprova se violar um critério combinado ou causar regressão ou risco concreto. Se não, vira pendência |
| Raro, mas o teste provou um estrago sem volta, como apagar arquivo da pessoa ou vazar senha | Reprova |
| Qualquer outro caso raro, mesmo grave ou com regressão | Vira pendência e não segura o merge |

Exemplos: um arredondamento discreto que muda o total contratado reprova; espaçamento sem efeito no combinado não reprova. Travar ao clicar duas vezes em Salvar reprova; travar só com um nome de 300 letras vira pendência.

Pendência anota-se uma vez em `.memory/TASKS/PENDENCIAS_FUTURAS.md` (FULL) ou em `.memory/00_INDEX.md` (LITE). Achado refutado ou duplicado leva motivo curto e sai. Zero bloqueios aprova; não peça outra passada só por sugestões. Issue só para bug ou tarefa fora do escopo do PR (GF-08). Problema do PR fica no PR.

## 5. Merge (GF-13)

1. Com o APROVADO vigente (regra 3), mostre o [resumo de entrega](../templates/full/DELIVERY.md) com o número do PR e pergunte "Posso fazer o merge?". Se o merge dispara sozinho um efeito externo, como publicar para clientes por uma automação de deploy, a pergunta diz isso com clareza, e o mesmo sim cobre os dois. Se não couber em linguagem simples, divida a entrega.
2. Com o sim, confira logo antes do merge:
   - **Branch:** `git diff --stat <aprovado> <atual>` só mostra arquivos de handoff, índice (`00_INDEX.md`, `TASKS/INDEX.md`) e pendências (`PENDENCIAS_FUTURAS.md`), e o `git diff` deles só traz o parecer, o estado da entrega e as pendências desse parecer. Essa é a lista inteira. Qualquer outra mudança, como critério ou decisão em `DECISIONS.md` ou arquivo do produto, é versão nova.
   - **Principal:** atualize a referência e confira que `git rev-parse <principal>` é a principal testada do parecer.
   - **Volta:** regra 5.
   - O destino é o combinado, não há conflito, as verificações obrigatórias passaram e os efeitos do merge são os da pergunta. Respeite as proteções existentes e nunca as contorne.
3. Se algo mudou, não junte. Versão nova vai ao teste na rodada seguinte. Se só a principal avançou, traga-a como na seção 3 e peça novo teste (regra 1). Sem conflito, ele é o próximo teste da mesma rodada. Com conflito, resolvê-lo é correção e conta como rodada. Com o novo APROVADO, pergunte de novo.
4. Repita a comparação da principal imediatamente antes do comando, porque `--match-head-commit` só protege a branch do PR. Com GitHub, `gh pr merge <n> --match-head-commit <atual>`, com o método que o repositório aceita (`--merge`, `--squash` ou `--rebase`). Se o PR mudou, o comando falha: volte ao item 2. Sem GitHub, com a regra 6 antes de cada comando a seguir, vá à pasta em que `<destino>` já está aberta (`git worktree list`) ou, se não houver, `git switch <destino>`. Se ela tem mudanças pendentes da pessoa em arquivos do Git (`git status --porcelain -uno`), pare e avise. Confira que `git rev-parse <destino>` é a principal testada (só atrás dela, avance com `git merge --ff-only <principal>`; outro caso, pare). Depois, `git merge --no-ff <atual>`.
5. Confirme depois: com GitHub, `gh pr view <n> --json state` mostra `MERGED`; sem GitHub, `git merge-base --is-ancestor <atual> <destino>` sai com 0. Atualize a referência e rode `git log --first-parent --oneline <principal testada>..<principal>` (sem GitHub, `..<destino>`). Deve aparecer só o commit do merge (no `--rebase`, só os commits do PR). Outra linha é um commit que entrou perto do merge, antes ou depois dele (regra 4): conte à pessoa o que mudou e peça um teste independente da principal como ficou. Se reprovar, a correção é uma entrega nova. Com remoto sem GitHub, enviar `<destino>` é envio externo: só com o sim da pessoa, que pode vir na pergunta do merge, e sem forçar. Recusado, pare e explique.

O número do PR e o commit aprovado ficam no handoff, dentro da branch, antes do merge. Não escreva na principal depois dele. Não ligue fila de merge automático na plataforma. Se a principal já exige fila (`gh api graphql -F owner=<dono> -F name=<repo> -F n=<n> -f query='query($owner:String!,$name:String!,$n:Int!){repository(owner:$owner,name:$name){pullRequest(number:$n){isMergeQueueEnabled}}}'` traz `true`), não junte, nem com `--auto` ou `--admin`: pare e explique que a fila pode juntar uma combinação que ninguém testou. Se a consulta falhar, isso não prova que não há fila: não junte sem confirmar.

## 6. Limite de rodadas (GF-09)

Uma rodada é uma versão construída ou corrigida mais o teste independente dela. A rodada 1 é A e B. Não zere a contagem por achado, agente, chat ou commit. Não gastam rodada: esperar resposta ou teste remoto (`PAUSED`), teste INCOMPLETO e novo teste só por avanço da principal sem conflito.

- Erro repetido não encerra o ciclo antes do limite, porque o agente novo é a hipótese nova.
- Se quem constrói ou corrige não faz a própria prova passar, não houve teste nem commit (regra 1): isso não vira REPROVADO nem gasta rodada. Um agente novo continua na mesma pasta, pela frase da regra 2, mesmo com worktree ou auxiliar, sem trocar de branch, limpar ou guardar as mudanças em outro lugar. Se o segundo também falhar, marque `BLOCKED`, explique que a tentativa está só nos arquivos daquela pasta, sem commit, não apague nada e dê opções, como no limite.
- Acabou o limite sem aprovação: marque `BLOCKED`, [registre o bloqueio](../templates/core/BLOQUEIO.md) e explique em português simples o que falhou, o que foi tentado e o que está preservado (branch, PR aberto, nada revertido). Ofereça opções, como mais rodadas, reduzir o pedido ou pausar. Nunca peça rodadas extras antes disso. Sem merge.

## 7. Sem auxiliares

Com `GP-02 = nao`, ou se a ferramenta não abrir outra sessão, cada papel roda numa conversa nova, sem histórico, aberta pela pessoa na pasta da entrega (a worktree, se houver) com a frase da regra 2. O `/start` aciona a skill mesmo antes de a principal ter `.memory/`. A conversa nova faz o papel inteiro a partir do PR e do parecer vigente ou, se a construção parou, dos arquivos sem commit e do tentado no handoff. Se há mudanças sem commit, faz antes a pergunta de proteção da [retomada](modos-entrada.md). Quem corrige anota no handoff a rodada e o commit novo e segue a regra 1. Enquanto isso, use `PAUSED`. Quando a pessoa voltar, leia o PR, o handoff ou os arquivos de parecer, registre os pareceres locais (seção 4) e siga o ciclo. Sem nenhuma sessão independente possível, `BLOCKED`.

## 8. Retomada e proteção da principal

Ao retomar, confira no Git e no PR a branch, a versão, o parecer vigente e o saldo de rodadas. Com GitHub, commit que falta no remoto após `git fetch` só é enviado se o handoff registra que ele passou na prova (regra 1). Se não registra, ou se é uma pausa antiga sem prova, não envie: pare e explique. PR fechado sem merge não libera a próxima entrega. Não repita envio nem merge.

Não exija token manual, segunda conta nem configuração. Em repositório público, ofereça uma vez, na conversa inicial, a regra que obriga PR na principal com 0 aprovações. Lá ela é gratuita e só entra com o sim da pessoa. Não ofereça onde o plano não inclui o recurso e nunca sugira tornar um projeto público para ganhá-lo.
